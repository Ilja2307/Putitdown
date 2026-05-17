# Putitdown — Concept Document (v4)

> Vision, core loop, features at the product level.
> Detailed technical and edge-case specs live in `docs/` (referenced from each section).
> No code in here. No task plan.
>
> Last updated: 2026-05-16
> Status: Pre-implementation, locked for v1 build
> Supersedes: CONCEPT.md v1, v2, v3

---

## 1. Vision

**Putitdown rewards you for staying under your daily doomscroll limit, and reminds you with humor when you open the apps that suck your time.**

Positioning between two existing extremes:

- *Apple Screen Time / Digital Wellbeing*: informative but ignorable.
- *Opal / one sec / Brick*: strict to the point of frustration; users uninstall.

Putitdown is the friendly middle: light friction at the moment of slip, real reward for discipline over time. Touch-grass-meets-Duolingo voice.

---

## 2. Core Function (the ONE thing)

> *"Reward me for staying under my doomscroll limit. Interrupt me gently when I slip. Keep it fun."*

If a proposed feature doesn't serve this sentence, it's out of MVP.

---

## 3. Core Loop (the 30-second cycle)

1. User reaches for the phone, opens Instagram (a tracked app).
2. **Full-screen overlay** appears: chosen mascot + random main-quote + breathing animation. No dismiss button yet.
3. After 5 seconds, a humorous dismiss button appears with randomized short text ("Geh weg!", "Noch hier?", "Touch grass").
4. User taps. Overlay closes. User stays inside the target app — but consciously.
5. The persistent status-bar notification updates: *"Heute: 1h 12m von 1h 30m. Streak: 4 🔥 · Best: 12 🏆"*.
6. At 50% / 80% / 100% of the daily limit, a vibration fires and the mascot's tone escalates (worried → passive-aggressive → sad/pathetic).
7. At local 00:01, the midnight job evaluates yesterday: if sum of tracked apps ≤ limit → streak +1, mascot happy. If over → streak resets, mascot becomes *huffy* for 24h. User can spend one weekly forgive to undo the break.

The **retention hook** is the streak combined with the personal best.

For implementation specifics of the overlay, see `docs/OVERLAY_AND_RELIABILITY.md`.

---

## 4. Target User

Self-aware adults (20s–40s) who:

- Know they doomscroll too much.
- Have tried Apple Screen Time / Digital Wellbeing and ignored them.
- Tried hard blockers (Opal, Brick) and uninstalled after friction frustration.
- Respond to humor and lightweight gamification.
- Want a sarcastic friend, not a warden.

Primary acquisition assumption: word of mouth + meme-shareable screenshots. The mascot's personality and the quotes are the shareable surface.

---

## 5. Feature Summary

### 5.1 Reminder Overlay

Triggered when user opens any tracked app. Full-screen overlay with mascot, breathing animation, randomly-selected main quote. After 5 seconds, humorous dismiss button appears with random short text. User taps to close.

**Frequency** (user-selectable in Settings):

| Mode | Cooldown per app |
|------|------------------|
| Sanft | 1× per app per day |
| **Standard** (default) | 1× per 2 hours per app |
| Direkt | 1× per 30 minutes per app |

**Day-0 Tutorial**: the very first reminder after onboarding shows a 3-bubble mascot introduction before the standard flow. Subsequent reminders skip the tutorial.

Detection latency: ~750 ms average (UsageStatsManager polling, intentional tradeoff against AccessibilityService).

→ Full overlay specification in `docs/OVERLAY_AND_RELIABILITY.md`.

### 5.2 Persistent Screen-Time Notification

Always-visible status-bar notification showing today's total, daily limit, current streak, and personal best.

- Channel `screen_time_status`, IMPORTANCE_LOW, non-dismissible.
- Updates adaptively (60s on screen-on, 5min on screen-off, instant on screen-on broadcast).
- Silent by default. Vibration only at milestones.

Lockscreen visibility hint shown once after Notifications permission is granted, with deep-link to system settings (since some Android configurations hide notification content on lockscreen).

### 5.3 Milestone Vibration Triggers

| Threshold | Vibration | Mascot |
|-----------|-----------|--------|
| 50% | short double pulse | worried |
| 80% | medium triple pulse | passive_aggressive |
| 100% | long single pulse | sad (2/3) or pathetic (1/3), deterministic per day |
| >100% | silent | unchanged |

Each milestone fires at most once per day. Tone of milestone quotes escalates (sanft → ernst → dramatisch).

### 5.4 Streak Mechanic

