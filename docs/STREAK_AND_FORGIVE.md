# Streak & Forgive Mechanic

> The retention engine. Every edge case has been documented because streak bugs destroy user trust faster than crashes.
>
> Referenced by: `CONCEPT.md` §5.3 (milestones), §5.4 (streak), `docs/DATE_HANDLING.md` (dates and time math), `docs/OVERLAY_AND_RELIABILITY.md` §5.4 (dormancy backfill).

---

## 1. Formal Streak Definition

A user has a **streak of N days** if, for each of the most recent N consecutive local calendar days, the sum of foreground time spent in tracked apps was less than or equal to that day's `daily_limit_minutes`.

Pseudo-formal:

```
streak(today) = N where:
  for each d in (today-N+1) .. today:
    sum(tracked_apps_usage_on(d)) ≤ daily_limit_in_effect_on(d)
  AND
  (today-N == 0) OR (sum(tracked_apps_usage_on(today-N)) > daily_limit_in_effect_on(today-N))
```

Special properties:

- **Today is always part of the streak in progress.** Streak ≥ 1 even on Day 0 of a fresh install.
- **Limit in effect on day D** is the limit value at the moment the midnight job processes day D. Changes after midnight don't retroactively affect closed days.
- **The boundary day before the streak** (the day where the user went over) is NOT in the streak. Streak counts consecutive successes only.

---

## 2. Storage Schema

### 2.1 Room: `streak_history`

```kotlin
@Entity(tableName = "streak_history")
data class StreakHistoryEntry(
    @PrimaryKey val date: String,            // YYYY-MM-DD, ISO-8601
    val totalDoomscrollMillis: Long,         // sum of tracked apps for that day
    val dailyLimitMinutes: Int,              // limit in effect when day was processed
    val underLimit: Boolean,                 // totalDoomscrollMillis <= dailyLimitMinutes * 60_000
    val streakCountAfter: Int                // streak count after this day was processed
)
```

One row per local calendar day. Written by the midnight job and by the backfill algorithm.

### 2.2 DataStore: live state

```kotlin
current_streak: Int = 0                       // updated by midnight job, atomic break, or forgive
personal_best_streak: Int = 0                 // monotonic: only grows
last_break_at_epoch_ms: Long = 0L             // for huffy state (24h window)
last_midnight_processed_date: String = ""     // YYYY-MM-DD of the most recent processed day
forgive_used_at_epoch_ms: Long = 0L           // 0 = never used; see docs/DATE_HANDLING.md
```

`personal_best_streak` is **never** reduced. Even after destructive migration (database wipe), it's preserved in DataStore.

---

## 3. Daily Streak Calculation (Midnight Job)

### 3.1 Job scheduling

`AlarmManager.setExactAndAllowWhileIdle` fires at 00:01 local time. Compute the exact millis as documented in `docs/DATE_HANDLING.md`.

After the job runs, immediately re-schedule for the next 00:01.

### 3.2 Job execution

```kotlin
fun runMidnightJob() {
    val yesterday = LocalDate.now(ZoneId.systemDefault()).minusDays(1)
    processDay(yesterday)
    scheduleNextMidnightJob()
}

fun processDay(date: LocalDate) {
    val dateString = date.toString()  // ISO-8601

    // Idempotency: if already processed, skip
    val existing = streakHistoryDao.findByDate(dateString)
    if (existing != null) return

    val totalMillis = queryDoomscrollTotalFor(date)
    val limitInEffect = readDailyLimitMinutes()
    val underLimit = totalMillis <= (limitInEffect.toLong() * 60_000L)

    val previousEntry = streakHistoryDao.findByDate(date.minusDays(1).toString())
    val newStreakCount = if (underLimit) {
        // Continue streak from yesterday, +1 for today
        (previousEntry?.streakCountAfter ?: 0) + 1
    } else {
        0
    }

    val entry = StreakHistoryEntry(
        date = dateString,
        totalDoomscrollMillis = totalMillis,
        dailyLimitMinutes = limitInEffect,
        underLimit = underLimit,
        streakCountAfter = newStreakCount
    )
    streakHistoryDao.insert(entry)

    // Update live DataStore state
    writeCurrentStreak(newStreakCount)
    if (newStreakCount > readPersonalBestStreak()) {
        writePersonalBestStreak(newStreakCount)
    }
    if (!underLimit) {
        recordBreakNow()
        triggerStreakBreakNotification()
    }
    writeLastMidnightProcessedDate(dateString)
}
```

