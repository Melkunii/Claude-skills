---
name: ui-ux-pro-max
description: >
  Comprehensive UI/UX quality system. Covers design direction, interface polish,
  design-system generation and audit, production motion, and WCAG 2.2 accessibility.
  Use when building, reviewing, or improving any web or native UI — from a single
  component to a full product.
origin: community
composed-from:
  - make-interfaces-feel-better (ECC community)
  - frontend-design-direction (ECC community)
  - design-system (ECC)
  - motion-ui (ECC)
  - accessibility (ECC)
  - web/design-quality (ECC)
---

# UI/UX Pro Max

A single skill that wires together all layers of quality UI/UX work: direction,
polish, systems, motion, and accessibility. Use it from first sketch to
production audit.

---

## When to Use

- Starting a new page, component, dashboard, or product UI.
- Reviewing a UI that "feels off" but you can't pinpoint why.
- Auditing for accessibility, design-system drift, or motion quality.
- Before or during a redesign — to understand what you have and what to change.
- Any time the output needs to look like a real product, not a template.

---

## Part 1 — Design Direction

Before writing a single line of code, choose a direction:

| Question | Why it matters |
|----------|----------------|
| **Purpose** — what job does this interface do? | Shapes density, layout, and hierarchy. |
| **Audience** — who repeats this workflow daily? | Determines what they need to scan first. |
| **Tone** — utilitarian / editorial / playful / industrial / refined / maximal / minimal? | Drives typography, color, and motion choices. |
| **Memorable detail** — one idea that makes it feel intentional. | Distinguishes it from template output. |
| **Constraints** — framework, a11y, performance, existing tokens? | Keeps direction achievable. |

Match direction to domain:
- SaaS operations tools: dense, quiet, scannable — repeated daily use wins over expressiveness.
- Portfolio / launch / editorial: expressive — visual character is the product.
- Never force a landing-page composition onto a tool that gets used every day.

### Anti-Patterns — Direction

- Do not default to "clean and minimal" — choose a specific direction.
- Do not use purple-to-blue gradients, decorative blobs, or oversized hero cards unless they serve a clear purpose.
- Do not hide the primary workflow behind generic marketing sections.
- Do not add a new design dependency for a flourish that doesn't pay for itself.

---

## Part 2 — Interface Polish

### Concentric Radius

For nested rounded surfaces:

```
outer radius = inner radius + padding
```

When padding is large, treat layers as separate surfaces rather than forcing
the math. The goal is optical coherence.

### Optical Alignment

Geometric centering ≠ visual centering. Icon buttons, triangles, arrows, and
asymmetric glyphs often need a pixel-level offset. Fix the SVG when possible;
otherwise adjust with margin or padding.

### Shadows and Borders

- Borders → separation and focus rings.
- Layered shadows → depth on cards, buttons, dropdowns, popovers.
- Keep shadows transparent and subtle enough to work across backgrounds.

### Text Wrapping

```css
/* Headings and short titles */
h1, h2, h3 { text-wrap: balance; }

/* Captions, descriptions, short body */
p, li, figcaption { text-wrap: pretty; }

/* Prices, counters, timers, tables */
.numeric { font-variant-numeric: tabular-nums; }
```

Never apply `balance` or `pretty` to long prose, code, or preformatted content.

### Font Smoothing (macOS)

```css
html {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
```

### Image Outlines

```css
img {
  outline: 1px solid rgba(0, 0, 0, 0.1);
  outline-offset: -1px;
}
@media (prefers-color-scheme: dark) {
  img { outline-color: rgba(255, 255, 255, 0.1); }
}
```

Use neutral alpha outlines. Do not tint image outlines with the brand palette.

### Hit Areas

Interactive controls need at least a 40×40 px hit area (44×44 px preferred).
Expand with a pseudo-element when the visible element is smaller; do not let
expanded areas overlap.

### Transition Scope

```css
/* Never */
.button { transition: all 150ms; }

/* Always */
.button {
  transition-property: transform, background-color, box-shadow;
  transition-duration: 150ms;
  transition-timing-function: ease-out;
}
```

Use `will-change` only for first-frame stutter on `transform`, `opacity`, or
`filter`. Never `will-change: all`.

