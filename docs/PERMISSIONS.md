# Permissions & Onboarding Flow

> All Android permissions Putitdown requires, the exact onboarding flow that requests them, and the handling of every denial path.
>
> Referenced by: `CONCEPT.md` §5.7, every screen that surfaces permission state, every service-start path that must verify permissions.

---

## 1. Permission Inventory

| Permission | Granted via | Required for | Critical? |
|------------|-------------|--------------|-----------|
| `PACKAGE_USAGE_STATS` | System Settings (not runtime dialog) | Reading screen time, foreground-app detection, weekly-average anchor | Yes — app cannot function |
| `SYSTEM_ALERT_WINDOW` | System Settings (not runtime dialog) | Drawing the full-screen reminder overlay | Yes — core feature blocked |
| `FOREGROUND_SERVICE` | Manifest only, no user grant | Declaring foreground service | Manifest |
| `FOREGROUND_SERVICE_SPECIAL_USE` | Manifest only, no user grant | API 34+ foreground service type | Manifest |
| `POST_NOTIFICATIONS` | Runtime dialog (Android 13+) | Persistent screen-time notification | High — graceful degradation possible |
| `VIBRATE` | Manifest only, no user grant | Milestone vibrations | Manifest |
| `RECEIVE_BOOT_COMPLETED` | Manifest only, no user grant | Service auto-restart on boot | Manifest |
| `SCHEDULE_EXACT_ALARM` | Runtime dialog (Android 12+) — see special note | Exact midnight job scheduling | Yes — streak calculation depends on it |
| `QUERY_ALL_PACKAGES` | Manifest only — needs Play Store justification | Listing installed apps for tracking picker | Yes — onboarding step 2 blocked otherwise |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | System Settings deep-link | Service longevity on aggressive OEMs | Low — optional, banner shown if denied |

**Special note on `SCHEDULE_EXACT_ALARM`**: On Android 13 (API 33), this is granted automatically. On Android 14+ (API 34+), it requires user grant via system settings if `USE_EXACT_ALARM` is not declared. Putitdown uses `USE_EXACT_ALARM` instead (granted at install time, no user dialog), permitted because our use case is alarm-clock-like (recurring midnight job).

---

## 2. Manifest Block

```xml
<!-- Critical user-granted -->
<uses-permission android:name="android.permission.PACKAGE_USAGE_STATS"
    tools:ignore="ProtectedPermissions" />
<uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

<!-- Foreground service -->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_SPECIAL_USE" />

<!-- Alarms -->
<uses-permission android:name="android.permission.USE_EXACT_ALARM" />

<!-- System -->
<uses-permission android:name="android.permission.VIBRATE" />
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />

<!-- App list (Play Store justification required) -->
<uses-permission android:name="android.permission.QUERY_ALL_PACKAGES"
    tools:ignore="QueryAllPackagesPermission" />

<!-- Optional, runtime-asked, gracefully degrades -->
<uses-permission android:name="android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS" />
```

**Explicitly NOT in manifest:**

```xml
<!-- ❌ Never. Privacy posture says no network. -->
<!-- <uses-permission android:name="android.permission.INTERNET" /> -->
<!-- <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" /> -->

<!-- ❌ Never. AccessibilityService is deliberately excluded; see docs/PLAY_STORE_RISKS.md -->
<!-- <uses-permission android:name="android.permission.BIND_ACCESSIBILITY_SERVICE" /> -->
```

Manifest must also contain:

```xml
<application
    android:allowBackup="false"
    android:fullBackupContent="false"
    android:dataExtractionRules="@xml/data_extraction_rules">
```

`data_extraction_rules.xml` must disable backup of all app data (privacy posture).

---

## 3. Onboarding Flow

Six logical steps. Each step has a corresponding screen and persisted state.

### 3.1 State persistence

Onboarding state is persisted via two DataStore keys defined in the master key inventory: `onboarding_step` and `onboarding_completed` (see `docs/ARCHITECTURE.md` §5.2 for the full key list and their `PutitdownPreferences` wrapper).

