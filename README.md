# appimage-update

Keep a folder of AppImages current, and keep their file names honest.

One bash script, no daemon, no database. It looks at every `.AppImage` in a
folder (by default `~/Applications`), asks each upstream what the current
release is, downloads and verifies the new build, and renames the file to the
name upstream actually publishes when your copy is up to date but badly named —
for example `anicraft-0.2.0-linux-x86_64.AppImage` that is really version
0.3.0, or `SomeApp-latest.AppImage` that should carry a version.

## What it does

- **Finds the update source per app.** AppImages carry their own update
  metadata in an ELF section called `.upd_info`
  (`gh-releases-zsync|owner|repo|channel|glob` or `zsync|url`). That is read
  with `readelf`, which only ever reads the file.
- **Checks the published release**, not a zsync diff: it queries GitHub's
  release API (or a plain `HEAD` request for vendor download links), picks the
  asset for this architecture, and compares it to what you have.
- **Verifies before swapping.** GitHub publishes a SHA-256 digest for every
  release asset; the download goes to a `.part` file in the same folder, is
  checked against that digest and the expected size, and is only then moved
  into place. A file that fails verification never replaces the one you have.
- **Fixes names only when content is provably identical** — matching digest, or
  matching size and version. It never renames a file you have customised.
- **Keeps launchers working.** Renames rewrite the `Exec=` line of any
  `.desktop` entry that pointed at the old path, retarget symlinks in the
  folder and in `~/.local/bin`, and refresh the desktop database.
- **Keeps backups.** Replaced files go to
  `~/.local/state/appimage-updater/backups/<timestamp>/`, and the last few runs
  are kept (`--keep`, default 2).
