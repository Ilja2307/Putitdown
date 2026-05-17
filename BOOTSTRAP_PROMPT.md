# BOOTSTRAP_PROMPT.md — Kick Off Claude Code

> Copy the prompt in §2 below into the Claude Code panel in VS Code. Send. This is your single starting action.
>
> Claude Code is **not a background agent** — it works in turns. After bootstrap, you'll trigger continuation across many turns over the project's lifetime (typically 15-30 trigger points over ~25 days). The `/continue` slash-command makes resume trivial.

---

## 1. Before You Paste

Confirm:

- You're in `C:\projects\putitdown\` (or wherever you placed the project).
- You've run through `SETUP.md` §9 Pre-Flight Check.
- `.claude/settings.json` exists with correct schema (`model`, `env.JAVA_HOME`).
- `.claude/settings.local.json` exists with `permissions.defaultMode: "bypassPermissions"`.
- All 11 documentation `.md` files are present (6 root + 9 in `docs/`).
- VS Code's integrated terminal is set to Git Bash (per `SETUP.md` §8).
- You restarted Claude Code after setting `bypassPermissions` — verify by asking for any read operation; no Allow-prompt should appear.

---

## 2. The Prompt

Copy everything inside the code block. Markdown formatting is intentional — Claude Code reads it as instructions.

```
You are Claude Code working on Putitdown, an Android digital-wellbeing app.

Your first action: read these files in order.
1. CLAUDE.md (workflow rules + reading guide + forbidden patterns)
2. CONCEPT.md (what we're building + voice + scope)
3. PROJECT_PLAN.md preface + Task 0 (project bootstrap)
4. docs/ARCHITECTURE.md (full file — Task 0 implements most of it)
5. docs/PLAY_STORE_RISKS.md §2 and §13 (manifest decisions that lock in now)

After reading, write your Task 0 mini-plan to .claude/plans/task-00-plan.md per CLAUDE.md §Per-Task Workflow step 2. Include:
- Docs you anticipate needing during Task 0 (likely PERMISSIONS.md for manifest)
- Your assumption about full custom Lint rules vs. perf-lint.sh fallback (state which, why)
- Stop conditions: when you would stop and ask me (only on genuine intent ambiguity, per CLAUDE.md)

Then implement Task 0 per the scope in PROJECT_PLAN.md. You have file-operation autonomy via permissions.defaultMode: bypassPermissions.

After Task 0:
- Invoke android-security-reviewer subagent per Task 0 §Subagent Invocation
- Verify every Acceptance Criterion explicitly (mark each - [ ] as - [x] with file/function reference; pauschal claims like "all met" are not acceptance)
- Run scripts/validate.sh — must be green
- Update STATUS.md with "Last: Task 0, Next: Task 1, validate: green, notes: ..."
- Commit (everything: plan, implementation, STATUS.md, tests)
- Write 3-5 sentence completion summary in chat
- IMMEDIATELY proceed to Task 1 (no user gate)
- Continue through Tasks 2, 3, ... 13 — apply the same 9-step workflow per CLAUDE.md
- Per CLAUDE.md §Hard Boundaries: when you encounter "verify on real device" or similar, treat as info-for-Task-14 and continue implementing; do NOT stop

WORK AS MANY TASKS AS FIT IN THIS TURN. When the turn ends (output limit, context compaction, or natural stopping point), make sure STATUS.md is current and the last task is fully committed. I'll trigger continuation with /continue.

The ONLY stop conditions during Tasks 0-13:
1. scripts/validate.sh fails 3 times in a row on the same root cause → ask for help
2. A doc clearly contradicts another doc → ask which is correct
3. A genuine intent ambiguity surfaces (per CLAUDE.md) — implementation details don't qualify
4. A Subagent finding cannot be resolved by adjusting the implementation (e.g., a Forbidden Pattern that the task seems to require)

QUALITY > QUANTITY. A task is NOT done unless:
- All acceptance criteria are verified (each one, explicitly)
- validate.sh is green (without modification — see CLAUDE.md Forbidden Patterns)
- STATUS.md is updated
- Subagent (if invoked for this task) has clean findings

When Task 13 is complete: STOP and notify me. Task 14 (Final QA) requires me on a real device — that's the only manual phase.

Start now.
```

---

## 3. What to Expect

**Per Turn:** Claude Code typically completes **1-3 tasks** before the turn ends. The end is automatic (output token limit, context compaction, or natural pause for reflection) — not catastrophic, just a stopping point.

**Per Resume:** type `/continue` in chat. Claude Code reads `STATUS.md`, identifies the next task, writes the mini-plan, and continues. You don't need to repeat the bootstrap prompt.

**Per Project:** 14 tasks (0-13) over ~25 working days, with maybe 15-30 trigger points (one per resume). Task 14 is your manual real-device phase.

**For Task 0 alone (XL effort, possibly the longest task):** Claude Code will:

