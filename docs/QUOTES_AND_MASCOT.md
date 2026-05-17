# Quotes & Mascot

> The two surfaces that carry Putitdown's personality: the random main-quote shown during the breathe phase, the dismiss-button text, and the mascot whose state visually mirrors the user's progress.
>
> Referenced by: `CONCEPT.md` §5.5 (quotes), §5.6 (mascot), `docs/OVERLAY_AND_RELIABILITY.md` §8 (Day-0 tutorial uses mascot).

---

## 1. Quote Engine

### 1.1 Two pools, two purposes

| Pool | Purpose | Length | Storage |
|------|---------|--------|---------|
| **A — Main Quotes** | Shown centered during the 5s breathe phase | ≤12 words | In-code `Quotes.MAIN` constant |
| **B — Dismiss Buttons** | Shown on the dismiss button after breathe phase | ≤4 words | In-code `Quotes.DISMISS` constant |

Both pools live as compile-time Kotlin constants. **Not in Room.** Reasoning: quotes are read-only for users in v1, and app updates can change the pool without DB migration. Trivial to extend, trivial to test.

### 1.2 Slug-based IDs (not integers)

```kotlin
data class MainQuote(
    val slug: String,        // stable identifier, e.g. "insta_again_touch_grass"
    val text: String,        // the actual quote
    val tags: Set<String>    // see §1.4 tag system
)
```

Slugs are **stable identifiers**: removing or reordering quotes across app versions never invalidates `last_3_quote_slugs` stored in DataStore. The bounds-check turns into a `set-membership` check ("does the user's last-3 list contain any slug no longer in the current pool? If yes, drop those from the list").

```kotlin
// DataStore
last_3_quote_slugs: List<String> = []   // e.g. ["halbzeit_atme", "insta_again_touch_grass"]
```

Why not integers? Quote-pool ordering may change between app versions. If v1.0.2 removes a quote that had ID 7, and the user's `last_3_quote_ids` contains 7, we'd point at a different quote semantically. Slugs are immune to this.

### 1.3 Quote Repository (Interface for Testability)

Quotes live as constants, but access goes through an interface so unit tests can inject fake pools:

```kotlin
interface QuoteRepository {
    fun pickMainQuote(context: QuoteContext): MainQuote
    fun pickDismissButtonText(): String
    fun recordShown(slug: String)
    fun validateAndCleanLastShown()
}

class DefaultQuoteRepository(
    private val dataStore: DataStore<Preferences>,
    private val clock: Clock = Clock.systemDefaultZone()
) : QuoteRepository {
    private val mainPool: List<MainQuote> = Quotes.MAIN
    private val dismissPool: List<String> = Quotes.DISMISS
    // ... implementation
}

// Test
class FakeQuoteRepository(
    val customMainPool: List<MainQuote>,
    val customDismissPool: List<String>
) : QuoteRepository { /* ... */ }
```

Production binds `DefaultQuoteRepository` via Hilt; tests inject `FakeQuoteRepository`.

### 1.4 Tag System (reduced for v1)

Only six tag categories in v1. Adding more comes when the pool grows past 50 quotes.

| Tag | Used when |
|-----|-----------|
| `app_open` | Default tag for any general reminder. Every main quote not in a specific milestone/streak context carries this. |
| `milestone_50` | 50% of daily limit crossed. Tone: sanft, friendly heads-up. |
| `milestone_80` | 80% of daily limit crossed. Tone: ernst, "streak at risk". |
| `milestone_100` | 100% of daily limit crossed. Tone: dramatisch, "streak gone". |
| `streak_first_day` | Day 0/1 of a fresh install or post-break. Tone: encouraging. |
| `streak_break` | Reminder shown shortly after a streak break (within 24h). Tone: passive-aggressive. |

Note that `app_open` and milestone tags are **mutually exclusive** in practice — a quote tagged `milestone_50` is shown only when the 50% threshold fires, not during regular `app_open` events.

### 1.5 Selection algorithm