Resume behavior — if the user kills the app mid-flow and re-opens, they resume at `onboarding_step`. On every resume:

1. Validate that all permissions for completed steps are still granted.
2. If any permission was revoked, **roll back to the earliest step that requires it.**

```kotlin
fun resolveResumeStep(): Int {
    if (onboarding_completed) return -1  // skip onboarding entirely
    var step = onboarding_step
    if (step >= 2 && !hasUsageAccess()) step = 2
    if (step >= 4 && !hasOverlayPermission()) step = 4
    return step
}
```

### 3.2 Step 1 — Welcome

**Screen content:**

- Mascot illustration (default character, not yet picked — just visual brand)
- Headline: *"Weniger Handy. Mehr Leben."*
- One-sentence subhead explaining the app
- Single button: *"Los geht's"*

**Action on button tap:** `onboarding_step = 1`, navigate to Step 2.

**No permission requested.** Pure value-prop screen.

### 3.3 Step 2 — Pick Tracked Apps

**Requires:** `QUERY_ALL_PACKAGES` (manifest-granted at install).

**Screen content:**

- Headline: *"Welche Apps lassen dich zu lange scrollen?"*
- Multi-select list of installed launchable apps
- Smart defaults pre-selected (see §4 below)
- Counter at top: *"X / 10 ausgewählt"*
- Disabled "Weiter" button if 0 apps selected; enabled if 1–10

**Limit enforcement:**

- Soft cap visual at 10 selections; if user tries to select the 11th, show toast: *"In v1 unterstützen wir bis zu 10 Apps. Wähle deine 10 wichtigsten."*
- Hard cap at 15 (UI prevents further selection silently).

**Persistence:** Selected app `package_name` strings written to Room `tracked_apps` table.

**Action on button tap:** `onboarding_step = 2`, navigate to Step 3.

### 3.4 Step 3 — Usage Access Permission

**Requests:** `PACKAGE_USAGE_STATS`.

**Screen content:**

- Headline: *"Eine Sache brauchen wir noch."*
- Explanation: *"Wir zeigen dir gleich, wie viel du wirklich scrollst. Dafür brauchen wir Zugriff auf deine Bildschirmzeit. Wir senden nichts ins Internet — die App hat dafür gar keine Erlaubnis."*
- Single button: *"Erlauben"* → opens `ACTION_USAGE_ACCESS_SETTINGS`
- Below button: small text *"Ohne diese Erlaubnis kann Putitdown nicht funktionieren."*

**System Intent:**

```kotlin
Intent(Settings.ACTION_USAGE_ACCESS_SETTINGS).also {
    it.flags = Intent.FLAG_ACTIVITY_NEW_TASK
    startActivity(it)
}
```

**Detection on return:** Use `lifecycleScope` + `onResume` to re-check `AppOpsManager.checkOpNoThrow(AppOpsManager.OPSTR_GET_USAGE_STATS, ...)`.

```kotlin
fun hasUsageAccess(): Boolean {
    val appOps = getSystemService(Context.APP_OPS_SERVICE) as AppOpsManager
    val mode = appOps.unsafeCheckOpNoThrow(
        AppOpsManager.OPSTR_GET_USAGE_STATS,
        Process.myUid(),
        packageName
    )
    return mode == AppOpsManager.MODE_ALLOWED
}
```

**Denial handling:**

- If still not granted on return: re-show the same explanation with slightly firmer copy: *"Putitdown kann nichts tun ohne diese Erlaubnis. Versuch's nochmal?"*
- Cannot proceed without grant. No timeout, no skip.

**Action when granted:** `onboarding_step = 3`, navigate to Step 4.

### 3.5 Step 4 — Set Daily Limit (with Anchor)

**Requires:** Usage Access from Step 3 to read the past-week average.

**Screen content depends on the computed weekly average.** Five branches:

#### Branch A — weekly_avg < 30 min

User barely uses tracked apps. Anchor is meaningless.

- Anchor text: *"Du scrollst kaum. Aber willkommen. Setz dein Ziel:"*
- Slider default: 90 min
- Slider range: 30 min – 4 h

