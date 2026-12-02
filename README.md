# App Preview

BB plugin for starting worktree apps and listing, sharing, or stopping listeners.

- [VISION.md](VISION.md): users, outcomes, and boundaries.
- [USAGE.md](USAGE.md): features, CLI, and settings.
- [PROGRESS.md](PROGRESS.md): next action, backlog, and recent releases.
- [ANATOMY.md](ANATOMY.md): plugin architecture, commands, and sources.

## Install from this checkout

Requires BB 0.41+ and plugin SDK 0.4.34+.

```bash
cd app
npm ci
bb plugin install .
```

Open Preview in the thread side panel or run `bb preview detect`.
Start may install dependencies and run repository scripts; Share exposes
a port through BB Connect, and Kill sends a process signal. Review the
[usage and limits](USAGE.md) before using those actions.

Development checks from `app/`: `npm test`, `npm run lint`, and
`npm run typecheck`. [CHANGELOG.md](CHANGELOG.md) records release history;
[PROGRESS.md](PROGRESS.md) records the legacy distribution-locator mismatch.
