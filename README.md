# Putitdown

A digital wellbeing app for Android. The mascot guilt-trips you when you doomscroll past your daily limit.

Touch-grass-meets-Duolingo voice. Local-only — no servers, no accounts, no tracking.

**Status:** v1 MVP. Documentation complete, ready to bootstrap. See `SETUP.md` → `BOOTSTRAP_PROMPT.md` to start.

---

## Repository Layout

```
/
├── README.md              ← you are here
├── SETUP.md               ← read this next: install dependencies + configure
├── BOOTSTRAP_PROMPT.md    ← copy/paste prompt that kicks off Claude Code
│
├── CLAUDE.md              ← meta-doc: how Claude Code works on this project
├── CONCEPT.md             ← vision, features, scope, voice
├── PROJECT_PLAN.md        ← task roadmap, 15 tasks from bootstrap to ship
│
└── docs/                  ← detailed specs
    ├── ARCHITECTURE.md         tech stack, package structure, DI, persistence
    ├── DESIGN.md               visual design system: colors, typography, shape, animation
    ├── DATE_HANDLING.md        date math, DST, rolling windows
    ├── PERMISSIONS.md          all permissions, onboarding flow detail
    ├── OVERLAY_AND_RELIABILITY.md  service architecture, overlay pattern, recovery
    ├── QUOTES_AND_MASCOT.md    quote engine, mascot states, asset selection skill
    ├── STREAK_AND_FORGIVE.md   streak math, midnight job, forgive mechanic
    ├── PERFORMANCE_BUDGET.md   design constraints (battery, memory, cold-start)
    ├── ACCESSIBILITY.md        mainstream UX hygiene
    └── PLAY_STORE_RISKS.md     build-time decisions for future Play Store submission
```

After Task 0 (bootstrap) runs, the layout extends with `app/` (Android module), `gradle/`, `.claude/`, `scripts/`, and `lint-checks/`. See `docs/ARCHITECTURE.md` §3 for the full code structure.

---

## How to Find Things

**"How do I start building?"** → `SETUP.md`, then `BOOTSTRAP_PROMPT.md`.

**"What is the app supposed to do?"** → `CONCEPT.md`.

**"How does feature X work?"** → `docs/` — file name maps to the feature area.

**"What is Claude Code currently doing? / Where did we leave off?"** → `STATUS.md` at project root (created during Task 0). Single source of truth for resume state.

**"How does Claude Code know how to work on this project?"** → `CLAUDE.md`.

**"Why was decision Y made this way?"** → check the relevant `docs/` file. Most decisions are documented inline with their rationale.

**"How do I resume Claude Code after a break?"** → in chat, type `/continue` (or paste "Read STATUS.md, continue with next task"). See `BOOTSTRAP_PROMPT.md` §5.

---

## Tech Stack

Android-native, Kotlin + Compose + Material 3. Single-module app. Min SDK 26, target SDK 35. No network code, no analytics, no third-party SDKs beyond standard AndroidX.

Full details in `docs/ARCHITECTURE.md` §1.

---

## License

Not yet licensed. v1 is a personal project. License decision deferred to v2.0 (when monetization or open-sourcing becomes relevant).

---

## Roadmap

- **v1** — local app, free, sideloaded. Touch-grass mascot + streak gamification + reminder overlay.
- **v1.0.x** — bi-weekly quote releases (+10 quotes per release).
- **v1.1** — English UI, additional mascots.
- **v2.0** — Premium tier, possibly cloud sync, possibly Play Store launch (decision pending v1 stability).

Detailed v2.0 considerations in `CONCEPT.md` §9. Out-of-scope items for v1 listed in `CONCEPT.md` §8.