# Performance Budget — Design Constraints

> Concrete performance targets that **shape how the code is written**. These are not tests Claude Code runs; they are constraints Claude Code respects while implementing each module.
>
> Verification against these targets happens **once**, in the final QA phase (Task 14), on the user's real device. Until then, "performance" means "wrote the code the right way so we won't blow these budgets later."
>
> Referenced by: `docs/OVERLAY_AND_RELIABILITY.md` §4.3 (adaptive tick), §7 (animation tiers); `docs/ARCHITECTURE.md` §10 (linting catches some antipatterns).

---

## 1. Targets That Matter

| Metric | Good | Acceptable | Red flag |
|--------|------|------------|----------|
| Battery (background, screen off) | < 1% / hour | 1–2% / hour | > 2% / hour → Play Store flags |
| Battery (foreground, overlay shown) | < 3% / hour | 3–5% / hour | > 5% → user notices |
| Service heap | < 30 MB | 30–60 MB | > 60 MB → OOM kills on low-end |
| Service heap delta over 100 overlay cycles | < 2 MB | 2–5 MB | > 5 MB → leak |
| APK size (release, after R8) | < 8 MB | 8–15 MB | > 15 MB → user hesitates to install |
| Cold start (notification tap → Main visible) | < 800 ms | < 1.5 s | > 2 s → user thinks app is broken |
| UsageStats query (per tick, 10 apps) | < 30 ms | < 100 ms | > 200 ms → tick budget blown |
| Overlay first frame after trigger | < 500 ms | < 1500 ms | > 1500 ms → "the overlay is laggy" |

These targets are measured on a **mid-range device** (e.g., Pixel 6a or equivalent). On low-end devices (Performance Class ≤ 10), expect ~2× the times; acceptable as long as nothing crosses red-flag levels.

---

## 2. Battery — The Critical One

### 2.1 Sources of background drain

| Source | Mitigation |
|--------|------------|
| Polling UsageStatsManager every 1.5s | Already adaptive: 60s/5min split per `docs/OVERLAY_AND_RELIABILITY.md` §4.3 |
| Wakelocks from `setExactAndAllowWhileIdle` | Used only for midnight job + 15-min watchdog — 100 wakeups/day total, acceptable |
| Notification updates | Use `notify()` with `NotificationCompat.Builder().setOngoing(true).setOnlyAlertOnce(true)` to suppress re-alerts |
| Compose recomposition inside foreground service | Service doesn't render Compose; only ViewModels do, and they're observed by UI which is lifecycle-aware |

### 2.2 Measurement (Task 14 only — user activity, physical device)

Battery drain cannot be measured by Claude Code or any static analysis. It requires a real Android device sitting idle for hours. **This is a user activity executed once in Task 14 (Final QA), not during implementation tasks.**

Until Task 14, "performance" means writing code that respects the design constraints in this document — adaptive tick, no allocations in tick paths, no eager work in Application.onCreate, etc. We trust the code to be good and verify on real device once.

When Task 14 arrives, the user follows this procedure on their personal Android device.

**Setup on WSL (Windows host)**:

