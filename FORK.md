# Fork notes (herdr-app)

This file lives only on the `fork` branch of lunelson/herdr-app. Never commit it to `master` or a PR branch, and leave it out when cherry-picking patches for upstream. Read it with `AGENTS.md`: it adds to those rules and never replaces them. Machine-specific notes (what is installed where, and when) go in the gitignored `AGENTS.local.md`.

## What the fork is

A machine running the fork has a Herdr.app built from this checkout's `fork` branch instead of an official release. It's built with `scripts/install-macos` and moved to `/Applications` (see Building), signed with the local `Herdr Local Dev` code-signing certificate in the login keychain when present (`Authority=Herdr Local Dev`; falls back to ad hoc), and `~/.local/bin/herdr-app` points at it. Signing with a persistent local certificate keeps macOS TCC permissions (Full Disk Access, folder grants) valid across fork rebuilds. It reports the version of the upstream code it is based on. Builds from source never check for or install updates (`src/update.rs`: only release builds set `HERDR_APP_RELEASE`), wherever the bundle lives.

It's paired with a fork build of herdr-core from the sibling checkout `../herdr-core` (branch `fork`; see its `FORK.md`). Some patches need both halves.

## Keep only one Herdr.app

While on the fork, don't keep an official copy of the app on the machine. Both copies have the bundle ID `dev.herdr.app`, and macOS starts apps by bundle ID (Dock, Spotlight, `open -a Herdr`, and System Settings' "Quit & Reopen" after a privacy permission change), so it may pick either. If the official copy starts, it points `~/.local/bin/herdr-app` at itself and installs its own update, and the first start after such an update runs `hc update`, which replaces the fork core. Check with `lsregister -dump | rg '^path:.*/Herdr\.app'`: only `/Applications/Herdr.app` should show.

## Branches

- `fork`: the latest upstream release tag plus the patches below and this file, each its own commit. It tracks `origin/fork` on lunelson/herdr-app; it is rebased onto a release tag (`v*`) by naming it explicitly, never onto `upstream/master`, so every build sits on code upstream released. For the 2026-12-21 build we took all of upstream through `v0.1.21-22-gf68344d`. Return to release tags with the first release after v0.1.21. The primary Mac builds it for both Macs. Never open a PR from it.
- PR branches (e.g. `fix/display-palette`): cut from `upstream/master`, carrying one patch each. Upstream work happens on branches like these, never on `fork`.
- `master`: tracks upstream; keep it untouched.

Remotes: `origin` is lunelson/herdr-app, `upstream` is herdrdev/herdr-app. Every local branch is pushed to `origin` and tracks it, PR branches too, whether or not their PR is open (`git push -u origin <branch>`).

## Patches carried on `fork`

| Patch | Upstream | Status |
|---|---|---|
| `fix: tell the core the theme's palette so programs see its colors (#827)`: display facts sent to the core include the theme's 16 ANSI colors, so programs asking for them (OSC 4, e.g. Pi's default theme) get the theme's colors. Needs the core patch in `../herdr-core`. | issue [herdrdev/herdr-app#827](https://github.com/herdrdev/herdr-app/issues/827); PR [herdrdev/herdr-app#1420](https://github.com/herdrdev/herdr-app/pull/1420) (`fix/display-palette`) | PR opened 2026-11-24 |
| `feat: layout blocks can fit their content with size {"fit": true}`: a third layout size, so a block in a row (column) takes its content's width (height); used by herdr-mods' `ln-main` tab bar. App only. | none yet; it grows the app's core (layout documents), so it needs Can's go before a PR (`AGENTS.md`) | on `fork` only |
| `feat: toggle connected machines visibility in sidebar and picker`: a server-icon toggle in the `Spaces` header flips persisted `shared("machines.hidden")`, hiding remote machines from `spaces` (and its fallback git polling), `agents` (and `agent.next`/`prev`), `picker`, and `workspace-status`. App mods only. | none yet | on `fork` only |
| `feat(macos): sign local fork builds with Herdr Local Dev certificate`: `scripts/install-macos` signs with the `Herdr Local Dev` identity (falling back to `-`), keeping macOS TCC permissions stable across rebuilds. Paired with the core signing patch in `../herdr-core`. | none (fork-only) | on `fork` only |
| `fix: keep terminal cell backgrounds inside the grid` | fork only | `EXTEND_CELL_BACKGROUNDS` in `src/terminal.rs` disables alternate-screen edge fills in the margins. Pane headers still follow the program background. |
| `build(macos): support paired fork installs` | fork only | Pass `--stage /absolute/path/Herdr.app` to `scripts/install-macos` to bundle and sign the packaged binary without Cargo, registration or CLI relinking. |
| `fix: keep helpers with their new parent after handoff` | fork only | Follow the core fork’s `terminal.reparent` events so the helpers list and `herdr-app ls` update immediately. |

Update this table when a patch is added, lands upstream, or is dropped.

## Paired builds