### Polish Checklist

- [ ] Nested rounded elements are optically coherent.
- [ ] Icons are visually centered.
- [ ] Buttons/cards/popovers use borders or shadows for the right reason.
- [ ] Headings and short text avoid awkward wrapping.
- [ ] Dynamic numbers use `tabular-nums`.
- [ ] Images have neutral outlines where needed.
- [ ] Enter and exit animations are split, subtle, and interruptible.
- [ ] Buttons have tactile active states without exaggerated motion.
- [ ] `transition: all` and `will-change: all` are absent.
- [ ] Small controls still have ≥ 40 px hit areas.

---

## Part 3 — Design System

### Mode A: Generate

1. Scan CSS / Tailwind / styled-components for existing patterns.
2. Extract: colors, typography, spacing, border-radius, shadows, breakpoints.
3. Research 2–3 reference products in the same domain.
4. Propose a design token set (CSS custom properties + JSON).
5. Generate `DESIGN.md` with rationale for each decision.
6. Create a self-contained `design-preview.html`.

### Mode B: Audit (score 0–10 per dimension)

| Dimension | What to check |
|-----------|---------------|
| Color consistency | Using the defined palette vs. random hex values |
| Typography hierarchy | Clear h1 > h2 > h3 > body > caption |
| Spacing rhythm | 4 / 8 / 16 px scale or arbitrary values |
| Component consistency | Similar elements look and behave similarly |
| Responsive behavior | Fluid at all breakpoints |
| Dark mode completeness | Complete or half-done |
| Animation quality | Purposeful, not gratuitous |
| Accessibility | Contrast ratios, focus states, touch targets |
| Information density | Cluttered vs. clean |
| Polish | Hover, loading, and empty states designed |

Each scored dimension gets specific examples and a fix with exact `file:line`.

### Mode C: AI-Slop Detection

Flag and fix:
- Gratuitous gradients everywhere.
- Default purple-to-blue palette.
- Purposeless glassmorphism cards.
- Rounded corners on elements that shouldn't be rounded.
- Excessive scroll animations.
- Generic hero with centered text over a stock gradient.
- Zero-personality sans-serif stack.

### Anti-Template Policy

Do not ship generic template-looking UI. Every meaningful frontend surface
must demonstrate **at least four** of these qualities:

1. Clear hierarchy through scale contrast.
2. Intentional spacing rhythm — not uniform padding everywhere.
3. Depth or layering through overlap, shadows, surfaces, or motion.
4. Typography with character and a real pairing strategy.
5. Color used semantically, not just decoratively.
6. Hover, focus, and active states that feel designed.
7. Grid-breaking editorial or bento composition where appropriate.
8. Texture, grain, or atmosphere when it fits the direction.
9. Motion that clarifies flow, not distracts.
10. Data visualization treated as part of the design system.

---

## Part 4 — Motion System

### Motion Tokens

```ts
// motionTokens.ts
export const motionTokens = {
  duration: { fast: 0.18, normal: 0.35, slow: 0.6 },
  easing: {
    smooth: [0.22, 1, 0.36, 1] as [number, number, number, number],
    sharp:  [0.4,  0, 0.2, 1] as [number, number, number, number],
  },
  distance: { sm: 8, md: 16, lg: 24 },
}
```

### When Motion Is Justified

Only use motion when it does one of these:
- Guides attention (onboarding, key action).
- Communicates state (loading → loaded, open → closed, error).
- Preserves spatial continuity (navigation, layout shift).

If it does none of these → remove it.

### Performance Rules

Safe to animate: `transform`, `opacity`.  
Avoid animating: `width`, `height`, `top`, `left`.

### Accessibility

```tsx
import { useReducedMotion } from "motion/react"

export function FadeIn() {
  const reduce = useReducedMotion()
  return (
    <motion.div
      initial={{ opacity: 0, y: reduce ? 0 : 24 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: reduce ? 0.1 : 0.35, ease: [0.22, 1, 0.36, 1] }}
    />
  )
}
```

```css
@media (prefers-reduced-motion: reduce) {
  * { transition-duration: 0.01ms !important; animation-duration: 0.01ms !important; }
}
```

### AnimatePresence `mode`

