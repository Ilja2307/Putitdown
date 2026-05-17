# PROJECT_PLAN.md — Putitdown v1 Roadmap

> The task graph from empty repo to shippable APK.
> Each task is a single commit (or a small commit sequence) with explicit acceptance criteria.
> Run tasks in order. Don't skip ahead; later tasks depend on earlier ones.
>
> Workflow rules in `CLAUDE.md`. Specs in `docs/` and `CONCEPT.md`. This file is the *what* and *when*.

---

## Autonomy Model

Claude Code runs autonomously through this plan. **Tasks 0 → 13 execute in sequence without waiting for user input.** After each task's validate.sh passes and commit lands, Claude Code immediately proceeds to the next task.

There is exactly **one stop point**:

| Stop point | When | Why |
|------------|------|-----|
| **Task 14 — Final QA** | After Task 13 polish completes | Real-device verification. Only the user has access to physical Android hardware. |

Outside this single point, Claude Code does not wait for `/continue` invocations, does not ask "should I proceed", does not pause for sign-off. It loops: read → mini-plan → implement → verify acceptance → validate.sh → update STATUS.md → commit → completion summary → next task.

If validate.sh fails 3× on the same root cause (per `CLAUDE.md` §2.4), Claude Code stops and asks for help — this is an exception condition, not a gate.

The user's role during Tasks 0–13: occasional observation. You don't have to type anything. If you see something weird in the chat, push back per `CLAUDE.md` §8.

Specifically about Task 9 (Mascot Selection): Claude Code picks the mascot autonomously per the `mascot-research` skill workflow. The user reviews the choice visually in Task 14 and can request a swap there if not satisfied.

---

## How to Use This Document

For Claude Code: when you start a task, this file's section for that task tells you:

1. **Goal** — one-sentence outcome.
2. **Reading** — which `docs/` files to load. Don't load others unless you need to.
3. **Scope** — which files you create or modify.
4. **Acceptance Criteria** — what must be true to mark the task complete.
5. **Unit Tests** — class names and what they test.
6. **Dependencies** — which earlier tasks must be complete.
7. **Estimated Effort** — S (≤ 4h), M (≤ 1 day), L (≤ 2 days), XL (2+ days). Sanity check, not a deadline.
8. **Risks / Notes** — things that may surprise you.

Then follow the per-task workflow in `CLAUDE.md` §4: write mini-plan → implement → validate.sh → commit → completion report.

---

## Task Overview

| # | Task | Effort | Manual gate? |
|---|------|--------|--------------|
| 0 | Project Bootstrap | XL | — |
| 1 | Compose Overlay Host Implementation | M | — |
| 2 | Foundation: Data Model & DI | M | — |
| 3 | Domain Logic: Date, Quotes, Mascot State | L | — |
| 4 | Domain Logic: Streak, Milestone, Forgive | L | — |
| 5 | Foreground Service & App Detection | L | — |
| 6 | Notifications: Persistent & Break | M | — |
| 7 | Receivers: Boot, Screen, Watchdog, Forgive, Midnight | M | — |
| 8 | Onboarding Flow | L | — |
| 9 | Mascot Selection & Integration | M | — |
| 10 | Reminder Overlay UI | L | — |
| 11 | Main Screen, Settings, Tracked Apps Picker | L | — |
| 12 | OEM Recovery & Service-Kill Banner | M | — |
| 13 | Pre-QA Polish (Splash, Theme, A11y modifiers) | M | — |
| 14 | Final QA & Submission Prep | L | **Yes** — full manual phase, only manual gate in the project |

Total estimated effort: 20–30 working days. Claude Code runs through Tasks 0–13 autonomously; only Task 14 requires user involvement on a real device.

---

## Task 0 — Project Bootstrap

### Goal
Empty repo → working Android project with all infrastructure (Gradle, Hilt, lint, tests, scripts) ready for feature work.

### Reading
- `CLAUDE.md` (workflow)
- `CONCEPT.md` (vision + scope)
- `docs/ARCHITECTURE.md` (the entire file — stack, package structure, build config, DI, lint)
- `docs/DESIGN.md` (color values, typography, shape, animation specs to bake into theme files)
- `docs/PLAY_STORE_RISKS.md` §2, §13 (manifest decisions that lock in now)

### Scope
- `gradle/libs.versions.toml` — full version catalog from `docs/ARCHITECTURE.md` §2.2.
- `build.gradle.kts` (project root) + `app/build.gradle.kts` — per §2.1, §2.3.
- `app/src/main/AndroidManifest.xml` — per `docs/PERMISSIONS.md` §2 + `docs/PLAY_STORE_RISKS.md` §2.2 (FGS specialUse subtype). Empty `application` block; service/activity declarations come in later tasks.
- `app/src/main/res/xml/data_extraction_rules.xml` — per `docs/ARCHITECTURE.md` §5.5.
- `app/src/main/res/values-de/strings.xml` and `app/src/main/res/values/strings.xml` — initial placeholder strings only (e.g., app_name).
- `app/src/main/res/values/colors.xml` — splash_background per `docs/DESIGN.md` §10.
- `app/src/main/res/values-night/colors.xml` — dark splash_background per `docs/DESIGN.md` §10.
- `app/src/main/res/font/` — Plus Jakarta Sans TTF files (Regular 400, Medium 500, Bold 700, ExtraBold 800) downloaded from Google Fonts per `docs/DESIGN.md` §3.1.
- `ui/theme/Color.kt` — populate with light + dark color schemes from `docs/DESIGN.md` §2.1 (Light) and §2.2 (Dark). Use the exact hex values listed; do not generate tonal palettes via Material Theme Builder — the warm-minimal palette is intentionally hand-tuned and Material Theme Builder will dilute it toward generic M3. **Do not leave as placeholder values** — design tokens are baked in at bootstrap.
- `ui/theme/Typography.kt` — populate with the full type scale from `docs/DESIGN.md` §3.2.
- `ui/theme/Shape.kt` — populate with shape scale from `docs/DESIGN.md` §4.
- `ui/theme/Theme.kt` — `PutitdownTheme` composable wiring Color + Typography + Shape into `MaterialTheme()`, with light/dark scheme switching based on `isSystemInDarkTheme()`. **Do not** use `dynamicColor` (banned per `docs/DESIGN.md` §12).
- `PutitdownApplication.kt` (Hilt entry point, per §4.1).
- `MainActivity.kt` (minimal Compose host wrapping content in `PutitdownTheme`, showing one Text "Putitdown" — placeholder, replaced in later tasks).
- `data/prefs/Keys.kt` — full inventory of DataStore keys per `docs/ARCHITECTURE.md` §5.2.
- `data/prefs/PutitdownPreferences.kt` — wrapper with Flow getters and suspend setters for every key.
- `di/AppModule.kt`, `di/PreferencesModule.kt`, `di/SystemModule.kt`, `di/DomainModule.kt`, `di/DatabaseModule.kt` — empty `@Module` annotations with `SingletonComponent` bindings; concrete `@Provides` and `@Binds` added in later tasks as needed.
- `data/room/PutitdownDatabase.kt` — declared with `entities = [TrackedApp::class, StreakHistoryEntry::class]`, version 1, exportSchema true. The entities themselves get bodies in Task 2.
- `lint-checks/` — Gradle subproject with the 5 custom lint rules from `docs/ARCHITECTURE.md` §10.1 (`PutitdownNoInternetPermission`, `PutitdownNoNetworkLibs`, `PutitdownDomainNoAndroid`, `PutitdownNoCalendar`, `PutitdownNoLogD`).
  - If writing the full custom lint detectors is high-effort, fallback per `docs/ARCHITECTURE.md` §10.1: write `scripts/perf-lint.sh` as regex-based pre-commit gate. Document the decision in `lint-checks/README.md`.