1. Install ADB on Windows side (`scoop install adb` or Android Studio Platform Tools).
2. Connect Android device via USB, enable USB Debugging in Developer Options.
3. Either use `adb.exe` directly from Windows PowerShell, OR
4. Install `usbipd-wsl` (https://github.com/dorssel/usbipd-win) to forward the USB device into WSL, then `adb` works inside WSL.

**Procedure**:

```bash
# Verify device is connected
adb devices

# Reset battery stats baseline
adb shell dumpsys batterystats --reset

# Disconnect USB cable (important — USB charges the device, invalidates measurement)
# Lock device and leave on a table for 2 hours

# Reconnect USB, pull stats
adb shell dumpsys batterystats > stats.txt

# Search for our app
grep -A 5 "com.putitdown.app" stats.txt
```

Look for `Estimated power use` or `Computed drain` lines. The total drain for `com.putitdown.app` divided by 2 hours should be under 2%/hour.

If above the target: the user reports back to Claude Code, which investigates the design constraints in this document, identifies the violation in code, and fixes. Common causes in priority order:

1. Service tick logic doing too much work each tick → review §6 constraints
2. AlarmManager schedules firing more often than designed → review §2.1
3. UsageStats query loading unbounded history → always pass start/end millis bounded to today

### 2.3 Doze-mode behavior

Doze restricts our background work. We accept this — the user has decided their phone is idle, the OS is right to suppress us. When the device exits Doze, our watchdog alarm fires and the service catches up.

We do **not** request `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` to evade Doze. It's only requested for OEM-aggressive battery killers (Xiaomi etc.), not for Doze.

---

## 3. Memory

### 3.1 Service heap

The foreground service holds: Hilt-injected singletons (~5 MB), Compose runtime via `OverlayHost` when active (~10 MB), Room connection (~3 MB). Total baseline ~20 MB. Peaks during overlay show, returns to baseline on dismiss.

**The leak risk is the overlay**: every `OverlayHost.show()` allocates Compose state; every `dismiss()` must clean up via `disposeComposition()` + `viewModelStore.clear()` (full pattern in `docs/OVERLAY_AND_RELIABILITY.md` §1.3).

The 100-cycle heap test (Task 1 acceptance criterion) validates this once and for all.

### 3.2 Antipatterns

```kotlin
// ❌ Allocating per-tick
fun tick() {
    val allApps = mutableListOf<TrackedApp>()  // new list every tick
    trackedAppDao.findAll().forEach { allApps.add(it) }
    // ...
}

// ✅ Reuse via state
private val trackedAppsFlow: StateFlow<Set<String>> = trackedAppDao.findEnabledFlow()
    .map { it.map(TrackedApp::packageName).toSet() }
    .stateIn(scope, SharingStarted.Eagerly, emptySet())

fun tick() {
    val packages = trackedAppsFlow.value
    // ...
}
```

```kotlin
// ❌ Strings concatenated in tight loop
quote.tags.joinToString(",") { it.uppercase() }  // creates many intermediate strings

// ✅ Avoided since we don't actually need this — but the pattern matters
//    Generally: avoid String concat inside service tick.
```

```kotlin
// ❌ Lambdas capturing service context implicitly
serviceScope.launch {
    val result = doSomething { input -> processWith(this@PutitdownService, input) }
}

// ✅ Pass explicitly
serviceScope.launch {
    val result = doSomething { input -> processWith(input) }
}
```

---

## 4. APK Size

Standard release configuration in `docs/ARCHITECTURE.md` §2.3 enables R8 (`isMinifyEnabled = true`, `isShrinkResources = true`). Expected output for this app's deps: ~5-7 MB.

If APK exceeds 10 MB, investigate:

1. SVG assets — make sure they're VectorDrawable XML, not bundled raster fallbacks.
2. Mascot SVG complexity — 6 variants × overly-complex paths can balloon to 1 MB. Target: each SVG under 30 KB after VectorDrawable optimization (use Android Studio's "Convert to vector asset" + manual cleanup).
3. Unused Material 3 icons — `androidx.compose.material:material-icons-extended` is 3+ MB on its own. Use `material-icons-core` (default in compose-bom) and only add extended if specifically needed.
4. Hilt-generated code — fine, but verify R8 is shrinking it (it does by default).

Don't ship debug builds; debug builds skip R8 and are 2-3× larger.

---

## 5. Cold Start

### 5.1 Notification-tap-to-visible pipeline

```
User taps notification
  → System spawns process (if killed)
  → Application.onCreate (Hilt init)
  → MainActivity.onCreate
  → Compose initial frame
  → First user-perceived frame
```

Target: < 800 ms on mid-range. The dangerous segment is **Application.onCreate** because Hilt initializes all `@Singleton` graph nodes lazily on first use, but Room initialization is sometimes eager.

### 5.2 Splash screen

Use Android 12+ default splash screen (no custom Compose loading screen needed):

```xml
<style name="Theme.App.Starting" parent="Theme.SplashScreen">
    <item name="windowSplashScreenAnimatedIcon">@drawable/ic_mascot_happy</item>
    <item name="windowSplashScreenBackground">@color/splash_background</item>
    <item name="postSplashScreenTheme">@style/Theme.Putitdown</item>
</style>
```

Splash automatically shows the mascot icon while the process spins up. On older Android (8-11), the splash style still works via AppCompat's compat library.

### 5.3 Antipatterns at app start

```kotlin
// ❌ Eager work in Application.onCreate
class PutitdownApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        runBlocking { backfillStreakHistory() }  // 200+ ms hit
        warmupRoomDatabase()                      // another 100 ms
    }
}

// ✅ Defer to first composition or to service start
class PutitdownApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        Logging.initialize(BuildConfig.DEBUG)  // < 5 ms
        // Everything else lazy / deferred
    }
}
```

Backfill happens when the service starts (not on every app cold-start). Main Screen's data loads asynchronously after first frame, showing skeleton state until ready.

---

## 6. Service-Tick Cost

A single tick runs every 60s (screen on) or 5min (screen off). Each tick budget: **30 ms**.

```kotlin
fun tick() {
    val t0 = SystemClock.elapsedRealtime()

    // 1. Query UsageStats — ~10 ms for 10 tracked apps, today's bucket
    val todayMs = usageStatsReader.queryTodayTotal(trackedPackages)

    // 2. Compute milestone state — ~1 ms (pure arithmetic)
    val milestones = milestoneDetector.check(todayMs, currentLimitMs)

    // 3. Update DataStore (heartbeat + any milestone flags) — ~5 ms (suspending, but coroutine)
    preferences.updateHeartbeat(System.currentTimeMillis())

    // 4. Rebuild and post notification — ~3 ms
    notificationManager.notify(NOTIF_ID, builder.build(notifData))

    // 5. Trigger any vibration for crossed milestones — ~1 ms
    milestones.firedNow.forEach { vibrator.vibrateFor(it) }

    val elapsed = SystemClock.elapsedRealtime() - t0
    if (elapsed > 30) Timber.w("Slow tick: %dms", elapsed)
}
```

The Timber warning catches regressions during development. In release builds, Timber is no-op (per `docs/ARCHITECTURE.md` §8), so the measurement is debug-only — but that's enough.

---

## 7. Frame Rate (FPS) — Overlay Only

Frame-rate matters only inside the overlay (Compose recomposition during breathing animation). The full strategy with device-tier fallback is in `docs/OVERLAY_AND_RELIABILITY.md` §7. Summary:

- **HIGH tier (Pixel 6+, Performance Class ≥ 13):** smooth 60 FPS, full animation.
- **MID tier (2018–2020 mid-range):** 30 FPS acceptable, animation simplified to 2-frame crossfade.
- **LOW tier or LEGACY (pre-API 31):** static mascot, no animation.

The Reduced-Motion accessibility setting always wins regardless of tier (per `docs/ACCESSIBILITY.md` §1.4).

---

## 8. When To Profile

For a single-developer MVP, profiling is reactive — done when symptoms appear, not as routine.

Trigger a profiling session if any of these are observed:

| Symptom | Tool | What to look for |
|---------|------|------------------|
| User reports "battery hot" or device warm | Battery Historian (`adb bugreport`) | High `top-app` time, frequent wakeups |
| Service kills detected (heartbeat staleness banner) | logcat + Process Stats | OOM, ANR, ForegroundServiceDidNotStartInTime |
| Overlay feels laggy on real device | Android Studio Profiler + GPU Inspector | Janky frames, GC during animation |
| APK suddenly grew | `./gradlew :app:dependencies` + APK Analyzer | New transitive dep, asset balloon |
| Cold-start > 2s | Macrobenchmark or simple `ActivityManager.getRunningTasks()` timing | Heavy Application.onCreate, Room init blocking |

Skip routine profiling for v1. Run battery measurement once before release; profile reactively if user complaints come in post-launch.

---

## 9. Forbidden Patterns

```kotlin
// ❌ Don't poll UsageStatsManager faster than 1.5s.
// Reason: battery + Play Store policy.

// ❌ Don't use String concatenation in service tick code paths.
// Reason: allocates per-tick, adds up to GC pressure.

// ❌ Don't initialize Room synchronously in Application.onCreate.
// Reason: blocks cold-start.

// ❌ Don't load full UsageStats history per tick.
// Reason: O(weeks of data) instead of O(today). Always bound startMs/endMs to today.

// ❌ Don't import androidx.compose.material:material-icons-extended unless explicitly needed.
// Reason: 3+ MB APK bloat. Use material-icons-core (default).

// ❌ Don't add a custom splash screen (Compose loading screen).
// Reason: defeats Android 12+ system splash. Use windowSplashScreenAnimatedIcon instead.

// ❌ Don't use BroadcastReceiver.goAsync() unless absolutely needed.
// Reason: extends BR lifetime, easy to leak service references.

// ❌ Don't measure performance in debug builds.
// Reason: debug builds are 2-3× slower and have logging overhead. Always release-build profiles.
```

---

## 10. Final-QA Phase Verification (Task 14 only)

Performance verification happens **once**, in Task 14 (Final QA), on the user's real device. Not during implementation tasks. Not per-commit. Not as part of validate.sh.

The split:

### 10.1 What runs in validate.sh during implementation (Claude Code, every task)

Static checks only — these catch performance antipatterns at code level, not actual runtime behavior:

- [ ] APK size after R8 build (regression guard):
  ```bash
  ./gradlew assembleRelease
  size=$(stat -c %s app/build/outputs/apk/release/app-release.apk)
  if [ "$size" -gt 12582912 ]; then echo "APK too large: $size bytes"; exit 1; fi
  ```
- [ ] No `material-icons-extended` dependency:
  ```bash
  ./gradlew :app:dependencies --configuration releaseRuntimeClasspath | grep -q "material-icons-extended" && exit 1 || true
  ```
- [ ] Unit tests pass (`./gradlew testReleaseUnitTest`).
- [ ] Static-code antipattern scan (custom Detekt rule or `scripts/perf-lint.sh`, see §10.3).

These run continuously. They don't measure runtime performance — they verify code-level invariants that **enable** good runtime performance.

### 10.2 What the user does in Task 14 (once, on real device)

These are not Claude Code's concern. They're listed in `docs/MANUAL_QA_CHECKLIST.md` (created during Task 14) and executed by the user on their personal Android device:

- Battery: 2h idle test per §2.2 → expect `< 2%/h` drain.
- Cold start: tap notification on real device, time first frame visible → expect `< 1500 ms`.
- Overlay smoothness: trigger overlay on Instagram, observe breathing animation → no visible jank.
- Mascot state transitions: walk through all 6 states by manipulating limit values → no flicker.
- Manual Logcat watch during 10-minute usage session in debug build → no `Timber.w("Slow tick:...")` lines.

If any of these fail in Task 14, the user reports back, Claude Code investigates and fixes the implementation, and the user re-runs the affected check.

### 10.3 Static performance heuristics Claude Code can check per-task

To catch the obvious cases before final QA, validate.sh can include grep-based code checks. These are not performance tests — they're code-pattern lint rules dressed up:

- ❌ `delay(` calls with values `< 1000` inside files in `service/` package → likely too-frequent polling.
- ❌ `Application.onCreate` body length > 20 lines → likely doing too much synchronous work.
- ❌ String concatenation inside files in `service/` named `Tick` or `Detector` → likely per-tick allocation.
- ❌ Imports of `androidx.compose.material:material-icons-extended` → APK bloat.

These catch the easy cases. Design-level performance bugs (e.g., querying full UsageStats history per tick) need code review, not lint.

### 10.4 What we do NOT automate (deliberately)

Skipped for v1:

- Macrobenchmark setup (overhead too high for single-dev MVP).
- Frame-time measurement tooling.
- CI-integrated APK-size tracking over time (the simple size check in §10.1 is enough).
- Battery measurement automation (would require a device farm).