#### Branch B — weekly_avg between 30 and 90 minutes

- Anchor text: *"Du scrollst etwa Xm pro Tag. Setz ein Ziel:"* (X = weekly_avg formatted)
- Slider default: `max(weekly_avg × 0.7, 30)` rounded to nearest 15 min
- Slider range: 30 min – 4 h

#### Branch C — weekly_avg between 90 and 240 minutes

- Anchor text: *"Du scrollst etwa Xh pro Tag. Setz ein Ziel:"*
- Slider default: `weekly_avg × 0.7` rounded to nearest 15 min
- Slider range: 30 min – 4 h

#### Branch D — weekly_avg > 240 minutes

User is heavy. Don't shame, but don't pretend 4h is a stretch goal.

- Anchor text: *"Xh pro Tag. Wir reden nicht drüber. Setz erstmal ein erreichbares Ziel:"*
- Slider default: 240 min (max)
- Slider range: 30 min – 4 h
- Subtext below slider: *"4h ist das Maximum in v1. Steigerung möglich, wenn du den ersten Streak knackst."*

#### Branch E — weekly_avg unavailable (no data / fresh device)

UsageStatsManager returns empty/zero buckets.

- Anchor text: *"Wir haben noch keine Daten zu deiner Nutzung. Setz dein Ziel:"*
- Slider default: 90 min
- Slider range: 30 min – 4 h

#### Branch resolution function

```kotlin
fun resolveLimitAnchor(): LimitAnchor {
    val avgMin = computeLastWeekAvgMinutes() ?: return LimitAnchor.Unavailable
    return when {
        avgMin < 30 -> LimitAnchor.Low
        avgMin < 90 -> LimitAnchor.Mid(avgMin, default = max(((avgMin * 7) / 10 / 15) * 15, 30))
        avgMin < 240 -> LimitAnchor.High(avgMin, default = ((avgMin * 7) / 10 / 15) * 15)
        else -> LimitAnchor.Heavy(avgMin, default = 240)
    }
}
```

**Persistence:** Slider value written to `daily_limit_minutes` in DataStore on `onValueChangeFinished`.

**Action on continue:** `onboarding_step = 4`, navigate to Step 5.

### 3.6 Step 5 — Remaining Permissions (Bundled)

Three permissions requested on a single screen, with three buttons that show ✅ when granted.

**Screen content:**

- Headline: *"Drei letzte Dinge."*
- Three rows:

| Row | Title | Subtext | Button |
|-----|-------|---------|--------|
| 1 | Overlay über andere Apps | *"Damit das freundliche Maskottchen dich begrüßen kann."* | Erlauben → ✅ |
| 2 | Akku-Optimierung ausschalten | *"Damit Android uns nicht im Hintergrund killt."* | Erlauben → ✅ (optional, can skip) |
| 3 | Benachrichtigungen | *"Damit du deine Streak in der Statusleiste siehst."* | Erlauben → ✅ |

- Below all rows: a "Weiter" button. Enabled when **Overlay and Notifications are granted** (Battery is optional).

#### 3.6.1 Overlay permission

**System Intent:**

```kotlin
Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION).also {
    it.data = Uri.parse("package:$packageName")
    it.flags = Intent.FLAG_ACTIVITY_NEW_TASK
    startActivity(it)
}
```

**Detection on return:** `Settings.canDrawOverlays(context)`.

**Denial handling:** Cannot proceed without it. Re-show with explanation: *"Ohne Overlay-Erlaubnis sehen wir dich nicht — und können nichts sagen. Probier's bitte nochmal."*

#### 3.6.2 Battery Optimization (optional)

**System Intent:**

```kotlin
Intent(Settings.ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS).also {
    it.data = Uri.parse("package:$packageName")
    it.flags = Intent.FLAG_ACTIVITY_NEW_TASK
    startActivity(it)
}
```

**Detection on return:** `PowerManager.isIgnoringBatteryOptimizations(packageName)`.

**Denial handling:** **Skippable**. Show banner in Main Screen later if service kills are detected.