- `scripts/validate.sh` — per `docs/ARCHITECTURE.md` §12.
- `scripts/pre-commit-gate.sh` — runs ktfmt + detekt + perf-lint quickly before commit.
- `.claude/commands/continue.md` — slash-command that, when invoked, reads `STATUS.md`, identifies the next incomplete task, writes the mini-plan to `.claude/plans/task-NN-plan.md`, starts implementation. Use this to resume after any interruption (turn end, session restart, days off).
- `.claude/agents/android-security-reviewer.md` — subagent that audits forbidden patterns (network code, AccessibilityService, exposed receivers, etc.). **Explicitly invoked in Tasks 0, 5, 7, 11, 13** — see those tasks' Subagent sections. Not auto-triggered.
- `.claude/skills/mascot-research/SKILL.md` — verbatim content from `docs/QUOTES_AND_MASCOT.md` §3.2.
- `.claude/plans/` folder with `TEMPLATE.md` matching `CLAUDE.md` §Per-Task Workflow step 2. One `task-NN-plan.md` per task is written during workflow step 2.
- `STATUS.md` (project root) — initial template with sections: "Last completed task", "validate.sh status", "Next task", "Open notes for next turn". Initial content after Task 0 commit: "Last: Task 0 — Project Bootstrap. validate.sh: green. Next: Task 1 — Overlay Foundation. Notes: [bootstrap-specific notes]."
- `.gitignore` — standard Android + Kotlin (build outputs, `.idea`, `local.properties`) PLUS `.claude/settings.local.json` (personal Claude Code settings, **must not be committed** — contains `permissions.defaultMode: bypassPermissions` which is per-user, not project-wide). PLUS `.claude/.credentials.json`, `.kotlin/`, `app/build/`, `*.iml`, `.DS_Store`.
- `OVERLAY_DECISION.md` — placeholder file in repo root, body: `"Pending. To be filled in Task 1."`.

### Acceptance Criteria
- [ ] `./gradlew assembleRelease` succeeds. APK produced.
- [ ] `./gradlew test` succeeds (no tests yet, exits 0).
- [ ] `./gradlew lintRelease` succeeds (custom lint rules pass on empty codebase).
- [ ] `./gradlew detekt` succeeds.
- [ ] `./gradlew ktfmtCheck` succeeds.
- [ ] `scripts/validate.sh` runs end-to-end with exit 0.
- [ ] `MainActivity` launches in an emulator (user verifies once; or marked as "to be verified in Task 1 alongside the spike").
- [ ] Manifest contains exactly the permissions listed in `docs/PERMISSIONS.md` §2 (no more, no less).
- [ ] Manifest has zero networking permissions.
- [ ] `data_extraction_rules.xml` is wired (`android:dataExtractionRules="@xml/data_extraction_rules"`).
- [ ] All 5 custom lint rules (or perf-lint.sh fallback) catch their respective antipatterns when tested against a synthetic violation.
- [ ] `.claude/skills/mascot-research/SKILL.md` matches `docs/QUOTES_AND_MASCOT.md` §3.2 verbatim.
- [ ] `.claude/commands/continue.md` exists and is invocable.
- [ ] `.claude/plans/TEMPLATE.md` exists with structure matching `CLAUDE.md` §Per-Task Workflow step 2.
- [ ] `STATUS.md` exists at project root with initial content (Last: Task 0, Next: Task 1).
- [ ] `scripts/validate.sh` includes an APK-size check: builds release APK, fails if size > 8 MB (per `docs/PERFORMANCE_BUDGET.md` §1).
- [ ] Custom Lint rule (or `scripts/perf-lint.sh` fallback) forbids `preferencesKey(`, `intPreferencesKey(`, `stringPreferencesKey(`, etc. outside `data/prefs/Keys.kt` — prevents silent DataStore key collisions.

### Subagent Invocation
After implementation, before `scripts/validate.sh`: invoke `android-security-reviewer` to audit:
- AndroidManifest.xml (no INTERNET, no BIND_ACCESSIBILITY_SERVICE, FGS subtype correct, no over-exposed receivers)
- All permission declarations match `docs/PERMISSIONS.md` §2
- Gradle dependencies contain no networking libraries

Report subagent findings in the task completion summary. Fix findings before commit.

### Unit Tests
None yet — there's no domain logic.

### Dependencies
None — first task.

### Risks / Notes
- This task is big. **Do not split into multiple commits** unless validate.sh would otherwise fail mid-stream; the goal is "first green build". If commits are needed, group by concern (gradle setup / manifest / DI / scripts).
- Custom lint rules are the highest-risk subtask (Android Lint custom-rule API is fiddly). If burning 4+ hours on them, take the fallback (regex-based `perf-lint.sh`) and move on.
- Do NOT add any feature code in this task. Resist the urge to "just sketch out" the foreground service or onboarding. Those have their own tasks.

---

