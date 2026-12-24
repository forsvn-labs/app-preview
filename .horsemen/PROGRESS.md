# Progress

## 2026-12-13

**Shipped:** Nothing shipped today. The marketplace entry still points to the old repository address.

The owner approved the [vision](VISION.md#what-we-choose): one preview process per worktree instead of a general process manager. Keep the [BB Play icon](DESIGN.md#taste-and-rationale). Use Doop only if the owner requests custom artwork.

**For people:** Use the [checkout instructions](../README.md#quick-start) while we check the marketplace install.

**Next:** The release maintainer should reinstall from the marketplace and check that BB loads `app/` from the intended tag.

**Blocked:** We need a successful install from the listing before we can recommend it. The marketplace change merged on October 3, but that does not prove the install works.

**Proof:** [Marketplace PR #194](https://github.com/get-bb/marketplace/pull/194) · [Current listing](https://github.com/get-bb/marketplace/blob/main/entries/app-preview.json) · [Tagged app](https://github.com/forsvn-labs/app-preview/tree/v0.2.9/app)

### Before the next release

- Correct the repository address in [the package](../app/package.json) and the install command in [the plugin guide](../app/README.md).
- Review the [development checks](ANATOMY.md#run). All 111 tests passed with Node 26. The current checkout reported 963 lint errors and 40 TypeScript errors.

### Backlog

- Process logs, watch mode, `ports ps`, and orphan cleanup are ideas only.

## 2026-12-04

**Shipped:** Internal design notes now distinguish the BB panel rules from design preferences.

**For people:** Contributors can compare the rules with the [reasons behind them](DESIGN.md#taste-and-rationale).

**Next:** Not recorded

**Blocked:** Not recorded

**Proof:** [PR #8](https://github.com/forsvn-labs/app-preview/pull/8)

## 2026-09-10

**Shipped:** Agents can start only detected recipes and need confirmation for share, unshare, and kill. Scoped packages work.

**For people:** You can check the action and port before an agent exposes your app or stops a process.

**Next:** Not recorded

**Blocked:** Not recorded

**Proof:** [v0.2.9](https://github.com/forsvn-labs/app-preview/releases/tag/v0.2.9) · [Try it](FEATURES.md#ask-an-agent-to-run-a-preview)

## 2026-09-07

**Shipped:** Users pick manual or agent browser mode; Preview prefers the frontend ready URL.

**For people:** You can keep the browser closed until you want to see the app.

**Next:** Not recorded

**Blocked:** Not recorded

**Proof:** [v0.2.8](https://github.com/forsvn-labs/app-preview/releases/tag/v0.2.8) · [Try it](FEATURES.md#choose-when-the-browser-opens)

## 2026-09-06

**Shipped:** Users can list, share, and kill ports from the Ports panel.

**For people:** Check which process uses a port before you stop it.

**Next:** Not recorded

**Blocked:** Not recorded

**Proof:** [v0.2.6](https://github.com/forsvn-labs/app-preview/releases/tag/v0.2.6) · [Try it](FEATURES.md#find-a-listening-port)

## 2026-09-05

**Shipped:** Users can preview on a remote browser through BB Connect.

**For people:** Open the share URL on your phone while the app runs on the BB machine.

**Next:** Not recorded

**Blocked:** Not recorded

**Proof:** [v0.2.2](https://github.com/forsvn-labs/app-preview/releases/tag/v0.2.2) · [Try it](FEATURES.md#share-to-a-phone-or-remote-browser)
