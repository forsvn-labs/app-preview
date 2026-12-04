# App Preview taste

Judgment that [DESIGN.md](DESIGN.md) cannot hold. Source: the design rules in
[DESIGN.md at 563fcf4](https://github.com/forsvn-labs/app-preview/blob/563fcf4/DESIGN.md).

## North star

Feel like part of BB, not a separate app.

## Always

- Use the host's visual language.
- Keep launch, stop, and share states clear.
- Make actionable controls look different from status.
- Keep keyboard access.
- Make confirmation text specific to the requested action.

## Never

- Add a color, font, or radius that the BB host does not supply.

## Decisions

| Date | Decision | Why | Source |
| --- | --- | --- | --- |
| 2026-09-10 | Share, unshare, and kill need confirmation. | They expose a port or end a process. | [v0.2.9](https://github.com/forsvn-labs/app-preview/releases/tag/v0.2.9) |

## Open questions for Hung

- Does the marketplace listing need its own icon or screenshots? If yes, they get a Doop canvas.