## Task 1 — Compose Overlay Host Implementation

### Goal
Implement the canonical Compose-in-WindowManager overlay pattern. Foundation for Task 10 (full reminder overlay).

### Reading
- `docs/OVERLAY_AND_RELIABILITY.md` §1 (canonical pattern, including §1.3 with the exact implementation)
- `docs/ACCESSIBILITY.md` §1.4 (reduced motion — minimal compliance from the start)

### Scope
- `overlay/OverlayHost.kt` — exact pattern from `docs/OVERLAY_AND_RELIABILITY.md` §1.3 (LifecycleOwner + ViewModelStoreOwner + SavedStateRegistryOwner provided manually; `disposeComposition()` called in `dismiss()`).
- `overlay/OverlayHostTest.kt` — instrumented test under `app/src/androidTest/`. Tests:
  - 100 successive `show { Text("test") }` → `dismiss()` cycles complete without exception.
  - Heap delta over the 100 cycles < 5 MB (measured via `Runtime.getRuntime().totalMemory()` before/after, with `System.gc()` cleanup between).
  - `dismiss()` releases the ViewModelStore (verified by retained instance check).
- `OVERLAY_DECISION.md` (repo root) — Claude Code writes: *"Compose-Overlay confirmed. Instrumented test in place at `app/src/androidTest/.../OverlayHostTest.kt`. Will run in Task 14 alongside other device tests."*

### Acceptance Criteria
- [ ] `OverlayHost` is implemented per the canonical pattern from `docs/OVERLAY_AND_RELIABILITY.md` §1.3.
- [ ] `OverlayHostTest.kt` exists and compiles.
- [ ] `./gradlew assembleAndroidTest` succeeds (compiles the instrumented test APK).
- [ ] `validate.sh` passes.
- [ ] `OVERLAY_DECISION.md` is filled in.

### Unit Tests
None — the test for this module is instrumented (runs against an emulator/device in Task 14).

### Dependencies
- Task 0 complete.

### Risks / Notes
- This is no longer a "spike with decision gate". The pattern is well-established for Compose-on-WindowManager and is the documented approach for Compose 1.6+ overlays. If it ever fails in Task 14 device testing (unlikely), fallback to XML for `OverlayHost.kt` only — isolated to one file, ~2 hours of work.
- The instrumented test is **not** run during validate.sh per `docs/ARCHITECTURE.md` §11 — instrumented tests require connected device. They get run by the user in Task 14 with `./gradlew connectedAndroidTest`.
- After this task: proceed automatically to Task 2.

---

## Task 2 — Foundation: Data Model & DI

### Goal
Room entities + DAOs + Hilt providers wired up. The app can write/read tracked apps and streak history.

### Reading
- `docs/ARCHITECTURE.md` §3 (package structure), §4 (DI), §5.1 (Room schema), §5.3 (preferences wrapper)
- `docs/STREAK_AND_FORGIVE.md` §2 (storage schema for streak history)

### Scope
- `data/room/TrackedApp.kt` — entity.
- `data/room/TrackedAppDao.kt` — `findAll`, `findEnabled`, `findEnabledFlow`, `insert`, `delete`.
- `data/room/StreakHistoryEntry.kt` — entity.
- `data/room/StreakHistoryDao.kt` — `findByDate`, `insert`, `findRecent(limit: Int)`.
- `data/room/PutitdownDatabase.kt` — uncomment migrations, finalize.
- `di/DatabaseModule.kt` — `@Provides` for database + DAOs.
- `di/PreferencesModule.kt` — `@Provides` for DataStore + `PutitdownPreferences`.

### Acceptance Criteria
- [ ] Room schema file `app/schemas/com.putitdown.app.data.room.PutitdownDatabase/1.json` exists and is committed.
- [ ] `validate.sh` passes.
- [ ] `PutitdownPreferences.onboardingCompleted` (Flow) emits `false` on fresh install.
- [ ] Inserting a `TrackedApp` and querying `findEnabledFlow` returns it.

### Unit Tests
- `data/room/PutitdownDatabaseSmokeTest` — minimal Robolectric or in-memory Room test that inserts a TrackedApp and reads it back. (If Robolectric setup is high-effort, defer this single test to Task 3 alongside the domain tests; mark the entity correct via compilation.)

### Dependencies
- Task 0 complete.

### Risks / Notes
- Don't add Room entities beyond TrackedApp and StreakHistoryEntry. The plan explicitly excludes `quote_history`, `daily_app_usage`, and other tables. See `docs/STREAK_AND_FORGIVE.md` §2 and `docs/ARCHITECTURE.md` §5.1.

---

## Task 3 — Domain Logic: Date, Quotes, Mascot State

### Goal
Pure-logic core that doesn't touch Android: date helpers, quote selection algorithm, mascot state machine. All JVM-testable.

### Reading
- `docs/DATE_HANDLING.md` (entire file)
- `docs/QUOTES_AND_MASCOT.md` §1, §2 (quote engine + mascot state)
- `docs/ARCHITECTURE.md` §3 (layering rule: `domain/` has no Android imports)

### Scope
- `domain/time/DateProvider.kt` (interface) + `domain/time/SystemDateProvider.kt` (impl using `Clock.systemDefaultZone()`).
- `domain/quote/Quotes.kt` — the in-code constant with the 20 seed quotes from `docs/QUOTES_AND_MASCOT.md` §1.9 (Claude Code can refine wording within voice rules, must preserve tag distribution from §1.8).
- `domain/quote/MainQuote.kt`, `domain/quote/QuoteContext.kt`, `domain/quote/Trigger.kt`.
- `domain/quote/QuoteRepository.kt` (interface) + `domain/quote/DefaultQuoteRepository.kt` (impl) — implements §1.5 selection algorithm.
- `domain/mascot/MascotState.kt` (enum: HAPPY, WORRIED, PASSIVE_AGGRESSIVE, SAD, PATHETIC, HUFFY).
- `domain/mascot/MascotStateResolver.kt` — implements `docs/QUOTES_AND_MASCOT.md` §2.2 priority + §2.3 deterministic daily choice.
- `di/DomainModule.kt` — `@Binds` for DateProvider and QuoteRepository.

