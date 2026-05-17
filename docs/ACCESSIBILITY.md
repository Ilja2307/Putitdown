# Accessibility (Mainstream UX Hygiene)

> Putitdown's core concept (visual mascot, scrolling-shaming, streak gamification) is visually-driven. Screen-reader users aren't a meaningful audience for v1.
>
> This document keeps only the accessibility basics that benefit our actual mainstream users: people with thick fingers, people in their 40s who set system font to 1.3x, people with motion sensitivity. These cost near-zero engineering time when done right from the start.

---

## 1. Five Things That Actually Matter

### 1.1 Text uses `sp`, never `dp`

```kotlin
// ✅ Yes — scales with system font setting
Text(fontSize = 18.sp)

// ❌ No — ignores user preference
// (Compose blocks dp on Text anyway, but the rule extends to custom layouts)
```

### 1.2 Material 3 color scheme + system dark mode

Use `MaterialTheme.colorScheme.*` tokens, never raw hex. Dark mode follows system setting automatically — no in-app toggle needed for v1.

```kotlin
// ✅ Yes
Text(color = MaterialTheme.colorScheme.onSurface)

// ❌ No
Text(color = Color(0xFF202020))
```

Material 3's default schemes meet WCAG AA contrast. We get this for free.

### 1.3 Touch targets ≥ 48dp

Material 3 components default to 48dp. The only places we need to be explicit:

- Checkboxes in the tracked-apps picker → wrap each row in `Modifier.heightIn(min = 48.dp).clickable {}` so the entire row is tappable, not just the 24dp checkbox.
- Custom icon buttons → use `IconButton` (48dp) not raw `Icon` with `Modifier.clickable`.

### 1.4 Respect reduced motion

The breathing-circle animation in the overlay is exactly the kind of 4-second pulse that triggers nausea for users with vestibular disorders. They've enabled "Reduce motion" in system settings for a reason. We honor it.

```kotlin
@Composable
fun isReduceMotionEnabled(): Boolean {
    if (Build.VERSION.SDK_INT < Build.VERSION_CODES.S) return false
    val context = LocalContext.current
    val am = context.getSystemService(Context.ACCESSIBILITY_SERVICE) as AccessibilityManager
    return am.isReduceMotionEnabled
}

@Composable
fun BreathingCircle() {
    if (isReduceMotionEnabled()) {
        StaticCircle()  // no animation
        return
    }
    AnimatedPulseCircle()
}
```

One helper function. Applies to: breathing-circle animation (overlay), mascot entrance animation (Day-0 tutorial), streak-number count-up (Main Screen). Other animations are subtle enough to stay.

### 1.5 Mascot states distinguishable without color

This is a **mascot-research skill constraint**, not UI-code work. The skill (`docs/QUOTES_AND_MASCOT.md` §3, Step 3) explicitly requires:

- Body language / posture differs across the 6 states (crossed arms for huffy, slumped for sad, etc.)
- Facial expression differs (eyebrow position, mouth corners)
- Not relying purely on color shifts

Quick check during asset selection: load the 6 SVGs into a color-blindness simulator (e.g., Sim Daltonism). All 6 should remain distinguishable as their specific state.

Costs 5 minutes during the mascot-selection task. Zero engineering elsewhere.

---

## 2. Font Scaling at 1.5x (Realistic Edge)

The overlay layout is the most fragile. At 1.5x font scale on a 360dp-wide phone, the 12-word quote could wrap to 4 lines.

Strategy already documented in `docs/OVERLAY_AND_RELIABILITY.md` §7.2: shrink mascot from 200dp to 150dp when `LocalConfiguration.current.fontScale >= 1.5f`, and wrap the overlay column in `verticalScroll(rememberScrollState())`.

This is the only screen we explicitly handle. Other screens use standard scrolling Column / LazyColumn and adapt naturally.

---

## 3. Test Approach

No automated a11y tests. During Task 14 final polish, manually verify:

- [ ] Overlay at system font scale 1.5x — quote readable, dismiss button reachable.
- [ ] System dark mode — every screen still looks right.
- [ ] Reduce-motion enabled in system settings → breathing animation is static.
- [ ] Tracked-apps picker rows tap reliably (full-row hit zone).
- [ ] 6 mascot SVGs pass a color-blindness simulator check.

5 minutes total. Done.

---

## 4. Forbidden Patterns

```kotlin
// ❌ Do not use .dp for text sizing.
// Reason: defeats system font scaling.

// ❌ Do not hardcode hex colors for theme-able UI.
// Reason: breaks dark mode + Material 3 dynamic theming.

// ❌ Do not communicate critical state via color alone.
// Reason: 8% color blindness; pair color with icon, text, or shape difference.

// ❌ Do not skip the reduce-motion check on the breathing animation.
// Reason: motion sensitivity is real; the check is a 1-line helper.
```

---

## 5. What This Document Intentionally Doesn't Cover

- TalkBack content descriptions on every element
- Switch Access focus management
- Voice Access labeling
- Heading semantics for screen-reader navigation
- Accessibility Scanner runs
- Lockscreen notification screen-reader handling
- Custom semantics modifiers beyond what Material 3 provides

These are real accessibility concerns for apps with screen-reader audiences. Putitdown's concept (visual mascot, scrolling-shaming) doesn't have such an audience. If v2.0 monetization brings a meaningful screen-reader user base, this document grows. For v1, no.