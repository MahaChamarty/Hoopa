---
name: "Hoopa Academic Light"
description: "Calm, trustworthy Material 3 mobile design system for Hoopa, an academic lecture recording and structured PDF note-taking app with multilingual support."
---

## Overview

Hoopa is designed for university students who need a calm, focused, and dependable companion during live lectures. Grounded in Android Material 3 principles, the system pairs a deep academic indigo primary with a soft teal accent over a warm, paper-like off-white canvas. Generous spacing, large one-handed touch targets (minimum 48px), and soft rounded cards reduce cognitive load so students can start a background recording in one tap and review structured, multilingual PDF notes without distraction.

## Colors

The palette uses a deep academic indigo (`#141E6B` / `#2D3682`) to convey trust and focus, paired with a soft teal (`#00696B` / `#D7F4F4`) for secondary accents, active indicators, and concept highlights. Surfaces sit on a warm off-white paper ground (`#FAF8F5`) with crisp white (`#FFFFFF`) elevated cards and PDF document pages. Semantic status colors are reserved strictly for recording state, offline alerts, audio warnings, and error recovery.

- **Primary:** Deep indigo for primary actions, active navigation, and brand identity.
- **Secondary:** Soft teal for accents, active recording states, and concept chips.
- **Surface:** Warm off-white background with tonal container steps for clear hierarchy.
- **Semantic:** Amber warning for low-audio and offline states, emerald for ready/saved states, and crimson for failed states or destructive actions.

```yaml
colors:
  warning: "#855300"
  on-warning: "#FFFFFF"
  warning-container: "#FFF3D6"
  on-warning-container: "#5C3800"
  success: "#146C2E"
  on-success: "#FFFFFF"
  success-container: "#E0F4E4"
  on-success-container: "#0D4D20"
  light:
    primary: "#141E6B"
    on-primary: "#FFFFFF"
    primary-container: "#E0E2FF"
    on-primary-container: "#141E6B"
    secondary: "#00696B"
    on-secondary: "#FFFFFF"
    secondary-container: "#D2F2F2"
    on-secondary-container: "#004F51"
    tertiary: "#431E00"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#FFE8D6"
    on-tertiary-container: "#4F2500"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FAF8F5"
    on-background: "#1B1B20"
    surface: "#FAF8F5"
    surface-dim: "#E8E4DB"
    surface-bright: "#FAF8F5"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F4F1EB"
    surface-container: "#EFECE4"
    surface-container-high: "#E8E4DB"
    surface-container-highest: "#E0DCD2"
    on-surface: "#1B1B20"
    surface-variant: "#E6E3DC"
    on-surface-variant: "#49474F"
    outline: "#76747D"
    outline-variant: "#D5D1C8"
    inverse-surface: "#303035"
    inverse-on-surface: "#F2EFF7"
    inverse-primary: "#BDC2FF"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#BDC2FF"
    on-primary: "#1E2774"
    primary-container: "#2D3682"
    on-primary-container: "#DFE0FF"
    secondary: "#72D6D8"
    on-secondary: "#003738"
    secondary-container: "#004F51"
    on-secondary-container: "#8FF3F4"
    tertiary: "#FFB784"
    on-tertiary: "#4F2500"
    tertiary-container: "#643000"
    on-tertiary-container: "#FFDCC6"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#131318"
    on-background: "#E4E1E9"
    surface: "#131318"
    surface-dim: "#131318"
    surface-bright: "#39393E"
    surface-container-lowest: "#0D0E13"
    surface-container-low: "#1B1B20"
    surface-container: "#1F1F24"
    surface-container-high: "#29292F"
    surface-container-highest: "#34343A"
    on-surface: "#E4E1E9"
    surface-variant: "#464651"
    on-surface-variant: "#C6C5D3"
    outline: "#908F9C"
    outline-variant: "#464651"
    inverse-surface: "#E4E1E9"
    inverse-on-surface: "#303035"
    inverse-primary: "#4E58A5"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

Hoopa uses **Noto Sans** across all headline and body roles for a clean, neutral academic voice that pairs seamlessly with **Noto Sans Telugu** and **Noto Sans Devanagari** for mixed-script lecture notes. **Source Code Pro** is used for recording timers, formulas, and technical notation.

```yaml
typography:
  display-lg:
    fontFamily: "Noto Sans"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Noto Sans"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Noto Sans"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Noto Sans"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Noto Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Noto Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Noto Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0.15px
  body-md:
    fontFamily: "Noto Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0.15px
  label-lg:
    fontFamily: "Noto Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Noto Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.3px
  label-sm:
    fontFamily: "Noto Sans"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.4px
  mono-lg:
    fontFamily: "Source Code Pro"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 36px
    letterSpacing: 0px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Hoopa uses a single-column mobile fluid layout (390px target viewport) optimized for one-handed thumb reach. Page margins are 16px (`page-margin`), cards use generous internal padding (`gutter-md` / `gutter-lg`), and interactive controls maintain at least 48px touch targets.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 28px
  page-margin: 16px
```

## Elevation & Depth

Hoopa relies on **Tonal Layers** (warm off-white ground `#FAF8F5` with `#FFFFFF` or `#F4F1EB` cards) paired with subtle `outline-variant` hairline borders (`1px`) for crisp separation without heavy shadows. Only floating action buttons and modal dialogs use soft, diffused ambient elevation.

## Shapes

Material 3 rounded geometry gives Hoopa a friendly, approachable academic feel. Cards use `lg` (16px) or `xl` (20px) corners, buttons and chips use `full` (pill) or `md` (12px) corners, and PDF document pages use `md` (12px) corners.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 20px
  2xl: 28px
  full: 9999px
```

## Motion & Micro-interaction

Motion is calm and purposeful, supporting focus without distraction. Interactive press states respond in `100ms`, while dialogs and tab transitions decelerate smoothly over `220ms`. Audio level meters animate smoothly without jarring jumps.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Calm, academic, and reassuring. Clear, concise instructions without buzzwords.
- **Capitalisation:** Sentence case for all headings, buttons, chips, and labels (e.g., "Add subject", "Notes ready", "Audio is too quiet - move the phone closer").
- **Terminology:** Consistently use "Subject" (for course folders), "Lecture" / "Notes" (for recorded documents), and "My notes" (for personal annotations).
- **Button and action labels:** Action-oriented verb phrases ("Add subject", "Retry", "Export with my notes", "Delete all data").
- **Numbers and dates:** Use tabular numerals for timers and document counts, and concise day-month formats (e.g., `14 Feb`, `24 Feb`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