```kotlin
data class QuoteContext(
    val trigger: Trigger,
    val targetApp: String?  // for future per-app tags; ignored in v1
)

enum class Trigger {
    APP_OPEN, MILESTONE_50, MILESTONE_80, MILESTONE_100,
    STREAK_FIRST_DAY, STREAK_BREAK
}

fun pickMainQuote(context: QuoteContext): MainQuote {
    val requiredTag = when (context.trigger) {
        Trigger.APP_OPEN -> "app_open"
        Trigger.MILESTONE_50 -> "milestone_50"
        Trigger.MILESTONE_80 -> "milestone_80"
        Trigger.MILESTONE_100 -> "milestone_100"
        Trigger.STREAK_FIRST_DAY -> "streak_first_day"
        Trigger.STREAK_BREAK -> "streak_break"
    }

    val last3 = readLast3Slugs()
    val candidates = mainPool.filter { it.tags.contains(requiredTag) }

    // Strict pass: exclude last 3 shown
    val strict = candidates.filterNot { it.slug in last3 }
    if (strict.isNotEmpty()) return strict.random()

    // Fallback A: allow repeat from last 3 (relaxed exclusion)
    if (candidates.isNotEmpty()) return candidates.random()

    // Fallback B: fall back to app_open default pool (shouldn't happen if seeding rules below are honored)
    val appOpenCandidates = mainPool.filter { it.tags.contains("app_open") }
    return appOpenCandidates.random()
        ?: error("Empty quote pool — should never happen. Check Quotes.MAIN seed.")
}
```

After picking, record the slug:

```kotlin
fun recordShown(slug: String) {
    val updated = (listOf(slug) + readLast3Slugs()).take(3)
    writeLast3Slugs(updated)
}
```

### 1.6 Validation on app start

App-update may have removed a slug that's still in `last_3_quote_slugs`. Clean once on app start:

```kotlin
fun validateAndCleanLastShown() {
    val current = readLast3Slugs()
    val validSlugs = mainPool.map { it.slug }.toSet()
    val cleaned = current.filter { it in validSlugs }
    if (cleaned.size != current.size) writeLast3Slugs(cleaned)
}
```

Called from the service's `onStartCommand` or `Application.onCreate`, whichever runs earliest after install/update.

### 1.7 Dismiss button text selection

Simpler — no tags, no exclusion, just random:

```kotlin
fun pickDismissButtonText(): String = dismissPool.random()
```

If we want to avoid repeats here too, future v1.x can add `last_dismiss_text` to DataStore. Not in v1 — Dismiss texts are 4 words long, repetition is acceptable and not perceived as stale.

### 1.8 Seeding constraints for v1.0

Curation rule for `Quotes.MAIN`:

| Tag | Minimum quotes |
|-----|----------------|
| `app_open` | 8 |
| `milestone_50` | 2 |
| `milestone_80` | 2 |
| `milestone_100` | 2 |
| `streak_first_day` | 2 |
| `streak_break` | 2 |
| **Total** | **18 unique, plus 2 floaters for variety = 20** |

A quote can carry multiple tags (e.g., a quote tagged both `app_open` and `weekend` would be valid when the latter tag is reintroduced post-v1). For v1 with the reduced tag set, most quotes carry exactly one tag.

### 1.9 Initial seed pool (Claude Code curates the final list during implementation)

These 20 main quotes serve as the starting set. Implementation task may polish wording, replace any that don't land, but must preserve the tag distribution above.