### 3.3 Querying yesterday's total

```kotlin
fun queryDoomscrollTotalFor(date: LocalDate): Long {
    val zone = ZoneId.systemDefault()
    val startMs = date.atStartOfDay(zone).toInstant().toEpochMilli()
    val endMs = date.plusDays(1).atStartOfDay(zone).toInstant().toEpochMilli()

    val trackedPackages = trackedAppsDao.findEnabled().map { it.packageName }.toSet()
    val stats = usageStatsManager.queryUsageStats(
        UsageStatsManager.INTERVAL_DAILY,
        startMs,
        endMs
    )

    return stats
        .filter { it.packageName in trackedPackages }
        .sumOf { it.totalTimeInForeground }
}
```

UsageStatsManager's `INTERVAL_DAILY` bucket aligns to local-day boundaries on most Androids, but exact alignment is OEM-dependent. We're conservative: query covers exactly one local-midnight-to-midnight window.

---

## 4. Backfill Algorithm (Missed Midnight Jobs)

The midnight job can be skipped if: device was off at 00:01, service was killed and not restarted in time, Doze suppressed the alarm, OEM battery killer was active.

### 4.1 Backfill trigger points

Run backfill from these entry points:

- App start (Application.onCreate)
- Service start (PutitdownService.onCreate)
- Boot recovery (BootReceiver)
- Dormancy recovery (see `docs/OVERLAY_AND_RELIABILITY.md` §5.4)

### 4.2 Backfill algorithm

```kotlin
fun backfillStreakHistory() {
    val lastProcessed = readLastMidnightProcessedDate()
    val today = LocalDate.now(ZoneId.systemDefault())
    val yesterday = today.minusDays(1)

    // Determine range to backfill
    val startDate = if (lastProcessed.isEmpty()) {
        // Fresh install: nothing to backfill before today
        return
    } else {
        LocalDate.parse(lastProcessed).plusDays(1)
    }

    if (startDate.isAfter(yesterday)) return  // already up-to-date

    var currentDate = startDate
    while (!currentDate.isAfter(yesterday)) {
        processDay(currentDate)  // same as midnight job, idempotent
        currentDate = currentDate.plusDays(1)
    }
}
```

### 4.3 Anti-cheat property

The backfill must satisfy: **it can only confirm or break a streak. It can never artificially extend it.**

This is automatically true because `processDay` only reads from UsageStatsManager (system-provided, not user-writable) and writes to local DB. If the user uninstalls and reinstalls Putitdown trying to "reset" their bad days, UsageStatsManager still shows the historical usage and backfill will correctly mark those days as broken.

The only way for a user to game backfill is to clear UsageStatsManager data — which requires factory reset or root. Acceptable threat model.

---

## 5. Atomic Streak Break (Mid-Day Limit Increase)

### 5.1 The rule

If the user increases `daily_limit_minutes` at any point during the day, the current streak is broken **immediately**, irrevocably. Reducing the limit back later in the same day does not restore.

### 5.2 Why the slider needs race-aware handling

Compose's `Slider` fires `onValueChange` on every drag pixel and `onValueChangeFinished` once when the drag ends. Naïve implementation:

```kotlin
// ❌ WRONG
Slider(
    value = limitMinutes.toFloat(),
    onValueChange = { /* live preview */ },
    onValueChangeFinished = {
        if (newValue > limitMinutes) breakStreak()  // limitMinutes is already the new value here!
        limitMinutes = newValue
    }
)
```

The bug: by the time `onValueChangeFinished` fires, the state has already been updated through `onValueChange`, so comparison is meaningless.

