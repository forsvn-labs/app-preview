# App Preview changelog

## Unreleased

- The [playbook](.horsemen/FEATURES.md) now includes command output and steps to check
  a share or stop a listener. See [Progress](.horsemen/PROGRESS.md) for install checks.

## 0.2.9 — 2026-09-10

### Changed

- Start passes the program and arguments separately. Use plain arguments
  when you [override a command](.horsemen/FEATURES.md#preview-an-app).
- Agents can only start detected recipes. [Confirm agent requests](.horsemen/FEATURES.md#ask-an-agent-to-run-a-preview)
  to share, unshare, or kill in BB. The install guide explains scripts,
  dependencies, process signals, and BB Connect access.

### Fixed

- Preview recognizes scoped packages.

[Release v0.2.9](https://github.com/forsvn-labs/app-preview/releases/tag/v0.2.9)

## 0.2.7–0.2.8 — 2026-09-07

### Added

- [Choose when the browser opens](.horsemen/FEATURES.md#choose-when-the-browser-opens).
  Select `agent` for automatic tabs. The default is `manual`.

### Fixed

- Preview prefers the frontend URL when the terminal also shows an API URL.
  When the port changes, Preview shares the new port before it removes the old share.

[Tag v0.2.8](https://github.com/forsvn-labs/app-preview/tree/v0.2.8)

## 0.2.3–0.2.6 — 2026-09-06

### Added

- Adjust browser settings and [find listening ports](.horsemen/FEATURES.md#find-a-listening-port).
  Use **Share** and **Unshare** in Preview or Ports. Use **Kill** to
  [free a development port](.horsemen/FEATURES.md#free-a-port). System apps and
  Docker-published ports are protected.

### Fixed

- The plugin builds during installation from Git.

[Tag v0.2.6](https://github.com/forsvn-labs/app-preview/tree/v0.2.6)

## 0.2.0–0.2.2 — 2026-09-05

### Added

- Preview manages the in-app browser and reports when a worktree is unavailable.
  Use BB Connect to [open a preview remotely](.horsemen/FEATURES.md#share-to-a-phone-or-remote-browser).

[Release v0.2.2](https://github.com/forsvn-labs/app-preview/releases/tag/v0.2.2)

## 0.1.0 — 2026-09-05

### Added

- [Preview an app](.horsemen/FEATURES.md#preview-an-app) from the current BB thread.
  Choose a startable app in a monorepo and control it from the panel.

[Tag v0.1.0](https://github.com/forsvn-labs/app-preview/tree/v0.1.0)