```kotlin
object Quotes {
    val MAIN = listOf(
        // app_open (8)
        MainQuote("insta_again_touch_grass",      "Insta wieder? Touch grass.",                                setOf("app_open")),
        MainQuote("algo_doesnt_love",             "Der Algorithmus liebt dich nicht zurück.",                  setOf("app_open")),
        MainQuote("five_more_minutes",            "Du sagst immer 'nur 5 Minuten'. Lüg dich nicht selbst an.", setOf("app_open")),
        MainQuote("bro_not_help",                 "Bro, das hilft dir gerade nicht.",                          setOf("app_open")),
        MainQuote("doom_costs_dopamine",          "Doomscrolling kostet Dopamin. Und du hast nicht mehr viel.", setOf("app_open")),
        MainQuote("really_now",                   "Wirklich? Jetzt?",                                          setOf("app_open")),
        MainQuote("phone_isnt_friend",            "Dein Handy ist nicht dein Freund.",                         setOf("app_open")),
        MainQuote("what_if_outside",              "Was wäre, wenn du jetzt raus gehst?",                       setOf("app_open")),

        // milestone_50 (2, sanft)
        MainQuote("halbzeit_atme",                "Halbzeit. Atme.",                                           setOf("milestone_50")),
        MainQuote("fifty_percent_chill",          "50% durch. Locker bleiben, du schaffst das.",              setOf("milestone_50")),

        // milestone_80 (2, ernst)
        MainQuote("streak_in_gefahr",             "Streak in Gefahr. Du schaffst das nicht durch Reels.",     setOf("milestone_80")),
        MainQuote("eighty_warning",               "80%. Letzte Warnung vor dem Bruch.",                       setOf("milestone_80")),

        // milestone_100 (2, dramatisch)
        MainQuote("streak_gone_tomorrow",         "Streak gone. Tomorrow is a new chance to fail again. Or not.", setOf("milestone_100")),
        MainQuote("limit_hit_huff",               "Limit erreicht. Wir sind beleidigt.",                      setOf("milestone_100")),

        // streak_first_day (2)
        MainQuote("day_one_love",                 "Day 1 in progress. Love at first sight.",                  setOf("streak_first_day")),
        MainQuote("fresh_start_today",            "Today is yours. Try not to blow it.",                      setOf("streak_first_day")),

        // streak_break (2, passive-aggressive)
        MainQuote("every_breakup_new_start",      "Every break-up has a new start. Today is yours.",          setOf("streak_break")),
        MainQuote("oh_youre_back",                "Oh, du bist zurück. Versuch's nochmal.",                  setOf("streak_break")),

        // floaters (2, multi-context)
        MainQuote("scroll_won_money_no",          "Hat Scrollen dich schon mal reich gemacht? Eben.",         setOf("app_open")),
        MainQuote("future_self_judging",          "Dein zukünftiges Ich schaut zu und schüttelt den Kopf.",   setOf("app_open"))
    )

    val DISMISS = listOf(
        "Geh weg!",
        "Touch grass jetzt",
        "Okay ich geh",
        "5 mehr Minuten",
        "Lass mich",
        "Ich höre auf",
        "Bin gleich weg",
        "Nur kurz",
        "Versprochen, gleich",
        "Bitte sei still"
    )
}
```

### 1.10 Distribution strategy (continuous releases)

After v1.0 ships, quote additions become app-update releases. The release cadence:

| Version | Quotes added | Total pool | Target release |
|---------|--------------|------------|----------------|
| v1.0.0 | 20 main + 10 dismiss | 20 / 10 | Launch |
| v1.0.1 | +10 main | 30 / 10 | ~2 weeks post-launch |
| v1.0.2 | +10 main, +5 dismiss | 40 / 15 | ~6 weeks post-launch |
| v1.0.3 | +10 main | 50 / 15 | ~10 weeks post-launch |

Adding quotes is **one PR**: edit `Quotes.kt`, bump version code, build, release. No backend, no migration. Anti-repetition list self-cleans via §1.6.

Beyond v1.0.3, the curation rule relaxes: more tags can be added (time-of-day, app-specific, weekend) as the pool diversifies.

---

## 2. Mascot

### 2.1 Six states

| State | Trigger | Visual direction |
|-------|---------|------------------|
| `happy` | Day total <50% of limit, no streak break in last 24h | Default — content, neutral-positive |
| `worried` | Day total 50–80% | Concerned eyebrows, slight frown |
| `passive_aggressive` | Day total 80–100% | Side-eye, judgmental smirk |
| `sad` | Day total ≥100%, picked 2/3 of the time | Disappointed, sigh body language |
| `pathetic` | Day total ≥100%, picked 1/3 of the time | Dramatic, hand-on-forehead, "the audacity" energy |
| `huffy` | 24h after streak break, overrides all others | Crossed arms, looking away, eingeschnappt |