### Acceptance Criteria
- [ ] All files in `domain/` have **zero** android imports (verified by custom lint rule `PutitdownDomainNoAndroid` from Task 0).
- [ ] `Quotes.MAIN` contains exactly 20 entries (config validated by test below).
- [ ] `Quotes.DISMISS` contains 10 entries.
- [ ] All quote slugs are unique.
- [ ] validate.sh passes.

### Unit Tests
- `DateHandlingTest` — per `docs/DATE_HANDLING.md` §Test Requirements.
- `QuoteRepositoryTest` — per `docs/QUOTES_AND_MASCOT.md` §4 (automated portion).
- `MascotStateTest` — per `docs/QUOTES_AND_MASCOT.md` §4.
- `QuoteSeedingTest` — config validation per `docs/QUOTES_AND_MASCOT.md` §4.

### Dependencies
- Task 0 (DataStore Keys for last_3_quote_slugs), Task 2 (DataStore wrapper).

### Risks / Notes
- Resist adding more abstractions. `MascotStateResolver` is a class with one function; don't make it an interface unless a test needs to mock it (the test mocks the inputs — DateProvider and percentage — not the resolver itself).
- The 20 seed quotes are illustrative; you can polish wording but stay in the voice. **Don't** add an 11th tag category for v1.

---

## Task 4 — Domain Logic: Streak, Milestone, Forgive

### Goal
The retention engine: streak calculation, midnight job logic, backfill, forgive mechanic, milestone detection, time-manipulation detection. All JVM-testable.

### Reading
- `docs/STREAK_AND_FORGIVE.md` (entire file)
- `docs/DATE_HANDLING.md` (for the shared time helpers, no re-implementation)

### Scope
- `domain/streak/StreakCalculator.kt` — implements `processDay()` from `docs/STREAK_AND_FORGIVE.md` §3.2.
- `domain/streak/BackfillEngine.kt` — implements §4.2.
- `domain/streak/StreakBreakReason.kt` (enum: OVER_LIMIT, LIMIT_INCREASED).
- `domain/streak/UsageStatsReader.kt` (interface) — abstracts `UsageStatsManager.queryUsageStats`. Impl class in `data/system/` comes in Task 5.
- `domain/milestone/MilestoneDetector.kt` — implements `docs/STREAK_AND_FORGIVE.md` §8.
- `domain/forgive/ForgiveManager.kt` — implements §7.
- `domain/anticheat/TimeManipulationDetector.kt` — implements `docs/DATE_HANDLING.md` §Time-Manipulation Detection.

### Acceptance Criteria
- [ ] `BackfillEngine` is idempotent: calling it twice for the same date range doesn't duplicate `streak_history` rows.
- [ ] `processDay` cannot extend a streak unless yesterday was under limit (anti-cheat invariant verified by test).
- [ ] validate.sh passes.

### Unit Tests
- `StreakCalculationTest` — per `docs/STREAK_AND_FORGIVE.md` §11.
- `MidnightJobTest`, `BackfillTest`, `ForgiveTest`, `MilestoneDetectionTest`, `TimeManipulationTest` — same source.

### Dependencies
- Task 3 (DateProvider, MascotStateResolver).

### Risks / Notes
- The race-safe slider pattern in `docs/STREAK_AND_FORGIVE.md` §5.3 is **NOT** in this task — it's part of Task 11 (Settings screen). Don't write it here; this task is pure logic.
- `UsageStatsReader` is defined here as an interface so the impl can live in `data/system/` (Android-dependent) in Task 5 without forcing this task to depend on Android APIs.

---

## Task 5 — Foreground Service & App Detection

### Goal
The foreground service runs, polls UsageStats every 1.5 s (adaptive), detects tracked-app opens, writes heartbeat, and triggers the overlay.

### Reading
- `docs/OVERLAY_AND_RELIABILITY.md` §3 (detection), §4 (service architecture)
- `docs/PERFORMANCE_BUDGET.md` (design constraints — adaptive tick, no allocations in tick)
- `docs/STREAK_AND_FORGIVE.md` §8 (milestone trigger from service)

### Scope
- `service/PutitdownService.kt` — ForegroundService, type `specialUse`, with the subtype from `docs/PLAY_STORE_RISKS.md` §2.2.
- `service/ForegroundAppDetector.kt` — polling per `docs/OVERLAY_AND_RELIABILITY.md` §3.2.
- `service/AdaptiveTickScheduler.kt` — per §4.3 (60s screen-on, 5min screen-off, instant on screen-on broadcast).
- `service/HeartbeatWriter.kt` — writes heartbeat to DataStore.
- `data/system/UsageStatsReader.kt` — Android-side impl of the interface from Task 4.
- `data/system/PermissionChecker.kt` — `hasUsageAccess()`, `hasOverlayPermission()`, `hasNotificationsPermission()`.
- `notification/NotificationChannelSetup.kt` — creates both channels (`screen_time_status`, `streak_break_event`).
- `app/src/main/AndroidManifest.xml` — add the `<service>` declaration. Remove SpikeActivity.

### Acceptance Criteria
- [ ] Service can be started via `ContextCompat.startForegroundService` without crashing.
- [ ] In a logcat-watched test session, polling fires every ~1.5 s when screen on, every ~5 min when screen off.
- [ ] Heartbeat increments in DataStore after each tick.
- [ ] When user opens a tracked-app's package (simulated via test harness), `onTrackedAppOpened` callback fires.
- [ ] validate.sh passes.

### Subagent Invocation
After implementation, before `scripts/validate.sh`: invoke `android-security-reviewer` to audit:
- Service declaration: `android:exported="false"`, FGS type `specialUse` with correct subtype
- Service does not bind/expose ContentProvider, Binder, or any other entry point
- `PutitdownService` lifecycle (no leaks, proper stopForeground semantics)
- No network calls or imports

### Unit Tests
- `ForegroundAppDetectorTest` — per `docs/OVERLAY_AND_RELIABILITY.md` §9.

### Dependencies
- Tasks 0, 2, 3, 4.

### Risks / Notes
- The service's `onCreate` calls `startForeground` within 10 seconds (Android requirement). The notification used for `startForeground` is built immediately by `PersistentNotificationBuilder` (which doesn't exist yet — placeholder content is fine, real content comes from Task 6). Note this dependency: Task 6 follows immediately and replaces the placeholder.
- Don't call the overlay from this task. The overlay is wired up in Task 10. For now, `onTrackedAppOpened` just logs.

---