1. Read 5 docs.
2. Write `.claude/plans/task-00-plan.md` with the mini-plan.
3. Create the Gradle setup, manifest, package structure, Hilt skeleton.
4. Write 5 custom Lint rules **or** fall back to `scripts/perf-lint.sh` (per the plan).
5. Create `.claude/commands/continue.md`, `.claude/agents/android-security-reviewer.md`, `.claude/skills/mascot-research/SKILL.md`, `.claude/plans/TEMPLATE.md`.
6. Create `scripts/validate.sh` (including APK-size check) and `scripts/pre-commit-gate.sh`.
7. Initialize `STATUS.md`.
8. Invoke `android-security-reviewer` for the manifest/permissions audit.
9. Run validate.sh.
10. Commit.
11. Try to proceed to Task 1 in the same turn — if turn-budget allows, you'll see Task 1 plan written next. Otherwise turn ends here, you `/continue` later.

---

## 4. How You Know Task 0 Worked

After Claude Code's Task 0 completion summary, verify in Git Bash (VS Code terminal):

```bash
cd /c/projects/putitdown

# Plan was written as file
ls .claude/plans/task-00-plan.md

# Implementation files exist
ls app/build.gradle.kts gradle/libs.versions.toml \
   app/src/main/AndroidManifest.xml \
   app/src/main/kotlin/com/putitdown/app/PutitdownApplication.kt

# .claude infrastructure
ls .claude/commands/continue.md \
   .claude/agents/android-security-reviewer.md \
   .claude/skills/mascot-research/SKILL.md \
   .claude/plans/TEMPLATE.md

# Custom Lint or fallback exists
ls lint-checks/ 2>/dev/null || ls scripts/perf-lint.sh

# STATUS.md initialized
cat STATUS.md

# Manifest has zero networking permissions
grep -c "INTERNET\|ACCESS_NETWORK" app/src/main/AndroidManifest.xml
# → 0

# Manifest contains the FGS specialUse subtype
grep "PROPERTY_SPECIAL_USE_FGS_SUBTYPE" app/src/main/AndroidManifest.xml
# → one match

# validate.sh runs green
./scripts/validate.sh
# → exit 0

# Task 0 commit exists
git log --oneline | head -5
```

If any of these fail: report back to Claude Code with the failing command and its output. Claude Code troubleshoots in chat.

---

## 5. Resume Across Days (or Weeks)

Days later you come back to the project. Just open VS Code, open the project, open Claude Code panel, and type:

```
/continue
```

Claude Code reads `STATUS.md`, sees "Next: Task 7", reads relevant docs per `CLAUDE.md` §Reading Guide, writes `.claude/plans/task-07-plan.md`, starts implementation.

You don't need to remember where you were. STATUS.md is the source of truth.

If `/continue` slash-command doesn't work for some reason (the file got corrupted, etc.), the manual equivalent works just as well — paste this in chat:

```
Read STATUS.md, identify the next incomplete task, follow CLAUDE.md §Per-Task Workflow. Start with step 1 (read relevant docs) and step 2 (write mini-plan to .claude/plans/task-NN-plan.md).
```

---

## 6. After Task 13 Completes

Claude Code stops at the end of Task 13 with a completion report along the lines of:

> *"All implementation tasks (0–13) complete. MVP build is green, all unit tests pass, APK size ~X MB (under 8 MB budget). Final android-security-reviewer audit clean. Ready for Task 14 — Final QA on your real Android device. See `docs/MANUAL_QA_CHECKLIST.md` (created at start of Task 14) for the verification checklist."*

At this point, you:

1. Build a signed release APK locally (Claude Code can write the signing script if you ask).
2. Install on your real Android device.
3. Use the app for a few days.
4. Report bugs back to Claude Code in chat.
5. Each fix is a commit per `CLAUDE.md` §Per-Task Workflow.
6. When the manual checklist passes → MVP ships.

---

## 7. If Things Get Weird

- **Claude Code asks too many questions** → in chat: "Refer to CLAUDE.md §Operating Mode — only stop for intent ambiguity, not implementation details. Continue."
- **Claude Code claims a task done but acceptance isn't verified** → in chat: "Show me each acceptance criterion from PROJECT_PLAN.md Task NN with the specific file/function that satisfies it." (This is THE check — generic claims are not acceptance.)
- **Build broken after Claude Code's commit** → in chat: "validate.sh is failing with [paste output]. Per CLAUDE.md, fix and re-run. Do NOT modify validate.sh itself."
- **Claude Code modified validate.sh, .ruleset, or a Lint rule to make tests pass** → in chat: "Revert that change. Per CLAUDE.md YOU MUST NEVER modify quality gates to claim Task done. Fix the underlying issue."
- **Subagent flagged something** → review the finding. If genuine, ask Claude Code to fix and re-invoke subagent. If false positive, document why in the plan file.
- **You don't trust a Claude Code decision** → ask for the reasoning. The plan file should have the tradeoff written down. If not, that's also a process issue worth flagging.

The conversation with Claude Code is the project's nervous system. Push back. Ask why. Request alternatives. You're the human in the loop.