### 5.3 Correct pattern

Track the value at drag start, separately from live state:

```kotlin
@Composable
fun DailyLimitSlider(
    initialMinutes: Int,
    onCommit: (Int) -> Unit,
    onIncreaseDetected: () -> Unit
) {
    var currentValue by remember { mutableIntStateOf(initialMinutes) }
    var valueAtDragStart by remember { mutableIntStateOf(initialMinutes) }
    var isDragging by remember { mutableStateOf(false) }

    Slider(
        value = currentValue.toFloat(),
        onValueChange = { newValue ->
            if (!isDragging) {
                valueAtDragStart = currentValue
                isDragging = true
            }
            currentValue = newValue.roundToInt()
        },
        onValueChangeFinished = {
            isDragging = false
            if (currentValue > valueAtDragStart) {
                onIncreaseDetected()
            }
            onCommit(currentValue)
        },
        valueRange = 30f..240f,
        steps = (240 - 30) / 15 - 1  // 15-minute steps
    )
}
```

### 5.4 No-double-break rule (U14)

If `current_streak == 0` already (streak was broken earlier), a limit increase does **not** re-trigger break events:

```kotlin
fun handleLimitIncrease() {
    if (readCurrentStreak() == 0) {
        // Streak already broken; no event, no notification, no huffy reset
        return
    }
    breakStreak(reason = "limit_increased")
}

fun breakStreak(reason: String) {
    val prevStreak = readCurrentStreak()
    writeCurrentStreak(0)
    recordBreakNow()
    insertStreakBreakHistoryEntry(reason)
    triggerStreakBreakNotification()
    // personal_best_streak unchanged (it's preserved monotonically)
}
```

This prevents the "app keeps scolding me after I'm already broken" UX problem.

### 5.5 Edge: streak break event during midnight job

The midnight job can also trigger a break (yesterday went over). In that case:

- `current_streak` set to 0
- `last_break_at_epoch_ms` set to the midnight-job execution time (~00:01)
- Notification triggered immediately
- Huffy state begins; lasts 24h from that timestamp

If the user already had `current_streak = 0` (broke earlier in the previous day), midnight job processes day normally but `breakStreak` early-returns per §5.4.

---

## 6. Personal Best Streak

### 6.1 Update rule

`personal_best_streak` is updated only by `processDay`:

```kotlin
if (newStreakCount > readPersonalBestStreak()) {
    writePersonalBestStreak(newStreakCount)
}
```