**Definition**: Consecutive midnight-to-midnight days where `sum(tracked_apps_today_minutes) ≤ daily_limit_minutes`.

**Personal Best Streak**: Persists forever, never breaks. Displayed alongside current streak.

**Weekly Forgive**: User can undo one streak break per rolling 7-day window. Forgive button appears in Notification action AND on Main Screen when available.

**Edge cases** (timezone travel, limit-change-during-day, missed midnight job, time manipulation): all specified in detail.

→ Full streak spec in `docs/STREAK_AND_FORGIVE.md`.

### 5.5 Quote Engine

Two pools, both stored as in-code Kotlin constants (not Room), making app-update releases of new quotes trivial:

- **Pool A — Main Quotes** (20 for v1.0): long-form (≤12 words), shown during breathe phase
- **Pool B — Dismiss Buttons** (10 for v1.0): short (≤4 words), shown on dismiss button

Tag system simplified for v1 small pool: only `app_open`, `milestone_50/80/100`, `streak_first_day`, `streak_break`.

**Distribution strategy**: continuous biweekly releases (v1.0.1, v1.0.2, etc.) add 10 quotes each — humor stays fresh without backend.

→ Full quote spec in `docs/QUOTES_AND_MASCOT.md`.

### 5.6 Mascot

**One mascot character in v1**, with 6 SVG state variants:

| State | Trigger |
|-------|---------|
| `happy` | <50% of limit, no recent break |
| `worried` | 50–80% |
| `passive_aggressive` | 80–100% |
| `sad` / `pathetic` | >100% (2/3 sad, 1/3 pathetic, picked once per day) |
| `huffy` | 24h after streak break, overrides all others |

Settings shows a Mascot section with the default character + 2-3 greyed-out placeholders (*"Mehr in Kürze"*), signaling v1.2 expansion.

Mascot asset selection and naming done in implementation via the `mascot-research` Claude Code skill.

→ Full mascot spec in `docs/QUOTES_AND_MASCOT.md`.

### 5.7 Onboarding Flow (6 steps)

