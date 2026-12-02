# Anatomy

A BB plugin in `app/`: a TypeScript server that BB hosts, React panels, and a
SQLite state store. Canonical source:
[forsvn-labs/app-preview](https://github.com/forsvn-labs/app-preview). The
package keeps the old `bb-plugin-app-preview` name.

## Stack

- Host: BB 0.41+ and `@get-bb/plugin-sdk` 0.4.34 (the minimum the manifest
  declares). BB supplies the runtime, React, and Connect.
- App: TypeScript 5 server, React 19 panels, Radix, Hugeicons 4, Zod 4.
- State: SQLite through `better-sqlite3` 12. Runtime state only, not project knowledge.
- Checks: Vitest 3, oxlint 1, and `tsc`.

## Map

- `app/server.ts`: registers BB tools, RPC, and CLI.
- `app/service.ts`: preview lifecycle. One process per worktree.
- `app/detect.ts`: framework and start-recipe detection.
- `app/ready.ts`: finds the usable URL in terminal output.
- `app/ports-*.ts`: listener scan, classification, and kill. Adapted from port-whisperer ([THIRD_PARTY.md](app/THIRD_PARTY.md)).
- `app/share-port.ts`: BB Connect exposure.
- `app/confirm.ts`: plugin-issued confirmation tokens for agent actions.
- `app/skills/app-preview/SKILL.md`: the bundled agent workflow. Update it when agent actions change.
- `scripts/publish-mirror.sh`: old subtree export helper. Not the source of truth.

## How it connects

```mermaid
flowchart LR
  panel["Preview and ports panels<br/>app/app.tsx, app/ports-panel.tsx"] -->|RPC| server["Plugin server<br/>app/server.ts"]
  cli["BB CLI and agent tools"] --> server
  server -->|agent actions| confirm["Confirmation tokens<br/>app/confirm.ts"]
  server --> service["Preview lifecycle<br/>app/service.ts"]
  service --> detect["Recipe detection<br/>app/detect.ts"]
  service -->|start recipe| term["BB terminal"]
  term -->|output| ready["URL finder<br/>app/ready.ts"]
  service -->|mode agent| browser["BB in-app browser<br/>app/browser-tabs.ts"]
  server --> ports["Port scan, classify, kill<br/>app/ports-actions.ts, app/ports-*.ts"]
  service & ports --> store[("SQLite state<br/>app/store.ts")]
  service & ports -->|share| connect["bb connect expose<br/>app/share-port.ts"]
```

- Classification guards block Docker and system ports before a kill or share.

## Run

- Dev: `cd app && npm ci && bb plugin dev`
- Test: `npm test`, `npm run lint`, `npm run typecheck` from `app/`. Lifecycle integration tests are in `app/server.test.ts`.
- Ship: tag `vX.Y.Z`; BB installs by tag and subdirectory. Marketplace install is not verified.

## Sources

- Google Drive project `forsvn/app-preview`: BB and SDK references, demo originals, planning, and review captures. Open `OPEN THIS.md` first. Access: Hung's personal account; resolve with `python3 drive_projects.py forsvn/app-preview` in the private tools repository.
- Marketplace listing: [get-bb/marketplace PR #194](https://github.com/get-bb/marketplace/pull/194).

## Gotchas

- This repository is public. Keep folder IDs, mounted paths, and credentials out of it.
- `app/bun.lock` and `app/package-lock.json` are separate snapshots and can disagree.
- `bb plugin types` repins SDK types to the running BB version.