| Mode | When to use |
|------|-------------|
| `"wait"` | Exit finishes before enter starts — modals, toasts, page transitions. |
| `"sync"` | Overlap is intentional — crossfade carousels only. |
| `"popLayout"` | Exiting element removed from flow immediately — lists, tabs, dismissible cards. |

Always specify `mode` explicitly.

### Device Adaptation

```ts
const isLowEnd =
  typeof navigator !== "undefined" && (
    (navigator.deviceMemory !== undefined && navigator.deviceMemory <= 2) ||
    (navigator.deviceMemory === undefined && navigator.hardwareConcurrency <= 4)
  )
const duration = isLowEnd ? 0.2 : 0.4
```

### Motion Anti-Patterns

- Animating layout properties (`width`, `height`, `top`, `left`).
- Infinite animations with no state meaning.
- `staggerChildren` > 0.1 s — feels sluggish.
- Omitting `mode` on `AnimatePresence`.
- Using motion purely for decoration.
- `layout` prop on large or full-viewport containers.

### Motion QA Checklist

- [ ] No CLS.
- [ ] Keyboard interaction still works.
- [ ] Focus trapped in modals; restored on close.
- [ ] `AnimatePresence mode` set explicitly everywhere.
- [ ] `useReducedMotion` + CSS media query both honored.
- [ ] No hydration warnings in Next.js.
- [ ] Animations stop cleanly on unmount.

---

## Part 5 — Accessibility (WCAG 2.2 AA)

### POUR Framework

| Principle | Core requirement |
|-----------|-----------------|
| Perceivable | Text alternatives, 4.5:1 contrast (normal text) / 3:1 (large/UI), reflow to 400% zoom. |
| Operable | All controls keyboard-reachable, 24×24 px min target (SC 2.5.8), visible focus (SC 2.4.11). |
| Understandable | Consistent navigation, descriptive error messages, no redundant entry (SC 3.3.7). |
| Robust | Correct Name/Role/Value, `aria-live` for dynamic updates. |

### Cross-Platform Mapping

| Feature | Web | iOS (SwiftUI) | Android (Compose) |
|---------|-----|---------------|-------------------|
| Label | `aria-label` / `<label>` | `.accessibilityLabel()` | `contentDescription` |
| Hint | `aria-describedby` | `.accessibilityHint()` | `semantics { stateDescription }` |
| Role | `role="button"` | `.accessibilityAddTraits(.isButton)` | `semantics { role = Role.Button }` |
| Live updates | `aria-live="polite"` | `.accessibilityLiveRegion(.polite)` | `semantics { liveRegion = LiveRegionMode.Polite }` |

### Anti-Patterns

- `<div>` used as a button without `role` and keyboard support.
- Error state indicated only by color change.
- Modal that doesn't trap focus.
- Icon-only button with no text label.

### Accessibility Checklist

- [ ] Interactive elements ≥ 24×24 px (Web) or ≥ 44×44 pt (Native).
- [ ] Focus indicators clearly visible and high-contrast.
- [ ] Modals contain focus while open; release on `Escape` or close button.
- [ ] Dropdowns restore focus to trigger element on close.
- [ ] Forms provide text-based error suggestions.
- [ ] All icon-only buttons have a descriptive label.
- [ ] Content reflows at 400% zoom without horizontal scroll.
- [ ] No color-only meaning anywhere.

---

## Full Review Output Format

When auditing or reviewing, report findings as:

```
### [Component or Page Name]

**Direction**: <direction used or recommended>

| Layer | Issue | Fix | File:Line |
|-------|-------|-----|-----------|
| Polish | `transition: all` on .button | Use explicit properties | src/Button.tsx:34 |
| Motion | Missing `mode` on AnimatePresence | Add `mode="wait"` | src/Modal.tsx:12 |
| A11y | Icon-only close button, no label | Add aria-label="Close" | src/Modal.tsx:28 |
| System | Arbitrary hex #3a7bd5 outside tokens | Map to --color-primary | src/Card.tsx:8 |

**Score**: Polish 7/10 · System 5/10 · Motion 8/10 · A11y 6/10
```

Omit layers that are clean. Include the full file path whenever possible.