### 2.2 State priority

```kotlin
fun currentMascotState(): MascotState {
    if (isWithin24hOfBreak()) return MascotState.HUFFY

    val percentage = currentDayUsagePercentage()
    return when {
        percentage < 50 -> MascotState.HAPPY
        percentage < 80 -> MascotState.WORRIED
        percentage < 100 -> MascotState.PASSIVE_AGGRESSIVE
        else -> overLimitChoice()  // sad or pathetic, deterministic per day
    }
}

fun isWithin24hOfBreak(): Boolean {
    val lastBreak = last_break_at_epoch_ms
    if (lastBreak == 0L) return false
    return (System.currentTimeMillis() - lastBreak) < 24L * 60L * 60_000L
}
```

### 2.3 Deterministic daily choice for sad vs pathetic

The `sad` (2/3) / `pathetic` (1/3) split must be **stable for an entire local calendar day**, not randomized per tick. Otherwise the mascot flickers between states every 60 seconds the user crosses 100%.

```kotlin
// DataStore
mascot_over_limit_choice_for_date: String = ""   // "YYYY-MM-DD|sad" or "YYYY-MM-DD|pathetic"

fun overLimitChoice(): MascotState {
    val today = LocalDate.now(ZoneId.systemDefault()).toString()
    val stored = mascot_over_limit_choice_for_date
    val storedDate = stored.substringBefore("|", missingDelimiterValue = "")
    val storedChoice = stored.substringAfter("|", missingDelimiterValue = "")

    if (storedDate == today && storedChoice in setOf("sad", "pathetic")) {
        return MascotState.valueOf(storedChoice.uppercase())
    }

    // First over-limit moment today; roll the die
    val choice = if (Random.nextInt(3) == 0) MascotState.PATHETIC else MascotState.SAD
    mascot_over_limit_choice_for_date = "$today|${choice.name.lowercase()}"
    return choice
}
```

Date rollover at midnight clears the stored value (because date comparison fails), triggering a fresh roll the next time the user crosses 100%.

### 2.4 Where the state is rendered

| Surface | What the state changes |
|---------|------------------------|
| Persistent notification | Small icon variant (24x24dp) in the notification's `setSmallIcon` or `setLargeIcon` |
| Overlay (breathe phase) | Large illustration (200x200dp area), state determines which SVG renders |
| Main Screen | Center hero illustration (250x250dp), state determines which SVG renders, plus state-specific microcopy below ("Du machst das gut" / "Streak in Gefahr" / etc.) |

State is read from a single `mascotStateFlow: StateFlow<MascotState>` exposed by the service via Hilt-injected ViewModel. All three surfaces observe.

### 2.5 v1 asset strategy: 1 mascot, 6 SVGs

Six SVG files in `app/src/main/res/drawable/`:

```
mascot_<char_name>_happy.xml
mascot_<char_name>_worried.xml
mascot_<char_name>_passive_aggressive.xml
mascot_<char_name>_sad.xml
mascot_<char_name>_pathetic.xml
mascot_<char_name>_huffy.xml
```

The `<char_name>` placeholder is resolved during the mascot-research implementation task. Until then, the constant `MASCOT_CHAR_NAME = "<UNRESOLVED>"` lives in code; build will fail until the task sets it.

### 2.6 Settings: mascot picker stub

Settings → Personalization → Mascot section displays:

```
┌──────────────────────────────────────┐
│  Mascot                              │
├──────────────────────────────────────┤
│  ●  [Default Mascot]      (selected) │
│  ○  [Coming soon]         (greyed)   │
│  ○  [Coming soon]         (greyed)   │
│                                      │
│  Mehr Charaktere in v1.2.            │
└──────────────────────────────────────┘
```

