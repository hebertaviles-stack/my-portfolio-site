---
name: Executive Precision
colors:
  surface: '#051424'
  surface-dim: '#051424'
  surface-bright: '#2c3a4c'
  surface-container-lowest: '#010f1f'
  surface-container-low: '#0d1c2d'
  surface-container: '#122131'
  surface-container-high: '#1c2b3c'
  surface-container-highest: '#273647'
  on-surface: '#d4e4fa'
  on-surface-variant: '#c6c6cd'
  inverse-surface: '#d4e4fa'
  inverse-on-surface: '#233143'
  outline: '#909097'
  outline-variant: '#45464d'
  surface-tint: '#bec6e0'
  primary: '#bec6e0'
  on-primary: '#283044'
  primary-container: '#0f172a'
  on-primary-container: '#798098'
  inverse-primary: '#565e74'
  secondary: '#4edea3'
  on-secondary: '#003824'
  secondary-container: '#00a572'
  on-secondary-container: '#00311f'
  tertiary: '#c4c7c9'
  on-tertiary: '#2d3133'
  tertiary-container: '#15181a'
  on-tertiary-container: '#7e8183'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#e0e3e5'
  tertiary-fixed-dim: '#c4c7c9'
  on-tertiary-fixed: '#191c1e'
  on-tertiary-fixed-variant: '#444749'
  background: '#051424'
  on-background: '#d4e4fa'
  surface-variant: '#273647'
typography:
  headline-xl:
    fontFamily: Inter
    fontSize: 64px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  headline-xl-mobile:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '800'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1200px
  section-gap: 128px
  gutter: 24px
  margin-mobile: 20px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

This design system is built for a high-end professional portfolio that balances executive authority with modern creative flair. The brand personality is confident, precise, and understated. It targets high-value clients and recruiters who prioritize clarity and results over decorative flourish.

The design style is a hybrid of **Minimalism** and **Modern Corporate**. It utilizes generous whitespace to let work samples breathe, while employing sharp, high-contrast accents to guide the user's eye to key conversion points. The emotional response should be one of immediate trust, technical competence, and effortless sophistication.

## Colors

The palette is anchored in a deep, nocturnal Navy (`#0F172A`) to establish a premium, "dark mode" foundation. This provides a sophisticated backdrop that makes imagery and text pop.

- **Primary (Deep Navy):** Used for the main background and deep structural elements.
- **Secondary (Emerald Accent):** Used sparingly for high-impact actions, active states, and focus indicators. This color represents growth and precision.
- **Tertiary (Cloud White):** Reserved for primary headings and body text to ensure maximum readability against the dark background.
- **Neutral (Slate):** Used for secondary text, borders, and UI metadata to create a clear hierarchy.

## Typography

The design system relies exclusively on **Inter** to maintain a systematic, utilitarian aesthetic. The type scale is aggressive, creating a clear distinction between the "big ideas" (Headlines) and the "details" (Body).

For large display text, use the `headline-xl` with tight letter spacing to create a dense, impactful visual block. For body copy, prioritize line height to ensure long-form project descriptions remain legible. All labels and overlines should use the `label-sm` style with increased letter spacing for a refined, technical look.

## Layout & Spacing

This design system uses a **fixed grid** model for desktop, centered within the viewport to maintain a sense of focus and control. 

- **Desktop:** 12-column grid, 1200px max-width, 24px gutters. Sections are separated by a massive `section-gap` (128px) to reinforce the one-page narrative structure.
- **Mobile:** Single column layout with 20px side margins. Padding is reduced to `stack-lg` between vertical elements.
- **Rhythm:** Use a strict 8px base unit for all internal component spacing (padding, gaps).

## Elevation & Depth

To maintain a modern, flat aesthetic, this design system avoids traditional drop shadows. Instead, it utilizes **Tonal Layers** and **Low-contrast Outlines**.

1.  **Level 0 (Base):** Deep Navy (`#0F172A`).
2.  **Level 1 (Cards/Surface):** A slightly lighter tint of the background or a 1px border using `#1E293B`.
3.  **Level 2 (Interactive):** When hovered, elements should not lift; instead, they should trigger a secondary color border or a subtle background shift.

Glassmorphism is used exclusively for the global navigation bar, featuring a 12px backdrop blur and 10% white opacity to maintain context as the user scrolls through work samples.

## Shapes

The shape language is **Soft** (0.25rem/4px). This minimal rounding keeps the interface looking professional and architecturally sound without the "bubbly" feel of consumer apps. 

- **Buttons & Inputs:** Use the standard 4px radius.
- **Project Cards:** Use `rounded-lg` (8px) to distinguish content blocks from UI controls.
- **Avatars:** Circular (full pill) to provide a single point of organic contrast in a geometric layout.

## Components

### Buttons
- **Primary:** Solid Emerald background with Navy text. No border. 4px radius.
- **Secondary:** Transparent background with a 1px Slate border. Emerald text on hover.
- **Text:** Uppercase labels with a subtle underline that expands on hover.

### Cards (Project Showcase)
Cards should feature full-width imagery with a 1px interior border. Titles should be `headline-md`. Metadata (year, role) should use `label-sm` in Slate. On hover, the image should subtly scale (1.05x) within its container.

### Input Fields
Darker than the background. 1px border in Slate. Focus state: Border changes to Emerald with a subtle outer glow (0px 0px 0px 2px Emerald at 20% opacity).

### Chips (Skills/Tags)
Small, low-contrast pills. Navy background with a 1px Slate border. Text in Slate `label-sm`.

### Section Headers
Always preceded by a numeric indicator (e.g., "01.") in Emerald. The main title uses `headline-lg` in Cloud White, followed by a horizontal rule that extends to the edge of the grid.