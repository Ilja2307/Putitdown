# Overlay & Service Reliability

> The full-screen reminder overlay, the foreground service that detects app-opens, and the recovery mechanisms that keep the service alive on hostile OEMs.
>
> This is the tech-densest area of the codebase. Most subtle bugs in Putitdown will live here.
>
> Referenced by: `CONCEPT.md` §5.1 (overlay), §5.2 (notification), §5.3 (milestones), Task 1 spike decision gate.

---

## 1. Overlay Architecture

### 1.1 The challenge

Drawing a full-screen Compose UI on top of another app (Instagram, TikTok) requires a `WindowManager.addView` call with a custom `View` that wraps Compose. Compose normally lives inside an `Activity` and gets its `LifecycleOwner`, `ViewModelStoreOwner`, and `SavedStateRegistryOwner` from the host. In a `WindowManager`-attached view there is no host, so we must provide all three ourselves.

If we get this wrong, two things happen:
- **Crashes** on first overlay show, because Compose's `setContent` requires the owners.
- **Memory leaks** that accumulate across overlays: every overlay creates Compose instances that retain references to the previous overlay's state.

Both are common enough that this is **Task 1 in the project plan**: a 4-hour spike to verify the pattern works on minimum-SDK 26 emulator and a real device before the rest of the build proceeds.

### 1.2 Spike acceptance criteria

Task 1 must demonstrate, on a clean API-26 emulator and a real device:

1. Overlay shows on tap of a launcher icon (proxying for tracked-app open) within 500ms.
2. Mascot + quote + dismiss button render correctly with Material 3 styling.
3. 100 successive show → dismiss cycles leave heap usage flat (within 2 MB of baseline).
4. Compose recomposition triggered by state change inside the overlay works (e.g., button text changes).
5. The pattern is documented in the spike commit as the canonical overlay implementation.

If any criterion fails: spike is red → fall back to XML overlay layout (still possible with the rest of the app in Compose). Document the decision in `OVERLAY_DECISION.md` in the repo root.

### 1.3 The pattern (canonical)

```kotlin
class OverlayHost(
    private val context: Context,
    private val windowManager: WindowManager
) : LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner {

    private val lifecycleRegistry = LifecycleRegistry(this)
    private val store = ViewModelStore()
    private val savedStateRegistryController = SavedStateRegistryController.create(this)

    override val lifecycle: Lifecycle get() = lifecycleRegistry
    override val viewModelStore: ViewModelStore get() = store
    override val savedStateRegistry: SavedStateRegistry get() = savedStateRegistryController.savedStateRegistry

    private var composeView: ComposeView? = null

    init {
        savedStateRegistryController.performAttach()
        savedStateRegistryController.performRestore(null)
        lifecycleRegistry.currentState = Lifecycle.State.INITIALIZED
    }

    fun show(content: @Composable () -> Unit) {
        check(composeView == null) { "Overlay already shown; call dismiss() first" }

        val view = ComposeView(context).apply {
            setViewTreeLifecycleOwner(this@OverlayHost)
            setViewTreeViewModelStoreOwner(this@OverlayHost)
            setViewTreeSavedStateRegistryOwner(this@OverlayHost)
            setContent(content)
        }
        composeView = view

        val layoutParams = WindowManager.LayoutParams(
            WindowManager.LayoutParams.MATCH_PARENT,
            WindowManager.LayoutParams.MATCH_PARENT,
            WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY,
            WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE or
                WindowManager.LayoutParams.FLAG_LAYOUT_IN_SCREEN or
                WindowManager.LayoutParams.FLAG_LAYOUT_INSET_DECOR,
            PixelFormat.TRANSLUCENT
        )

        lifecycleRegistry.currentState = Lifecycle.State.RESUMED
        windowManager.addView(view, layoutParams)
    }

    fun dismiss() {
        val view = composeView ?: return
        windowManager.removeView(view)
        view.disposeComposition()
        lifecycleRegistry.currentState = Lifecycle.State.DESTROYED
        store.clear()
        composeView = null
    }
}
```

