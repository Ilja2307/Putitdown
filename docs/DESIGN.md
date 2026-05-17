# Design — Visual Language

> The "how it looks" spec. Counterpart to `CONCEPT.md` §7 (which covers voice/tone, i.e. "how it speaks").
>
> Direction: **Warm Minimal Foundation + Bold Playful Moments.** Touch-grass-meets-Duolingo, taken literally — the *touch-grass* part is the warm minimal base (One Sec, Opal vibes), the *Duolingo* part is the playful moments around the mascot and streak celebrations.
>
> Read this for any UI implementation task. Default Material 3 colors and typography are explicitly **not** what we want — that's the 0815 AI look.

---

## 1. Vibe Direction

Two layers, one feels through the other:

**Base layer (95% of pixels):** Warm minimal. Sand and cream tones, lots of whitespace, generous typography, sanft. The user should feel like they're in a calm space, not a casino.

**Accent layer (5% of pixels, but high-attention moments):** Bold playful. The mascot, the streak counter, milestone celebrations, the overlay's dismiss button. These are where personality breaks through.

The base is so calm that the accent moments **pop**. If we made everything bold-playful (Duolingo-style throughout), the brand would feel exhausting. The minimal base lets the personality moments land.

---

## 2. Color Palette

Reference values. Each color has a Compose `Color` constant defined in `ui/theme/Color.kt`.

### 2.1 Light Mode

| Token | Hex | Use |
|-------|-----|-----|
| `background` | `#F8F4ED` | App background — warm off-white, cream tone |
| `surface` | `#F3EDE3` | Cards, sheets, slightly warmer than background |
| `surfaceVariant` | `#EAE2D4` | Selected list items, dividers (very subtle) |
| `primary` | `#5C7A3F` | Moss green — buttons, streak number, mascot accents |
| `onPrimary` | `#FFFFFF` | Text/icon on primary surfaces |
| `primaryContainer` | `#D4DFBE` | Primary button hover, milestone badges |
| `onPrimaryContainer` | `#1A2A0C` | Text on primaryContainer |
| `secondary` | `#C46442` | Burnt terracotta — accents, important warnings, milestone celebrations |
| `onSecondary` | `#FFFFFF` | Text on secondary |
| `secondaryContainer` | `#F6D0BE` | Subtle secondary moments |
| `onSecondaryContainer` | `#3A1A0E` | Text on secondaryContainer |
| `tertiary` | `#A8C8DC` | Baby blue — Forgive button, Personal Best, info accents (see §2.4) |
| `onTertiary` | `#1F3540` | Text on tertiary |
| `tertiaryContainer` | `#DDEAF2` | Subtle tertiary moments (tooltip backgrounds, info banners) |
| `onTertiaryContainer` | `#1F3540` | Text on tertiaryContainer |
| `onSurface` | `#2A2620` | Primary text — warm dark brown, not pure black |
| `onSurfaceVariant` | `#5C544A` | Secondary text, captions |
| `outline` | `#9B9388` | Borders, dividers |
| `error` | `#A03A2A` | Errors — warm red, not aggressive |
| `onError` | `#FFFFFF` | Text on error |

### 2.2 Dark Mode

Dark mode is not just "invert the colors". Warm minimal in dark = warm dark brown, not black. The mascot still pops, but the canvas feels like firelight, not a void.

