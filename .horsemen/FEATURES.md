# App Preview playbook

## Start

[Install from a checkout](../README.md#quick-start) with BB 0.41+ and plugin SDK
0.4.34+. Open a thread for a worktree you trust. Run `bb preview detect`.
Check the `Workspace:` and `Command:` lines before you start the app.
This full-trust plugin can install dependencies and run repository scripts.

Run the examples in a BB session. For structured output, add `--json` to
`bb preview` commands. Outside a session, add `--thread` and the thread ID
to `detect`, `start`, `restart`, `stop`, and `status`.

## Features

### Preview an app

1. Open **Preview** in the thread side panel. You can also use the play button
   in the header or **Preview app** in the command palette.
2. If you see **Apps in this worktree**, choose an app. Check **Start command**
   and **Port**, then select **Start**.
3. Wait for the URL. Select **Open in browser** to inspect the app.
4. Select **Restart** to run it again or **Stop** to end the preview.

**Result:** BB runs the app in a thread terminal. The panel shows the status
and URL. If the app prints both an API URL and a frontend URL, Preview prefers
the frontend. See the [demo](../app/demo.gif).

**Example:** Run `bb preview start`. Once the server is ready, `bb preview status`
shows `Status: running` and an `Open:` URL. Use `bb preview restart` or
`bb preview stop` to control the same preview.

**Tip:** For a detected directory such as `apps/web`, use
`bb preview start --cwd apps/web --port 5173`. If startup fails, expand **Logs**.

**Limits:** Only one preview runs per worktree. A second start returns the
existing process. A user can override the command in the panel or with
`--command "npm run dev"`. The command accepts plain arguments without shell substitutions.

### Choose when the browser opens

1. Run `bb plugin config app-preview`.
2. Set **Open the in-app browser** to `manual` (default) or `agent`.
3. Start a preview. In manual mode, select **Open in browser** when ready.

**Result:** In agent mode, BB opens a tab when the app is ready and closes
that tab when you stop the preview. In manual mode, you control the tab.

**Example:** With `agent` selected, run `bb preview start` and wait for the
tab. Run `bb preview stop` to close it.

**Tip:** For a slow start, increase **Seconds to wait for a ready URL**
from the default of 90. **Install dependencies before start** is on by default.
Turn it off if you manage dependencies yourself.

**Limits:** The setting applies to agent starts too. The old auto-open
setting does not carry over on upgrade.

### Find a listening port

1. Open **Ports** in the sidebar or select **Ports** in **Preview**.
2. Enter a port, process, or project in **Filter ports**.
3. Select **Show all** to include system apps. Select **Refresh** to scan again.

**Result:** Each row shows a TCP port, process name, and process ID (PID).
Preview processes and shared ports appear first in the panel.

**Example:** `bb preview ports --all` prints a table that starts with
`PORT`, `PID`, and `PROCESS`, or `No listening ports.` if the scan is empty.

**Tip:** Clear the filter if you see no matches. `bb preview ports` lists
development servers by default.

**Limits:** The scan runs on the BB server machine. Windows is not supported.

### Share to a phone or remote browser

1. Find the running app in **Preview** or its listener in **Ports**.
2. If the URL is local, select **Share**. If BB already shows a `getbb.app`
   URL, use that URL.
3. Copy the URL and open it on the other device. Select **Unshare** when done.

**Result:** BB Connect forwards the port to the share URL until you remove
the share. The app can keep running locally.

**Example:** For an app on port 5173, `bb preview share 5173` prints an HTTPS
URL. `bb preview unshare 5173` prints `Unshared :5173`.

**Tip:** Connect forwards to `127.0.0.1`. If the server listens only on IPv6,
restart it with an IPv4 binding.

**Limits:** Anyone with the URL can reach the shared app. You cannot share
Docker-published ports or system apps from **Ports**.

### Free a port

1. In **Ports**, check the port and PID. For a preview you started, use
   **Stop** in **Preview** first.
2. To stop another development server, select **Kill** on its row.
3. Select **Confirm** to send the signal or **Cancel** to keep it running.
   Refresh the list to check the result.

**Result:** BB reports whether it sent the signal. When the process stops
listening, the row disappears.

**Example:** If your disposable server owns port 5173, `bb preview kill 5173`
reports `Sent SIGTERM` followed by the target on success.

**Tip:** The CLI accepts a port, PID, or range such as `3000-3010`.
Check every target first. `--force` sends `SIGKILL` instead of `SIGTERM`.

**Limits:** The CLI acts without the panel prompt. Kill refuses system apps
and Docker-published ports.

### Ask an agent to run a preview

1. In the BB thread, ask the agent to detect the apps with `preview_app`.
2. Name the app to start. If there are several, specify the directory from
   the detection result. Open the returned URL.
3. For port actions, ask the agent to use `preview_ports`. Check the action
   and target in BB before you select **Confirm** or **Cancel**.

**Result:** The agent can report the running preview and list listeners.
BB waits for your decision on agent requests to share, unshare, or kill.

**Example:** Ask the agent to detect the app. Compare the reported directory
and command with `bb preview detect` in the same thread.

**Tip:** If detection fails, use **Start command** in the panel. See the
[agent workflow](../app/skills/app-preview/SKILL.md) for the tool inputs.

**Limits:** `preview_app` can only start a detected recipe. It cannot run a
custom command.
