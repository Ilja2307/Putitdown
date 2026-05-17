# Play Store Risks — Build-Time Decisions

> v1 is sideloaded (no Play Store at launch). But v1.x or v2.0 is **definitely** going to Play Store. Decisions that affect submission must be right *now*, not retrofitted later.
>
> This document covers what must be set up correctly in v1 to keep Play Store submission a one-day task, not a one-month refactor.
>
> Referenced by: `docs/PERMISSIONS.md` §8 (QUERY_ALL_PACKAGES justification text), `docs/OVERLAY_AND_RELIABILITY.md` §3.1, §4.1, §6 (service decisions that touch policy).

---

## 1. What Can Be Changed Later vs Must Be Right Now

| Decision | Decided now? | Why |
|----------|--------------|-----|
| FGS type and subtype string | **NOW** | Re-review on type change; subtype reviewed at upload |
| AccessibilityService usage | **NOW** | Adding later triggers full policy review |
| INTERNET permission | **NOW** | Adding later flips Data Safety form |
| Backend / network calls | **NOW** | Same as above |
| Analytics SDK | **NOW** | Data Safety form |
| Crash-reporting SDK | **NOW** | Data Safety form |
| `QUERY_ALL_PACKAGES` permission | **NOW** | Requires justification text at submission |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | **NOW** | Policy-sensitive; alternative is in-app instructions |
| `SCHEDULE_EXACT_ALARM` vs `USE_EXACT_ALARM` | **NOW** | Different review treatment |
| Min SDK / target SDK | **NOW** | targetSdk locked by Play Store policy each year |
| App icon, app name, package ID | **NOW** | Cannot rename a package post-launch without losing data |
| Store listing texts, screenshots | LATER | Free to rewrite at upload time |
| Pricing, in-app products | LATER | v1 is free anyway |
| Target audience / age rating | LATER | Computed via questionnaire at upload |
| Privacy policy URL | LATER | But policy *content* is determined by §3 below |

The "**NOW**" rows are baked into the code. The "LATER" rows are text and configuration in the Play Console at upload time.

---

## 2. Foreground Service `specialUse` — The Highest-Risk Decision

### 2.1 Why specialUse

Android 14 introduced mandatory `foregroundServiceType` declarations. Pre-defined types (camera, location, mediaPlayback, etc.) don't fit our use case: we monitor foreground apps to draw an overlay. The catch-all is `specialUse`, which **requires Google's reviewer to read our justification string and decide it's acceptable**.

If Google rejects the subtype string, the app cannot run its service on Android 14+. There is no automatic fallback.

### 2.2 The subtype string we use

```xml
<service
    android:name=".service.PutitdownService"
    android:foregroundServiceType="specialUse"
    android:exported="false">
    <property
        android:name="android.app.PROPERTY_SPECIAL_USE_FGS_SUBTYPE"
        android:value="Real-time screen time tracking and user-initiated digital wellbeing reminders that require continuous monitoring of foreground app changes via UsageStatsManager." />
</service>
```

This string is designed to pass review on these explicit grounds:

1. **"Real-time"** — justifies the need for a persistent service, not a periodic worker.
2. **"User-initiated"** — emphasizes the service runs because the user opted in.
3. **"Digital wellbeing"** — names a Google-blessed category (Google itself ships Digital Wellbeing).
4. **"UsageStatsManager"** — names a legitimate API that the user explicitly granted access to.
5. **No mention of "blocking", "preventing", "force"** — would trigger different policy review.

### 2.3 If Google rejects the subtype

If post-submission Google asks for changes:

- **Don't** switch to `dataSync` (implies network sync, which we don't do — false claim).
- **Don't** switch to `mediaPlayback` (we don't play media).
- **Do** revise the subtype string. Possible alternative phrasings (in escalating directness):
  - *"Continuous user-foreground-app monitoring required for the user's self-set digital wellbeing reminders and screen time tracking. No data leaves device."*
  - *"User-installed digital wellbeing tool that observes the user's own app usage via UsageStatsManager (user-granted permission) to display screen time and trigger user-configured reminders."*