**Play Store risk note:** Requesting this permission can trigger Play Store policy review. If our justification ("digital wellbeing requires continuous service") is rejected, the fallback is to remove the system intent and replace with a static in-app instruction screen (deep-link to system settings without API call). See `docs/PLAY_STORE_RISKS.md`.

#### 3.6.3 Notifications permission (Android 13+)

**Runtime dialog:**

```kotlin
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
    requestPermissions(arrayOf(Manifest.permission.POST_NOTIFICATIONS), REQ_NOTIFY)
}
```

**On older Android (<13):** Permission auto-granted; skip dialog, mark row as ✅ immediately.

**Denial handling:** **Soft-allowed**. App proceeds without the permission, but:
- Persistent notification cannot show. The core sticky surface is missing.
- In-app banner on Main Screen explains: *"Wir können dir deine Streak nicht zeigen, solange Benachrichtigungen aus sind."* with deep-link to re-grant.

#### 3.6.4 Lockscreen visibility hint (after Notifications granted)

Once Notifications is ✅, show a small one-time hint above the Weiter button:

> *"Damit deine Streak auf dem Lockscreen sichtbar ist, prüfe einmalig, ob Putitdown-Benachrichtigungen Inhalte zeigen darf."*
> 
> [Lockscreen einrichten] button → deep-link

**Deep-link (Android 8+):**

```kotlin
Intent(Settings.ACTION_CHANNEL_NOTIFICATION_SETTINGS).also {
    it.putExtra(Settings.EXTRA_APP_PACKAGE, packageName)
    it.putExtra(Settings.EXTRA_CHANNEL_ID, "screen_time_status")
    startActivity(it)
}
```

Persisted: `lockscreen_hint_shown: Boolean = true` so it doesn't repeat on resume.

**Action when Overlay + Notifications granted:** `onboarding_step = 5`, navigate to Step 6.

### 3.7 Step 6 — Done + Day-0 Magic

**Screen content:**

- Mascot animates in (1.5–2 second entrance)
- Headline (appears after mascot lands): *"Halt. Schließ jetzt diese App. Geh raus. Wir sehen uns gleich wieder."*
- Below headline: small text *"Dein erster Streak startet jetzt. Bei deinem nächsten Insta-Tap sagen wir hi."*
- Single "Fertig" button — appears after 2 seconds, can be tapped earlier (no forced delay)

**Action on Fertig:**

```kotlin
onboarding_completed = true
onboarding_step = 5
day0_tutorial_shown = false  // armed for first reminder
```

Navigate to Main Screen.

The service is started **before** navigating, so the persistent notification appears within seconds.

---

## 4. Smart Defaults for Step 2

Pre-checked apps if installed on device:

```kotlin
val SUGGESTED_DOOMSCROLL_APPS = listOf(
    "com.instagram.android",        // Instagram
    "com.zhiliaoapp.musically",     // TikTok (global)
    "com.ss.android.ugc.trill",     // TikTok (alt package)
    "com.google.android.youtube",   // YouTube
    "com.twitter.android",          // X / Twitter (legacy package)
    "com.x.android",                // X (new package, if present)
    "com.reddit.frontpage",         // Reddit
    "com.snapchat.android",         // Snapchat
    "com.facebook.katana"           // Facebook
)
```

**Resolution:**

```kotlin
fun suggestedAppsInstalled(): List<InstalledApp> {
    val pm = context.packageManager
    return SUGGESTED_DOOMSCROLL_APPS.mapNotNull { pkg ->
        try {
            val info = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
                pm.getApplicationInfo(pkg, PackageManager.ApplicationInfoFlags.of(0L))
            } else {
                @Suppress("DEPRECATION")
                pm.getApplicationInfo(pkg, 0)
            }
            InstalledApp(pkg, info.loadLabel(pm).toString())
        } catch (e: PackageManager.NameNotFoundException) {
            null
        }
    }
}
```

In the picker UI: suggested-and-installed apps appear at top, pre-checked. All other launchable apps appear below, unchecked, alphabetically sorted.

---

