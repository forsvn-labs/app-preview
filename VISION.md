# Vision

## Who we serve

BB users and their coding agents need to run and inspect the app from the
current thread's worktree.

## The future we want

You can choose an app in a monorepo, then start, stop, and restart it in a
thread terminal. Ports lists listeners on the BB server machine.
Share exposes a port through BB Connect; remote clients use the share URL.

## Our mission

We help BB users and their coding agents run a startable app from the
current thread's worktree and inspect it locally or on a remote browser or phone.

## What we choose

We choose one preview process per worktree over a general process manager.
Preview detects the launch recipe and follows the user's browser setting.

- Manual browser mode is the default; agent mode opens when ready and closes on Stop.
- Node previews bind `127.0.0.1` for Connect forwarding.
- Start may install dependencies and run repository scripts. Agents start detected recipes; share, unshare, and kill need plugin-issued confirmation.
- Share and kill refuse Docker-published ports and system apps.

We exclude a general log viewer, a watcher, arbitrary shell commands from
agents, and automatic orphan cleanup. See the [backlog](PROGRESS.md#backlog).
