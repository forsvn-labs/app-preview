# Anatomy

A BB plugin in `app/`: a TypeScript server that BB hosts, React panels, and a
SQLite state store. Canonical source:
[forsvn-labs/app-preview](https://github.com/forsvn-labs/app-preview). The
package keeps the old `bb-plugin-app-preview` name.

## Stack

- Host: BB 0.41+ and `@get-bb/plugin-sdk` 0.4.34. BB supplies the runtime and Connect.
- App: TypeScript server, React panels, Radix, Hugeicons, and Zod.
- State: SQLite through `better-sqlite3`. Runtime state only, not project knowledge.
- Checks: Vitest, oxlint, and `tsc`.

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

1. A panel, the CLI, or an agent tool calls the server.
2. The service detects a recipe and starts it in a BB terminal.
3. Ready parsing finds the URL; the browser opens if the mode is `agent`.
4. Share calls `bb connect expose`; classification guards block Docker and system ports.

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