**Critical points:**

- Set all three `setViewTree*Owner` calls **before** `setContent`. Compose checks them at composition time.
- `disposeComposition()` is mandatory in `dismiss()`. Without it, Compose retains the previous content tree.
- `store.clear()` releases any `ViewModel`s the overlay's composables created.
- The `LifecycleRegistry` transitions through `INITIALIZED → RESUMED → DESTROYED`. We skip `STARTED` because the overlay has no paused-but-attached state — it's either showing or removed.
- The `check(composeView == null)` guard prevents double-show races. If the polling service detects an app-open while an overlay is already showing (e.g., user switched apps quickly), the second `show()` is rejected. Caller handles by waiting or skipping.

### 1.4 Layout parameters explained

| Flag | Reason |
|------|--------|
| `MATCH_PARENT` width + height | Full-screen overlay |
| `TYPE_APPLICATION_OVERLAY` | Required since Android 8 for non-system apps drawing over others |
| `FLAG_NOT_FOCUSABLE` | Lets the underlying app keep input focus; we capture taps via Compose `Modifier.clickable` only on our buttons |
| `FLAG_LAYOUT_IN_SCREEN` + `FLAG_LAYOUT_INSET_DECOR` | Extends our overlay under status/nav bars so the mascot fills the whole screen |
| `PixelFormat.TRANSLUCENT` | Allows our Compose content (with rounded corners, shadows) to render correctly |

We deliberately do **not** use `FLAG_NOT_TOUCH_MODAL`. The default behavior — overlay receives all touches in its bounds — is what we want for the dismiss button.

### 1.5 Memory leak prevention checklist

For any change to `OverlayHost` or its callers, verify:

- [ ] `dismiss()` always called before letting `OverlayHost` go out of scope.
- [ ] No `ViewModel` inside the overlay holds a reference to `Application` context (use `viewModelScope` for coroutines).
- [ ] No `Composition` callbacks (`DisposableEffect`) leak listeners (every `onDispose` must clean up).
- [ ] No `BroadcastReceiver` registered inside overlay composables (register at service level instead).

The 100-cycle spike test (1.2 criterion 3) verifies these in aggregate.

---

## 2. Lockscreen Interaction

### 2.1 The problem

User opens Instagram from the lockscreen widget on some Androids (e.g., "Tap to wake + tap shortcut" combos), or has the device set to wake-and-unlock-on-fingerprint, or simply has the phone unlocked but the screen is about to lock when our polling tick fires.

If we call `windowManager.addView` while `KeyguardManager.isKeyguardLocked() == true`, the overlay either:
- Appears over the lockscreen (system policy violation on some Android versions; may trigger SecurityException on others)
- Appears but is invisible until unlock (user sees a black flash, then the overlay)
- Is silently denied by the OS

None of these are acceptable.

### 2.2 The check

Before every `OverlayHost.show()`:

```kotlin
fun canShowOverlayNow(): Boolean {
    val km = context.getSystemService(Context.KEYGUARD_SERVICE) as KeyguardManager
    if (km.isKeyguardLocked) return false
    val pm = context.getSystemService(Context.POWER_SERVICE) as PowerManager
    if (!pm.isInteractive) return false
    return Settings.canDrawOverlays(context)
}
```

If `canShowOverlayNow()` returns false, skip this show attempt. Do not queue it for retry — the user already moved on.

### 2.3 Race: app open detected, then user locks phone immediately

Polling tick at `T=0ms` detects `instagram.android` foreground.
At `T=200ms` user presses power button → device locks.
At `T=500ms` our service finishes processing and calls `show()`.
At `T=501ms` `isKeyguardLocked() = true` → we skip.

**This is correct behavior.** The cooldown for this app is **not** consumed because we never showed. Next time the user opens the same app post-unlock, we try again, subject to normal cooldown.

