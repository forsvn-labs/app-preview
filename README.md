# App Preview

Run the app from your current BB thread and open it on your computer or phone.
If the worktree contains several apps, choose one in **Preview**. Use **Ports**
to see which processes listen on the BB machine.

## Quick start

Use BB 0.41 or later with plugin SDK 0.4.34 or later. Start at the root of
this checkout. The [marketplace entry](.horsemen/PROGRESS.md#2026-12-13) still uses
the old repository address.

1. Install the plugin:

   ```sh
   cd app
   npm ci
   bb plugin install .
   ```

2. Open a BB thread for an app you trust. Run `bb preview detect` to check
   the worktree and start command.
3. Open **Preview** in the thread side panel. Choose the app and select **Start**.
   When the URL appears, select **Open in browser**. See the [demo](app/demo.gif).

This plugin has full access to run repository scripts and install dependencies.
BB Connect can make the app available to anyone with the share URL.
**Kill** sends a signal to a process on the BB machine.

## Explore

- [Preview and manage ports](.horsemen/FEATURES.md) · [Release notes](CHANGELOG.md)
- [Product goals](.horsemen/VISION.md) · [Current work](.horsemen/PROGRESS.md)
- [Operator guide](.horsemen/ANATOMY.md) · [Design rules](.horsemen/DESIGN.md) · [Original files](.horsemen/BINARY.md)

## Contributing

[Report a problem](https://github.com/forsvn-labs/app-preview/issues) with the
BB version, steps, and expected result. Before you open a pull request, run
the [development checks](.horsemen/ANATOMY.md#run) from `app/`. Include any failures.

## License

[MIT](app/LICENSE). See [third-party credits](app/THIRD_PARTY.md) for the port tools.
