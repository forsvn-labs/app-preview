---
version: alpha
name: App Preview
description: BB plugin panels that inherit the BB host theme. No tokens of their own.
omitted:
  - section: colors
    reason: The BB host theme supplies every color through shadcn CSS variables.
  - section: typography
    reason: The BB host theme supplies the fonts.
  - section: rounded
    reason: The BB host theme supplies the radii.
  - section: spacing
    reason: Tailwind defaults inside the host panel.
---

# App Preview design

Design judgment lives in [TASTE.md](TASTE.md). No Doop canvas: the plugin has
no logo or marketing designs. Its BB icon is the stock `Play` icon
([app/package.json](app/package.json)).

## Overview

The Preview and Ports panels sit inside BB and use BB's visual language. They
add no colors, fonts, or radii. The panels are
[app/app.tsx](app/app.tsx) and [app/ports-panel.tsx](app/ports-panel.tsx).

## Components

- shadcn/ui primitives from the BB plugin registry (`@bb`), with no restyling.
- Hugeicons for icons.
- Keep launch, stop, and share states clear. Make actions look different from status.
- Confirmation text names the exact action that the user approves.

## Accessibility

- Every control works from the keyboard. Icon-only buttons carry an `aria-label`.

## Versions

| Name | Status | Doop frame |
| --- | --- | --- |
| BB host theme | production | none |
| Project icon (`favicon.png`, auto-detected) | production | none |

## Surface map

| Surface | Version used | Use on |
| --- | --- | --- |
| BB Preview and Ports panels | BB host theme | |
| Marketplace listing | BB `Play` icon | |
