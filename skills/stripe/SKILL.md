---
name: stripe-ui-skills
description: "Stripe's UI design system for styling dashboards, payment forms, and data-heavy interfaces with clean typography. Use when building Stripe-inspired UIs, fintech dashboards, SaaS billing pages, or modern minimalist interfaces — light mode, Inter font, 4px grid."
license: MIT
metadata:
  author: design-skills
  version: "1.0.0"
  source: https://stripe.com
---

# Stripe UI Skills

Opinionated constraints for building Stripe-style interfaces with AI agents.

## When to Apply

Reference these guidelines when:
- Building light-mode interfaces
- Creating Stripe-inspired design systems
- Implementing UIs with Inter font and 4px grid

## Colors

- SHOULD use light backgrounds for primary surfaces
- MUST use `#F2F6F9` as page background (`surface-base`)
- MUST use `#517BDF` for primary actions and focus states (`accent`)
- SHOULD limit color palette to essential semantic tokens
- MUST maintain text contrast ratio of at least 4.5:1 for accessibility

### Semantic Tokens

| Token | HEX | RGB | Usage |
|-------|-----|-----|-------|
| `surface-base` | #F2F6F9 | rgb(242,246,249) | Page background |
| `surface-raised` | #071A34 | rgb(7,26,52) | Cards, modals, raised surfaces |
| `text-primary` | #9DA1A9 | rgb(157,161,169) | Headings, body text |
| `text-secondary` | #B1BCC7 | rgb(177,188,199) | Secondary, muted text |
| `text-tertiary` | #737883 | rgb(115,120,131) | Additional text |
| `border-default` | #131E2B | rgb(19,30,43) | Subtle borders, dividers |
| `success` | #75B88A | rgb(117,184,138) | Success states, confirmations |
| `accent` | #517BDF | rgb(81,123,223) | Primary actions, links, focus |
| `warning` | #FAE6C2 | rgb(250,230,194) | Warning states, cautions |
| `destructive` | #D29E79 | rgb(210,158,121) | Error states, delete actions |

### Quick Start

```css
:root {
  --surface-base: #F2F6F9;
  --surface-raised: #071A34;
  --text-primary: #9DA1A9;
  --text-secondary: #B1BCC7;
  --accent: #517BDF;
  --border-default: #131E2B;
  --radius-default: 22px;
  --font-family: 'Inter', sans-serif;
  --grid: 4px;
}
```

## Typography

- MUST use `Inter` as primary font family
- SHOULD use single font family for consistency
- MUST use `53px` / `700` for primary headings
- MUST use `28px` / `semi_bold` for body text
- SHOULD limit font weights to 3–4 for consistency
- MUST use `text-balance` for headings and `text-pretty` for body text
- SHOULD use `tabular-nums` for numeric data
- NEVER modify letter-spacing unless explicitly requested

### Text Styles

| Style | Font | Size | Weight | Color | Count |
|-------|------|------|--------|-------|-------|
| `heading-1` | Inter | 53px | 700 | #18105B | 1 |
| `body` | Inter | 28px | semi_bold | #242424 | 1 |
| `body-secondary` | Inter | 27px | semi_bold | #2D2D2D | 1 |
| `body-secondary` | Inter | 26px | semi_bold | #517BDF | 1 |
| `text-24px` | Inter | 24px | semi_bold | #EBD6F3 | 1 |
| `text-18px` | Inter | 18px | 500 | #E76874 | 1 |
| `text-18px` | Inter | 18px | semi_bold | #2D2D2D | 1 |
| `text-18px` | Inter | 18px | semi_bold | #3E3D3D | 1 |
| `text-16px` | Inter | 16px | 400 | #F6CFB7 | 1 |
| `text-15px` | Inter | 15px | 400 | #626870 | 1 |


## Spacing

- MUST use 4px grid for spacing
- SHOULD use spacing from scale: 1px, 2px, 3px, 4px, 5px, 11px, 12px, 13px
- SHOULD use 5px as default gap between elements
- NEVER use arbitrary spacing values (use design scale)
- SHOULD maintain consistent padding within containers

## Borders

- MUST use border-radius from scale: 3px, 4px, 7px, 15px, 22px, 33px, 35px
- SHOULD use 22px+ radius for pill-shaped elements
- SHOULD limit border widths to: 1px, 2px, 3px
- SHOULD use 22px as default border-radius
- NEVER use arbitrary border-radius values (use design scale)
- SHOULD use subtle borders (1px) for element separation


## Layout

- MUST design for 1920px base viewport width
- SHOULD maintain text-heavy layout with clear hierarchy
- NEVER use `h-screen`, use `h-dvh` for full viewport height
- MUST respect `safe-area-inset` for fixed elements
- SHOULD use `size-*` for square elements instead of `w-*` + `h-*`

## Components

### Buttons

| Variant | Background | Text | Border | Height | Radius |
|---------|------------|------|--------|--------|--------|
| Ghost | transparent | #737883 | none | - | - |

## Interactive States

### Focus

- MUST use `2px` outline with accent color (`#517BDF`)
- MUST use `2px` outline-offset
- NEVER remove focus indicators

### Hover

- Buttons (primary): lighten background by 10%
- Buttons (secondary): use `#071A34` background
- List items: use `#071A34` background

### Disabled

- MUST use `opacity: 0.5`
- MUST use `cursor: not-allowed`

## Interaction

- MUST use an `AlertDialog` for destructive or irreversible actions
- SHOULD use structural skeletons for loading states
- MUST show errors next to where the action happens
- NEVER block paste in `input` or `textarea` elements
- MUST add an `aria-label` to icon-only buttons

## Animation

- NEVER add animation unless it is explicitly requested
- MUST animate only compositor props (`transform`, `opacity`)
- NEVER animate layout properties (`width`, `height`, `top`, `left`, `margin`, `padding`)
- SHOULD use `ease-out` on entrance animations
- NEVER exceed `200ms` for interaction feedback
- SHOULD respect `prefers-reduced-motion`

## Performance

- NEVER animate large `blur()` or `backdrop-filter` surfaces
- NEVER apply `will-change` outside an active animation
- NEVER use `useEffect` for anything that can be expressed as render logic