These say the same thing in different wordings, designed to address different review concerns (privacy fear vs. category fit fear).

### 2.4 Detection of rejection

We don't know about rejection until upload. Mitigation:

- Test on Android 14+ emulator during development to confirm service starts.
- Submit to Internal Testing track first (faster reviewer turnaround) before Production.
- Keep the subtype string in a single constant (`fgs_subtype` string resource) so it's one change to update if needed.

---

## 3. AccessibilityService — Deliberately Excluded

### 3.1 The temptation

`AccessibilityService` would detect foreground app changes **instantly** (zero polling latency). Our overlay would feel snappier (0ms vs ~750ms average).

### 3.2 Why we don't

Google heavily reviews apps that use AccessibilityService. Their stated policy (as of late 2024): AccessibilityService is for accessibility users (vision/motor disabilities). Using it for non-accessibility purposes is grounds for removal, even retroactively.

A 2020 Google enforcement wave removed many digital-wellbeing and app-blocker apps that used AccessibilityService for foreground-app detection. Cold Turkey Blocker, Stay Focused, and others either pivoted to UsageStats or got removed.

### 3.3 The tradeoff we accept

~750ms latency between app open and overlay show. Acceptable for "friendly reminder" use case. Would not be acceptable for "hard blocker" use case (which we explicitly don't ship — see `CONCEPT.md` §8).

### 3.4 Forbidden in manifest

```xml
<!-- ❌ Never. Removing AccessibilityService usage later requires architectural change. -->
<!-- <service android:name=".PutitdownAccessibilityService" 
              android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE" /> -->
<!-- <uses-permission android:name="android.permission.BIND_ACCESSIBILITY_SERVICE" /> -->
```

If a future task tries to add this for "faster detection", reject it. The latency tradeoff was deliberate.

---

## 4. `QUERY_ALL_PACKAGES` — Justification Required at Upload

### 4.1 Why we need it

Onboarding Step 2 (`docs/PERMISSIONS.md` §3.3) lets the user pick which apps to track from their installed apps. `QUERY_ALL_PACKAGES` is required to list them.

### 4.2 Justification text for Play Console submission

Pre-prepared, ready to paste. Stored in `docs/PLAY_STORE_SUBMISSION_TEXTS.md` (created during Task 14 alongside MANUAL_QA_CHECKLIST.md):

> Putitdown displays the user's installed launchable applications in a single picker during onboarding (Step 2: "Pick tracked apps"). The user manually selects which apps trigger digital-wellbeing reminders. The app does not transmit installed-app lists off-device — it has no INTERNET permission. Querying all packages is necessary because the user's list of doomscroll-relevant apps is not predictable in advance and varies per user.

### 4.3 Fallback if Google rejects

If Google rejects the justification, alternative: use `<queries>` block in manifest with a hardcoded list of suggested apps (Instagram, TikTok, etc. — the SUGGESTED_DOOMSCROLL_APPS list from `docs/PERMISSIONS.md` §4).

User loses ability to track non-listed apps. UX degradation, but unblocks submission.

This fallback **is not pre-built in v1**. The build-time decision is: keep `QUERY_ALL_PACKAGES`. If rejected, a fallback PR adds `<queries>` and removes `QUERY_ALL_PACKAGES`. Estimated ~2 hours of work; not blocking submission.

---

## 5. `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` — Policy-Sensitive

### 5.1 The problem

We need our foreground service to survive OEM battery killers (Xiaomi, Samsung, etc.). The cleanest solution is asking the user for `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` to whitelist us.

Google's policy: this permission is restricted. Apps must demonstrate that they "cannot perform their core function without the exemption". Digital-wellbeing falls into the gray zone — Google might or might not accept the justification.

### 5.2 v1 strategy: request, but degrade gracefully

We request the permission in onboarding (`docs/PERMISSIONS.md` §3.6.2) but:

- It's **skippable**. User can deny and continue.
- If denied, an in-app banner appears later if service kills are detected.
- The app degrades to "best effort" but does not crash.

### 5.3 If Google rejects the permission request itself

If Play Console rejects the use of `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`:

- Remove the permission from manifest.
- Replace the "Erlauben" button in onboarding Step 5 with "Anleitung" button.
- "Anleitung" button → in-app instructional screen with screenshots: *"Open Settings → Apps → Putitdown → Battery → set to 'Unrestricted'."*
- No system API call. User does the navigation manually.

This fallback is more friction but Play-Store-safe. Implementation cost: ~3 hours. Not built in v1, planned as a contingency.

---

## 6. `USE_EXACT_ALARM` vs `SCHEDULE_EXACT_ALARM`

### 6.1 The decision

We use `USE_EXACT_ALARM` for the midnight streak job.

Differences (from Android docs):

| Permission | Granted by | Reviewed by Google? |
|------------|-----------|---------------------|
| `USE_EXACT_ALARM` | Install-time (auto) | Yes — restricted to alarm-clock-like apps |
| `SCHEDULE_EXACT_ALARM` | User dialog | No special review |

`USE_EXACT_ALARM` avoids a user dialog (Android 14+ otherwise prompts). The tradeoff: Google reviews our use case at upload. "Recurring at midnight for streak calculation" is alarm-clock-like (matches the use cases Google allows: alarm clock, calendar reminder), so we expect approval.

### 6.2 If Google rejects USE_EXACT_ALARM

Fallback: switch to `SCHEDULE_EXACT_ALARM`. Costs an extra permission dialog during onboarding (we add it to Step 5). Otherwise functionally identical.

Implementation cost: ~1 hour (one permission line in manifest, one dialog step in onboarding). Not built in v1.

---

## 7. Data Safety Form — Pre-Filled

The Play Console requires a Data Safety form for every app. Pre-filled answers for Putitdown v1 (review at upload):

| Question | Answer |
|----------|--------|
| Does your app collect data? | **No** |
| Does your app share data? | **No** |
| Are app activities logged outside the device? | **No** |
| Does your app require user authentication? | **No** |
| Where is data processed? | **On device only** |
| Does the app encrypt data in transit? | **N/A — no transmission** |
| Can users request data deletion? | **N/A — no data leaves device. Uninstall = data deletion.** |

**If v2.0 introduces analytics or cloud sync**, the entire form must be re-completed. v1's "No" answers are only true because of the privacy posture in `CONCEPT.md` §8. Breaking that posture later requires a new submission with updated Data Safety, not a silent in-app update.

---

## 8. Target SDK Policy

Google's policy (as of late 2024): new app submissions must target SDK 34+ (Android 14). Existing apps must update to targetSdk N-1 within 1 year of API N release.

Putitdown's current target: SDK 35 (Android 15). Forward-looking, no immediate concern.

We will need to bump targetSdk again ~Q3 2026 (when SDK 36 is released and Play Store starts requiring it for new submissions). Track via subscribing to the Android Developer changelog.

---

## 9. Permissions Summary for Play Console

These are the permissions Google sees when our manifest is parsed at upload. Each must have either a justification field filled in Play Console, or be sufficiently common to not need one.

| Permission | Play Console treatment |
|------------|------------------------|
| `PACKAGE_USAGE_STATS` | "Sensitive" — auto-flagged. Standard for digital-wellbeing apps. Justification field: "Display screen time analytics and trigger user-configured reminders". |
| `SYSTEM_ALERT_WINDOW` | "Sensitive" — auto-flagged. Justification: "Display gentle full-screen reminders over user-selected doomscroll apps." |
| `POST_NOTIFICATIONS` | Standard runtime permission, no justification. |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE` | Standard for foreground services. Subtype string §2.2 is the review surface. |
| `USE_EXACT_ALARM` | Restricted. Justification: "Recurring midnight job for daily streak calculation, alarm-clock-like cadence." |
| `VIBRATE`, `RECEIVE_BOOT_COMPLETED` | Standard, no special review. |
| `QUERY_ALL_PACKAGES` | Restricted. Justification §4.2 above. |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Restricted. Optional in our app; if rejected, fallback in §5.3. |

---

## 10. Submission Timeline Estimate

When v1 is implementation-complete and Manual QA in Task 14 passes:

| Step | Time | Owner |
|------|------|-------|
| Final manual QA on personal device | 1 day | User |
| Create signed release APK with proper keystore | 2 hours | User (Claude Code generates the script) |
| Play Console account setup ($25 one-time fee) | 1 hour | User |
| App listing: screenshots, descriptions, icon, feature graphic | 4 hours | User + Claude Code (texts via skill) |
| Fill Data Safety form (using §7 above) | 1 hour | User |
| Fill all permission justifications (using §9 above) | 1 hour | User |
| Submit to Internal Testing track | 30 minutes | User |
| Wait for review | 1–7 days | Google |
| Fix any rejection issues | 0–2 days | User + Claude Code |
| Promote to Production | 30 minutes | User |

**Realistic timeline from "feature complete" to "in Play Store": 1–2 weeks** assuming no major rejection. Most of the work is documentation/upload, not code.

---

## 11. The Smell Test Before Submission

Before clicking "Submit for review", verify each of these:

- [ ] APK runs on Android 14 emulator without crashing (validates `specialUse` subtype is accepted by the runtime, separate from Google's review).
- [ ] Manifest contains zero networking permissions.
- [ ] No third-party SDK that fetches anything (Firebase, Crashlytics, AppCenter, etc.).
- [ ] All `restricted` permissions (per §9) have prepared justifications in `docs/PLAY_STORE_SUBMISSION_TEXTS.md`.
- [ ] Data Safety form pre-filled per §7.
- [ ] Privacy policy URL is live and matches the in-app privacy statement (currently: "all local, no transmission, uninstall = deletion").
- [ ] App targets SDK 34 or higher.
- [ ] Icon, name, and package match what we want for Production (these are locked after first submission).

This list is what Task 14 puts you through. Not Claude Code's job during implementation tasks.

---

## 12. What Changes If We Go Premium in v2.0

When v2.0 introduces a Premium tier (per `CONCEPT.md` §9):

1. Data Safety form changes if Premium adds analytics/sync (likely yes).
2. New permissions if Premium uses cloud (e.g., `INTERNET` — would re-trigger the "no network" decision).
3. Subscription billing requires `com.android.vending.BILLING` permission + Play Billing Library.
4. Privacy policy URL must be updated to cover the new data flows.
5. App becomes "monetized" in Play Console, triggers different policy categories.

**These are v2.0 problems, not v1 problems.** But they motivate keeping v1 architecturally clean — adding `INTERNET` later for premium sync is one line; explaining to Google why a free privacy-first app is now monetized is harder if the v1 baseline was sloppy.

---

## 13. Forbidden Patterns (for v1, in service of clean future submission)

```xml
<!-- ❌ Do not add INTERNET permission for any reason in v1. -->
<!-- Reason: triggers Data Safety form change later; let's keep v1's privacy story clean. -->

<!-- ❌ Do not add BIND_ACCESSIBILITY_SERVICE for any reason. -->
<!-- Reason: see §3 above. Permanent decision. -->

<!-- ❌ Do not add Firebase, Crashlytics, AppsFlyer, Amplitude, Mixpanel, etc. -->
<!-- Reason: every analytics/crash SDK breaks the "no data collection" claim. -->

<!-- ❌ Do not target SDK below 34. -->
<!-- Reason: Play Store won't accept new submissions targeting older SDKs. -->

<!-- ❌ Do not use applicationId different from intended Play Store package. -->
<!-- Reason: package ID is permanent once published. -->
```