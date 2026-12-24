---
name: App Preview
description: Preview a worktree app and manage ports in the BB host theme.
colors: {}
typography: {}
rounded: {}
spacing: {}
---

# App Preview design

## Overview

Show which worktree and app you are about to run. In Ports, show which
process owns each port. Keep the state visible beside the action.
BB supplies the theme. The plugin defines no separate tokens or design canvas.

## Colors

- Use `text-foreground` for a running preview and `text-destructive` for
  an error or exit. Keep the status text so color is never the only signal.
- Use `text-muted-foreground` for secondary details. Check that the path and
  URL stay legible against the panel background in each BB theme.
- Use the host's `border-border` and `rounded-md` for listener rows.

## Typography

- Inherit the BB font and fallback stack. The plugin ships no font files.
- Use `text-sm` for labels and `text-xs` for metadata.
- Use `font-mono` for paths, URLs, port numbers, and logs.

## Layout

- Keep Preview actions below the scroll area. Wrap them with `flex-wrap gap-2`
  on narrow panels.
- Keep the Ports filter above the scrolling list. Use `px-4 py-3` on the list.
- Break long URLs across lines so the copy button stays visible.
- Stack confirmation buttons on narrow screens. Use a row from `sm` up.

## Components

- Use the [BB registry](../app/components.json) primitives and Hugeicons.
- Replace **Start** with **Stop** while the preview runs.
- Disable **Open in browser** until a URL is ready.
- Replace **Share** with **Unshare** when the port has a share URL.
- After **Kill**, show **Confirm** and **Cancel** on that row. Escape cancels.
- Name the action and target in agent requests. Disable both buttons during submission.

## Do's and Don'ts

- Do test every control with the keyboard. Give icon-only controls an `aria-label`.
- Do show errors as text with `role="alert"` in the panels.
- Don't make a status badge look like a button.
- Don't introduce colors, fonts, or radii outside the BB theme.

## Versions

| Version | Surface | Status | Frames | Notes |
| --- | --- | --- | --- | --- |
| BB host theme | Preview | production | None | [Browser modes](https://github.com/forsvn-labs/app-preview/tree/v0.2.8) |
| BB host theme | Ports | production | None | [Port actions](https://github.com/forsvn-labs/app-preview/tree/v0.2.6) |
| BB host theme | Agent confirmation | production | None | [v0.2.9](https://github.com/forsvn-labs/app-preview/releases/tag/v0.2.9) |
| BB Play | Marketplace listing | production | None | [Listing](https://github.com/get-bb/marketplace/blob/main/entries/app-preview.json) |
| Auto-detected icon | Project icon | production | None | [Icon commit](https://github.com/forsvn-labs/app-preview/commit/b02cbda1099149698787c30ed0953ab0c5cdc31c) |

## Surface map

| Surface | Where in code | Canvas page |
| --- | --- | --- |
| Preview | [Thread panel, header, and palette](../app/app.tsx) | None |
| Ports | [Sidebar panel](../app/ports-panel.tsx) | None |
| Agent confirmation | [Confirmation form](../app/confirm-form.tsx) | None |
| Marketplace listing | [Play icon in the manifest](../app/package.json) | None |
| Project icon | [Repository image](../favicon.png) | None |

## Taste and rationale

- **Preference:** Make the plugin feel like part of BB. Keep controls familiar
  and distinguish actions from status. [Original rules](https://github.com/forsvn-labs/app-preview/blob/563fcf4/DESIGN.md)
- **Decision, 2026-09-10:** Ask before an agent shares, unshares, or kills.
  These actions change who can reach an app or stop a process.
  [Release](https://github.com/forsvn-labs/app-preview/releases/tag/v0.2.9)
- **Decision, 2026-12-13:** The [owner](PROGRESS.md#2026-12-13) kept the BB **Play** icon for the
  [marketplace listing](https://github.com/get-bb/marketplace/blob/main/entries/app-preview.json).
  Use Doop for editable frames only if the owner requests custom artwork.
