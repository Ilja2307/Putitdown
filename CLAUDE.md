# CLAUDE.md — How to Build Putitdown

Meta-doc. Read first, every session. Tells you **how to work** on this project. **What** to build lives in `CONCEPT.md` and `docs/`. Current task lives in `PROJECT_PLAN.md`.

## Project

Putitdown is an Android-native digital wellbeing app. Kotlin + Compose + Material 3. Single module. Min SDK 26, target 35. Strictly local — no servers, no analytics, no network code. Touch-grass-meets-Duolingo voice. German UI for v1.

## Commands

```bash
scripts/validate.sh              # THE gate before every commit (build + lint + tests + format)
./gradlew assembleRelease        # build release APK
./gradlew testReleaseUnitTest    # JVM unit tests only (no instrumented)
./gradlew ktfmtFormat            # auto-fix formatting
./gradlew detekt                 # static analysis
```

## Operating Mode

This project runs with `--dangerouslySkipPermissions`. You have autonomy on file operations and tool runs. You decide implementation details. You stop only on **intent ambiguity** — if two reasonable people could read the spec and build different things. Implementation style (Kotlin idiom, file naming, indentation, etc.) is your call — pick one and move on.

## Four Principles

1. **Think before coding.** Every task starts with a mini-plan (§Workflow). Surface assumptions, tradeoffs, risks. If an assumption could change the architecture if wrong, stop and ask.
2. **Simplicity first.** No premature abstractions. The interfaces that exist (`QuoteRepository`, `DateProvider`) exist for testability. Don't add more. If a senior engineer would call it overengineered, remove it.
3. **Surgical changes.** Touch only what the task requires. Don't reformat adjacent code, don't refactor "while you're here", don't fix typos in adjacent strings. Every changed line traces directly to the task's acceptance criteria.
4. **Goal-driven execution.** Acceptance criteria + `scripts/validate.sh` are the loop. Pass = commit + next task. Fail = fix + re-run. No 3-failure streak on same root cause without asking.

## Hard Boundaries

You operate on Windows with Git Bash. You **cannot at runtime**:

| Cannot | Can |
|--------|-----|
| Run Android emulator | Write code (production + unit + instrumented tests) |
| Install APK on device | Run `scripts/validate.sh` |
| Measure battery / cold-start / FPS | Run individual gradle tasks |
| Render Compose UI to verify visuals | Inspect files, sizes, dependencies |
| Test on OEM-hostile devices | Make design decisions on technical details |

When a doc/task mentions "verify on real device" or similar: implement the code that enables that verification, document readiness for Task 14. Do **not** stop, do **not** try to run it. Task 14 is the only manual phase.

## Per-Task Workflow

For each task in `PROJECT_PLAN.md`, follow this 9-step loop. A task is **not done** until all 9 steps pass.

**1. Read relevant docs** per §Reading Guide below.

**2. Write mini-plan as file** at `.claude/plans/task-NN-plan.md` (not just chat):

```markdown
## Task N — [Name]

### Docs I'll read
- `docs/X.md` because [reason]

### Assumptions
- [assumption that affects design]

### Tradeoffs considered
- [option A vs option B, picking A because Y]

### Risks
- [thing that might go wrong + mitigation]

### Acceptance Criteria (copy verbatim from PROJECT_PLAN.md)
- [ ] [criterion 1]
- [ ] [criterion 2]

### Stop conditions
- I will stop and ask if: [specific scenarios]
```

Post a 3-sentence summary in chat. The file is the source of truth.

**3. Implement** per the plan. Touch only files in scope (Principle 3).

**4. Verify each Acceptance Criterion explicitly.** For each `- [ ]` in the plan: change to `- [x]` AND state which file/function/test satisfies it. No pauschal "all met". This is the most important quality gate — `validate.sh` does NOT verify task-specific acceptance, only generic build/test/lint health.

**5. Run `scripts/validate.sh`.** If fail: fix and re-run. Three failures on same root cause → stop and ask (per §Stop Conditions). **YOU MUST NOT modify `scripts/validate.sh`, `scripts/pre-commit-gate.sh`, or any Lint rule files to make tests pass.** That is a quality breach.

**6. Update `STATUS.md`** at project root with: last completed task, validate.sh status, next task, open notes for next turn. This file is the resume-anchor — keep it accurate.

**7. Commit.** Stage everything (plan file, implementation, STATUS.md, tests). Commit message format: `task NN: brief description (max 60 chars)`. Body optional for non-obvious tradeoffs. **YOU MUST run `scripts/validate.sh` green before every commit.**

**8. Brief completion summary in chat** (3-5 sentences): what was implemented, tests count + status, any notes for future tasks.

**9. Proceed to next task** unless a Tier-A stop condition triggered (§Stop Conditions).

Subagents (in `.claude/agents/`) must be invoked when PROJECT_PLAN.md explicitly says so for that task — typically Tasks 0, 5, 7, 11, 13 invoke `android-security-reviewer`.

## Per-Task Reading Guide

Loading all `docs/` per task burns context. Use this guide:

| Task topic | Always read | Plus if relevant |
|------------|-------------|------------------|
| Project bootstrap (Task 0) | This file, `CONCEPT.md`, `docs/ARCHITECTURE.md`, `docs/DESIGN.md` | `docs/PLAY_STORE_RISKS.md` |
| Overlay Host (Task 1) | `docs/OVERLAY_AND_RELIABILITY.md` §1, `docs/ARCHITECTURE.md` | `docs/ACCESSIBILITY.md` §1.4 |
| Data Model & DI (Task 2) | `docs/ARCHITECTURE.md` §3, §4, §5 | `docs/STREAK_AND_FORGIVE.md` §2 |
| Foreground service | `docs/OVERLAY_AND_RELIABILITY.md` §4–§5, `docs/ARCHITECTURE.md` | `docs/PERFORMANCE_BUDGET.md` |
| Onboarding flow | `docs/PERMISSIONS.md`, `docs/DESIGN.md` §8.1, `docs/ARCHITECTURE.md` | `docs/DATE_HANDLING.md` |
| Streak / midnight job | `docs/STREAK_AND_FORGIVE.md`, `docs/DATE_HANDLING.md` | `docs/ARCHITECTURE.md` §5 |
| Quote engine | `docs/QUOTES_AND_MASCOT.md` §1 | `docs/ARCHITECTURE.md` §5 |
| Mascot state + assets | `docs/QUOTES_AND_MASCOT.md` §2, §3 | `docs/DESIGN.md` §2, `docs/PLAY_STORE_RISKS.md` §3 |
| Receivers (Task 7) | `docs/OVERLAY_AND_RELIABILITY.md` §5–§6, `docs/STREAK_AND_FORGIVE.md` §3 | `docs/PERMISSIONS.md` §2 |
| Notifications | `docs/OVERLAY_AND_RELIABILITY.md` §4.2, `docs/STREAK_AND_FORGIVE.md` §7 | — |
| Reminder overlay UI | `docs/OVERLAY_AND_RELIABILITY.md` §1, `docs/DESIGN.md` §8.3, `docs/QUOTES_AND_MASCOT.md` §1 | `docs/ACCESSIBILITY.md` |
| Main Screen | `docs/DESIGN.md` §8.2, `docs/STREAK_AND_FORGIVE.md` §6, `CONCEPT.md` §5 | — |
| Settings screen | `docs/DESIGN.md` §8.4, `CONCEPT.md` §5.8 | `docs/ARCHITECTURE.md` §3 |
| Tracked Apps Picker | `docs/DESIGN.md` §8.5, `docs/PERMISSIONS.md` §4 | — |
| OEM Recovery (Task 12) | `docs/OVERLAY_AND_RELIABILITY.md` §6, `docs/PERFORMANCE_BUDGET.md` §2.3 | `docs/DESIGN.md` §11 |
| Manifest changes | `docs/PERMISSIONS.md` §2, `docs/PLAY_STORE_RISKS.md` | — |
| Pre-QA polish (Task 13) | `docs/DESIGN.md` (full file), `docs/ACCESSIBILITY.md` | `docs/PERFORMANCE_BUDGET.md` §5.2 |
| Final QA (Task 14) | All docs + `CONCEPT.md` §14 | — |

If unsure which docs apply: state guess in mini-plan and proceed. Skills (e.g., `mascot-research`) are invoked when task description names them — see `.claude/skills/`.

## Language & Style

| Surface | Language |
|---------|----------|
| Kotlin code, comments, KDoc | English |
| String resources `values-de/strings.xml` | German (v1 is DE-only) |
| Default strings `values/strings.xml` | English (Android fallback) |
| Commit messages, `docs/*.md` | English |
| Conversation with user | German (mirror their language) |

Format: `ktfmt` (auto-fix via `./gradlew ktfmtFormat`). Imports: explicit, no wildcards. KDoc only where intent isn't obvious. No file-level license headers. DataStore keys all in `data/prefs/Keys.kt`.

## Forbidden Patterns

```kotlin
// YOU MUST NEVER add INTERNET permission or network libraries (retrofit, okhttp, ktor, etc).
// Privacy posture lock-in. Breaking this changes Data Safety form and trust model.

// YOU MUST NEVER add AccessibilityService (BIND_ACCESSIBILITY_SERVICE).
// Play Store policy lock-in. See docs/PLAY_STORE_RISKS.md §3 for history.

// YOU MUST NEVER modify scripts/validate.sh, scripts/pre-commit-gate.sh, or any
// custom Lint rule file to make a failing test pass. That is a quality-gate breach.
// If validate.sh fails 3× on the same root cause, stop and ask the user. Loosening
// the gate to claim "Task done" is the worst-case silent regression.

// ❌ No @Ignore, @Disabled, or assumeTrue(false) annotations to skip tests.
//    Tests are either passing, failing-and-being-fixed, or deleted with justification.
//    Skipped tests accumulate to silent dead code.
// ❌ No java.util.Date / Calendar / SimpleDateFormat. Use java.time. See docs/DATE_HANDLING.md.
// ❌ No kapt. Use ksp.
// ❌ No android.* imports in domain/. Layering rule. Enforced by custom lint.
// ❌ No Material You / dynamic color. Brand palette is fixed (see docs/DESIGN.md §12).
// ❌ No analytics, crash-reporting, or telemetry SDKs.
// ❌ No multi-module refactoring. v1 is single-module.
// ❌ No Compose UI tests. Out of scope for v1 (see docs/ARCHITECTURE.md §11).
// ❌ No String concat in service tick paths. Per-tick allocation. See docs/PERFORMANCE_BUDGET.md §3.2.
// ❌ No "TODO: revisit in v2" comments without link to CONCEPT.md §9 roadmap.
// ❌ No DataStore key declarations outside data/prefs/Keys.kt. Single source of truth
//    prevents silent collisions. Custom lint enforces this.
```

## When You're Confused

1. Re-read the relevant `docs/` file. Answer is often in a section you haven't opened.
2. Search the codebase. Earlier decisions are encoded there.
3. Check `CONCEPT.md` §12 glossary for term definitions.
4. **Then ask user.** Phrase: *"I see X in docs/Y.md saying A, but the code needs B. Which is correct?"*

Do not silently pick an interpretation and run. Do not stop for trivial implementation details (file naming, indentation). Pick one and document in mini-plan.