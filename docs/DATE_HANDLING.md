# Date and Time Handling

> All date/time conventions for Putitdown. Streak bugs come from inconsistent date math; this document prevents that.
>
> Referenced by: streak mechanics, forgive mechanic, milestone reset, midnight job, heartbeat staleness detection.

---

## Core Rules

1. **All date strings use ISO-8601 format**: `YYYY-MM-DD` for dates, `YYYY-Www` for ISO weeks. No other format anywhere in code, storage, or UI.

2. **Use `java.time` exclusively.** Forbidden: `java.util.Date`, `java.util.Calendar`, `java.text.SimpleDateFormat`. No third-party time libraries (Joda-Time, kotlinx-datetime, etc.).

3. **Source of truth for current date**: `LocalDate.now(ZoneId.systemDefault())`. Source for instants: `Instant.now()`. Source for epoch millis: `System.currentTimeMillis()`.

4. **Date rollover** happens at local midnight in the device's current time zone — never UTC.

---

## Allowed APIs (whitelist)

```kotlin
import java.time.LocalDate
import java.time.LocalDateTime
import java.time.LocalTime
import java.time.Instant
import java.time.Duration
import java.time.ZoneId
import java.time.ZonedDateTime
import java.time.format.DateTimeFormatter
import java.time.temporal.WeekFields
import java.time.temporal.IsoFields
```

These cover every use case in v1. Anything else needs a documented exception.

---

## DST Policy

**DST transitions are ignored.** A 23-hour or 25-hour day still counts as one logical day for streak purposes.

Rationale: trying to "compensate" for DST creates user-visible inconsistency (e.g., a streak that breaks on Sunday because the day was shorter than expected). The simpler model — every local calendar day is a "day" — matches user mental model.

Implementation: never compare wall-clock hours between two dates. Always operate on `LocalDate` for day-level math.

---

## Timezone Transitions (User Travel)

When the device's time zone changes (user flies west or east):

- Streak day boundary follows the **new** local time zone immediately.
- No retroactive adjustment of past `streak_history` entries.
- Edge cases (e.g., losing a day flying east at midnight) are accepted as-is.

This is documented in `CONCEPT.md` §5.4 as an accepted edge case, not engineered around.

---

## Rolling 7-Day Window (for Forgive Mechanic)

The forgive cooldown is a **rolling 7-day window**, not an ISO calendar week.

### Storage

Single `Long` field in DataStore:

```kotlin
forgive_used_at_epoch_ms: Long = 0L  // 0 = never used
```

### Availability check

```kotlin
fun isForgiveAvailable(): Boolean {
    val lastUsed = forgive_used_at_epoch_ms
    if (lastUsed == 0L) return true
    val now = System.currentTimeMillis()
    val sevenDaysMs = 7L * 24L * 60L * 60L * 1000L
    return (now - lastUsed) >= sevenDaysMs
}
```

### Consumption

When the user taps forgive:

```kotlin
forgive_used_at_epoch_ms = System.currentTimeMillis()
```

### Rationale

ISO weeks were considered (per `CONCEPT.md` Q&A) but rejected because:
- Sunday-night break + Monday-morning break would give two forgives within 12 hours (week reset).
- Rolling 7 days is uniformly fair: always at least 7 days between forgives.
- Simpler math, no week-boundary edge cases.

---

## ISO Week (used elsewhere, not for forgive)

If we need ISO week format for any other purpose (e.g., debug logs, future analytics), format is:

```kotlin
val iso: String = LocalDate.now().format(
    DateTimeFormatter.ofPattern("YYYY-'W'ww")  // e.g., "2026-W20"
)
```

ISO 8601 week definition: Monday = day 1; W01 contains the year's first Thursday.

---

## Milestone Reset (Once-Per-Day Firing)

Milestones (50%, 80%, 100%) fire at most once per local calendar day.

### Storage

Three separate fields in DataStore (ISO date strings):

```kotlin
milestone_50_fired_for_date: String = ""   // e.g., "2026-05-16"
milestone_80_fired_for_date: String = ""
milestone_100_fired_for_date: String = ""
```

### Fire check

