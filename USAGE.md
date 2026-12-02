# Usage

Start the app in the current BB thread's worktree, open it in a browser or on a
phone, and manage the ports that listen on the BB machine.

## Start

Needs BB 0.41+ and plugin SDK 0.4.34+. Install from a checkout:

```bash
cd app
npm ci
bb plugin install .
```

Open **Preview** in the thread side panel, the play control in the thread
header, or **Preview app** in the command palette. Or run `bb preview detect`.
Reload after edits with `bb plugin reload app-preview`.

## Features

### Preview an app

Preview detects the framework and start recipe in the worktree and runs it in a
BB terminal. In a monorepo, it lists each startable app; pick one. Start, Stop,
and Restart stay on that process. There is one preview per worktree.

- CLI: `bb preview start [--command <cmd>] [--cwd <dir>] [--port <n>]`, `stop`, `restart`, `status`.
- Agents: the `preview_app` tool. Agents can start only the detected recipe.
- `--command` overrides the recipe with a plain argv, with no substitutions.

### Browser mode

The **Open the in-app browser** setting is `manual` (default) or `agent`. In
`manual`, use **Open in browser**. In `agent`, the tab opens when the app is
ready, and Stop closes it.

### Ports

**Ports** in the sidebar lists listening TCP ports on the BB machine. Dev servers
show by default; **Show all** adds system apps. Kill sends SIGTERM or SIGKILL.

- CLI: `bb preview ports [--all]`, `bb preview kill [--force] <port|pid|range>`.
- Agents: the `preview_ports` tool.

### Share to a phone or remote browser

Share publishes a port as `https://<handle>--<port>.getbb.app` through BB
Connect. Anyone with the URL can reach it while the share exists. Unshare
removes it. Use the Preview panel, the Ports list, or
`bb preview share <port>` and `bb preview unshare <port>`.

## Settings

Run `bb plugin config app-preview`.

- **Install dependencies before start**: default on.
- **Open the in-app browser**: `manual` or `agent`.
- **Seconds to wait for a ready URL**: default 90.

## Limits

- This is a full-trust plugin. Start can install dependencies and run repository scripts.
- Agents need an in-app confirmation before share, unshare, or kill.
- Share and kill refuse Docker-published ports and system apps.
- Add `--json` for structured CLI output. Outside a session, pass `--thread <id>`.

Full behavior: [app/README.md](app/README.md).
