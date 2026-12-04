# Progress

Next action: Recheck [marketplace PR #194](https://github.com/get-bb/marketplace/pull/194)
and reinstall the intended `app/` subdirectory entry. Owner: unknown.

## Next

- Verify tag and subdirectory installation from the marketplace.
- Before the next release, fix the legacy repository name in [app/package.json](app/package.json) and the install line in [app/README.md](app/README.md).
- Rerun `npm test`, `npm run lint`, and `npm run typecheck`. TypeScript and oxlint debt exists but is not measured.

## Backlog

- Process logs, watch mode, `ports ps`, and orphan cleanup. Not approved scope.

## Shipped

- 2026-12-04: Design records follow the design-home rule: DESIGN.md in the design.md format and TASTE.md. [PR #8](https://github.com/forsvn-labs/app-preview/pull/8)
- 2026-09-10: Agents can start only detected recipes and need confirmation for share, unshare, and kill. Scoped packages work. [v0.2.9](https://github.com/forsvn-labs/app-preview/releases/tag/v0.2.9)
- 2026-09-07: Users pick manual or agent browser mode; Preview prefers the frontend ready URL. [v0.2.8](https://github.com/forsvn-labs/app-preview/releases/tag/v0.2.8)
- 2026-09-06: Users can list, share, and kill ports from the Ports panel. [v0.2.6](https://github.com/forsvn-labs/app-preview/releases/tag/v0.2.6)
- 2026-09-05: Users can preview on a remote browser through BB Connect. [v0.2.2](https://github.com/forsvn-labs/app-preview/releases/tag/v0.2.2)
