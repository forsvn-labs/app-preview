# Anatomy

BB runs the plugin server inside the host. The server finds a start command
in the current thread's worktree, runs it in a BB terminal, and returns the
app URL. Preview tracks one process per worktree. Ports reads listeners
across the entire BB machine.

## Stack

The [manifest](../app/package.json) separates plugin dependencies from development
packages. A development entry does not imply that a panel uses it at runtime.
Lock inventories: [npm](../app/package-lock.json) and [Bun](../app/bun.lock).
They are separate snapshots. Use the npm lock for `npm ci`.

| ID | Version | Job | Source |
| --- | --- | --- | --- |
| `runtime:bb` | >=0.41 | Host the server, panels, terminals, and browser | [Engines](../app/package.json) |
| `runtime:bbPluginSdk` | >=0.4.34 | Set the minimum host API | [Engines](../app/package.json) |
| `npm:@get-bb/plugin-sdk` | 0.4.34 | Supply plugin types and the test host | [Manifest](../app/package.json) |
| `service:bb-connect` | managed | Forward a local port to a remote browser | [Share adapter](../app/share-port.ts) |
| `service:github` | managed | Host source, tags, and release notes | [Repository](https://github.com/forsvn-labs/app-preview) |
| `runtime:node` | managed | Run npm scripts and load native test modules | [Tests](../app/server.test.ts) |
| `manager:npm` | managed | Install the plugin checkout and run checks | [Lock](../app/package-lock.json) |
| `manager:bun` | managed | Resolve the alternate dependency snapshot | [Lock](../app/bun.lock) |
| `npm:react` | 19 | Render panel components in BB | [Lock](../app/bun.lock) |
| `npm:react-dom` | 19 | Render DOM portals | [Lock](../app/bun.lock) |
| `npm:@hugeicons/core-free-icons` | ^4.1.3 | Supply named icons | [Manifest](../app/package.json) |
| `npm:@hugeicons/react` | ^1.1.6 | Render icons in React | [Manifest](../app/package.json) |
| `npm:@radix-ui/react-slot` | ^1.3.0 | Apply button props to child elements | [Manifest](../app/package.json) |
| `npm:zod` | ^4.3.6 | Validate RPC payloads and Connect output | [Manifest](../app/package.json) |
| `npm:better-sqlite3` | ^12.0.0 | Access SQLite in the test host. BB provides the runtime database | [Manifest](../app/package.json) |
| `npm:class-variance-authority` | ^0.7.1 | Define button variants | [Manifest](../app/package.json) |
| `npm:clsx` | ^2.1.1 | Combine conditional classes | [Manifest](../app/package.json) |
| `npm:tailwind-merge` | ^3.4.0 | Resolve conflicting utility classes | [Manifest](../app/package.json) |
| `npm:sonner` | ^1.7.4 | Notify users of port action results | [Manifest](../app/package.json) |
| `npm:@radix-ui/react-dialog` | ^1.1.19 | Supply the dialog component | [Manifest](../app/package.json) |
| `npm:@radix-ui/react-alert-dialog` | ^1.1.19 | Development dependency for alert dialogs | [Manifest](../app/package.json) |
| `npm:@radix-ui/react-context-menu` | ^2.3.3 | Development dependency for context menus | [Manifest](../app/package.json) |
| `npm:@radix-ui/react-dropdown-menu` | ^2.1.20 | Development dependency for dropdown menus | [Manifest](../app/package.json) |
| `npm:@radix-ui/react-hover-card` | ^1.1.19 | Development dependency for hover cards | [Manifest](../app/package.json) |
| `npm:@radix-ui/react-menubar` | ^1.1.20 | Development dependency for menu bars | [Manifest](../app/package.json) |
| `npm:@radix-ui/react-navigation-menu` | ^1.2.18 | Development dependency for navigation menus | [Manifest](../app/package.json) |
| `npm:@radix-ui/react-popover` | ^1.1.19 | Development dependency for popovers | [Manifest](../app/package.json) |
| `npm:@radix-ui/react-select` | ^2.3.3 | Development dependency for selection controls | [Manifest](../app/package.json) |
| `npm:@radix-ui/react-tooltip` | ^1.2.12 | Development dependency for tooltips | [Manifest](../app/package.json) |
| `npm:vaul` | ^1.1.2 | Development dependency for drawers | [Manifest](../app/package.json) |
| `npm:@pierre/diffs` | ^1.2.9 | Development dependency for diff views | [Manifest](../app/package.json) |
| `npm:cron-parser` | ^5.5.0 | Development dependency for cron expressions | [Manifest](../app/package.json) |
| `npm:hono` | ^4.11.9 | Development dependency for HTTP routing | [Manifest](../app/package.json) |
| `npm:@types/better-sqlite3` | ^7.6.12 | Check database calls | [Manifest](../app/package.json) |
| `npm:@types/node` | ^22.0.0 | Check Node APIs | [Manifest](../app/package.json) |
| `npm:@types/react` | ^19.0.0 | Check component props and hooks | [Manifest](../app/package.json) |
| `npm:@types/react-dom` | ^19.0.0 | Check React DOM calls | [Manifest](../app/package.json) |
| `npm:typescript` | ^5.7.0 | Check types without emitting files | [Manifest](../app/package.json) |
| `npm:vitest` | ^3.2.4 | Run unit and plugin integration tests | [Manifest](../app/package.json) |
| `npm:oxlint` | 1.81.0 | Check source and component rules | [Manifest](../app/package.json) |
| `npm:@oxlint/plugins` | 1.81.0 | Define local lint rules | [Manifest](../app/package.json) |
| `cli:lsof` | managed | List macOS sockets and directories, or Linux sockets as a fallback | [Scanner](../app/ports-platform.ts) |
| `cli:ss` | managed | Read Linux TCP listeners | [Scanner](../app/ports-platform.ts) |
| `cli:ps` | managed | Look up process details | [Scanner](../app/ports-platform.ts) |
| `cli:readlink` | managed | Resolve Linux process directories | [Scanner](../app/ports-platform.ts) |
| `cli:docker` | managed | Identify published container ports | [Scanner](../app/ports-platform.ts) |
| `cli:git` | managed | Locate the checkout for the legacy helper | [Wrapper](../scripts/publish-mirror.sh) |
| `cli:bash` | managed | Interpret the legacy mirror wrapper | [Wrapper](../scripts/publish-mirror.sh) |
| `cli:publish-public-mirror.sh` | managed | External mirror helper, absent from this checkout | [Wrapper](../scripts/publish-mirror.sh) |

## Map

- [Server](../app/server.ts) registers settings, CLI commands, agent tools, and
  panel calls. [Preview](../app/app.tsx) and [Ports](../app/ports-panel.tsx) are the UI entry points.
- [Service](../app/service.ts) controls start, stop, and restart.
  [Detection](../app/detect.ts) selects the target project's install and launch
  tools. These depend on the worktree. [Ready](../app/ready.ts) selects the URL
  from terminal output. [Browser tabs](../app/browser-tabs.ts) handles agent mode.
- [Store](../app/store.ts) keeps preview state in the plugin's SQLite database.
  [Port actions](../app/ports-actions.ts) combine [listener data](../app/ports-scan.ts),
  [classification](../app/ports-classify.ts), [signals](../app/ports-kill.ts), and
  [Connect shares](../app/share-port.ts).
- [Confirmation](../app/confirm.ts) verifies approval from the
  [form](../app/confirm-form.tsx) before agent port actions. Update the
  [bundled skill](../app/skills/app-preview/SKILL.md) when those actions change.

## How it connects

```mermaid
flowchart LR
  user["BB thread"] -->|Start| server["Plugin server"]
  server -->|Worktree path| detect["App detection"]
  detect -->|Launch recipe| terminal["BB terminal"]
  terminal -->|Output| ready["URL selection"]
  ready -->|Status and URL| panel["Preview"]
  panel -->|Open in browser| browser["BB browser"]
  ready -->|Agent mode| browser
```

```mermaid
flowchart LR
  ports["Ports or CLI"] -->|Port action| actions["Port service"]
  agent["Agent"] -->|Share, unshare, kill| form["BB confirmation"]
  form -->|Approval| actions
  actions -->|Inspect listeners| host["Host tools"]
  host -->|Ports and PIDs| actions
  db[("Preview state")] -->|Owned ports| actions
  actions -->|Expose IPv4 port| connect["BB Connect"]
  connect -->|Share URL| remote["Remote browser"]
```

| Caller | Destination | Data or action | Account |
| --- | --- | --- | --- |
| Panels and CLI | `runtime:bb` | Send the thread ID or port action to the plugin | none |
| Preview service | `runtime:bb` | Run a recipe, read terminal output, and save state | none |
| Share adapter | `service:bb-connect` | List, expose, or remove a port on the paired host | `paired-host` |
| Release maintainer | `service:github` | Publish a version tag and release notes | `maintainer` |

## Run

- Start: From `app/`, run `npm ci`, then `bb plugin dev`. Open a thread
  with a startable app. `bb preview detect` should print its command.
  After edits, use `bb plugin reload app-preview` for an installed copy.
- Verify: Run `npm test`, `npm run lint`, and `npm run typecheck` in `app/`.
  Expect passing tests and no diagnostics. See [current failures](PROGRESS.md#before-the-next-release).
  [Server tests](../app/server.test.ts) use a native SQLite module. Use the same
  Node version for installation and tests. Vitest skips live Connect calls.
- Ship: Check the version in the manifest, then tag `vX.Y.Z` in the
  [canonical repository](https://github.com/forsvn-labs/app-preview).
  Verify the tag contains `app/package.json`. Install the listed tag and
  `app/` subdirectory in BB and run `bb preview detect` before reporting success.
  The legacy mirror wrapper is not the release path.

`bb plugin types` changes the SDK pin to match the running BB version.
The [checkbox component](../app/components/ui/checkbox.tsx) imports
`@radix-ui/react-checkbox`, which the manifest does not declare.

## Accounts

| Alias | Service ID | Environment | Owner and role | Access route | Credential name |
| --- | --- | --- | --- | --- | --- |
| `paired-host` | `service:bb-connect` | Remote preview | BB user who controls the host | Select the paired host in BB | None in the plugin |
| `maintainer` | `service:github` | Public releases | Repository maintainer with write access | Request access from the repository owners | None in the plugin |

## Sources

- [Marketplace entry](https://github.com/get-bb/marketplace/blob/main/entries/app-preview.json)
  and [listing PR](https://github.com/get-bb/marketplace/pull/194): compare
  the install URL, tag range, and subdirectory before release.
- [Third-party credits](../app/THIRD_PARTY.md): review the port-whisperer license
  before changing port detection or signals.
- [Original files](BINARY.md): find the demo and project icon in Git.
  [Design](DESIGN.md#surface-map) maps each surface to its source.