The greyed-out rows are not tappable. The default mascot row is tappable but selecting it has no effect (already selected). This signals extensibility without doing real picker work. v1.2 will replace the rows with actual mascot options.

---

## 3. The `mascot-research` Claude Code Skill

A reusable skill that lives in `.claude/skills/mascot-research/SKILL.md`. Set up during Task 0 (bootstrap). Used when the implementation reaches the "select and integrate the mascot" task.

### 3.1 Purpose

To formalize the workflow Claude Code uses to:
1. Find a memorable, meme-community-loved character with a permissive license.
2. Extract 6 state variants (or generate them via stylistic consistency).
3. Choose a name that fits the character and Putitdown's voice.
4. Add license attribution to the About screen and credits file.

### 3.2 SKILL.md content (verbatim, to be created during Task 0)

```markdown
# mascot-research

Skill for selecting, naming, and integrating a mascot character for Putitdown.

## When to invoke

When the user (or Claude Code itself during a planned task) needs to:
- Pick the default mascot character for v1.0
- Add additional mascot characters for v1.2
- Replace a problematic mascot due to license issues or community feedback

## Workflow

### Step 1 — Determine sourcing options

Three primary sources (in order of preference):

1. **OpenMoji** (https://openmoji.org) — CC BY-SA 4.0. Handmade, distinctive style, large character set.
2. **Twemoji** (https://github.com/twitter/twemoji) — CC BY 4.0. Wide character set, simple recognizable style.
3. **DiceBear** (https://www.dicebear.com) — multiple subsets, various licenses. Especially "Bottts", "Adventurer", "Croodles" for meme-y styles.

If none of these yield a candidate that fits the meme-community-loved criterion, expand to:
4. Public domain illustration sets (search via https://publicdomainvectors.org or similar).
5. Specific permissive-license meme characters (e.g., open-source Doge/Pepe variants — verify license carefully).

### Step 2 — License verification

A candidate is acceptable only if its license is in this whitelist:
- CC0
- CC BY (any version, attribution required)
- CC BY-SA (any version, attribution + sharealike required)
- MIT
- Public domain

A candidate is rejected if license is:
- CC BY-NC (non-commercial — Putitdown may become commercial)
- CC BY-ND (no derivatives — we need 6 variants)
- Proprietary, no license, or ambiguous license

### Step 3 — Tone criteria

The character must satisfy ALL:
- Visually distinctive at 24x24dp (recognizable in notification small icon)
- Visually expressive at 200x200dp (overlay) and 250x250dp (main screen)
- Capable of conveying 6 emotional states with believable consistency:
  happy, worried, passive_aggressive, sad, pathetic, huffy
- Style consistent with "touch-grass-meets-Duolingo" — not too cute, not too edgy
- Memorable enough to feature on app store screenshots

### Step 4 — Variant generation

For each of the 6 states, ensure a distinctive visual:
- If the source provides expression variants directly (e.g., emoji with different faces): use them.
- If only a base illustration exists: generate 5 derivative variants via style-consistent edits
  (eyebrow position, body language, etc.). Use the same illustration style throughout — do not
  mix sources.

Place SVG files in `app/src/main/res/drawable/` named:
mascot_<char_name>_<state>.xml

### Step 5 — Naming

After the character is locked in, propose a name. Criteria:
- 1–2 syllables (notifications have limited space)
- German-friendly pronunciation (app is DE for v1)
- Not a real person's name (avoids endorsement implications)
- Fits the character's vibe

Examples (illustrative, not prescriptive):
- A grumpy frog: "Klops", "Murr"
- A small cute robot: "Pip", "Knöpfchen"
- A meme blob: "Klecks"

### Step 6 — Attribution & credits

Update three places:
1. `app/src/main/res/values-de/strings.xml`: add `mascot_credit` string with attribution text per license.
2. `app/src/main/assets/credits.md`: add full attribution block (source URL, author, license).
3. `app/src/main/res/values-de/strings.xml`: replace `MASCOT_CHAR_NAME` placeholder.

### Step 7 — Update Putitdown code

Replace the `MASCOT_CHAR_NAME` constant in `MascotConfig.kt`. Build verifies all 6 SVGs exist.

## Anti-patterns

- ❌ Mixing styles from different sources for the 6 variants (Frankenstein mascot).
- ❌ Using a character with ambiguous license, even temporarily.
- ❌ Naming the character a real person's name or trademark.
- ❌ Picking an overly cute / overly edgy character that doesn't match the brand voice.
- ❌ Generating SVG variants that look like AI-output (recognizable AI artifacts hurt the brand).

## Decision-making

Pick decisively. The user has explicitly delegated this choice and will review visually in Task 14.

If multiple candidates feel close in Step 3:
- Prefer the candidate with the cleanest license (CC0 > CC BY > CC BY-SA > MIT).
- Prefer the candidate with the simplest base illustration (easier to produce 6 variants without style drift).
- Prefer the candidate from OpenMoji over DiceBear over public-domain searches (in that order of source preference).

If no candidate satisfies all criteria from Steps 1–3:
- Fallback: generate a simple geometric mascot from scratch as a VectorDrawable (circle face + 6 distinct expressions). Public-domain by default since Claude Code authored it.
- Document the fallback in the completion report. User can request a different approach in Task 14.

Do not stop and ask the user for a pick. The visual review happens in Task 14.
```