```kotlin
val today: String = LocalDate.now(ZoneId.systemDefault()).toString()  // ISO-8601

fun shouldFireMilestone50(): Boolean = milestone_50_fired_for_date != today

fun markMilestone50Fired() {
    milestone_50_fired_for_date = today
}
```

No date arithmetic needed; string equality suffices.

---

## Midnight Job Scheduling

The streak-calculation job is scheduled via `AlarmManager.setExactAndAllowWhileIdle` (not WorkManager — see `docs/STREAK_AND_FORGIVE.md`).

### Compute next 00:01

```kotlin
fun nextMidnight01(): Long {
    val now = ZonedDateTime.now(ZoneId.systemDefault())
    val tomorrow0001 = now.toLocalDate()
        .plusDays(1)
        .atTime(0, 1)
        .atZone(ZoneId.systemDefault())
    return tomorrow0001.toInstant().toEpochMilli()
}
```

Important: schedule the **next** 00:01, not "now + 24h". The latter drifts if the device sleeps through the boundary.

### Re-scheduling

After the job fires (or on app start, boot, or unlock), check whether a midnight slot was missed. If `streak_history` lacks an entry for any day between `last_processed_date` and yesterday, run the backfill (see `docs/STREAK_AND_FORGIVE.md`).

---

## Time-Manipulation Detection

Anti-cheat: if `System.currentTimeMillis() < heartbeat_last_tick_epoch_ms`, the user moved the device clock backwards.

```kotlin
fun isClockMovedBackward(): Boolean {
    val now = System.currentTimeMillis()
    val lastTick = heartbeat_last_tick_epoch_ms
    if (lastTick == 0L) return false
    // tolerate 5 seconds of NTP correction
    return now < (lastTick - 5_000L)
}
```

If true: pause streak updates for 24 hours; show the time-manipulation banner from `CONCEPT.md` §10. Resume normal operation when `now >= clock_manipulation_detected_at + 24h`.

This is best-effort. Determined users can defeat it (uninstall, reinstall, etc.). Acceptable for v1.

---

## Heartbeat Staleness

Heartbeat staleness uses millisecond comparison:

```kotlin
fun isHeartbeatStale(thresholdMs: Long = 5L * 60_000L): Boolean {
    val now = System.currentTimeMillis()
    val lastTick = heartbeat_last_tick_epoch_ms
    return (now - lastTick) > thresholdMs
}
```

Threshold for showing the "service was killed" banner: 5 minutes.

---

## Formatting for Display (UI)

User-visible duration formatting:

```kotlin
fun formatDuration(minutes: Int): String = when {
    minutes < 60 -> "${minutes}min"
    minutes % 60 == 0 -> "${minutes / 60}h"
    else -> "${minutes / 60}h ${minutes % 60}min"
}
```

Examples: `"45min"`, `"1h"`, `"2h 15min"`.

No locale-specific formatting (no `DateTimeFormatter.ofLocalizedTime`). All UI strings are German for v1; format is fixed German pattern.

---

## Forbidden Patterns (caught by code review)

```kotlin
// ❌ NO
new Date()
Calendar.getInstance()
SimpleDateFormat(...)
System.currentTimeMillis() / 86400000L  // integer-divide epoch to "day index" — breaks on DST
"$year-$month-$day"                      // manual date string construction
ZonedDateTime.now(ZoneOffset.UTC)        // UTC for user-facing dates
```

```kotlin
// ✅ YES
LocalDate.now(ZoneId.systemDefault())
Instant.now()
val formatter = DateTimeFormatter.ISO_LOCAL_DATE
LocalDate.parse("2026-05-16", formatter)
```

---

## Test Requirements

Per `docs/ARCHITECTURE.md` §Test Strategy, these tests are mandatory:

- `DateHandlingTest`:
  - `LocalDate.now()` mockable via injected `Clock`
  - ISO format parsing/formatting round-trip
  - Rolling-7-day window: 6d23h59m → still locked; 7d00h00m → unlocked
  - DST transition day: 23h-day and 25h-day both count as 1 day
  - Time-backwards detection: tolerates 5s NTP drift, triggers on 30s+ backwards jumps

Coverage target for date module: ~80% (it's pure logic, easy to test, critical correctness).