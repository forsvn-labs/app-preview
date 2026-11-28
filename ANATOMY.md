# Anatomy

This public repository owns the BB plugin in `app/`. The package retains
its historical `bb-plugin-app-preview` name. Canonical source is
[forsvn-labs/app-preview](https://github.com/forsvn-labs/app-preview);
the historical subtree publisher is not the source of truth.

## Tech stack

- **Host:** BB 0.41+ and Plugin SDK 0.4.34+ from [app/package.json](app/package.json); BB supplies runtime and Connect exposure.
- **Application:** TypeScript server and recipes; React panels, Radix Slot, Hugeicons, and Zod. SQLite via `better-sqlite3` stores preview lifecycle state; the source and tests are colocated in `app/`.
- **Verification:** npm scripts for unit/integration tests, lint, and type checking; see [app/README.md](app/README.md) for installation and supported hosts.

### Runtime and delivery evidence

BB supplies the plugin host and Connect at runtime; `@get-bb/plugin-sdk` is also pinned for development. The Bun and npm lockfiles are separate snapshots and can disagree. Local plugin checks do not publish anything. [PROGRESS.md](PROGRESS.md) records v0.2.9 as the last release and marks current marketplace reinstall unverified.

### Direct dependencies

Declared specs come from the named manifests. Locked entries are checkout resolutions, not reports of installed or deployed versions. A range, optional package, or local fixture is not a production claim.

**[`app/package.json`](app/package.json)**

Runtime constraints: `bb >=0.41`, `bbPluginSdk >=0.4.34`.
Lock evidence: [`app/bun.lock`](app/bun.lock), [`app/package-lock.json`](app/package-lock.json).

| Package | Declared | Locked | Scope | Role |
| --- | --- | --- | --- | --- |
| `@hugeicons/core-free-icons` | `^4.1.3` | `4.3.0` | Runtime | Icon definitions and React rendering |
| `@hugeicons/react` | `^1.1.6` | `1.1.10` | Runtime | Icon definitions and React rendering |
| `@radix-ui/react-slot` | `^1.3.0` | `1.3.3` | Runtime | React UI primitive |
| `zod` | `^4.3.6` | `4.5.4` | Runtime | Schema validation |
| `@get-bb/plugin-sdk` | `0.4.34` | `0.4.34` | Development | Build and test against the host SDK |
| `@oxlint/plugins` | `1.81.0` | `1.81.0` | Development | Lint plugin API |
| `@pierre/diffs` | `^1.2.9` | `1.4.0` | Development | Diff rendering |
| `@radix-ui/react-alert-dialog` | `^1.1.19` | `1.1.23` | Development | React UI primitive |
| `@radix-ui/react-context-menu` | `^2.3.3` | `2.3.7` | Development | React UI primitive |
| `@radix-ui/react-dialog` | `^1.1.19` | `1.1.23` | Development | React UI primitive |
| `@radix-ui/react-dropdown-menu` | `^2.1.20` | `2.1.24` | Development | React UI primitive |
| `@radix-ui/react-hover-card` | `^1.1.19` | `1.1.23` | Development | React UI primitive |
| `@radix-ui/react-menubar` | `^1.1.20` | `1.1.24` | Development | React UI primitive |
| `@radix-ui/react-navigation-menu` | `^1.2.18` | `1.2.22` | Development | React UI primitive |
| `@radix-ui/react-popover` | `^1.1.19` | `1.1.23` | Development | React UI primitive |
| `@radix-ui/react-select` | `^2.3.3` | `2.3.7` | Development | React UI primitive |
| `@radix-ui/react-tooltip` | `^1.2.12` | `1.2.16` | Development | React UI primitive |
| `@types/better-sqlite3` | `^7.6.12` | `7.6.13` | Development | TypeScript declaration support |
| `@types/node` | `^22.0.0` | `22.20.1` | Development | TypeScript declaration support |
| `@types/react` | `^19.0.0` | `19.2.18` | Development | TypeScript declaration support |
| `@types/react-dom` | `^19.0.0` | `19.2.7` | Development | TypeScript declaration support |
| `better-sqlite3` | `^12.0.0` | `12.11.1` | Development | SQLite access |
| `class-variance-authority` | `^0.7.1` | `0.7.1` | Development | Component style variants |
| `clsx` | `^2.1.1` | `2.1.1` | Development | Class-name composition |
| `cron-parser` | `^5.5.0` | `5.10.0` | Development | Cron parsing utilities |
| `hono` | `^4.11.9` | `4.13.5` | Development | HTTP routing tooling |
| `oxlint` | `1.81.0` | `1.81.0` | Development | Linting |
| `sonner` | `^1.7.4` | `1.7.4` | Development | Toast notifications |
| `tailwind-merge` | `^3.4.0` | `3.6.0` | Development | Tailwind class conflict resolution |
| `typescript` | `^5.7.0` | `5.9.3` | Development | Type checking and compilation |
| `vaul` | `^1.1.2` | `1.1.2` | Development | Drawer UI |
| `vitest` | `^3.2.4` | `3.2.7` | Development | JavaScript test runner |

## At a glance

```text
app/                      Plugin source, bundled agent skill, tests, assets, licenses
scripts/                  Historical subtree export helper
favicon.png               Project icon
```

## Code

The BB server entry registers preview tools/RPC and delegates to the
lifecycle service. Detection turns supported application files into
working-directory/argv recipes. Readiness parsing identifies the usable
URL. SQLite holds plugin state. The React panels use the same service
for preview and port actions, with confirmation and classification guards.

| Path | Responsibility |
| --- | --- |
| `app/server.ts` | BB server/tool registration |
| `app/service.ts` | Preview lifecycle coordination |
| `app/detect.ts` | Framework and start-recipe detection |
| `app/paths.ts` | Worktree and path handling |
| `app/ready.ts` | Ready-URL recognition |
| `app/store.ts` | Plugin state persistence |
| `app/app.tsx` | Preview panel |
| `app/ports-panel.tsx` | Listener inventory/actions UI |
| `app/ports-scan.ts` | Platform listener scanning |
| `app/ports-classify.ts` | Process classification and guards |
| `app/ports-actions.ts` | Port action coordination |
| `app/share-port.ts` | BB Connect exposure |
| `app/confirm.ts` | Plugin-issued confirmation tokens |
| `app/browser-tabs.ts` | Browser tab lifecycle |
| `app/skills/app-preview/` | Bundled agent workflow |
| `scripts/publish-mirror.sh` | Historical export helper |

Tests live alongside these modules as `*.test.ts`. Lifecycle integration
is in [app/server.test.ts](app/server.test.ts).
From `app/`, configured checks are `npm test`, `npm run lint`, and
`npm run typecheck`. [README.md](README.md) owns local installation steps.

## Read before changing

- Read [app/README.md](app/README.md) before changing plugin behavior,
  installation, CLI, or settings.
- Read [app/package.json](app/package.json) for entry points, SDK requirements,
  and configured checks before executable changes.
- Read [app/skills/app-preview/SKILL.md](app/skills/app-preview/SKILL.md) before
  changing agent actions or the bundled workflow.

Where new work goes:

| To add | Put it in |
| --- | --- |
| Framework or launch-recipe detection | `app/detect.ts` |
| Lifecycle coordination | `app/service.ts` |
| Preview controls | `app/app.tsx` |
| Listener controls | `app/ports-panel.tsx` and the corresponding port modules above |
| Agent workflow instructions | `app/skills/app-preview/SKILL.md` |

## Knowledge

| Location | Contents |
| --- | --- |
| drive: project key forsvn/app-preview, resolved in the owner's private registry | `OPEN THIS.md` maps sources, resources, evidence, and archive |
| Plugin SQLite database | Runtime state, not project knowledge storage |

New knowledge follows the save rules in [BRAIN.md](BRAIN.md).

## Other documents

- [VISION.md](VISION.md): direction. [PROGRESS.md](PROGRESS.md): state and deferred work.
- [README.md](README.md): setup entry. [CHANGELOG.md](CHANGELOG.md): recorded releases.
- [app/README.md](app/README.md): installation, behavior, CLI, and settings.
- [app/THIRD_PARTY.md](app/THIRD_PARTY.md): Port Whisperer attribution.
- `AGENTS.md` and `CLAUDE.md`: agent entrypoints.
