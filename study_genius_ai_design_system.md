---
name: "Study Genius AI — Obsidian Scholar"
description: "A dark-mode-first AI education design system pairing deep navy-black tonal surfaces with electric blue and purple accents for focused mobile learning."
---

## Overview

**Study Genius AI** is a futuristic, high-precision mobile learning companion designed for students tackling complex subjects, PDF textbooks, and step-by-step mathematics. The interface evokes focus, clarity, and intelligent capability—combining a deep navy-black canvas with crisp electric blue and purple accents.

The design follows a **Modern Tonal Dark UI** philosophy: instead of heavy drop shadows or harsh neon clutter, hierarchy is established through subtle surface-container elevation steps, generous rounded geometry tailored for Android mobile ergonomics, and crisp geometric typography.

## Colors

The palette is anchored in deep navy-black neutrals (`#0A0E1A` to `#313442`) to prevent eye strain during extended study sessions and avoid pure `#000000` halation. **Electric Blue** (`primary` / `primary-container`) drives primary actions, AI Teacher interactions, and active navigation states, while **Vibrant Purple** (`secondary` / `secondary-container`) highlights AI reasoning steps, math solver intelligence, and study milestones.

- **Background & Surface:** Deep navy-black (`#0A0E1A` lowest container, `#0F131F` base surface) with stepped tonal containers (`#171B28`, `#1B1F2C`, `#262A37`, `#313442`).
- **Primary (Electric Blue):** `#ADC6FF` for high-contrast interactive elements and `#4D8EFF` for vibrant filled action containers.
- **Secondary (Purple):** `#D0BCFF` for AI intelligence accents and `#571BC1` for rich purple containers.
- **Semantic Status:** Emerald `#34D399` for mastered concepts/correct steps, Amber `#FBBF24` for study streaks/warnings, and Coral `#FFB4AB` for errors.

```yaml
colors:
  primary: "#ADC6FF"
  on-primary: "#002E6A"
  primary-container: "#4D8EFF"
  on-primary-container: "#001C46"
  secondary: "#D0BCFF"
  on-secondary: "#3C0091"
  secondary-container: "#571BC1"
  on-secondary-container: "#E9DDFF"
  tertiary: "#FFB786"
  on-tertiary: "#502400"
  tertiary-container: "#DF7412"
  on-tertiary-container: "#351600"
  success: "#34D399"
  on-success: "#003824"
  warning: "#FBBF24"
  on-warning: "#3F2A00"
  error: "#FFB4AB"
  on-error: "#690005"
  error-container: "#93000A"
  on-error-container: "#FFDAD6"
  background: "#0F131F"
  on-background: "#DFE2F3"
  surface: "#0F131F"
  surface-dim: "#0F131F"
  surface-bright: "#353946"
  surface-container-lowest: "#0A0E1A"
  surface-container-low: "#171B28"
  surface-container: "#1B1F2C"
  surface-container-high: "#262A37"
  surface-container-highest: "#313442"
  on-surface: "#DFE2F3"
  surface-variant: "#424754"
  on-surface-variant: "#C2C6D6"
  outline: "#8C909F"
  outline-variant: "#424754"
  inverse-surface: "#DFE2F3"
  inverse-on-surface: "#2C303D"
  inverse-primary: "#005AC2"
```

## Typography

A technical, futuristic pairing built for high legibility on Android mobile displays: **Space Grotesk** for geometric headlines and display titles, **Ubuntu** for clean, humanist body copy and chat responses, and **Space Mono** for mathematical expressions, formulas, and numerical metrics.

```yaml
typography:
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Space Grotesk"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Space Grotesk"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Ubuntu"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Ubuntu"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.1px
  body-sm:
    fontFamily: "Ubuntu"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.2px
  label-lg:
    fontFamily: "Space Grotesk"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Space Grotesk"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.3px
  label-sm:
    fontFamily: "Space Grotesk"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.4px
  mono-lg:
    fontFamily: "Space Mono"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: 0px
  mono-md:
    fontFamily: "Space Mono"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Designed primarily for **Android mobile viewports (390px)** using a fluid single-column and 2-column card grid with `16px` horizontal page margins and a strict `4px` base spacing step.

- **Page Margins:** `16px` (`page-margin`) on mobile so cards have generous width without feeling cramped.
- **Section Rhythm:** `24px` (`section`) between major dashboard or view sections; `12px`–`16px` between sibling cards.
- **Bottom Navigation Clearance:** Persistent Android bottom navigation bars sit at `z-30` with `88px` bottom padding on `<main>` so scrollable content never hides behind navigation.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 28px
  page-margin: 16px
```

## Elevation & Depth

Hierarchy relies on **tonal surface layering** paired with **subtle ghost outlines** (`outline-variant` at low contrast) rather than heavy drop shadows.

- **Base Canvas:** `surface` (`#0F131F`) or `surface-container-lowest` (`#0A0E1A`).
- **Primary Cards & List Rows:** `surface-container-low` (`#171B28`) or `surface-container` (`#1B1F2C`) with a crisp `1px` `outline-variant/40` border.
- **Interactive / Elevated Elements:** `surface-container-high` (`#262A37`) for inputs, search bars, and active chips; `surface-container-highest` (`#313442`) for pressed or selected controls.
- **Floating Chrome:** Sticky headers and Android bottom navigation bars use solid `surface-container-low` with a subtle top/bottom `outline-variant/40` divider—never heavy glassmorphism blur.

## Shapes

Android-native rounded geometry creates a friendly yet futuristic feel. Cards and containers use generous corner radii, while nested elements step down proportionally (`inner ≈ outer − padding`).

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp, responsive, and purposeful. Tap feedback on mobile cards and buttons resolves in `120ms`, while panels and step-by-step reveals decelerate smoothly in `240ms`. Never animate layout geometry—only `transform`, `opacity`, and color.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone:** Encouraging, intelligent, and concise—like a sharp, patient tutor. Avoid marketing fluff or buzzwords.
- **Capitalisation:** Sentence case for body copy, chat prompts, and settings descriptions; Title Case for screen titles and primary feature names (`AI Teacher`, `PDF Library`, `Math Solver`, `Practice Tests`).
- **Action Labels:** Specific verb-led actions (`Ask AI Teacher`, `Upload PDF`, `Solve Equation`, `Start Practice`).
- **Numbers & Math:** Always apply `tabular-nums` for scores, page counts, timestamps, and step numbers.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Toggle** → `@components/toggle.html` — `toggle-standard`, `toggle-label`, `toggle-description`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