- **Checks the launch menu at the end of every run**, so the menu and the folder
  agree: no AppImage without an entry, no entry pointing at a file that is gone,
  no app listed twice, no entry with a missing icon. `--fix-menu` repairs what
  it finds. [Details](#the-launch-menu).

## Requirements

`bash` 4+, `curl`, `jq`, `awk`, `perl`, and `readelf` from GNU binutils.
Optional:

- `gh` — used automatically when you are signed in, which avoids the anonymous
  GitHub API rate limit (60 requests/hour; enough to exhaust on a big folder).
- `update-desktop-database` — refreshes the menu cache after a rename.
- `notify-send`, or `omarchy-notification-send` on Omarchy — for `--notify`.

## Install

```sh
git clone https://github.com/jeffsauer/appimage-update
chmod +x appimage-update/appimage-update
./appimage-update/appimage-update --check
```

Drop it anywhere on `PATH`, or set `APPIMAGE_DIR` to point at your folder.

## Usage

```
appimage-update [options]

  -d, --dir DIR      Folder with AppImages (default: $APPIMAGE_DIR or ~/Applications)
  -c, --check        Report only; exit 1 when something is outdated
  -n, --dry-run      Show what would happen, change nothing
      --rename-only  Only fix filenames, never download
      --no-rename    Update in place, keep the current filenames
      --force        Re-download even when the file looks current
      --no-backup    Do not keep copies of replaced files
      --keep N       Number of backup runs to keep (default: 2)
      --notify       Send a desktop notification with the summary
      --desktop-dir DIR
                     Where .desktop files live (default: ~/.local/share/applications)
      --no-menu-check
                     Skip the launch menu check that runs at the end
      --fix-menu     Repair the launch menu (see below)
  -v, --verbose      Show API and download details
  -h, --help         Help
      --version      Version
```

Example session:

```
$ appimage-update --check
appimage-update 1.1.0 — /home/you/Applications (38 AppImages, x86_64)
dry run: nothing will be changed
  = audacity-linux-4.0.2-x86_64.AppImage — up to date (Audacity-4.0.2)
• cadcraft-0.20.1-linux-x86_64.AppImage — would update to cadcraft-0.21.0-linux-x86_64.AppImage (0.20.1 → 0.21.0)
✓ anicraft-0.2.0-linux-x86_64.AppImage — would rename to anicraft-0.3.0-linux-x86_64.AppImage
  ? LightBurn-Linux64-v1.7.08.AppImage — no update source

────────────────────────────────────────────────────────────
38 checked · 11 update(s) available · 26 current · 1 skipped · 0 failed

Launch menu (~/.local/share/applications)
✓ launch menu matches 38 AppImages
```

`--check` exits `1` when updates are available, so it fits a cron job or a bar
widget:

```sh
appimage-update --check --notify >/dev/null 2>&1
```

Exit status is `0` on success and `1` on any failure — also `1` with `--check`
when something is outdated, and `1` when the launch menu does not match the
folder.

## Where update information comes from

In order of precedence:

1. **The AppImage's own `.upd_info` section.** Most apps built with
   `appimagetool`, electron-builder or `linuxdeploy` ship this.
2. **`~/.config/appimage-updater/repos.conf`** — one entry per line, for apps
   that ship no metadata, or to override what they ship:

   ```
   # <filename glob>|<owner/repo>|<asset glob>|<channel>
   audacity-*.AppImage|audacity/audacity|audacity-linux-*-x86_64.AppImage|latest

   # a plain vendor download link instead of a GitHub release
   DevsFTP-*.AppImage|url|https://devsftp.com/download/download.php?file=linux-appimage
   ```

   `<channel>` is `latest` (the newest stable release), `latest-all` (newest
   release including prereleases) or an exact tag to pin a version. A `url`
   entry has no version in the file name, so it is detected by size and ETag.
3. **A built-in map** for the apps in the folder — edit `known_repo()` in the
   script if you want your own defaults in a fork.

If an app's own metadata stops working — a host that is down, a release that
was renamed — a mapping for that file is tried once instead. One example kept
in the built-in map: Hookshot's `.upd_info` points at a Forgejo instance that
is frequently offline, so the script falls back to its GitHub mirror.

## The launch menu

A file in the folder is not enough to launch an app: something has to write a
`.desktop` entry for it, and that is the half that rots. Renames and updates move
the target, and background integrators — `appimagekit`, `appimaged`, Omarchy's
`appimage-integrator` — write their own entries on top of the ones an app ships
inside itself. So every run ends by checking that the menu describes exactly
what is in the folder:

```
Launch menu (~/.local/share/applications)
• anicraft-0.3.0-linux-x86_64.AppImage has 2 entries (anicraft-0.desktop, ai.storyteller.anicraft.desktop) — keeping ai.storyteller.anicraft.desktop
• no launch entry for artcraft-launcher-0.20.5-linux-x86_64.AppImage
• 1 launch entries point at files that are no longer there
• artcraft-launcher-0.desktop has a missing icon (ai.storyteller.artcraft-launcher.png)
  repair with: appimage-update --fix-menu
```

Four problems are reported, and `--fix-menu` repairs all four:

| Problem | Repair |
|---|---|
| An AppImage with no entry | An entry is written from the `.desktop` file inside that AppImage, with `Exec`, `TryExec` and `Icon` pointed at the file you have. |
| An entry pointing at a file that is gone | Moved aside. Only entries whose target is inside your AppImage folder are touched — entries for apps installed elsewhere are left alone. |
| The same app listed twice | One entry is kept: the one the app maintains itself. The entry named after the file (`cadcraft-0.desktop`) is the one integrators delete and rebuild on every version change, so it is the one that goes missing. |
| An entry whose icon is gone | The icon is re-extracted from the AppImage. |

Everything removed goes to `~/.local/state/appimage-updater/backups/menu-<run>/`,
so a repair is always reversible; the last few are kept like the rest. `--check`
prints the same report with `would remove` / `would add` lines and changes
nothing. `~/.config/autostart` is scanned too. Use `--no-menu-check` to skip the
whole thing, which is also what makes `--check` ignore menu drift.

### If an integrator daemon is running

Integrators watch the folder and name their entry after the file up to the first
dot: `cadcraft-0.21.0-linux-x86_64.AppImage` → `cadcraft-0.desktop`. When a file
is replaced they delete that entry by name — which matches the *new* file just as
well — and then rebuild it by unpacking the new AppImage. If that rebuild is slow
or fails, the app silently vanishes from the menu; if the app also ships its own
entry, you get two. The updater waits up to 30 seconds for an integrator to
finish before checking, and `--fix-menu` heals whatever it left behind, so both
setups work. If you would rather the folder had one owner, point the integrator
somewhere else — for `appimage-integrator`, set `watch_directory` in
`~/.config/appimage-integrator/appimage-integrator.conf`.

## Notes and limits

- **No zsync deltas.** Downloads are full assets. `AppImageUpdate` and its CLI
  `appimageupdatetool` ([AppImageCommunity/AppImageUpdate][]) download only the
  changed blocks, which is much lighter on the bandwidth when upstream ships a
  `.zsync` file — worth using for a single big app. This script deliberately
  re-downloads the whole file: upstreams frequently forget to regenerate the
  `.zsync` next to a new asset, and a full download that is checked against the
  published digest either matches or fails loudly, whereas a delta can quietly
  produce a file that runs but is not the release. (For the record:
  `appimagetool` has no update mode at all — its `-u` only embeds update
  information when *building* an AppImage.)

[AppImageCommunity/AppImageUpdate]: https://github.com/AppImageCommunity/AppImageUpdate
- **Files with no metadata and no mapping are reported, never guessed.** If the
  vendor has no machine-readable "latest" link, add a `url|` line or update it
  by hand. LightBurn is a good example of this: its releases live in
  per-version directories, so there is nothing safe to auto-discover.
- **Prereleases are not silently adopted**, except when the app's own metadata
  asks for them (`latest-all`, which some nightly-style projects set). Pin such
  an app to stable with a config entry using `latest`.
- **Architecture is respected**: assets for `arm64`, `i686`, `riscv64` and
  friends are skipped when you are on `x86_64`, and vice versa.
- Only the AppImage payload is touched. Application settings in `~/.config` are
  never part of the swap.

## License

MIT — see [LICENSE](LICENSE).