## Task 6 — Notifications: Persistent & Streak Break

### Goal
Both notification types: the persistent status-bar notification (with adaptive content) and the one-shot streak-break heads-up notification with the Forgive action.

### Reading
- `docs/OVERLAY_AND_RELIABILITY.md` §4.2 (persistent notification config)
- `docs/STREAK_AND_FORGIVE.md` §7.2, §7.3 (forgive surfaces, break notification)
- `docs/ACCESSIBILITY.md` (sp not dp — applies here implicitly via system notifications)

### Scope
- `notification/PersistentNotificationBuilder.kt` — builds the IMPORTANCE_LOW ongoing notification.
- `notification/StreakBreakNotificationBuilder.kt` — builds the IMPORTANCE_DEFAULT one-shot with Forgive action.
- `service/PutitdownService.kt` — call `PersistentNotificationBuilder` in service tick, replacing placeholder.
- `service/MilestoneVibrator.kt` — encapsulates `docs/STREAK_AND_FORGIVE.md` §8.3 vibration patterns.

### Acceptance Criteria
- [ ] Persistent notification shows correct title (`Heute: Xh Ym von Zh`) and content (`Streak: N 🔥 · Best: M 🏆` per `docs/STREAK_AND_FORGIVE.md` §6.2 conditional rules).
- [ ] When personal best = 0, the "Best" portion is omitted (`docs/STREAK_AND_FORGIVE.md` §6.2).
- [ ] Notification updates within 1 s of an `ACTION_SCREEN_ON` broadcast (handled by AdaptiveTickScheduler from Task 5).
- [ ] StreakBreakNotificationBuilder produces a notification with the Forgive action only when `isForgiveAvailable() == true`.
- [ ] validate.sh passes.

### Unit Tests
- No unit tests for notification builders directly — they're Android-framework-heavy. Test the data-mapping logic that prepares notification content (e.g., the conditional Best display) as a pure-logic test.

### Dependencies
- Tasks 4 (forgive availability), 5 (service to use them).

### Risks / Notes
- StreakBreakNotificationBuilder is called from the place where `breakStreak()` runs. That place is the midnight job receiver (Task 7) and the settings slider commit (Task 11). For now, just have the builder ready.
- Pay attention to lockscreen visibility per `docs/OVERLAY_AND_RELIABILITY.md` §4.2 — channel must have `VISIBILITY_PUBLIC`.

---

## Task 7 — Receivers: Boot, Screen, Watchdog, Forgive, Midnight

### Goal
All BroadcastReceivers wired up: service auto-start on boot, service-restart on screen-on if dead, watchdog every 15 min, forgive consumption from notification, midnight job for streak calc.

### Reading
- `docs/OVERLAY_AND_RELIABILITY.md` §5 (recovery), §6 (OEM detection)
- `docs/STREAK_AND_FORGIVE.md` §3 (midnight job)
- `docs/PERMISSIONS.md` §2 (manifest permissions including USE_EXACT_ALARM, RECEIVE_BOOT_COMPLETED)

### Scope
- `receiver/BootReceiver.kt` — `BOOT_COMPLETED` only (not `LOCKED_BOOT_COMPLETED`, see §5.2).
- `receiver/ScreenStateReceiver.kt` — registered at runtime by the service.
- `receiver/WatchdogReceiver.kt` — restarts service if dead, re-arms next alarm.
- `receiver/ForgiveReceiver.kt` — handles tap on notification's "Forgive me?" action.
- `receiver/MidnightJobReceiver.kt` — runs `StreakCalculator.processDay` for yesterday at 00:01, then re-schedules.
- `service/PutitdownService.kt` — register/unregister ScreenStateReceiver in onCreate/onDestroy.
- `app/src/main/AndroidManifest.xml` — register manifest-declared receivers (BootReceiver, WatchdogReceiver, ForgiveReceiver, MidnightJobReceiver). ScreenStateReceiver stays runtime-only.

### Acceptance Criteria
- [ ] Reboot the device (in user-driven manual test, post-Task) → service starts after unlock.
- [ ] ScreenStateReceiver triggers an immediate tick on `ACTION_SCREEN_ON`.
- [ ] WatchdogReceiver, when service is dead (simulated by stopping it), restarts it.
- [ ] ForgiveReceiver consumes the forgive (writes `forgive_used_at_epoch_ms`, restores streak via `ForgiveManager`).
- [ ] MidnightJobReceiver is scheduled with `setExactAndAllowWhileIdle` for the next 00:01.
- [ ] validate.sh passes.

### Subagent Invocation
After implementation, before `scripts/validate.sh`: invoke `android-security-reviewer` to audit:
- All manifest-declared receivers: `android:exported="false"` unless system broadcasts require otherwise (BOOT_COMPLETED requires exported=true with permission RECEIVE_BOOT_COMPLETED)
- ForgiveReceiver: intent extras are validated/sanitized
- No receiver exposes parcelables that could be spoofed by other apps
- All Intent actions are explicit (no wildcards)

### Unit Tests
- `WatchdogReceiverTest` — per `docs/OVERLAY_AND_RELIABILITY.md` §9.

### Dependencies
- Tasks 4, 5, 6.

### Risks / Notes
- Don't fire actual `Intent.ACTION_BOOT_COMPLETED` in tests; it's enough to test the receiver's `onReceive` directly with a mocked Intent.
- The midnight job's re-schedule must compute "next 00:01" correctly, not "now + 24h". See `docs/DATE_HANDLING.md` §"Midnight Job Scheduling".

---

## Task 8 — Onboarding Flow

### Goal
All 6 onboarding steps with state persistence and resume on interruption.

### Reading
- `docs/PERMISSIONS.md` (entire file)
- `docs/DESIGN.md` §2 (color palette), §3 (typography), §4 (shape), §6 (spacing), §8.1 (Onboarding per-surface guidance)
- `docs/ARCHITECTURE.md` §3 (UI package structure)
- `CONCEPT.md` §5.7 (overview)

### Scope
- `ui/onboarding/OnboardingActivity.kt`
- `ui/onboarding/OnboardingViewModel.kt`
- `ui/onboarding/Step1Welcome.kt`, `Step2PickApps.kt`, `Step3UsageAccess.kt`, `Step4SetLimit.kt`, `Step5BundledPermissions.kt`, `Step6Done.kt`
- `ui/onboarding/OemInstructionScreen.kt` — inserted between Step 5 and Step 6 when `isHostileOEM() == true`.
- `domain/onboarding/LimitAnchorResolver.kt` — pure logic for the 5 branches per `docs/PERMISSIONS.md` §3.5.

