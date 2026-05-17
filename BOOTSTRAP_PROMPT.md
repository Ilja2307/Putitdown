# BOOTSTRAP_PROMPT.md — Kick Off Claude Code

> Copy the prompt in §2 below. Run `claude --dangerously-skip-permissions` in your project folder. Paste. Hit enter.
>
> This is a one-time action. Claude Code runs autonomously through Tasks 0–13 from this single prompt. The `/next-task` slash-command (created during Task 0) is only used for resuming after interruptions, not as a regular per-task ritual.

---

## 1. Before You Paste

Confirm:

- You're in `~/projects/putitdown/` (or wherever you placed the project, **not** under `/mnt/c/`).
- You've run through `SETUP.md` §8 Pre-Flight Check.
- `.claude/settings.json` exists with `dangerouslySkipPermissions: true`.
- All 11 documentation `.md` files are present.
- **You started Claude Code with the flag**: `claude --dangerously-skip-permissions` (not just `claude`). Without it, autonomy is off and Claude Code asks permission on every file edit.

---

## 2. The Prompt

Copy everything between the lines below (including the markdown formatting; Claude Code reads it as instructions, not literal text):

---

```
You are Claude Code working on Putitdown, an Android digital-wellbeing app.

Your first action: read these files in order.
1. CLAUDE.md (workflow rules + Karpathy principles + reading guide)
2. CONCEPT.md (what we're building + voice + scope)
3. PROJECT_PLAN.md (full task roadmap, especially §"Task 0 — Project Bootstrap")
4. docs/ARCHITECTURE.md (full file — Task 0 implements most of it)
5. docs/PLAY_STORE_RISKS.md §2 and §13 (manifest decisions that lock in now)

After reading, write your Task 0 mini-plan per CLAUDE.md §4.1 (the explicit template). Include:
- Which other docs/ you anticipate needing during Task 0 (probably PERMISSIONS.md for the manifest)
- Your assumption about whether to attempt full custom Lint rules vs. fall back to scripts/perf-lint.sh (state which, and why)
- Stop conditions: when you would stop and ask me (per CLAUDE.md §2.1, only on genuine intent ambiguity)

Then implement Task 0 per the scope in PROJECT_PLAN.md. Use --dangerously-skip-permissions autonomy: file operations and tool runs are pre-approved.

After Task 0:
- Run scripts/validate.sh
- Commit per CLAUDE.md §4.4
- Write the task completion report per CLAUDE.md §4.5
- IMMEDIATELY proceed to Task 1 (no user gate)
- Continue through Task 2, 3, ... 13 autonomously
- Per CLAUDE.md §3: when you encounter "verify on real device" or similar in any doc/task, treat it as info-for-Task-14 and continue implementing; do not stop and ask

The ONLY stop conditions during Tasks 0-13:
1. validate.sh fails 3 times in a row on the same root cause → ask for help
2. A doc clearly contradicts another doc → ask which is correct
3. A genuine intent ambiguity surfaces (per CLAUDE.md §2.1) — implementation details don't qualify; pick one and move on

When Task 13 is complete: STOP and notify me. Task 14 (Final QA) requires me on a real device — that's the only manual phase.

Start now.
```

---

## 3. What to Expect

Claude Code will run continuously through Tasks 0–13. Total estimated effort: 20–30 working days. You can leave it running, check in periodically, and trust the validate.sh gate to catch problems.

For Task 0 alone (XL effort, possibly a full working day), Claude Code will:

1. Write a mini-plan in chat (your check: does the plan make sense?).
2. Create the Gradle setup, manifest, package structure, Hilt skeleton.
3. Write the 5 custom Lint rules **or** fall back to `scripts/perf-lint.sh` (per the plan above).
4. Create `.claude/commands/next-task.md`, `.claude/agents/android-security-reviewer.md`, and `.claude/skills/mascot-research/SKILL.md`.
5. Create `scripts/validate.sh` and `scripts/pre-commit-gate.sh`.
6. Run validate.sh to confirm green build.
7. Commit.
8. **Proceed automatically to Task 1.**

Subsequent tasks (1–13) each follow the same loop: read relevant docs/, mini-plan, implement, test, validate, commit, next.

Claude Code stops only when:
- Task 13 is complete → notifies you it's MVP-ready for Task 14 (Final QA on your device).
- validate.sh fails 3× on the same root cause → asks for help.
- A doc contradicts another doc → asks which is correct.
- A genuine intent ambiguity surfaces.

You're welcome to monitor in chat as it goes, push back on decisions you don't like (per §6 below), or let it run.

---

## 4. How You Know It Worked

After Task 0's completion report, run these in WSL to verify:

```bash
cd ~/projects/putitdown

# Build works
./gradlew assembleRelease
# → BUILD SUCCESSFUL

# Validation gate works
./scripts/validate.sh
# → exit 0, ✓ all green

# Initial files in place
ls app/build.gradle.kts gradle/libs.versions.toml \
   app/src/main/AndroidManifest.xml \
   app/src/main/kotlin/com/putitdown/app/PutitdownApplication.kt

# Custom Lint or perf-lint fallback
ls lint-checks/ 2>/dev/null || ls scripts/perf-lint.sh

# .claude infrastructure
ls .claude/commands/next-task.md \
   .claude/agents/android-security-reviewer.md \
   .claude/skills/mascot-research/SKILL.md

# Manifest contains zero networking permissions
grep -c "INTERNET\|ACCESS_NETWORK" app/src/main/AndroidManifest.xml
# → 0

# Manifest contains the FGS specialUse subtype
grep "PROPERTY_SPECIAL_USE_FGS_SUBTYPE" app/src/main/AndroidManifest.xml
# → one match

# Git has a Task 0 commit
git log --oneline | head -3
# → "task 00: project bootstrap" (or similar)
```

If any of these fail: report back to Claude Code with the failing command and its output.

---

## 5. After Task 13 Completes

Claude Code stops at the end of Task 13 with a completion report along the lines of:

> *"All implementation tasks (0–13) complete. MVP build is green, all unit tests pass, APK size ~X MB. Ready for Task 14 — Final QA on your real Android device. See `docs/MANUAL_QA_CHECKLIST.md` (created at start of Task 14) for the verification checklist."*

At this point, you:

1. Build a signed release APK locally (Claude Code can write the script if you ask).
2. Install on your real Android device.
3. Use the app for a few days.
4. Report bugs back to Claude Code in chat.
5. Claude Code fixes bugs as you report them. Each fix is a commit per CLAUDE.md §4.4.
6. When the manual checklist passes → MVP ships.

After Task 0 commit, you don't need to type `/next-task`. Claude Code proceeds on its own. The `/next-task` slash-command exists for resuming after pauses (network blip, you closed the terminal, etc.).

---

## 6. If Things Get Weird

- **Claude Code asks too many questions** → in chat, tell it: "Refer to CLAUDE.md §1 and §2.1 — only stop for intent ambiguity, not implementation details. Continue."
- **Claude Code does something the spec doesn't say to** → in chat: "Show me the doc reference for that decision. If no doc backs it, revert and pick the spec-compliant approach."
- **Build is broken after Claude Code's commit** → in chat: "validate.sh is failing with [paste output]. Per CLAUDE.md §4.3, fix and re-run."
- **You don't trust a Claude Code decision** → ask in chat for the reasoning. The mini-plan should have flagged the tradeoff.

The conversation with Claude Code is the project's nervous system. Don't be shy about pushing back, asking why, requesting alternatives. You're the human in the loop.