```kotlin
fun handleAppOpened(pkg: String) {
    if (!shouldShowReminderFor(pkg)) return  // cooldown check
    if (!canShowOverlayNow()) {
        // Don't consume cooldown; just skip.
        return
    }
    overlayHost.show { ReminderOverlay(pkg) }
    markReminderShownFor(pkg)  // Consume cooldown only after successful show.
}
```

---

## 3. Foreground-App Detection

### 3.1 Polling, not AccessibilityService

Putitdown uses `UsageStatsManager.queryEvents` polled every 1.5 seconds. We deliberately **do not** use `AccessibilityService` for foreground detection, even though it would give us instant (0ms) latency. Reason: Play Store policy. See `docs/PLAY_STORE_RISKS.md`.

**Resulting latency:** 0–1500ms between the user opening Instagram and the overlay appearing. Average ~750ms. Users will perceive this as "the overlay shows up a moment after I tap" — acceptable; not "instant".

### 3.2 The polling loop

```kotlin
class ForegroundAppDetector(
    private val usageStatsManager: UsageStatsManager,
    private val trackedPackages: Set<String>,
    private val onTrackedAppOpened: (String) -> Unit
) {
    private var lastQueryEndMs: Long = System.currentTimeMillis()

    fun tick() {
        val now = System.currentTimeMillis()
        val events = usageStatsManager.queryEvents(lastQueryEndMs, now)
        val event = UsageEvents.Event()
        var lastForegroundedPkg: String? = null

        while (events.hasNextEvent()) {
            events.getNextEvent(event)
            if (event.eventType == UsageEvents.Event.ACTIVITY_RESUMED) {
                lastForegroundedPkg = event.packageName
            }
        }

        if (lastForegroundedPkg != null && lastForegroundedPkg in trackedPackages) {
            onTrackedAppOpened(lastForegroundedPkg)
        }

        lastQueryEndMs = now
    }
}
```

**Notes:**
- We process only `ACTIVITY_RESUMED` events. Other event types (`ACTIVITY_PAUSED`, `CONFIGURATION_CHANGE`, etc.) are ignored.
- We pick the **last** resumed event in the query window. This handles "user switched Insta → WhatsApp → TikTok" within one 1.5s window: we trigger on TikTok only.
- `lastQueryEndMs` ensures no event is processed twice across ticks.

### 3.3 App-switch within tracked apps

Scenario: user opens Insta (overlay fires for Insta), dismisses, taps TikTok within 10 seconds.

- Polling tick detects TikTok foregrounded.
- TikTok is in tracked set, has its own cooldown.
- If TikTok cooldown allows: overlay shows for TikTok too.

This is intentional: each tracked app has its own cooldown clock. The user explicitly opted into multiple apps, so multiple reminders within a short window is expected behavior.

### 3.4 Self-loop avoidance

If our own app (`com.putitdown.app`) appears in the foreground (e.g., user tapped the persistent notification to open Main Screen), we obviously don't fire an overlay. Tracked-apps set never contains our own package; the picker UI filters it out.

---

## 4. Foreground Service Architecture

### 4.1 Service type and subtype

```xml
<service
    android:name=".service.PutitdownService"
    android:foregroundServiceType="specialUse"
    android:exported="false">
    <property
        android:name="android.app.PROPERTY_SPECIAL_USE_FGS_SUBTYPE"
        android:value="Real-time screen time tracking and user-initiated digital wellbeing reminders that require continuous monitoring of foreground app changes via UsageStatsManager." />
</service>
```

This subtype string is reviewed by Google when the app is submitted. See `docs/PLAY_STORE_RISKS.md` for the fallback plan if rejected.

### 4.2 Notification channel

```kotlin
val channel = NotificationChannel(
    "screen_time_status",
    "Screen Time Status",
    NotificationManager.IMPORTANCE_LOW
).apply {
    description = "Zeigt deine heutige Screentime und Streak an."
    setShowBadge(false)
    setSound(null, null)
    enableVibration(false)
    // For lockscreen visibility hint to work:
    lockscreenVisibility = Notification.VISIBILITY_PUBLIC
}
```