### Acceptance Criteria
- [ ] User can complete all 6 steps end-to-end (manual user test, not automated).
- [ ] If user kills the app at Step 4 and re-launches, app resumes at Step 4.
- [ ] If user grants Usage Access in Step 3, then revokes from system settings, returning to app routes to Step 3 (per `docs/PERMISSIONS.md` §3.1 resolve function).
- [ ] LimitAnchorResolver returns the correct branch (A–E) for boundary values (29, 30, 89, 90, 239, 240, 0 / no data).
- [ ] OEM instruction screen is shown only on hostile OEMs.
- [ ] validate.sh passes.

### Unit Tests
- `OnboardingResumeTest`, `PermissionStatusTest`, `LimitAnchorBranchTest`, `RecoveryRoutingTest` — per `docs/PERMISSIONS.md` §9.

### Dependencies
- Tasks 2, 3 (DataStore, DateProvider).

### Risks / Notes
- Don't add a Compose UI test for the onboarding screens (out of scope per `docs/ARCHITECTURE.md` §11).
- Mascot is a placeholder image in this task. The real mascot integration happens in Task 9.
- LimitAnchorResolver is in `domain/` (pure logic). The UI calls it; UI doesn't compute branches itself.

---

## Task 9 — Mascot Selection & Integration

### Goal
Pick the v1 mascot character via the `mascot-research` skill, generate 6 state variants, name the character, integrate assets, update credits. Done autonomously — user reviews visually in Task 14 and can request a swap then.

### Reading
- `.claude/skills/mascot-research/SKILL.md` (the entire skill workflow)
- `docs/QUOTES_AND_MASCOT.md` §2.5 (asset strategy), §2.6 (settings stub)
- `docs/PLAY_STORE_RISKS.md` §3 (license requirements)

### Scope
- Follow `mascot-research` skill steps 1–7 end-to-end:
  1. Source scan — check OpenMoji, Twemoji, DiceBear first.
  2. License verification — must be in whitelist (CC0, CC BY, CC BY-SA, MIT, PD).
  3. Tone criteria — character must match touch-grass-meets-Duolingo voice, work at both 24dp and 200dp.
  4. Variant feasibility — must produce 6 distinguishable states (happy, worried, passive_aggressive, sad, pathetic, huffy) without color-only differentiation.
  5. Pick the best-fit candidate. **Don't surface 2-3 options for user pick** — choose decisively, document reasoning.
  6. Generate the 6 state SVGs from the chosen character.
  7. License + naming + integration.
- `app/src/main/res/drawable/mascot_<name>_happy.xml` (and 5 more state files).
- `app/src/main/res/values-de/strings.xml` — `mascot_credit`, `mascot_name`, `mascot_picker_coming_soon` strings.
- `app/src/main/assets/credits.md` — full attribution block.
- `domain/mascot/MascotConfig.kt` — `MASCOT_CHAR_NAME` constant set to the chosen name (replaces placeholder from Task 3).
- `ui/onboarding/Step1Welcome.kt` — replace placeholder with `mascot_<name>_happy.xml`.
- In the task completion report: include the chosen character's source URL, license, name, and brief justification ("Why this one fit"). User reads this in the next `/continue` invocation to understand what was picked.

### Acceptance Criteria
- [ ] All 6 SVGs exist in `res/drawable/` with the chosen character.
- [ ] License documented in `assets/credits.md` per skill step 7.
- [ ] License is in the whitelist (CC0, CC BY, CC BY-SA, MIT, public domain).
- [ ] `MascotConfig.MASCOT_CHAR_NAME` is no longer `<UNRESOLVED>`.
- [ ] `validate.sh` passes.
- [ ] After this task: proceed automatically to Task 10.

### Unit Tests
None — asset selection is visual. Verified by user during Task 14 visual review; user can request a mascot swap then if not satisfied (treated as a Task 14 bug-fix iteration).

### Dependencies
- Task 3 (MascotConfig structure exists).

### Risks / Notes
- Pick decisively. If multiple candidates feel close, pick the one with the cleanest license (CC0 > CC BY > CC BY-SA) and document the others as backups in the completion report (user can request a swap in Task 14 by referencing the backups).
- Never pick a candidate with ambiguous license, even temporarily. If no whitelist-licensed character fits, the fallback is a simple geometric mascot (circle face with 6 expressions) drawn from scratch as a VectorDrawable XML — public-domain-by-default. Document this fallback explicitly if used.
- The user explicitly delegated this choice ("ich ändere das später eh"). Don't waste cycles overthinking the pick — go with the first character that satisfies all criteria from skill steps 1-4.

---

## Task 10 — Reminder Overlay UI

### Goal
The full-screen overlay: mascot + quote + breathing animation, after 5s a dismiss button. Day-0 tutorial variant on first run.

### Reading
- `docs/OVERLAY_AND_RELIABILITY.md` §1 (canonical pattern, already implemented in Task 1), §5.1, §7 (animation tiers), §8 (Day-0 tutorial)
- `docs/QUOTES_AND_MASCOT.md` §2 (mascot state to display)
- `docs/DESIGN.md` §8.3 (Reminder Overlay per-surface guidance), §7 (animation personality), §6 (spacing)
- `docs/ACCESSIBILITY.md` §1.4 (reduced motion)

### Scope
- `overlay/ReminderOverlay.kt` — the Composable.
- `overlay/BreathingAnimation.kt` — with `isReduceMotionEnabled()` check and device-tier fallback per `docs/OVERLAY_AND_RELIABILITY.md` §7.
- `overlay/DismissButton.kt` — appears at 5 s, picks random text from `Quotes.DISMISS`.
- `overlay/Day0TutorialOverlay.kt` — 3-bubble variant per `docs/OVERLAY_AND_RELIABILITY.md` §8 and §5.1.
- `overlay/OverlayCoordinator.kt` — orchestrates: when `ForegroundAppDetector` fires, this class decides Day-0 vs normal, calls `OverlayHost.show`. Wired up in `PutitdownService`.