1. **Welcome** — *"Weniger Handy. Mehr Leben."*
2. **Pick tracked apps** — multi-select with smart defaults (Insta, TikTok, YouTube, X, Reddit, Snapchat, Facebook)
3. **Usage Access permission** — *"Wir zeigen dir gleich, wie viel du wirklich scrollst."*
4. **Set daily limit** — slider 30 min – 4 h, with weekly-average anchor (varies by user's actual usage; see `docs/PERMISSIONS.md` for branching)
5. **Remaining permissions** — Display Over Apps, Battery Optimization (optional), Notifications. Bundled with explanations. Lockscreen-visibility hint shown at end.
6. **Done + Day-0 Magic** — *"Halt. Schließ jetzt diese App. Geh raus. Wir sehen uns gleich wieder."*

State persisted: user can resume mid-flow after interruption.

→ Full onboarding spec in `docs/PERMISSIONS.md`.

### 5.8 Settings Screen

Compact, 3 sections + About:

```
TRACKING
  Daily limit           90 min
  Tracked apps          7 apps (max 10 in v1)

REMINDER
  Frequency             Standard (with explanatory subtext)

PERSONALIZATION
  Mascot                Default + "Mehr in Kürze" rows

ABOUT
  Version, Privacy, Lockscreen setup, Feedback, Credits
```

No quote editor, no history view, no charts beyond the 7-day bar on Main Screen.

---

## 6. Screen Surface

Four screens, well under the 5–7 framework budget:

| # | Screen | Notes |
|---|--------|-------|
| 1 | Onboarding flow | 6 sub-steps, resumable |
| 2 | Main Screen | Streak + best, today vs limit, weekly bar, mascot, conditional forgive button |
| 3 | Tracked Apps picker | Reachable from onboarding step 2 and Settings |
| 4 | Settings | Single scrollable screen |

---

## 7. Voice & Tone

**Touch-grass-meets-Duolingo.** Chaotic, slightly self-deprecating, never preachy, never shaming.

- App language is German for v1; English memes/phrases (*"Forgive me?"*, *"Touch grass"*, *"Bro"*) are kept where they're funky and culturally readable.
- Onboarding anchor text varies by user's actual usage (different tone for <30min/day vs >4h/day).
- Empty states reframe positively: *"Day 1 in progress 💫 Love at first sight"*, *"Every break-up has a new start. Today is yours."*

Microcopy reference and full tone palette: see §10 below.

---

## 8. Privacy Posture (non-negotiable)

- **Strictly local.** Zero network code in MVP.
- No `INTERNET` or `ACCESS_NETWORK_STATE` permission in manifest.
- No analytics, crash reporting, backend, WebView.
- App uninstall = data gone (streak, settings, personal best).
- `mailto:` feedback link is a system Intent, not a network call.
- `android:allowBackup="false"` to prevent Auto-Backup to Google servers.
- Enforced by automated code review during implementation.

---

## 9. Out of Scope for v1

To keep the surface minimal and shippable:

❌ Hard blocking · ❌ Per-app limits · ❌ Animated mascot · ❌ Home-screen widget · ❌ Configurable breathe duration · ❌ User-editable quotes · ❌ Multiple mascots · ❌ Apple Watch / Wear OS · ❌ iOS · ❌ Cloud sync / accounts · ❌ Social sharing · ❌ History beyond 7 days · ❌ Achievements / badges · ❌ Monetization (no IAP, no donate) · ❌ English UI · ❌ Analytics · ❌ Tonality mix · ❌ Compose UI tests · ❌ Service integration tests

If implementation hits a hard problem with a future feature, **park it**. Do not retrofit.

---

## 10. Tone & Microcopy Reference

| Surface | Sample |
|---------|--------|
| Onboarding step 1 hook | *"Weniger Handy. Mehr Leben."* |
| Onboarding step 3 prep | *"Wir zeigen dir gleich, wie viel du wirklich scrollst."* |
| Onboarding step 4 anchor (mid usage) | *"Du scrollst etwa Xh pro Tag. Setz ein Ziel:"* |
| Onboarding step 4 anchor (heavy >4h) | *"Xh pro Tag. Wir reden nicht drüber. Setz ein erreichbares Ziel:"* |
| Onboarding step 4 anchor (low <30min) | *"Du scrollst kaum. Aber willkommen. Setz dein Ziel:"* |
| Onboarding step 6 magic | *"Halt. Schließ jetzt diese App. Geh raus. Wir sehen uns gleich wieder."* |
| Streak Day 1 | *"Day 1 in progress 💫 Love at first sight."* |
| Streak after break | *"Every break-up has a new start. Today is yours."* |
| Streak active state | *"Streak: 7 🔥 · Du bist eine Maschine."* |
| Forgive button | *"Forgive me?"* |
| Forgive response | *"Eine Sünde vergeben. Mehr nicht."* |
| 50% milestone | *"Halbzeit. Atme."* (sanft) |
| 80% milestone | *"Streak in Gefahr. Du schaffst das nicht durch Reels."* (ernst) |
| 100% milestone | *"Streak gone. Tomorrow is a new chance to fail again. Or not."* (dramatisch) |
| Dismiss button text | *"Geh weg!"* / *"Touch grass jetzt"* / *"Okay ich geh"* / *"5 mehr Minuten"* |
| Battery banner | *"Android killt mich. Hilf mir auf die Whitelist?"* |
| Day-0 tutorial bubbles | *"Hi, ich bin [Name]."* / *"Ich nerve dich nicht ständig, versprochen."* / *"Aber jetzt: probier's, mach das Handy weg."* |
| Mascot picker stub | *"Mehr in Kürze"* |
| Time-manipulation banner | *"Du hast die Uhr verstellt. Wir schauen weg, aber Streaks pausieren bis morgen."* |
| Re-engagement after dormancy | *"Wir haben dich eine Weile nicht gesehen. Putitdown war im Standby."* |

Final curation of the 20 main quotes happens in the implementation task. Tone-escalation by milestone tag is a curation rule.

---

## 11. Glossary

| Term | Meaning |
|------|---------|
| Doomscroll app | An app the user marked as tracked. |
| Tracked apps | The set of doomscroll apps (max 10 in v1). |
| Daily limit | Global sum-limit (minutes) across all tracked apps. |
| Streak | Consecutive days the user kept the daily sum ≤ limit. |
| Personal best streak | Highest streak ever reached; persists across breaks. |
| Weekly forgive | Once-per-rolling-7-days ability to undo a streak break. |
| Reminder / Overlay | Full-screen overlay shown on tracked-app open. |
| Reminder frequency | User-chosen policy (Sanft / Standard / Direkt). |
| Breathe phase | Fixed 5s no-dismiss window at start of reminder. |
| Dismiss button | Humorous closing button after breathe phase. |
| Milestone | 50%, 80%, or 100% threshold of the daily limit. |
| Persistent notification | Always-visible status-bar notification. |
| Mascot | Character that visualizes the user's current state. |
| Huffy | Mascot's 24h post-streak-break state. |
| Main Quote (Pool A) | Long quote shown during breathe phase. |
| Dismiss Quote (Pool B) | Short button-text shown at dismiss. |
| Heartbeat | Periodic tick the service writes; used for service-kill detection. |
| Day-0 tutorial | One-time mascot intro on the first reminder. |
| Adaptive tick | Service update interval varying with screen state. |

---

## 12. Reference: Detailed Specifications

This concept is intentionally lean. All technical detail lives in dedicated documents in the `docs/` directory:

| Document | Covers |
|----------|--------|
| `docs/ARCHITECTURE.md` | Tech stack, dependency choices, data model (Room + DataStore), DI structure, test strategy |
| `docs/DATE_HANDLING.md` | ISO-8601, java.time usage, DST policy, timezone transitions, ISO week math |
| `docs/PERMISSIONS.md` | All Android permissions, granular onboarding flow, denial handling, anchor-value branching |
| `docs/OVERLAY_AND_RELIABILITY.md` | WindowManager+Compose specifics, lockscreen behavior, memory leaks, service recovery, OEM quirks |
| `docs/QUOTES_AND_MASCOT.md` | Quote engine algorithm, tag system, distribution strategy, mascot state machine, asset strategy, mascot-research skill |
| `docs/STREAK_AND_FORGIVE.md` | Streak edge cases, missed midnight job, forgive mechanic, anti-cheat, atomic break |
| `docs/ACCESSIBILITY.md` | TalkBack, font scaling, color contrast, motion reduction |
| `docs/PERFORMANCE_BUDGET.md` | Battery impact, memory targets, FPS targets, performance-class detection |
| `docs/PLAY_STORE_RISKS.md` | FGS specialUse justification, AccessibilityService deliberate exclusion, battery optimization permission, QUERY_ALL_PACKAGES |

Claude Code reads only the documents relevant to the current task. See `CLAUDE.md` for the per-task reading guide.

---

## 13. Future Considerations

- **v1.0.x — Quote releases** (~biweekly): +10 main quotes per minor release.
- **v1.1 — English UI**: translate strings, seed EN quote pool, language switch in Settings. Separate plan after v1 ships.
- **v1.2 — Home-screen widget** (Glance) + 2 additional mascot characters.
- **v1.3 — Mailto-based feedback** evolves into in-app form (still no backend).
- **v2.0 — Premium tier**: unlimited tracked apps, per-app limits, longer history, custom mascot uploads, configurable breathe duration. Free tier capped at 3 tracked apps.
- **v2.1 — iOS native app**, same design language.
- **v3.0 — Optional opt-in encrypted cloud sync** (no required account).

Future plans should not leak into v1 architecture, except: the data schema is designed so adding `is_premium`, per-app limits, language alternates, and mascot variations requires migrations only, not redesign.

---

## 14. Success Criteria for v1 MVP

The MVP is **shippable** when verified on a fresh install on a Pixel-class Android device running API 26+.

> These criteria are verified **once**, in Task 14 (Final QA), by the user on their personal Android device.
>
> They are not per-task gates. During implementation tasks, Claude Code's only gate is `validate.sh` (build, unit tests, lint, formatting). Manual verification on a real device happens once at the end of the project, when the implementation is complete.
>
> Detailed criteria with verification procedures live in `docs/MANUAL_QA_CHECKLIST.md`, which is itself created during Task 14.

Summary acceptance:

- Onboarding (6 steps) completes; resumable on interruption.
- Tracked-app open triggers overlay within 2 sec; first-ever overlay shows Day-0 tutorial.
- Persistent notification appears within 5 sec of onboarding completion; updates adaptively.
- Milestones fire correct vibration + quote + mascot state at 50/80/100%; silent >100%; once per day.
- Midnight job runs; missed runs recovered via UsageStatsManager backfill.
- Limit increase mid-day breaks streak atomically; no recovery via slider reduction.
- Personal best persists; weekly forgive restores broken streak (max 1 per rolling 7-day window).
- Mascot state correctly reflects limit-percentage and post-break window.
- All UI in German; respects dark mode.
- Settings persist; sliders propagate instantly.
- Zero networking permissions in manifest.
- Service runs 4h on Pixel uninterrupted; 8h on Xiaomi/Samsung with whitelist.
- Unit tests pass on listed modules; ~60-70% line coverage.
- Compose-overlay-spike (Task 1) outcome documented; chosen path consistent.
- Accessibility checks pass (TalkBack labels, font scaling, contrast).

Full criteria list with measurable verification methods: `docs/ARCHITECTURE.md` §Test Strategy.