`VISIBILITY_PUBLIC` is the channel default; users can still override per-notification visibility in system settings (which is why the lockscreen-hint screen exists in onboarding).

### 4.3 Adaptive tick strategy

The service ticks at one of three intervals depending on device state:

```kotlin
fun nextTickDelayMs(): Long {
    val pm = context.getSystemService(Context.POWER_SERVICE) as PowerManager
    return when {
        !pm.isInteractive -> 5L * 60_000L      // Screen off: 5 min
        else -> 60_000L                          // Screen on: 1 min
    }
    // Doze mode: handled by alarm receiver, not the loop
}
```

Plus immediate ticks triggered by:

- `Intent.ACTION_SCREEN_ON` broadcast → tick immediately so notification is fresh when user looks.
- `Intent.ACTION_USER_PRESENT` broadcast → tick immediately after unlock.
- Heartbeat-watchdog `AlarmManager` callback (every 15 min) → tick + verify service health.

Each tick performs:

1. Query UsageStatsManager for today's usage of tracked apps.
2. Compute total milliseconds for today.
3. Compare to `daily_limit_minutes * 60_000`.
4. Update persistent notification content.
5. Check milestone crossings (see `docs/STREAK_AND_FORGIVE.md`).
6. Write heartbeat timestamp to DataStore.

This is ~300 wakeups/day with screen mostly off (vs ~1440 in a naive 60s loop), well within Play Store's "responsible background work" guidelines.

### 4.4 Heartbeat write

At the end of every tick:

```kotlin
dataStore.edit { prefs ->
    prefs[KEY_HEARTBEAT] = System.currentTimeMillis()
}
```

Used by:
- Service-kill detection (Main Screen banner if stale > 5 min).
- Time-manipulation detection (see `docs/DATE_HANDLING.md`).
- 14-day dormancy recovery (see §5.4 below).

---

## 5. Service Lifecycle & Recovery

A service has multiple ways to die on Android, and multiple ways to come back. We handle all of them.

### 5.1 Initial start

After onboarding Step 6, before navigating to Main Screen:

```kotlin
val intent = Intent(context, PutitdownService::class.java)
ContextCompat.startForegroundService(context, intent)
```

The service immediately:
1. Creates notification channel (idempotent).
2. Posts initial persistent notification.
3. Calls `startForeground(NOTIF_ID, notification, FOREGROUND_SERVICE_TYPE_SPECIAL_USE)`.
4. Schedules first tick.
5. Schedules midnight `AlarmManager` job for 00:01 (see `docs/STREAK_AND_FORGIVE.md`).
6. Schedules 15-min watchdog `AlarmManager` job.

### 5.2 Boot recovery

```xml
<receiver android:name=".receiver.BootReceiver"
    android:exported="true"
    android:enabled="true">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
</receiver>
```

**Important:** we use `BOOT_COMPLETED`, not `LOCKED_BOOT_COMPLETED`. The latter fires before the user has unlocked the device, during Direct Boot mode, when our encrypted DataStore is **not yet readable**. Touching it would crash.

```kotlin
class BootReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        if (intent.action != Intent.ACTION_BOOT_COMPLETED) return
        if (!UserManager.get(context).isUserUnlocked) {
            // Defensive: shouldn't happen for BOOT_COMPLETED, but if device is in
            // an unusual state, defer via AlarmManager 30s later.
            scheduleDelayedServiceStart(context, delayMs = 30_000)
            return
        }
        if (isOnboardingCompleted()) {
            val intent = Intent(context, PutitdownService::class.java)
            ContextCompat.startForegroundService(context, intent)
        }
    }
}
```

### 5.3 Watchdog (AlarmManager every 15 minutes)

