---
name: "Apex Lane — Motorsport Arcade"
description: "High-contrast motorsport red and signal green vertical racing UI with chamfered sport HUD pills and crisp condensed telemetry."
---

## Overview

Apex Lane is a vertical 2-way highway bike-racing arcade game built for quick mobile sessions. The visual language pairs high-contrast motorsport red and signal green accents against crisp daylight surfaces and dark asphalt road lanes, giving players instant peripheral readability at high speed.

## Colors

The palette anchors on Motorsport Red (`#C8102E` / `#9E001F`) for primary race actions and danger cues, paired with Signal Green (`#006E24` / `#51E169`) for boost readiness and safe lane indicators, and Deep Cyan (`#005468` / `#82D1ED`) for shield and invisibility power-ups.

- **Primary:** High-energy motorsport red for start triggers, speed-boost states, and crash alerts.
- **Secondary:** Signal green for coin multipliers, active boosts, and traffic-clear cues.
- **Tertiary:** Cool telemetry cyan for shield and invisibility power-up timers.

```yaml
colors:
  gold: "#FFB800"
  asphalt: "#23262B"
  light:
    primary: "#9E001F"
    on-primary: "#FFFFFF"
    primary-container: "#C8102E"
    on-primary-container: "#FFDAD8"
    secondary: "#006E24"
    on-secondary: "#FFFFFF"
    secondary-container: "#70FF82"
    on-secondary-container: "#007527"
    tertiary: "#005468"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#006E87"
    on-tertiary-container: "#B6EBFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFF8F7"
    on-background: "#281717"
    surface: "#FFF8F7"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF0EF"
    surface-container: "#FFE9E8"
    surface-container-high: "#FFE1E0"
    surface-container-highest: "#FBDBDA"
    on-surface: "#281717"
    on-surface-variant: "#5C403F"
    outline: "#906F6E"
    outline-variant: "#E5BDBB"
  dark:
    primary: "#FFB3B1"
    on-primary: "#680011"
    primary-container: "#C8102E"
    on-primary-container: "#FFDAD8"
    secondary: "#51E169"
    on-secondary: "#00390F"
    secondary-container: "#00B040"
    on-secondary-container: "#003A0F"
    tertiary: "#82D1ED"
    on-tertiary: "#003543"
    tertiary-container: "#006E87"
    on-tertiary-container: "#B6EBFF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#1F0F0F"
    on-background: "#FBDBDA"
    surface: "#1F0F0F"
    surface-container-lowest: "#190A0A"
    surface-container-low: "#281717"
    surface-container: "#2C1B1B"
    surface-container-high: "#382525"
    surface-container-highest: "#43302F"
    on-surface: "#FBDBDA"
    on-surface-variant: "#E5BDBB"
    outline: "#AC8887"
    outline-variant: "#5C403F"
```

## Typography

**Barlow Condensed** delivers tall, racing-bib impact for titles and score callouts. **Lexend** keeps overlay instructions and power-up labels effortless to scan, while **Red Hat Mono** locks speedometer, coin, and timer digits to a tabular grid.

```yaml
typography:
  display-lg:
    fontFamily: "Barlow Condensed"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Barlow Condensed"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Barlow Condensed"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: 0px
  headline-lg-mobile:
    fontFamily: "Barlow Condensed"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: 0px
  title-md:
    fontFamily: "Barlow Condensed"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0.2px
  body-md:
    fontFamily: "Lexend"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Lexend"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Red Hat Mono"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.4px
  mono-md:
    fontFamily: "Red Hat Mono"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Mobile-first full-bleed 390x884 viewport. The racing canvas fills 100% of the screen, with a top-docked telemetry cluster inset by 12px and a bottom thumb-zone control bar. A strict 4px/8px grid keeps HUD pills aligned.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  2xl: 32px
```

## Elevation & Depth

Chamfered Sport surfaces rely on crisp 2px outlines (`outline-variant` or `primary`) and subtle, tight tinted drop shadows (`0 4px 12px rgba(40, 23, 23, 0.14)`) rather than heavy blurs, keeping overlays legible over moving traffic.

## Shapes

HUD pills, power-up badges, and start/crash modal cards use a 12px radius (`md`) for a fast, chamfered sport silhouette, while action buttons use 12px with full-pill status indicators (`9999px`) for timers.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

HUD feedback is immediate (100ms ease-out) for button presses and power-up activation, while modal overlays enter in 220ms with a decelerating curve. All game-loop animations run on the HTML5 Canvas at 60fps.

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
    duration: 140ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

Direct, punchy motorsport copy in sentence case. Use action verbs on triggers ("Start Race", "Ride Again", "Boost"). Keep telemetry labels short ("SPD", "COINS", "DIST") with tabular monospace figures.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