It's never reset by:
- Streak break (current_streak goes to 0; best stays)
- Limit increase
- App reinstall (if DataStore survives — which it doesn't by default; see §6.3)
- Forgive consumption (which restores current_streak, not best — best is unaffected)

### 6.2 Conditional display

`personal_best_streak == 0` means user has never had a streak. Showing "Best: 0" is meaningless and demotivating.

**Display rules:**

| `personal_best_streak` | Persistent notification | Main Screen |
|------------------------|------------------------|--------------|
| 0 | Show only "Streak: X 🔥" | Show only "Streak: X 🔥" (no Best row) |
| ≥ 1 | Show "Streak: X 🔥 · Best: Y 🏆" | Show two rows: current + best |

### 6.3 Persistence across reinstall

DataStore is wiped on app uninstall. Personal best is lost. Documented in onboarding step 6 final hint:

> *"Dein Streak und Best leben lokal auf diesem Gerät. Deinstallieren = weg."*

No cloud backup in v1 per privacy posture.

---

## 7. Forgive Mechanic

### 7.1 Availability check

Rolling 7-day cooldown using `forgive_used_at_epoch_ms`. See `docs/DATE_HANDLING.md` §"Rolling 7-Day Window (for Forgive Mechanic)" for the `isForgiveAvailable()` function definition, the storage approach, and the rationale for choosing rolling-7-days over ISO weeks.

This document covers what happens when forgive is consumed and how it's surfaced to the user; the cooldown math lives in DATE_HANDLING.md.

### 7.2 Visibility — three surfaces

Forgive must be discoverable. Three surfaces show the action when available:

| Surface | Trigger | Behavior |
|---------|---------|----------|
| Notification (one-shot, heads-up) | At the moment of streak break | New notification channel `streak_break_event`, IMPORTANCE_DEFAULT (heads-up). Action button: "Forgive me?". Auto-dismisses on tap or after 24h. |
| Persistent screen-time notification | Continuously when forgive available + current_streak == 0 | Notification action attached: "Forgive me?". Tap restores streak, removes action. |
| Main Screen | Continuously when forgive available + current_streak == 0 | Mascot illustration holds a button: "Forgive me?". Tap restores streak. |

If forgive is NOT available (already used in current rolling 7-day window), all three surfaces hide the action. Main Screen shows a subtle hint: *"Nächste Vergebung in X Tagen."*

### 7.3 Streak-break notification (one-shot)

Channel created at service start:

```kotlin
val channel = NotificationChannel(
    "streak_break_event",
    "Streak Break Alerts",
    NotificationManager.IMPORTANCE_DEFAULT  // heads-up
).apply {
    description = "Wird einmal pro Bruch angezeigt, falls Vergebung möglich."
    enableVibration(true)
    setShowBadge(false)
}
```

Posted when `breakStreak` runs AND `isForgiveAvailable() == true`:

```kotlin
fun triggerStreakBreakNotification() {
    if (!isForgiveAvailable()) {
        // No notification if user can't even forgive — would just be salt in wound
        return
    }
    val forgiveIntent = PendingIntent.getBroadcast(
        context,
        REQ_FORGIVE,
        Intent(context, ForgiveReceiver::class.java),
        PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
    )
    val notification = NotificationCompat.Builder(context, "streak_break_event")
        .setSmallIcon(R.drawable.ic_mascot_huffy_small)
        .setContentTitle("Streak gebrochen.")
        .setContentText("Eine Sünde dürfen wir vergeben. Mehr nicht.")
        .addAction(R.drawable.ic_forgive, "Forgive me?", forgiveIntent)
        .setAutoCancel(true)
        .setTimeoutAfter(24L * 60L * 60_000L)  // auto-dismiss after 24h
        .build()
    notificationManager.notify(NOTIF_ID_STREAK_BREAK, notification)
}
```

### 7.4 Consumption

When user taps any forgive surface:

```kotlin
fun consumeForgive() {
    if (!isForgiveAvailable()) return  // defensive; UI should prevent this

    val lastBrokenStreakValue = readLastBrokenStreakValue()
    writeCurrentStreak(lastBrokenStreakValue)
    writeForgiveUsedAtEpochMs(System.currentTimeMillis())
    writeLastBreakAtEpochMs(0L)  // clear huffy
    cancelStreakBreakNotification()
    refreshAllSurfaces()  // notification + main screen update
}
```

`lastBrokenStreakValue` is stored separately:

```kotlin
// DataStore
last_broken_streak_value: Int = 0   // for forgive restoration
```

Written inside `breakStreak`:

```kotlin
fun breakStreak(reason: String) {
    val prevStreak = readCurrentStreak()
    writeLastBrokenStreakValue(prevStreak)  // remember for potential forgive
    writeCurrentStreak(0)
    // ...
}
```

### 7.5 Forgive applies to any break reason

If the break was caused by limit-increase (§5.4) AND the user's actual usage yesterday was also over-limit, forgive still restores. We don't try to "validate" — the user spent their slot, they chose to use it. The mechanic is intentionally lenient.

### 7.6 Mascot huffy clearance

When forgive is consumed:
- `last_break_at_epoch_ms` is set to 0L → `isWithin24hOfBreak()` returns false → huffy state ends immediately
- Mascot state recomputes based on current-day usage percentage (§ `docs/QUOTES_AND_MASCOT.md` §2.2)

This is the intended UX: forgive doesn't just restore the streak number — it visibly reconciles the mascot.

---

## 8. Milestone Detection (Once-Per-Day)

### 8.1 Detection logic in service tick

```kotlin
fun checkMilestones(currentMillis: Long, limitMinutes: Int) {
    val limitMillis = limitMinutes.toLong() * 60_000L
    val pct = (currentMillis * 100) / limitMillis
    val today = LocalDate.now(ZoneId.systemDefault()).toString()

    if (pct >= 50 && readMilestone50FiredForDate() != today) {
        fireMilestone(50)
        writeMilestone50FiredForDate(today)
    }
    if (pct >= 80 && readMilestone80FiredForDate() != today) {
        fireMilestone(80)
        writeMilestone80FiredForDate(today)
    }
    if (pct >= 100 && readMilestone100FiredForDate() != today) {
        fireMilestone(100)
        writeMilestone100FiredForDate(today)
    }
    // >100% silent, no fire
}

fun fireMilestone(level: Int) {
    vibrateFor(level)
    val context = QuoteContext(
        trigger = when (level) {
            50 -> Trigger.MILESTONE_50
            80 -> Trigger.MILESTONE_80
            100 -> Trigger.MILESTONE_100
            else -> error("Invalid milestone level")
        },
        targetApp = null
    )
    val quote = quoteRepo.pickMainQuote(context)
    updatePersistentNotificationWithMilestoneQuote(quote)
}
```

### 8.2 Date rollover resets fired flags

The flags are date strings, not booleans. When `today` changes (midnight), comparison `readMilestone50FiredForDate() != today` becomes true again automatically, fired flag is "reset" by being stale-dated.

No explicit reset job needed.

### 8.3 Vibration patterns

```kotlin
fun vibrateFor(level: Int) {
    val pattern = when (level) {
        50 -> longArrayOf(0, 100, 100, 100)        // short double
        80 -> longArrayOf(0, 150, 100, 150, 100, 150)  // medium triple
        100 -> longArrayOf(0, 500)                  // long single
        else -> return
    }
    val effect = VibrationEffect.createWaveform(pattern, -1)
    vibrator.vibrate(effect)
}
```

Patterns final-tuned after first device test per `docs/PERFORMANCE_BUDGET.md`.

### 8.4 Edge: limit changed mid-day

If user reduces limit and crosses a milestone they had already crossed under the old limit:

- Old limit 120 min, user used 70 min → 50% milestone fired.
- User reduces limit to 90 min → 70/90 = 78%, near 80% but 80 hasn't fired yet.
- User reaches 75 min → 75/90 = 83%, crosses 80% → fires.

This is correct behavior: milestones fire when the **current** percentage crosses the threshold, regardless of historical state.

If user increases limit and is now below 50% under the new limit, the 50% flag remains set for the day (already fired) and won't re-fire today even if the user crosses 50% under the new larger limit. This is intentional: once you've been warned at 50% today, we don't re-warn.

---

## 9. Time Manipulation Detection

Detection runs on every service tick. The `detectTimeManipulation()` function with its 5-second NTP tolerance and the underlying date math are defined in `docs/DATE_HANDLING.md` §"Time-Manipulation Detection". This section covers only the **streak-specific effect** when manipulation is detected.

### 9.1 Effect on streak math

If `detectTimeManipulation()` returns true:

```kotlin
writeClockManipulationDetectedAt(System.currentTimeMillis())
writeStreakUpdatesPausedUntil(System.currentTimeMillis() + 24L * 60L * 60_000L)
showTimeManipulationBanner()
```

While the pause is active:

- Midnight job runs but only logs; doesn't update `current_streak` or `streak_history`.
- Backfill is also paused.
- Persistent notification shows: *"Streaks pausiert. Wir reden morgen wieder."*
- Milestones still fire (they're about current-day usage, not streak math).

Pause clears automatically when `System.currentTimeMillis() >= readStreakUpdatesPausedUntil()`.

### 9.2 Threat model

This catches **casual** time manipulation. A motivated cheater can uninstall + clear app data, reinstall, and start fresh. Acceptable threat model — the app is for the user's own benefit, not adversarial.

---

## 10. Empty State Microcopy

These render on Main Screen when the state would otherwise be confusing:

| State | Main Screen text |
|-------|------------------|
| `current_streak == 0` AND `personal_best_streak == 0` (fresh install Day 0) | *"Day 1 in progress 💫 Love at first sight."* |
| `current_streak == 0` AND `personal_best_streak >= 1` AND broke earlier today | *"Every break-up has a new start. Today is yours."* |
| `current_streak == 0` AND `personal_best_streak >= 1` AND no break today (rare, e.g., reinstall) | *"Frische Karten. Bester Streak: 12 🏆"* |
| `current_streak == 1` | *"Day 1 läuft. Ein Anfang."* |
| `current_streak in 2..6` | *"Streak: X 🔥"* (no extra encouragement; keep it terse) |
| `current_streak in 7..29` | *"Streak: X 🔥 Du bist konsequent."* |
| `current_streak >= 30` | *"Streak: X 🔥 Du bist eine Maschine."* |

Several variants per state can be rotated for variety; defined in the same in-code constant as quotes.

---

## 11. Test Requirements

Per `docs/ARCHITECTURE.md` §Test Strategy:

- `StreakCalculationTest` (unit, fake UsageStats):
  - 7-day clean run → streak == 7
  - 7-day clean run + 1 over-day → streak == 0
  - 14-day mixed → streak count matches expected
  - Streak break sets `last_break_at_epoch_ms`
  - Limit change mid-day: increase breaks, decrease does not
  - No-double-break: limit increase when `current_streak == 0` is no-op
  - Personal best monotonic over 30 simulated days
- `MidnightJobTest`:
  - Idempotent: running twice for same date doesn't duplicate `streak_history`
  - Computes correct `streakCountAfter`
- `BackfillTest`:
  - 5-day gap correctly backfills 5 entries
  - Backfill cannot extend streak beyond what UsageStats shows
  - Empty `last_midnight_processed_date` → no-op (fresh install)
- `ForgiveTest`:
  - Available after 0 ms used → true
  - Available after 6d 23h 59m → false
  - Available after 7d 0h 0m → true
  - Consume restores last broken streak value
  - Consume clears `last_break_at` → mascot exits huffy
- `MilestoneDetectionTest`:
  - 50/80/100 fire once per day at correct thresholds
  - >100% silent
  - Date rollover resets fired flags via string comparison
  - Mid-day limit change interactions per §8.4
- `SliderRaceTest` (Compose UI):
  - Drag up + release fires `onIncreaseDetected`
  - Drag down + release does NOT fire
  - Drag up + drag down (same gesture) ends below start: does NOT fire (final value compared to start)
- `TimeManipulationTest`:
  - 5s backwards: no detection (NTP tolerance)
  - 30s backwards: detected, pause begins
  - Pause clears after 24h elapsed
  - Streak updates paused during window

Coverage target: ~75% on `streak/` package. The backfill and forgive logic are pure functions and easily testable.

---

## 12. Forbidden Patterns

```kotlin
// ❌ Do not update streak from the foreground service tick.
// Reason: ticks are frequent (60s). Streak should only update at midnight or via forgive.
//   Otherwise race conditions and double-counting.

// ❌ Do not use System.currentTimeMillis() / (24 * 60 * 60_000) to compute "day index".
// Reason: breaks across DST and timezones. Use LocalDate per docs/DATE_HANDLING.md.

// ❌ Do not store `last_broken_streak_value` permanently after forgive consumption.
// Reason: it's only useful for the next forgive operation; old values are misleading.

// ❌ Do not silently re-trigger break events for already-broken streaks.
// Reason: UX problem (app keeps scolding); see §5.4 no-double-break rule.

// ❌ Do not show "Best: 0 🏆" to users.
// Reason: it's tautological with current_streak. Hide best row when zero.

// ❌ Do not retroactively modify historical streak_history entries via the slider.
// Reason: the slider's effect is on TODAY's streak, not past days. Past days are frozen.

// ❌ Do not allow forgive to restore a streak that was set to 0 by anti-cheat pause.
// Reason: those weren't real breaks; restoring them is meaningless.
```