### Acceptance Criteria
- [ ] Overlay shows on tracked-app open (manual test by user; can be verified on emulator with adb shell am start).
- [ ] After 5 seconds, dismiss button appears with random short text.
- [ ] First-ever overlay shows Day-0 tutorial (3 bubbles, then normal flow).
- [ ] `day0_tutorial_shown` is set to `true` after first overlay; subsequent overlays skip tutorial.
- [ ] 24h after onboarding completion, the tutorial is skipped even if not yet shown (per §8.1).
- [ ] Reduced-motion mode disables breathing animation, replaces with static circle.
- [ ] validate.sh passes.

### Unit Tests
- No automated UI tests (out of scope). Unit-test the `Day0TutorialResolver` logic if it's a separate pure function (the 24h cap check).

### Dependencies
- Tasks 1 (OverlayHost), 3 (QuoteRepository), 5 (service), 9 (mascot assets).

### Risks / Notes
- The breathing animation is the place where reduced-motion respect happens. Implementing it without that check is a v1 bug. Do not ship without it.
- If `OVERLAY_DECISION.md` says "Falling back to XML", swap the Compose-based overlay for an XML-based equivalent. Most of this task's logic doesn't change.

---

## Task 11 — Main Screen, Settings, Tracked Apps Picker

### Goal
The three primary in-app screens, with proper navigation and the race-safe daily-limit slider.

### Reading
- `CONCEPT.md` §5.8, §6
- `docs/STREAK_AND_FORGIVE.md` §5.3 (slider race-safe pattern), §6 (display rules)
- `docs/DESIGN.md` §2 (color), §2.4 (Forgive button is the primary baby-blue moment), §8.2 (Main Screen), §8.4 (Settings), §8.5 (Tracked Apps Picker)
- `docs/ARCHITECTURE.md` §3 (package structure)

### Scope
- `ui/main/MainScreen.kt`, `MainViewModel.kt`, `ForgiveButton.kt`, `WeeklyBarChart.kt`.
- `ui/settings/SettingsScreen.kt`, `SettingsViewModel.kt`, `DailyLimitSlider.kt` (race-safe per §5.3), `MascotPickerStub.kt`.
- `ui/trackedapps/TrackedAppsPickerScreen.kt`, `TrackedAppsPickerViewModel.kt`.
- Navigation between these three screens via Compose Navigation (or simple Activity navigation if Compose Nav adds complexity for 3 screens — pick the simpler option).

### Acceptance Criteria
- [ ] Main Screen shows current streak, personal best (only when ≥ 1), today's progress vs limit, weekly chart (7 bars), mascot in current state.
- [ ] Forgive button appears on Main Screen when `current_streak == 0` AND `isForgiveAvailable() == true`.
- [ ] Tapping Forgive restores last broken streak value and clears huffy state.
- [ ] Settings: dragging daily limit slider up + releasing breaks streak (per §5.3 race-safe pattern). Dragging up then back to original before release does NOT break streak.
- [ ] Settings: changing reminder frequency persists and propagates within 60 s (next service tick).
- [ ] Mascot picker stub shows current mascot + 2 greyed-out "Coming soon" rows.
- [ ] Tracked Apps picker enforces soft cap of 10 (toast at attempt to select 11th), hard cap of 15.
- [ ] validate.sh passes.

### Subagent Invocation
After implementation, before `scripts/validate.sh`: invoke `android-security-reviewer` to audit:
- Tracked Apps picker: only uses `QUERY_ALL_PACKAGES` permission appropriately, doesn't leak package info externally
- All Activities/Composables: no implicit Intents to other apps without user action
- DailyLimitSlider race-safe pattern actually implemented per §5.3 (not just claimed)
- No user-tracked data is written to logs or persistent stores outside the documented Room/DataStore keys

### Unit Tests
- Pure-logic ViewModels that compute display state from preferences/DAOs. Specifically, the conditional Best display logic from `docs/STREAK_AND_FORGIVE.md` §6.2.
- The race-safe slider is a Compose UI concern; per `docs/ARCHITECTURE.md` §11, Compose UI tests are out of scope. The pattern is verified by user in Task 14.

### Dependencies
- All previous tasks for plumbing; Task 9 for mascot.

### Risks / Notes
- The weekly bar chart reads from UsageStatsManager directly (not from Room) per `docs/ARCHITECTURE.md` §7.3 (single source of truth). Don't add a `daily_app_usage` Room table.
- Resist the urge to add chart libraries. A simple 7-row LazyColumn with Box-based bars is enough.

---

## Task 12 — OEM Recovery & Service-Kill Banner

### Goal
OEM-specific instruction content + Main Screen banner when service kills are detected.

### Reading
- `docs/OVERLAY_AND_RELIABILITY.md` §6 (entire section)
- `docs/PERFORMANCE_BUDGET.md` §2.3 (Doze behavior)

### Scope
- `domain/oem/OemDetector.kt` — `isHostileOEM()` per §6.2.
- `ui/onboarding/OemInstructionScreen.kt` — finalize content per §6.3 (placeholder content from Task 8 gets replaced with real per-OEM instructions + screenshots).
- `data/system/ServiceKillDetector.kt` — checks heartbeat staleness > 5 min.
- `ui/main/ServiceKillBanner.kt` — shows on Main Screen when ServiceKillDetector returns positive.
- `app/src/main/res/drawable/oem_<manufacturer>_step_<n>.png` — research and capture screenshots per §6.3 implementation procedure.

### Acceptance Criteria
- [ ] On a Xiaomi/Samsung/Oppo/Huawei device matching `isHostileOEM()`, the OEM instruction screen appears between Step 5 and Step 6.
- [ ] Service-kill banner appears on Main Screen when heartbeat staleness exceeds 5 min in the last 24 h.
- [ ] Banner CTA "Reparieren" opens the correct deep-link for the current device (or generic battery settings if no specific deep-link known).
- [ ] validate.sh passes.

### Unit Tests
- `OemDetectorTest` — verifies detection of each manufacturer string.

### Dependencies
- Tasks 5, 11.

### Risks / Notes
- This is the task that needs real-OEM-device verification. If you don't have a Xiaomi device, the MIUI screenshots and deep-link can be researched from public docs but can't be tested. Mark as "best effort for v1; revise in v1.1 if user feedback indicates failure".
- The OEM instruction strings are German per `docs/PERMISSIONS.md` §1 (app language).

---

## Task 13 — Pre-QA Polish

