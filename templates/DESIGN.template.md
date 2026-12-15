# DESIGN.md — [project name]

The durable visual contract. Every later phase (surfaces, code, Penpot, critic gates) reads this file. Rules: cross-links use reference syntax `{colors.primary}`; every value is hex/sRGB (no oklch/P3); prose explains WHY and when-to-use, not just values. Zero raw hex in component sections — components reference tokens only.

## 1. Overview
[The visual world in a paragraph: POV, surface MODE (Persuade/Operate/Read/Experience), what this product feels like, anti-references (what it is NOT).]

## 2. Colors
Tokens with roles, hex values, and when-to-use for each. 1 primary + 1 accent + 2 neutrals maximum (surfaces like cards may be noted separately).
- `colors.primary` = **#hex** — [when to use, WHY]
- `colors.accent` = **#hex** — [when to use, WHY; contrast duty: body text on accent must pass 4.5:1]
- `colors.neutral-ink` / `colors.neutral-bg` = **#hex** / **#hex** — [roles]
- [semantic states: success/warning/error/danger + disabled/skeleton, hex each]

## 3. Typography
- Display: [family] — [where] · Body: [family] — [where] · Numerals/data: [family or same] (1 display + 1 body total)
- Type scale: [size ramp with px/rem, line-heights, weights used]
- Rules: [max sizes, tracking, when display font is allowed]

## 4. Layout
[Grid/density model, spacing rhythm (spacing tokens), max widths, responsive breakpoints behavior, mobile chrome rules]

## 5. Elevation & Depth
[Depth model (flat/hairline/shadow ramp), when elevation is used, shadow tokens if any]

## 6. Shapes
[Radii scale with px values + rule of use, border style, corner treatment]

## 7. Components
[Per component family (buttons, inputs, cards, tables, nav, modals...): anatomy + style expressed ONLY via tokens ({colors.primary}, {radii.md}...) + states (hover/active/disabled/focus-visible). Reference the surface MODE for interaction density.]

## 8. Do's and Don'ts
[Explicit guardrails: banned patterns (category-default AI tells), contrast floor, no raw hex, vibrancy device use limits, motion limits]