```kotlin
fun scheduleWatchdog(context: Context) {
    val alarmManager = context.getSystemService(Context.ALARM_SERVICE) as AlarmManager
    val pendingIntent = PendingIntent.getBroadcast(
        context,
        REQ_WATCHDOG,
        Intent(context, WatchdogReceiver::class.java),
        PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
    )
    alarmManager.setExactAndAllowWhileIdle(
        AlarmManager.RTC_WAKEUP,
        System.currentTimeMillis() + 15L * 60_000L,
        pendingIntent
    )
}
```

```kotlin
class WatchdogReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        if (!isServiceRunning(context, PutitdownService::class.java)) {
            ContextCompat.startForegroundService(
                context,
                Intent(context, PutitdownService::class.java)
            )
        }
        scheduleWatchdog(context)  // re-arm
    }
}
```

`isServiceRunning` uses `ActivityManager.getRunningServices()` (deprecated in API 26+ but still works for own-app introspection).

### 5.4 14-day dormancy recovery

User installs Putitdown, completes onboarding, then doesn't open the app for 14 days. The OEM aggressively cached/killed the service. Watchdog alarms may have been suppressed too. UsageStatsManager shows continued Insta opens during this period.

Recovery on next app launch:

```kotlin
fun checkDormancyOnLaunch() {
    val lastHeartbeat = heartbeat_last_tick_epoch_ms
    val now = System.currentTimeMillis()
    val daysDormant = (now - lastHeartbeat) / (24L * 60L * 60_000L)

    if (daysDormant >= 1L) {
        // Backfill streak history from UsageStats for missed days
        backfillStreakHistory(fromDate = LocalDate.now().minusDays(daysDormant + 1))
    }
    if (daysDormant >= 7L) {
        // Show re-engagement banner per CONCEPT.md §10
        showReEngagementBanner(daysDormant)
    }
    // Restart service regardless
    ContextCompat.startForegroundService(
        context,
        Intent(context, PutitdownService::class.java)
    )
}
```

The `backfillStreakHistory` call is detailed in `docs/STREAK_AND_FORGIVE.md`. Important property: backfill **can only confirm or break** existing streak; it cannot synthetically increase it (anti-cheat).

### 5.5 Screen-on as a recovery hook

If the service has been killed and the user simply uses the phone normally (no app launch), the next `ACTION_SCREEN_ON` broadcast wakes our `ScreenStateReceiver`:

```kotlin
class ScreenStateReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        when (intent.action) {
            Intent.ACTION_SCREEN_ON, Intent.ACTION_USER_PRESENT -> {
                if (isOnboardingCompleted() && !isServiceRunning(context, PutitdownService::class.java)) {
                    ContextCompat.startForegroundService(
                        context,
                        Intent(context, PutitdownService::class.java)
                    )
                }
            }
        }
    }
}
```

Registered **at runtime** (not in manifest), from the service itself when it starts. On manifest-registered receivers, screen-on intents are not delivered on Android 7+. Runtime-registered receivers do receive them.

This means: if the service is dead, no one is registering the receiver, so the receiver doesn't fire. **This is acceptable** — the watchdog alarm + boot receiver + dormancy-on-launch cover the other paths.

---

## 6. OEM-Specific Battery Handling

### 6.1 Hostile OEMs

| Manufacturer | Behavior | Mitigation deep-link available? |
|--------------|----------|--------------------------------|
| Xiaomi (MIUI) | Aggressive background kill, "Battery Saver" auto-applied | Yes — `Settings.ACTION_APPLICATION_DETAILS_SETTINGS` + manual MIUI navigation |
| Huawei (EMUI) | "Protected Apps" whitelist required | No standard deep-link; show screenshot guide |
| Oppo / OnePlus (ColorOS / OxygenOS) | Auto-launch + battery exemption needed | Partial; varies by version |
| Samsung (One UI) | "Sleeping apps" auto-categorization | `Settings.ACTION_BATTERY_USAGE` works on most One UI versions |
| Vivo (FuntouchOS) | Similar to Oppo | No standard deep-link |

### 6.2 Detection