### Goal
Splash screen, Material 3 theme finalization, dark mode verification, accessibility modifier sweep.

### Reading
- `docs/DESIGN.md` (entire file — Theme.kt, Color.kt, Typography.kt must match this spec exactly)
- `docs/ACCESSIBILITY.md` (entire file — small, ~130 lines)
- `docs/PERFORMANCE_BUDGET.md` §5.2 (splash screen)
- `CONCEPT.md` §10 (microcopy reference)

### Scope
- `ui/theme/Theme.kt`, `Color.kt`, `Typography.kt` — Material 3 schemes, light + dark.
- `app/src/main/res/values/themes.xml` — `Theme.App.Starting` for Android 12+ splash per `docs/PERFORMANCE_BUDGET.md` §5.2.
- Sweep all `Text` Composables: verify `.sp` not `.dp`.
- Sweep all clickable rows: verify ≥ 48 dp touch target.
- Add `isReduceMotionEnabled()` check to all animations (overlay breathing already done in Task 10; check mascot entrance, streak counter, etc.).
- Add Material 3 section headers to Settings.
- Final string-resource sweep: every user-visible string in `values-de/strings.xml`, every default placeholder in `values/strings.xml`.

### Acceptance Criteria
- [ ] All Text uses sp not dp (lint catches deprecated dp-on-Text).
- [ ] System dark mode produces a dark UI on every screen (user verifies once in Task 14).
- [ ] Splash screen shows mascot icon during cold start (user verifies once).
- [ ] No hardcoded user-visible strings in Kotlin code (lint catches if strict mode).
- [ ] validate.sh passes.

### Subagent Invocation
After implementation, before `scripts/validate.sh`: invoke `android-security-reviewer` for a **final full audit** of the entire codebase:
- Sweep for any added INTERNET / AccessibilityService / network code since Task 0
- All exported components (Activities, Receivers, Services) reviewed for exposure surface
- Manifest permissions reconciled against `docs/PERMISSIONS.md` §2 — no drift
- DataStore keys all in `data/prefs/Keys.kt`, no orphans
- No analytics SDKs, no telemetry imports, no third-party SDKs added since Task 0
- Resource files: no embedded URLs, no telemetry IDs

This is the gatekeeper before MVP. Fix any findings before commit.

### Unit Tests
None — all visual.

### Dependencies
- All previous tasks.

### Risks / Notes
- This task is the place to catch every "oops, I hardcoded a string" or "I used dp instead of sp" mistake from earlier tasks. Be thorough.

---

## Task 14 — Final QA & Submission Prep

### Goal
Verify the entire app on real device(s). Fix bugs found. Prepare Play Store submission texts. Ship-ready.

### Reading
- `CONCEPT.md` §14 (success criteria)
- All `docs/` files (for cross-referencing during bug investigation)
- `docs/PLAY_STORE_RISKS.md` (entire file, for submission prep)

### Scope (Claude Code's part)
- Create `docs/MANUAL_QA_CHECKLIST.md` — walks user through every success criterion from `CONCEPT.md` §14 with verification steps and expected outcomes. Approx 200 lines.
- Create `docs/PLAY_STORE_SUBMISSION_TEXTS.md` — pre-filled answers for §7 Data Safety, §9 Permission Justifications, store listing description (≤4000 chars), short description (≤80 chars), feature graphic concept brief.
- Bug fixes as the user reports them via the manual QA process. Each bug fix is its own commit per `CLAUDE.md` §4.4.

### Scope (user's part)
- Build a signed release APK (use the keystore wizard in Android Studio or `keytool` from CLI; Claude Code can write the script).
- Install on personal device(s).
- Walk through `docs/MANUAL_QA_CHECKLIST.md`.
- Report bugs back to Claude Code via the conversation.
- Test mascot visual consistency in a color-blindness simulator one last time.
- Test battery drain per `docs/PERFORMANCE_BUDGET.md` §2.2 (2h idle, < 2%/h).
- Test cold start per `docs/PERFORMANCE_BUDGET.md` §10.2 (< 1.5 s on test device).
- Optional but recommended: install on a hostile-OEM device (Xiaomi, Samsung) to verify §12 worked.

### Acceptance Criteria
- [ ] All success criteria in `CONCEPT.md` §14 pass on a Pixel-class real device.
- [ ] No `Timber.w("Slow tick:...")` log lines during a 10-minute usage session (debug build).
- [ ] Battery drain < 2%/h.
- [ ] APK size < 12 MB.
- [ ] `docs/MANUAL_QA_CHECKLIST.md` is complete and checked off.
- [ ] `docs/PLAY_STORE_SUBMISSION_TEXTS.md` is ready to copy-paste into Play Console.
- [ ] User signs off on shipping.

### Unit Tests
None new — but all existing tests must still pass.

### Dependencies
- All previous tasks.

### Risks / Notes
- This is the only task where Claude Code interacts with the **user's actual device usage**. Be patient; bug reports may be vague ("the streak feels wrong"). Reproduce mentally first, ask clarifying questions, then implement fix.
- Don't add new features in Task 14. Anything that surfaces here is either a bug fix or a v1.1 ticket. Park v1.1 items in `CONCEPT.md` §9 — don't grow scope.
- The Play Store **submission itself** is not part of Task 14. Submission is a separate ~1 hour activity the user does after ship-ready. Account creation, screenshot upload, etc.

---

## What's NOT in v1 (re-stated for grep)

Per `CONCEPT.md` §8 — these are explicitly out of scope. If a task description seems to imply one, push back:

- Hard blocking
- Per-app limits
- Animated mascot
- Home-screen widget (Glance)
- Configurable breathe duration
- User-editable quotes
- Multiple mascots
- Apple Watch / Wear OS / iOS
- Cloud sync, accounts
- Social sharing
- Analytics, crash-reporting
- Monetization
- English UI
- Compose UI tests, full E2E tests

If a feature seems missing during implementation, check this list before adding. If it's here, it's not yours to build.

---

## After Task 14

Submission to Play Store Internal Testing track. Wait 1–7 days. Fix any review issues. Promote to Production.

Then: v1.0.1 prep — add 10 quotes (per `docs/QUOTES_AND_MASCOT.md` §1.10), tag a release, push. Repeat every ~2 weeks.

Then: v1.1 plan, written separately when v1 is stable in the wild.