For binary installs use [lunelson/herdr-builds](https://github.com/lunelson/herdr-builds) (private). The primary Mac maintains both `fork` branches. After rebasing, testing and pushing both, run `./herdr-builds/herdr-publish` from their parent directory. Publishing leaves the running app and core alone. The local reinstall steps below are only for updating the primary Mac itself.

On a receiving Apple Silicon Mac, use `herdr-upgrade` for the latest pair or `herdr-upgrade <fork-tag>` for an older pair. No source checkouts are needed. This restarts the core, so ask the owner before running it. Reopen the app afterwards. Keep only the fork app installed and use the same local signing identity on each successive install on that Mac. The installed manifest is in `~/.local/share/herdr-core/fork.json`.

## Setting up a new machine

1. Clone lunelson/herdr-app and lunelson/herdr-core side by side, add `upstream` remotes (herdrdev/…), and check out `fork` in both.
2. Create `AGENTS.local.md` in each checkout (gitignored) with a line saying to read `FORK.md`, plus anything specific to that machine.
3. Install Zig 0.16 (see Building), and create a self-signed Code Signing certificate named `Herdr Local Dev` in `~/Library/Keychains/login.keychain-db` (with `-T /usr/bin/codesign` so builds don't prompt) so TCC grants survive rebuilds.
4. Install the core first (`../herdr-core/FORK.md`), then the app (Building). Remove any official Herdr.app first (Keep only one Herdr.app).
5. Verify (below).

## Building

Builds need Zig 0.16, installed globally through mise (`zig@0.16.0`). Inside hc terminals the `just` mise shim may find no version, so call `bash scripts/install-macos` directly. Never run a bare `target/*/herdr-app` without a scratch `HERDR_APP_HOME` (`AGENTS.md`).

`scripts/install-macos` always writes `~/Applications/Herdr.app`. Move the result over `/Applications/Herdr.app` so only one Herdr.app exists (a running Herdr keeps going; it picks up the new build when reopened):

```sh
bash scripts/install-macos
rm -rf /Applications/Herdr.app && mv ~/Applications/Herdr.app /Applications/Herdr.app
LSR=/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister
"$LSR" -u ~/Applications/Herdr.app; "$LSR" -f /Applications/Herdr.app
ln -sfn /Applications/Herdr.app/Contents/MacOS/Herdr ~/.local/bin/herdr-app
```

## Updating `fork` when upstream moves

Move `fork` only when upstream tags a release; commits on `upstream/master` past the latest tag wait for the next one. The app and the core are versioned and released separately: each fork moves to its own repository's newest tag, the pair an official install also ends up with. Update both forks in one go, core first, so the app never runs against a core without its half of a patch. To see whether there's a new release, run in each checkout:

```sh
git fetch upstream --tags
tag=$(git describe --tags --abbrev=0 --match 'v*' upstream/master)
git log --oneline "$(git merge-base fork upstream/master)..$tag"   # empty: nothing to move to
```

1. If herdr-core has a new release, update the core fork first (`../herdr-core/FORK.md`). That restarts the user's real core; ask first.
2. `git switch fork && git rebase --onto "$tag" "$(git merge-base fork upstream/master)"`. The `--onto` form is right whether the old base is behind the tag or ahead of it; a plain `git rebase "$tag"` from a base ahead of the tag would replay untagged upstream commits as fork commits.
3. Carried patches are written on PR branches cut from `upstream/master`, which can be ahead of the tag. When a patch conflicts with upstream code the tag doesn't have yet, resolve on the release's side and keep only the patch's own change. The next tag brings that code back, so the same spots can conflict again the other way: the patch's PR branch shows its `upstream/master` shape.
4. If a carried patch has landed upstream, it was squash-merged, so it won't match: the rebase stops with conflicts or empty commits. Drop the carried commit (`git rebase --skip`, or `git rebase -i` and delete it) and update the table above.
5. Run `just test` (what CI runs). If `just` can't run, run its two lines directly: the `bun test scripts/…` list and `cargo test --locked`. Known failures that aren't the rebase's doing: `herdr-shell`'s `tests::render::a_readonly_script_editor_remains_selectable` fails on the primary Mac on `fork` as of 2026-12-18 (its simulated `ctrl-c` copies nothing), and with `tag.gpgSign=true` in git config the two `dependencies::tests` that run `git tag v1` fail with `no tag message?` (run them with `GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=tag.gpgSign GIT_CONFIG_VALUE_0=false`).
6. Reinstall (see Building), then quit Herdr and reopen `/Applications/Herdr.app`. Ask the user before quitting their app.
7. Verify (below).
8. `git push --force-with-lease origin fork`. After a rebase, `fork` and `origin/fork` have diverged on purpose: don't `git pull`, which would merge the old history back in. On another machine, take the pushed branch with `git fetch origin && git reset --hard origin/fork` (only when that machine's `fork` has no commits of its own).

To carry an upstream fix before it is released, cherry-pick it onto `fork` (`git cherry-pick -x <sha>`) and add it to the table above as a carried patch; the rebase onto the release that includes it drops it as empty.

PR branches stay on `upstream/master`: rebase them there and push them (`git push --force-with-lease origin <branch>`).

## Verify after a reinstall

- `herdr-app --version` reports the upstream version the fork is now based on, and `pgrep -lf Herdr.app` shows it running from `/Applications/Herdr.app`.
- `codesign -dvv /Applications/Herdr.app` and `codesign -dvv "$(readlink -f ~/.local/bin/hc)"` both say `Authority=Herdr Local Dev` (and `codesign -d -r -` shows `certificate leaf = H"..."`, not `cdhash`): the app and core forks are in place, not official builds.
- `lsregister -dump | rg '^path:.*/Herdr\.app'` lists only `/Applications/Herdr.app`.
- The palette patch works: Pi with its default theme shows the Herdr theme's colors.
- The personal mods still load on the new version: `just check` in `../herdr-mods`, then `herdr-app status` shows no errors.

## Going back to the official app

Once official releases carry every patch the machine depends on:

1. Quit Herdr and delete `/Applications/Herdr.app` (the fork).
2. Install the official app from herdr.dev into `/Applications`. Opening it points `~/.local/bin/herdr-app` at itself.
3. Let it update if it offers one. Then `hc update` for the official core (`../herdr-core/FORK.md`).
4. On that machine, delete `AGENTS.local.md` or mark it retired. Once no machine uses the fork, delete the `fork` branch.
