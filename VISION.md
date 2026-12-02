# Vision

App Preview helps BB users and their coding agents run a startable app from the
current thread's worktree and inspect it locally or on a remote browser or phone.

## Problem

Users and agents need to run and inspect the app from the current thread's
worktree. The outcome that matters most is one preview process per worktree, a
detected launch recipe, and browser controls that follow the user's open mode.

Done means: detect apps, choose among monorepo candidates, and start, stop, and
restart in a thread terminal. Ports lists listeners on the BB server machine.
Share exposes a port through BB Connect; remote clients use the share URL.

## Who it is for

- BB users and their coding agents.

## Principles

- Manual browser mode is the default; agent mode opens when ready and closes on Stop.
- Node previews bind `127.0.0.1` for Connect forwarding.
- Start may install dependencies and run repository scripts. Agents start detected recipes; share, unshare, and kill need plugin-issued confirmation.
- Share and kill refuse Docker-published ports and system apps.

## Never

- A general process manager, log viewer, watcher, arbitrary agent shell runner, or automatic orphan cleanup in the current product. Possible process-tool extensions are in the [PROGRESS.md](PROGRESS.md#backlog) backlog.