### 3.3 How the skill is used in implementation

The mascot integration task in `PROJECT_PLAN.md` references this skill. Claude Code reads `SKILL.md` at the start of the task and follows the workflow. The skill is reusable for v1.2 (when 2 more mascots are added).

---

## 4. Test Requirements

Per `docs/ARCHITECTURE.md` §11 — all JVM unit tests, run automatically via validate.sh on every implementation task:

- `QuoteRepositoryTest` (pure logic, FakeQuoteRepository):
  - Each trigger picks a quote tagged with the matching tag.
  - Last-3 exclusion works (never returns a slug present in `last_3_quote_slugs`).
  - Strict-pass empty → falls back to candidates with relaxed exclusion.
  - All-pools-empty edge case → falls back to `app_open` default; assertion fails if even that is empty (defensive).
  - `recordShown` updates list correctly, capped at 3.
  - `validateAndCleanLastShown` removes stale slugs.
- `MascotStateTest` (pure logic):
  - All 6 states reachable via correct percentage / huffy combinations.
  - `huffy` override takes priority over limit-based state.
  - Over-limit deterministic choice persists for a calendar day; rolls fresh on date change.
  - Distribution of `sad`/`pathetic` over N=300 simulated days approximates 2/3-1/3 (within 10% tolerance).
- `QuoteSeedingTest` (config validation):
  - `Quotes.MAIN` contains at least 8 `app_open`, 2 each of milestone_*, streak_*.
  - All slugs are unique.
  - All quotes ≤12 words.
  - All dismiss texts ≤4 words.
  - No quote is empty.

Coverage target: ~75% on `quote/` package.

Mascot visual verification (color-blind check, style consistency across 6 SVGs, recognizability at small icon size) is part of the mascot-research workflow (§3) and confirmed by the user when the asset is selected — not a per-task test Claude Code runs.

---

## 5. Forbidden Patterns

```kotlin
// ❌ Do not store quotes in Room.
// Reason: app-update friction; quotes are read-only in v1.

// ❌ Do not use integer IDs for quotes.
// Reason: removing/reordering breaks last_3 references across app versions.

// ❌ Do not roll the sad/pathetic die on every tick.
// Reason: causes mascot flicker between states within a day.

// ❌ Do not omit the slug validation on app start.
// Reason: stale slugs from a previous version corrupt the last_3 list silently.

// ❌ Do not mix mascot styles from different sources for the 6 state variants.
// Reason: Frankenstein effect; visual inconsistency.

// ❌ Do not embed quote text in UI strings (strings.xml).
// Reason: quotes are content, not UI chrome; mixing them invalidates the
//   "add 10 quotes per release" workflow.
```