```kotlin
fun isHostileOEM(): Boolean {
    val manufacturer = Build.MANUFACTURER.lowercase()
    return manufacturer in setOf("xiaomi", "redmi", "poco", "huawei", "honor",
                                  "oppo", "oneplus", "realme", "vivo")
}

// Samsung is treated separately because its deep-link works most of the time
fun isSamsung(): Boolean = Build.MANUFACTURER.equals("samsung", ignoreCase = true)
```

### 6.3 Onboarding-time OEM instruction screen

If `isHostileOEM() == true`, after Step 5 (permissions) but before Step 6 (done), insert an extra screen.

**Layout (final copy curated during implementation task):**

> **Headline:** *"Dein [Hersteller] braucht etwas Extra-Liebe."*
>
> **Subhead:** *"Diese Geräte killen Hintergrund-Apps wie uns. Damit Putitdown funktioniert, einmal das hier:"*
>
> **Per-OEM step list** with 3–5 actionable steps + accompanying screenshots in `res/drawable/`.
>
> **Button:** *"Geht klar"* (continues to Step 6 regardless of whether user followed steps; we can't verify externally)

**Step content per OEM is NOT specified here.** It depends on the actual MIUI / OneUI / ColorOS version at implementation time, which versions change UI flow between releases. The implementation task does the following:

1. Identify current major version of each hostile OEM (per Statcounter or similar).
2. Walk through the battery-whitelist + auto-start flow on a real device (or emulator with OEM skin if available).
3. Write the step-by-step copy + capture screenshots.
4. Store under `res/drawable/oem_<manufacturer>_step_<n>.png`.
5. Strings under `res/values-de/strings.xml` as `oem_<manufacturer>_step_<n>` keys.

This is the only screen where we tolerate the user not actually completing the action — there's no API to detect whether MIUI's auto-start is enabled.

### 6.4 Runtime banner if kills detected

In Main Screen, if heartbeat staleness >5 min has been detected within last 24h:

> **Banner:** *"Android killt mich. Hilf mir auf die Whitelist?"*
>
> **CTA button:** *"Reparieren"* → opens OEM-specific deep-link (or generic battery settings on non-hostile OEMs).

Banner dismissible; reappears if kills continue. Tracked via `kill_detected_count` in DataStore.

---

## 7. Animation Performance Budget

### 7.1 Targets

| Device class | Target FPS | Acceptable floor |
|--------------|-----------|------------------|
| Pixel-class (mid-2020 onward), Performance Class ≥ 11 | 60 FPS | 45 FPS |
| Mid-range 2018–2020 | 30 FPS | 24 FPS |
| Min-SDK 26 budget devices | 24 FPS | Skip animation, static crossfade |

### 7.2 Detection

API 31+ exposes Media Performance Class:

```kotlin
fun deviceTier(): DeviceTier {
    if (Build.VERSION.SDK_INT < Build.VERSION_CODES.S) return DeviceTier.LEGACY
    val pc = Build.VERSION.MEDIA_PERFORMANCE_CLASS
    return when {
        pc >= 13 -> DeviceTier.HIGH
        pc >= 11 -> DeviceTier.MID
        else -> DeviceTier.LOW
    }
}

enum class DeviceTier { HIGH, MID, LOW, LEGACY }
```

### 7.3 Animation behavior per tier

| Tier | Breathing circle |
|------|------------------|
| HIGH / MID | Smooth `infiniteRepeatable` `tween(4000, easing = EaseInOutSine)` |
| LOW | Crossfade between two static frames at 1Hz |
| LEGACY (pre-API 31) | Static mascot, no animation |

This is checked once in the overlay composable; no runtime FPS measurement needed (which would itself cost frames).

### 7.4 If user has reduced-motion accessibility setting

```kotlin
val accessibilityManager = context.getSystemService(Context.ACCESSIBILITY_SERVICE) as AccessibilityManager
val reduceMotion = accessibilityManager.isReduceMotionEnabled  // API 31+ only

if (reduceMotion) {
    // Static mascot, no breathing animation, regardless of tier
}
```

See `docs/ACCESSIBILITY.md` for the full a11y story.

---

## 8. Day-0 Tutorial Lifecycle

### 8.1 One-shot logic with time cap

```kotlin
fun shouldShowDay0Tutorial(): Boolean {
    if (day0_tutorial_shown) return false
    if (!onboarding_completed) return false
    val completedAt = onboarding_completed_at_epoch_ms
    val now = System.currentTimeMillis()
    val twentyFourHours = 24L * 60L * 60_000L
    return (now - completedAt) <= twentyFourHours
}
```

After 24h, the tutorial is skipped even if it never fired — the "magic moment" expired.

### 8.2 Persistence

```kotlin
// DataStore
day0_tutorial_shown: Boolean = false
onboarding_completed_at_epoch_ms: Long = 0L
```

Set `day0_tutorial_shown = true` immediately after the tutorial overlay is shown (not after dismiss — so a crash mid-tutorial doesn't loop it).

### 8.3 Tutorial overlay variant

Same `OverlayHost` as standard reminder, but with different composable content:

- Mascot enters with slight bounce animation (1 second).
- Speech bubble 1: *"Hi, ich bin [Name]. Das hier passiert jedes Mal, wenn du Insta öffnest."* — fade in over 0.5s, hold 3s.
- Speech bubble 2: *"Ich nerve dich nicht ständig, versprochen."* — fade swap, hold 3s.
- Speech bubble 3: *"Aber jetzt: probier's, mach das Handy weg."* — fade swap, hold 3s.
- Then transitions into the standard reminder layout (breathe phase + dismiss).

Total tutorial-specific time: ~10 seconds before standard 5s breathe begins.

---

## 9. Test Requirements

Per `docs/ARCHITECTURE.md` §Test Strategy:

- `OverlayHostTest` (instrumented, on emulator):
  - 100 show/dismiss cycles, heap delta < 2 MB.
  - Recomposition after state change works.
  - `dismiss()` releases the ViewModelStore.
- `ForegroundAppDetectorTest` (unit):
  - Single ACTIVITY_RESUMED in window → callback fires once with correct package.
  - Multiple events in window → callback fires only for last tracked-app event.
  - Untracked app foregrounded → no callback.
- `LockscreenInteractionTest` (unit, mocked KeyguardManager):
  - `canShowOverlayNow()` returns false when locked, true when unlocked-and-interactive.
- `WatchdogReceiverTest` (unit, mocked ServiceState):
  - When service dead → starts service.
  - When service alive → does nothing.
  - Always re-arms next alarm.

**Deliberately skipped for v1:**

- Real-device OEM kill testing on Xiaomi/Huawei/Oppo. Manual smoke test on a real Samsung device counts as the v1 verification.
- Full overlay rendering tests across all 6 mascot states. Visual QA done manually.

Coverage target: ~60% on `overlay/` and `service/` packages. The overlay code is mostly interaction with system APIs that are hard to unit test cheaply; integration tests on emulator are higher-value.

---

## 10. Forbidden Patterns

```kotlin
// ❌ Do not use AccessibilityService for foreground detection.
// Reason: Play Store policy. See docs/PLAY_STORE_RISKS.md.

// ❌ Do not poll UsageStatsManager at < 1 second intervals.
// Reason: Battery drain, Play Store flagging.

// ❌ Do not call windowManager.removeView() without first calling composeView.disposeComposition().
// Reason: Memory leak.

// ❌ Do not use LOCKED_BOOT_COMPLETED for service restart.
// Reason: DataStore is encrypted in Direct Boot mode; service will crash on first DB read.

// ❌ Do not register screen-on receivers in the manifest.
// Reason: Android 7+ ignores manifest-registered SCREEN_ON receivers.

// ❌ Do not use AlarmManager.setExact() without setExactAndAllowWhileIdle() variant for midnight.
// Reason: Doze mode will defer the alarm by hours.

// ❌ Do not assume the service stays running forever.
// Reason: Every OEM kills foreground services eventually. Design every code path with "service may have just started" in mind.
```