## 5. Re-Grant Detection on Every App Launch

When the app process starts, regardless of onboarding state:

```kotlin
fun validatePermissionsOnLaunch(): PermissionStatus {
    val usage = hasUsageAccess()
    val overlay = Settings.canDrawOverlays(context)
    val notif = if (Build.VERSION.SDK_INT >= 33) {
        ContextCompat.checkSelfPermission(context, Manifest.permission.POST_NOTIFICATIONS) ==
            PackageManager.PERMISSION_GRANTED
    } else true

    return PermissionStatus(usage, overlay, notif)
}
```

**Routing matrix:**

| `onboarding_completed` | Missing permission | Action |
|------------------------|--------------------|--------|
| false | any | Resume onboarding at `resolveResumeStep()` |
| true | Usage Access | Show full-screen blocker: *"Wir brauchen wieder Zugriff auf deine Bildschirmzeit."* + grant button. No Main Screen access. |
| true | Overlay | Show banner on Main Screen + blocker before any new reminder fires. |
| true | Notifications | Show dismissible banner on Main Screen. App still functional, persistent notification just missing. |
| true | all granted | Normal launch to Main Screen |

This runs on **every** app start, not just first launch. Permissions can be revoked from system settings at any time.

---

## 6. Permission Revocation While Service Running

The service holds permissions only as long as the system grants them. If the user revokes Overlay or Usage Access from system settings while Putitdown's service is alive:

- Service does **not** crash. It logs the revocation via internal Timber/Log statement.
- Next overlay attempt: `Settings.canDrawOverlays(context)` returns false → skip silently, log.
- Next UsageStats query: returns empty list → service updates persistent notification with zero progress (no reminder, no milestone trigger).
- On next user app launch, the routing matrix from §5 takes over.

No automatic notification to the user about revocation. They removed permission deliberately; we respect that.

---

## 7. Denial Recovery Copy

If user denies any critical permission and we need to re-explain, voice stays consistent (warm, slightly self-deprecating, never preachy):

| Permission | Re-ask copy |
|------------|-------------|
| Usage Access | *"Putitdown kann nichts tun ohne diese Erlaubnis. Versuch's nochmal?"* |
| Overlay | *"Ohne Overlay-Erlaubnis sehen wir dich nicht — und können nichts sagen. Probier's bitte nochmal."* |
| Notifications | *"Ohne Benachrichtigung können wir dir deine Streak nicht zeigen. Du kannst trotzdem weitermachen, oder wir versuchen's nochmal."* |
| Battery | (No re-ask. Banner appears only if service kills detected later.) |

Never threaten with deletion, never moralize. The app failing is the consequence; we say it once and let the user decide.

---

## 8. QUERY_ALL_PACKAGES Play Store Justification

When uploading to Play Store, a justification for `QUERY_ALL_PACKAGES` is required. Use this exact text:

> *"Putitdown displays the user's installed launchable applications in a single picker during onboarding (Step 2: 'Pick tracked apps'). The user manually selects which apps trigger digital-wellbeing reminders. The app does not transmit installed-app lists off-device — it has no INTERNET permission. Querying all packages is necessary because the user's list of doomscroll-relevant apps is not predictable in advance and varies per user."*

Backup approach if Google rejects: use `<queries>` block in manifest with explicit known packages only (from §4 SUGGESTED_DOOMSCROLL_APPS list). User then loses ability to track non-listed apps. Less flexible but unblocks Play Store submission. See `docs/PLAY_STORE_RISKS.md`.

---

## 9. Test Requirements

- `OnboardingResumeTest`: every persistence state restores correctly; permission revocation at each step rolls back correctly per §3.1.
- `PermissionStatusTest`: all `hasXxx()` checks return correct values across granted/denied/Android-version cases.
- `LimitAnchorBranchTest`: each of the 5 branches (A–E) produces expected slider default and copy, including boundary values (29, 30, 89, 90, 239, 240).
- `RecoveryRoutingTest`: routing matrix from §5 produces correct action for every combination.

Coverage target: ~70% on `permission/` package.