| Token | Hex | Use |
|-------|-----|-----|
| `background` | `#1F1A14` | Warm dark brown, far from pure black |
| `surface` | `#2A241D` | Cards, sheets |
| `surfaceVariant` | `#3A3329` | Selected items, subtle dividers |
| `primary` | `#9CB87A` | Sage green — same role as light's moss, lighter for contrast |
| `onPrimary` | `#1A2A0C` | Text on primary |
| `primaryContainer` | `#3F5526` | Subtle primary accents |
| `onPrimaryContainer` | `#D4DFBE` | Text on primaryContainer |
| `secondary` | `#E08A6B` | Coral — warmer than light's terracotta for dark BG contrast |
| `onSecondary` | `#3A1A0E` | Text on secondary |
| `secondaryContainer` | `#5C2E1A` | Subtle secondary moments |
| `onSecondaryContainer` | `#F6D0BE` | Text on secondaryContainer |
| `tertiary` | `#88B0C4` | Baby blue — desaturated for dark mode legibility, same role as light's `#A8C8DC` |
| `onTertiary` | `#0E2832` | Text on tertiary |
| `tertiaryContainer` | `#2A4A5A` | Subtle tertiary moments |
| `onTertiaryContainer` | `#DDEAF2` | Text on tertiaryContainer |
| `onSurface` | `#F0E8DC` | Primary text — warm off-white |
| `onSurfaceVariant` | `#B0A89A` | Secondary text, captions |
| `outline` | `#5C544A` | Borders, dividers |
| `error` | `#E07A6B` | Errors |
| `onError` | `#3A1A0E` | Text on error |

### 2.3 Color Usage Rules

- **Background ≠ surface.** Cards must visually lift off the background. Use surfaceVariant rarely.
- **Primary is for action and identity.** The streak number is primary. Main CTAs are primary. The mascot has primary-tinted highlights. **Don't** use primary for body text or chrome.
- **Secondary is for celebration and warning.** Milestone hit → secondary container appears. Limit threshold approaching → secondary tint. **Don't** use secondary as a primary CTA color.
- **Tertiary (baby blue) is the brand differentiator.** Used sparingly and intentionally — see §2.4 below for the exact placements. **Don't** use tertiary as primary CTA color, large surfaces, or anything where the moss-cream-terracotta feel would dominate the screen.
- **Never use pure black (`#000000`) or pure white (`#FFFFFF`).** The cream/warm-brown system is the whole point.
- **No gradients in v1.** Flat color blocks only. Gradients are too easy to overdo and read as cheap.

### 2.4 Where Baby Blue (`tertiary`) Appears

Baby blue is the **brand differentiator** that separates Putitdown from "just another warm-minimal app". It only works if it's restrained. Target: **5–10% of any screen's visual area**, never more than 15%.

#### ✅ Use baby blue (`tertiary` / `tertiaryContainer`) for:

1. **Forgive Button** (Main Screen + Notification Action) — full-width pill in `tertiary`. Most important baby-blue moment in the app. Differentiates from regular CTAs (which are primary/moss).
2. **Personal Best indicator** — the "Bester Streak: 12 🏆" line on Main Screen uses `tertiary` for the trophy icon tint (the text remains `onSurfaceVariant`).
3. **Day-0 Tutorial speech bubble background** — `tertiaryContainer` as fill, makes the tutorial visually distinct from regular UI moments.
4. **Onboarding progress dots** — current step is `primary` (moss), upcoming dots are `tertiary` (baby blue), completed dots are `primary` filled.
5. **Information Snackbars** (not Error, not Warning) — when surfacing info like "Tracked apps updated", use `tertiaryContainer` background.
6. **Tooltips** — `tertiaryContainer` background for any informational tooltip.
7. **Mascot picker stub** ("Mehr in Kürze" rows) — `tertiary` outline so disabled rows feel intentional, not just greyed out.
8. **Info-banners on Main Screen** (non-error informational) — service health "all good" indicator, milestone progress hint.

#### ❌ Do NOT use baby blue for:

1. Primary CTAs (those stay moss-primary)
2. App bar / top navigation backgrounds
3. Background or large surface areas (would shift the brand from warm-minimal to cold)
4. Active state indicators on tabs/bottom nav
5. Streak counter foreground
6. Mascot itself (mascot lives in its own asset palette per `docs/QUOTES_AND_MASCOT.md`)
7. Error states (use `error` red)
8. Loading spinners (use `primary`)
9. Borders/outlines on cards (use `outline`)
10. Dismiss button on overlay (that's `secondary` / celebration moment)

#### Rule of thumb

If you remove all baby-blue elements from a screen, the screen should still feel complete and branded (via cream + moss + terracotta). Baby blue is the "spice", not the dish. It exists for the small "huh, that's pleasant" moments — Forgive Button reveals itself softly, Personal Best stands out from streak metrics, Day-0 tutorial feels distinct from production UI.

---

## 3. Typography

### 3.1 Font Family

**Plus Jakarta Sans** — single font family, weight variations only.

Why this font:
- Geometric, modern, friendly. Reads warm but not childish.
- Excellent German diacritics (ä, ö, ü, ß).
- Open-source via Google Fonts (no licensing issues, free to bundle).
- 6 weights available — enough for hierarchy without bloat.

Bundle the .ttf files in `app/src/main/res/font/`. Use weights 400 (regular), 500 (medium), 700 (bold), 800 (extrabold). Skip 200, 300, 600 — saves ~80KB APK size.

```kotlin
val PlusJakartaSans = FontFamily(
    Font(R.font.plus_jakarta_sans_400, FontWeight.Normal),
    Font(R.font.plus_jakarta_sans_500, FontWeight.Medium),
    Font(R.font.plus_jakarta_sans_700, FontWeight.Bold),
    Font(R.font.plus_jakarta_sans_800, FontWeight.ExtraBold),
)
```

### 3.2 Hierarchy

| Style | Size | Weight | Line height | Use |
|-------|------|--------|-------------|-----|
| `displayLarge` | 57.sp | ExtraBold (800) | 64.sp | Streak number on Main Screen ("7 🔥") |
| `displayMedium` | 45.sp | Bold (700) | 52.sp | Onboarding Step headlines |
| `headlineLarge` | 32.sp | Bold (700) | 40.sp | Screen titles |
| `headlineMedium` | 28.sp | Medium (500) | 36.sp | Section headers |
| `titleLarge` | 22.sp | Medium (500) | 28.sp | Card headlines |
| `titleMedium` | 18.sp | Medium (500) | 24.sp | List item primaries |
| `bodyLarge` | 18.sp | Normal (400) | 28.sp | Quote in overlay |
| `bodyMedium` | 16.sp | Normal (400) | 24.sp | Standard body text |
| `bodySmall` | 14.sp | Normal (400) | 20.sp | Captions, tertiary text |
| `labelLarge` | 16.sp | Medium (500) | 24.sp | Button text |
| `labelMedium` | 14.sp | Medium (500) | 20.sp | Tags, chips |
| `labelSmall` | 12.sp | Medium (500) | 16.sp | Tiny labels, badges |

### 3.3 Typography Rules

- **Quote in overlay uses `bodyLarge` italic.** Italic + larger body gives the quote weight without screaming.
- **Streak number is the only `displayLarge` in the app.** It's the brand moment. Don't dilute it.
- **Onboarding headlines use `displayMedium`.** Bold, confident, warm.
- **No `displayLarge` in body content.** It's reserved.
- **Letter spacing:** use Compose defaults except for `displayLarge` where `-0.02.em` tightens for a more confident look.

---

## 4. Shape (Corner Radius)

Material 3 defaults are too sharp for the warm-minimal vibe. We round more.

```kotlin
val Shapes = Shapes(
    extraSmall = RoundedCornerShape(8.dp),
    small = RoundedCornerShape(12.dp),
    medium = RoundedCornerShape(20.dp),  // M3 default is 16
    large = RoundedCornerShape(28.dp),   // M3 default is 16
    extraLarge = RoundedCornerShape(36.dp),
)
```

| Surface | Shape |
|---------|-------|
| Buttons (default) | `extraLarge` (pill-shaped) |
| Cards | `medium` |
| Sheets | `large` top corners only |
| Mascot container | Circle (100%) |
| Chips, badges | `small` |
| Text fields | `medium` |
| Tooltips | `extraSmall` |

**Pill-shaped buttons** (radius = height/2) are the single biggest visual signal of the warm-minimal vibe. M3 default rectangular-with-rounded-corners buttons look corporate. Use pill shape for primary CTAs, dismiss buttons, forgive button.

---

## 5. Spacing Scale

Generous whitespace is part of the warm-minimal foundation. Use this 8dp-based scale:

```kotlin
object Spacing {
    val xxs = 4.dp
    val xs = 8.dp
    val sm = 12.dp
    val md = 16.dp
    val lg = 24.dp
    val xl = 32.dp
    val xxl = 48.dp
    val xxxl = 64.dp
}
```

Defaults for common patterns:

- Screen edge padding: `lg` (24dp)
- Vertical spacing between sections: `xxl` (48dp)
- Vertical spacing within sections: `md` (16dp) to `lg` (24dp)
- Padding inside cards: `lg` (24dp)
- Padding inside list rows: `md` vertical, `lg` horizontal
- Padding inside buttons: `lg` horizontal, `md` vertical

Whitespace generously. If a screen feels crowded, increase spacing before reducing content.

---

## 6. Animation Personality

Spring-based, not linear. The bold-playful moments use higher emphasis; the warm-minimal chrome uses subtle springs.

### 6.1 Standard durations

```kotlin
object MotionDuration {
    const val quick = 150        // ripples, taps, micro-feedback
    const val standard = 250     // most transitions
    const val emphasized = 400   // mascot enter, streak counter update
    const val hero = 600         // milestone celebration, forgive consumed
}
```

### 6.2 Spring presets

```kotlin
object MotionSpring {
    val chrome = spring<Float>(
        dampingRatio = Spring.DampingRatioNoBouncy,  // 1.0f
        stiffness = Spring.StiffnessMedium             // 1500f
    )

    val playful = spring<Float>(
        dampingRatio = 0.6f,  // moderate bounce
        stiffness = Spring.StiffnessMediumLow          // 400f
    )

    val celebration = spring<Float>(
        dampingRatio = 0.5f,  // pronounced bounce
        stiffness = Spring.StiffnessLow                // 200f
    )
}
```

### 6.3 Per-element guidance

| Element | Motion |
|---------|--------|
| Card expand/collapse | `chrome` |
| Screen-to-screen transition | `chrome`, 250ms |
| Mascot state change | `playful`, 400ms |
| Streak number count-up | `celebration`, 600ms |
| Milestone badge appearance | `celebration` with scale 0.8→1.1→1.0 |
| Forgive button consumed | `celebration` |
| Dismiss button appearance after 5s breathe | `playful`, fade + scale 0.9→1.0 |
| Breathing circle | Custom `infiniteRepeatable` with `EaseInOutSine`, 4s period |
| Slider drag | No animation, follows finger directly |
| Limit-slider commit | `chrome`, smooth tween |

### 6.4 Reduced motion respect

When `isReduceMotionEnabled()` (per `docs/ACCESSIBILITY.md` §1.4):

- All springs → `tween(150, easing = LinearEasing)`
- Breathing circle → static
- Mascot state changes → instant crossfade (100ms)
- Streak count-up → instant render

This is one if-branch per animation, not a separate code path.

---

## 7. Iconography

**Material Symbols Outlined** — not Material Icons (Filled). Outlined is lighter, more refined, fits warm-minimal.

```kotlin
import androidx.compose.material.icons.outlined.*

Icon(
    imageVector = Icons.Outlined.Settings,
    contentDescription = stringResource(R.string.settings)
)
```

**Standard size:** 24.dp. Don't go below 20.dp anywhere. For large touch targets (overlay dismiss), use 32.dp.

**Icon color:** `onSurfaceVariant` by default. `primary` for active states. Never `surface` (would be invisible).

**No custom icons in v1** beyond the mascot SVGs. If a Material Symbol doesn't exist for a need, use an emoji in text (🔥, 🏆) rather than a custom drawable.

---

## 8. Per-Surface Guidance

### 8.1 Onboarding (Steps 1–6)

- **Background:** alternating between `background` and `surface` per step (subtle parallax feel)
- **Layout:** full-bleed, mascot centered or top, text below
- **Headline:** `displayMedium`, primary text color
- **Body explanation:** `bodyLarge`, surface variant text
- **CTA button:** pill-shaped, primary color, large (56.dp height)
- **Step indicator:** small dots at top, `surfaceVariant` outline, primary fill
- **Mascot:** 200.dp, centered horizontally, prominent
- **Transitions between steps:** horizontal slide, `chrome` motion, 250ms

### 8.2 Main Screen

- **Background:** `background`
- **Top:** Streak number as displayLarge with 🔥 emoji, centered, taking ~25% of screen height
- **Below streak:** Personal best in titleMedium ("Bester Streak: 12 🏆"), `onSurfaceVariant` color, only if ≥ 1
- **Middle:** Mascot in current state, 180.dp
- **Below mascot:** Today's progress as bodyLarge ("Heute: 1h 12m von 1h 30m"), with subtle linear progress bar
- **Lower middle:** Weekly chart (7 bars), bars in `primary` if under limit, `secondary` if over
- **Bottom (conditional):** Forgive button if available, full-width pill, **tertiary (baby blue) color — this is the primary baby-blue moment in the app**
- **Padding:** screen edges `lg` (24dp), vertical sections separated by `xxl` (48dp)

### 8.3 Reminder Overlay

The brand moment. The user opens Instagram, our overlay appears.

- **Background:** Full screen `background` color, no transparency (we want focus)
- **Mascot:** 200.dp, top-third of screen
- **Quote:** bodyLarge italic, centered, max 80% screen width, generous line height
- **Breathing circle:** subtle, `outline` color stroke, 120.dp, behind/around mascot
- **Live counter:** "Heute: 1h 12m von 1h 30m" in bodyMedium at bottom
- **Dismiss button (appears after 5s):** Pill, secondary color (this is the playful moment), spring-in animation
- **No close button at top.** The dismiss button is the only exit. Forces the breathe phase.

### 8.4 Settings

- **Background:** `background`
- **Section headers:** `headlineMedium`, primary color, lots of top padding
- **List items:** standard M3 ListItem with our custom typography
- **Switches:** primary color when on
- **Daily limit slider:** thumb in primary, track in surfaceVariant
- **Mascot picker stub:** card with `medium` shape, currentmascot at 64.dp, label below, two greyed-out "Mehr in Kürze" rows

### 8.5 Tracked Apps Picker

- **Layout:** LazyColumn
- **Row:** full-width clickable, 56.dp min height
- **Left:** App icon (loaded from PackageManager) at 32.dp
- **Middle:** App name in titleMedium
- **Right:** Checkbox, primary color when checked
- **Selected items:** subtle `primaryContainer` background tint on the row
- **Search bar:** at top, M3 SearchBar with our shape and color

---

## 9. Empty States

Voice extends to empty states. They're not "no data" — they're mascot moments.

| Screen | Empty condition | Visual |
|--------|-----------------|--------|
| Weekly chart | < 1 day of data | Mascot happy state + "Erste Tage. Dein Streak fängt heute an." |
| Tracked apps | None selected | Mascot worried state + "Du musst mir sagen welche Apps." |
| Quotes (debug only) | Pool empty | Should never happen, but mascot pathetic + "Ich hab vergessen was zu sagen." |

Empty states use the same layout primitives as full states (don't create separate components). Just swap content.

---

## 10. Splash Screen

Android 12+ system splash (per `docs/PERFORMANCE_BUDGET.md` §5.2):

```xml
<style name="Theme.App.Starting" parent="Theme.SplashScreen">
    <item name="windowSplashScreenAnimatedIcon">@drawable/mascot_happy</item>
    <item name="windowSplashScreenBackground">@color/splash_background</item>
    <item name="windowSplashScreenIconBackgroundColor">@android:color/transparent</item>
    <item name="postSplashScreenTheme">@style/Theme.Putitdown</item>
</style>
```

**Splash background:** `#F8F4ED` (cream — same as light mode background). Looks warm and inviting even before the app loads. In dark-mode-active phones, system shows dark equivalent automatically.

**Splash icon:** `mascot_happy` SVG, sized at 200.dp via splash defaults.

---

## 11. Dark Mode Specifics

Dark mode is **on by default if system is dark**, automatic via Material 3. No user toggle for v1.

Key dark-mode considerations beyond color swap:

- **Mascot SVGs.** If the source character has light outlines on dark fill, those might disappear on dark BG. Verify each mascot state SVG renders cleanly on `#2A241D` surface. If not, generate dark-mode-variant SVGs and pick at runtime.
- **Splash screen.** Android picks `windowSplashScreenBackground` automatically by theme. Both themes should look intentional.
- **Elevation.** M3 dark mode uses surface tints based on elevation. Disable this — set `surfaceColorAtElevation = surface` in the dark color scheme. Otherwise cards get weird tint variations that fight the warm palette.

```kotlin
val DarkColorScheme = darkColorScheme(
    background = Color(0xFF1F1A14),
    surface = Color(0xFF2A241D),
    // ... etc
).copy(
    // Disable elevation tinting
    surfaceTint = Color.Transparent,
)
```

---

## 12. Material You / Dynamic Color

**Disabled.** We don't use `dynamicLightColorScheme()` / `dynamicDarkColorScheme()`.

Why: Material You replaces our brand palette with system-derived colors. The user might have a bright pink theme; our warm minimal aesthetic disappears. Brand consistency wins over personalization for v1.

```kotlin
// ❌ Don't:
val colorScheme = if (Build.VERSION.SDK_INT >= 31 && useDynamicColor) {
    if (isDark) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
} else ...

// ✅ Do:
val colorScheme = if (isDark) DarkColorScheme else LightColorScheme
```

---

## 13. Forbidden Patterns

```kotlin
// ❌ MaterialTheme.colorScheme.primary with default M3 purple.
// Reason: this is exactly the 0815 AI look we're avoiding.

// ❌ Pure white (#FFFFFF) or pure black (#000000) as background or text color.
// Reason: breaks the warm minimal foundation.

// ❌ Roboto font.
// Reason: default M3, instantly recognizable as "stock Android".

// ❌ Gradient backgrounds, gradient buttons, gradient anything.
// Reason: cheap-looking, hard to do well, doesn't fit the warm minimal aesthetic.

// ❌ Rectangular buttons with sharp corners or M3-default rounded.
// Reason: pill shape (extraLarge radius) is a brand signal. Don't dilute it.

// ❌ Material Icons Filled.
// Reason: too heavy. Outlined fits warm minimal.

// ❌ Linear animations or duration < 100ms for any UI transition.
// Reason: feels robotic. Springs or nothing.

// ❌ Dynamic Color (Material You).
// Reason: see §12. Disabled for v1.

// ❌ Stack 3+ different font sizes in one screen.
// Reason: hierarchy clarity. Use typography roles, not arbitrary sizes.

// ❌ More than 2 colors competing for attention on one screen.
// Reason: warm-minimal is 95% neutral, 5% accent. Don't stack accents.

// ❌ Baby blue (tertiary) covering more than ~15% of any screen.
// Reason: baby blue is the differentiator, not the brand. It needs the warm-cream
//   foundation to feel pleasant. Overuse turns Putitdown into a cold "info app".

// ❌ Baby blue on primary CTAs or app bars.
// Reason: muddies the role hierarchy. Primary stays moss, tertiary stays accent.

// ❌ Custom icons for things Material Symbols Outlined already has.
// Reason: APK bloat + inconsistency with system.
```

---

## 14. Mood Reference Apps (for Claude Code visual reference, not direct copying)

When in doubt about a UI decision, look at:

- **One Sec** — best reference for the warm minimal foundation and overlay vibe
- **Opal** — closest to our overall feel; warm + a clear single accent
- **Duolingo** — reference only for the **streak celebration** moments, not overall aesthetic
- **Bear Notes** — typography hierarchy reference (especially for the streak display)
- **Apple Notes (dark mode)** — warm dark mode that doesn't feel cold

Don't copy. Internalize the vibe.