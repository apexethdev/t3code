# Personal T3 Code frontend

This branch (`stable-frontend`) is a T3 Code **stable** release tag plus a small patch that adds a "Dock terminal in
right panel" setting. Upstream closed the PR (pingdotgg/t3code#19868). The owner runs the official,
signed stable **T3 Code (Beta)** desktop app and loads this branch's web build as a
[custom frontend](docs/user/custom-frontends.md). There is no custom app build any more.

Do not open PRs upstream from this branch.

## Layout

- `stable-frontend` = `<installed stable tag>` + the dock patch + this file. Stay on stable tags
  (`vX.Y.Z`); the owner does not want nightly. The base tag must match
  the version in **About T3 Code**, because the installed app supplies the desktop bridge and server.
- The patch: the dock setting and its follow-ups (shortcut visibility, focus handling, a "Terminal"
  header, docking on by default), the docked terminal and right panel opening on their own in a
  thread (new ones too) whose terminal was never opened, a taller default terminal, entering a
  thread always focusing the composer, the right panel opening at 40% of the window,
  double-clicking a resize handle to restore its default, and the translated strings. Mostly `apps/web`, plus one setting in `packages/contracts`.
- It is checked out in the main checkout, `~/development/t3code`, and the Pro's app loads
  `apps/web/dist` from there. Checking out another branch and building changes the live frontend.
- `stable-dock` is the old branch for custom DMG builds. It is no longer installed.
- Remotes: `origin` is the owner's fork. Upstream is `https://github.com/pingdotgg/t3code`.

## When the app updates

The app updates itself on the stable channel. Until the branch is rebased, the frontend is older
than the app, which can break. Follow "Keep your fork up to date" in
`docs/user/custom-frontends.md`:

```sh
git fetch upstream --tags
git rebase --onto vNEW vOLD stable-frontend   # vNEW = "v" + the version in About T3 Code
vp i && vp run check:changed
cd apps/web && vp build                    # the app reloads when dist/index.html changes
```

The MacBook Air (`ssh mbair`) has the same checkout at `~/development/t3code`, without installed
dependencies, and loads `apps/web/dist` from it. Build here, then copy the build over once its app is on
the same version: `rsync -a --delete apps/web/dist/ mbair:development/t3code/apps/web/dist/`.

Conflicts are common in `ChatView.tsx`, `ThreadStatusIndicators.tsx`, `terminalFocus.ts` and the
translation catalogs. For catalogs, take the tag's files, run `vp run i18n:generate` in `apps/web`,
then keep the tag's files plus only the new keys so the diff stays small.

Pushing a rebased branch to the fork is a force push. Ask the owner first.

## Using it

In the desktop app, **View → Use Custom Frontend…**, browse to
`~/development/t3code/apps/web/dist`, then **Trust and Use**. **View → Restore Bundled
Frontend** switches back.

The official app's settings schema has no dock setting, so it drops it when it saves client
settings. The frontend treats a missing value as on, so docking stays on; turning it off does not
survive a restart.
