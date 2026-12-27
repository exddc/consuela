# consuela

<p align="center">
  <img src="https://static.wikia.nocookie.net/familyguyfanon/images/1/15/Consuela.png/revision/latest/scale-to-width-down/260?cb=20161215031734" alt="Consuela" width="80">
</p>

consuela is a macOS cleanup script that removes leftover Xcode data and developer caches. It scans the groups you selected, prints how much this run will remove, and asks before it deletes anything. `consuela --report` prints a read-only storage report instead.

The script permanently deletes the data it lists. It asks for confirmation unless you pass `-y`. Do not run it if you need to keep any listed data.

## What it cleans

**Xcode (`--xcode`)**

- Throwaway test clones in `~/Library/Developer/XCTestDevices`
- Simulator devices whose runtime is gone (`xcrun simctl delete unavailable`), skipped when consuela finds more than one Xcode
- Unavailable simulator runtimes (`xcrun simctl runtime delete`), skipped when consuela finds more than one Xcode
- Contents of DerivedData, CoreSimulator caches, simulator logs, xcodebuild cache
- SwiftPM cache and CocoaPods cache

consuela keeps available simulators, source code, and runtimes that a found Xcode still uses.

`simctl` decides what is unavailable for the selected Xcode only. Another Xcode, such as Xcode-beta, may still need those simulators and runtimes. When there are unavailable simulators or runtimes and consuela finds more than one Xcode, it skips `xcrun simctl delete unavailable` and `xcrun simctl runtime delete`, lists the Xcodes it found, and still cleans the other Xcode items. To remove an old runtime yourself, run `xcrun simctl runtime list`, check that no Xcode still needs it, then run `xcrun simctl runtime delete <id>`.

consuela finds Xcode with Spotlight, in `/Applications` and `~/Applications`, and at the `xcode-select` path. It ignores Xcodes in the Trash. An Xcode on another mounted volume counts only if Spotlight reports it or it is the selected Xcode. If Spotlight reports no Xcode and there are unavailable simulators or runtimes to delete, consuela warns that it checked only those folders and the selected Xcode.

Without Xcode, consuela skips XCTestDevices, unavailable simulators, and unavailable runtimes, and cleans the rest of the group.

When the plan includes Xcode data, consuela checks for your Xcode, Simulator, booted simulators, and `xcodebuild`. If any are running, it lists them and asks for confirmation even when you passed `-y`. It also asks when the check fails. So `-y` does not make an Xcode cleanup unattended while these tools run. Do not start Xcode builds or tests until cleanup finishes.

**XcodeBuildMCP (`--xcodebuildmcp`)**

In `~/Library/Developer/XcodeBuildMCP/workspaces/*`, removes the contents of `DerivedData` and finished `test-products/*.xctestproducts` with their completion markers. Keeps `state`, `locks`, `logs`, `result-bundles`, other files, and whole workspaces that hold a lock.

For test products, consuela uses the same protection rule as XcodeBuildMCP's own `purge` command. The other rules are stricter:

- A `DerivedData` folder qualifies only when every entry is a project folder with an `info.plist` or a `*.noindex` folder. One unknown entry or symlink skips the whole folder.
- A test products folder qualifies only when its name matches `<tool>_<time>_pid<n>_<hex>.xctestproducts`, and either its `.xcodebuildmcp-completed` marker exists or the owning process has exited.
- A workspace with anything in `locks`, or an unreadable `locks` folder, is skipped.

consuela checks these rules again right before it deletes. When `XcodeBuildMCP` runs, consuela lists it with the Xcode tools and asks even with `-y`.

**Caches (`--cache`)**

Package-manager and tool caches that refill on demand:

- npm, npx, Yarn, pnpm, Bun, pip, uv, and Poetry caches
- Homebrew downloads, plus `brew cleanup` for old formula versions and stale files
- TypeScript typings (`~/Library/Caches/typescript`), node-gyp headers, Corepack package managers, pnpm metadata, Next.js SWC binaries, Prisma engines, Electron downloads, and the Deno cache

See Cleanup policy for the exact command on each plan line.

Poetry: consuela empties `cache` and `artifacts` inside Poetry's cache directory (`poetry config cache-dir`, default `~/Library/Caches/pypoetry`). It keeps `virtualenvs`. If `poetry config virtualenvs.path` points inside `cache` or `artifacts`, consuela skips that folder.

**Other caches (optional)**

With `--cache`, which includes a run without flags, consuela also looks at each folder directly inside `~/.cache` and `~/Library/Caches`. It lists every folder of 1G or more that no plan line covers, largest first, before asking to proceed. At a terminal, the confirmation prompt lets you run the default plan (`y`), include all listed other caches (`a`), or pick them one by one upfront (`p`, asking `Wipe <folder> (<size>)? [y/N]`). Only confirmed folders are wiped; the folder itself stays. These sizes are not part of `Plan:`.

- It asks only at a terminal. With `-y` or without a terminal, it lists the folders as skipped and deletes none of them. `--dry-run` and `--report` list them.
- It never offers `*.ShipIt` and `*-updater` folders (pending app updates), `com.apple.*`, `com.spotify.client`, or `ms-playwright`.
- It never offers a folder that holds or sits inside a path a plan line already covers. For example, `~/Library/Caches/pypoetry` holds Poetry's virtualenvs, so it is never offered.
- Symlinks, paths outside the allowlist, and folders with entries another user owns are skipped.

The app that wrote a folder downloads or rebuilds what it needs again. Quit the app first if it is running, such as a browser before you wipe its cache.

**Docker (`--docker` / `--docker-all`)**

- Unused images, including tagged images that no container uses
- Stopped containers and build cache (`docker system prune -af`)

**Docker dangling (`--docker-dangling`)**

- Dangling images, stopped containers, and build cache (`docker system prune -f`)

The Docker line is an estimate (`~`). consuela adds the Images, Containers, and Build Cache rows of the reclaimable column in `docker system df`. Those rows count images that no container uses, tagged or dangling, stopped containers, and build cache that is not in use. The real amount can be higher or lower. For example, df counts an image as in use while a stopped container refers to it, but prune removes that container first and can then remove the image.

`--docker` removes all of those. `--docker-dangling` keeps tagged images and some build cache, so it usually frees less than the estimate.

Build cache and images can share layers, so consuela adds the reclaimable column only. It never adds the image total to the build cache total.

After the plan, `--docker` lists kept Docker volumes sorted largest first (collapsing `0B` anonymous volumes into a count line) with their size and container usage. Volumes are never part of `--docker`, and their sizes are not in `Plan:`.

consuela resolves the Docker context once, the same way the `docker` command does. The lookup follows `DOCKER_HOST`, `DOCKER_CONTEXT`, and `docker context use`. The scan and the prune both use that context. The plan shows the context name for local sockets and the full endpoint for remote endpoints, `--docker-volume`, and `--report`. Any `unix://` socket counts as local. With `-y`, consuela skips Docker cleanup when the endpoint is not a `unix://` socket or cannot be read. Run consuela without `-y` to confirm a remote cleanup at the prompt.

## Opt-in targets

These flags are never part of a run without flags. Name them to include them. A run with only opt-in flags scans only those targets.

| Flag | Removes | Keeps |
| --- | --- | --- |
| `--xcode-previews` | Xcode Previews simulators, with `xcrun simctl --set "~/Library/Developer/Xcode/UserData/Previews/Simulator Devices" delete all` | the rest of `Xcode/UserData`, and `Simulator%20Devices` |
| `--fusion` | in `~/Library/Application Support/Autodesk/webdeploy/production`: Fusion version folders no launcher points to, and with them launchers whose version is gone | the active version, its launcher, `meta`, folders without a Fusion app, and folders newer than the launchers |
| `--simulators` | what you pick at the prompts: downloaded runtimes with their simulators, and simulators of 100M or more (delete or erase) | everything you do not pick, and running simulators |
| `--docker-volume NAME` | one named Docker volume, with `docker volume rm NAME` | every volume you did not name |

**Xcode Previews.** simctl deletes only registered devices, the folders with a `device.plist`. Folders without one stay. consuela never deletes `Xcode/UserData` itself. The Xcode check described above also covers this flag.

**Fusion.** Fusion keeps each version it streams in a folder named by a hex hash, about 11G each, and leaves old ones behind after updates. The `Autodesk Fusion.app` launcher symlink points into the active version. A folder qualifies only when all of these hold:

- No launcher resolves into it.
- Its name is lowercase hex, and it holds `Autodesk Fusion.app` or `Autodesk Fusion 360.app`.
- It is not newer than the launchers. A newer folder can be an update that is still downloading, so consuela keeps it and warns.

consuela skips the whole flag when no launcher points to a version, or when a process runs from `webdeploy`, such as Fusion or its streamer. It checks these rules again right before it deletes. Open Fusion once afterwards to confirm it starts.

**Simulators.** `--simulators` asks about each item at a terminal. It never picks a runtime or simulator by itself. With `-y`, `--dry-run`, or without a terminal, it lists the items and deletes none of them. Their sizes are not part of `Plan:`.

- **Runtimes**: `Delete runtime iOS 18.5 (8.0G) and its 13 simulator(s) (4.2G)? [y/N]`. `y` runs `xcrun simctl delete` on those simulators, then `xcrun simctl runtime delete`. Deleting the simulators first leaves none without a runtime. A runtime serves every Xcode on the Mac. Xcode > Settings > Components downloads it again.
- **Simulators** of 100M or more: `Big Phone (iOS 26.5, 4.0G, last used 2026-09-16): delete, erase, or keep? [d/e/K]`. `e` runs `xcrun simctl erase`, which resets the simulator to factory state and keeps it.

consuela asks about runtimes first, largest first, and skips the simulators of a runtime you deleted. The runtime that matches the selected Xcode's simulator SDK is marked `[selected Xcode]`. It offers only runtimes that `xcrun simctl runtime list` reports as ready and deletable, and that have no second image. A running simulator is never offered, and neither is its runtime.

Right before each step, consuela checks the simulator states again. It skips runtimes while any simulator runs (`launchd_sim`), in any device set, because Previews and test clones are not in `simctl list`. It reads the runtime's simulators again at that moment, so a simulator created after the scan is deleted with its runtime.

**ShipIt folders are never deleted.** Electron apps stage updates in `~/Library/Caches/<id>.ShipIt`. `ShipItState.plist` is JSON, and its `updateBundleURL` names the pending update. Cursor, for example, can hold a pending update that it installs on the next quit. `--report` lists these folders with the pending update and whether the updater runs.

**Docker volumes.** `--docker-volume NAME` deletes only the volumes you name. Repeat the flag for more. consuela never picks a volume from its name, age, size, or link count. It refuses a volume when:

- the volume does not exist,
- any container uses it, running or stopped,
- Docker cannot tell whether a container uses it,
- the endpoint is not a local `unix://` socket.

Each volume asks you to type its name at a terminal. This happens even with `-y`, and the run fails without a terminal. Right before `docker volume rm`, consuela checks again that the pinned context points to the same endpoint and that no container uses the volume. `--docker-volume` does not run `--docker` or any other group. consuela never runs `docker volume prune` or `docker system prune --volumes`.

## Storage report

```sh
consuela --report
```

`--report` scans every group and every opt-in target, prints sizes, and exits. It never deletes, with or without `-y`, and takes no group flags. It takes about a minute on a large disk. The report has these parts:

- **Cleanup targets**: each plan line with the flag that selects it, then the other caches of 1G or more that a run at a terminal asks about. Sizes are measured on disk. `~` marks an estimate of what the command frees, and `?` an unknown size. Totals show the run without flags and the opt-in flags separately.
- **Docker volumes**: name, size, and how many containers use each one.
- **Simulators and runtimes**: what `--simulators` would ask about.
- **Review only**: data consuela never deletes. It includes `/Library/Developer/CoreSimulator/Caches/dyld`, simulator devices, iOS DeviceSupport, ShipIt updates, Playwright browsers, Fusion webdeploy folders that `--fusion` keeps (the active one is marked), Notion, Spotify, Linear, and BambuStudio data, Poetry virtualenvs, the Docker Desktop disk image, `docker system df`, and space that frees itself: Time Machine local snapshots, `Deleting-*` folders in the temp folder, and simulator runtimes that simctl is still deleting. Each line says how to clean that data safely, if there is a way. A `>` before a size means part of the folder was unreadable.

The report checks fixed paths only. It does not search the whole disk.

## Install

Install with Homebrew:

```sh
brew install exddc/tap/consuela
```

Or run the installer:

```sh
curl -fsSL https://raw.githubusercontent.com/exddc/consuela/main/install.sh | sh
```

Homebrew installs the latest release. The installer installs the latest commit on `main`, which can be newer than the version `consuela --version` prints.

## Update

If you installed with Homebrew, update with Homebrew:

```sh
brew upgrade consuela
```

On a Homebrew install, `consuela --update` prints that command and changes nothing.

If you used the installer, replace your installed consuela with the latest version from GitHub:

```sh
consuela --update
```

`--update` downloads the latest `install.sh` from `main` and runs it with `CONSUELA_BIN` set to the directory of the consuela file you ran. It must be the only argument. If the file has not changed, the installer leaves it alone and says so.

`CONSUELA_URL` and `CONSUELA_SHA256` apply to the consuela download, as with the installer. Nothing checks the installer itself, so you trust it the same way as with `curl | sh`.

consuela refuses to update a symlink or a copy named anything other than `consuela`. If a symlink points into a git clone, run `git pull` in the clone.

Installations from before `--update` existed do not know the flag. Update them once by running the install command again. For a custom install directory, pass the same `CONSUELA_BIN`:

```sh
curl -fsSL https://raw.githubusercontent.com/exddc/consuela/main/install.sh | CONSUELA_BIN=/path/to/bin sh
```

## Usage

Run the full cleanup:

```sh
consuela
```

`-y` skips the confirmation prompt, except in the Xcode and Docker cases described above. `--dry-run` prints the plan and exits without deleting.

```sh
consuela --xcode
consuela --cache
consuela --docker
consuela --docker-dangling
consuela --xcode --cache
consuela --dry-run --cache
consuela --dry-run --xcode-previews --xcodebuildmcp
consuela --fusion
consuela --simulators
consuela --docker-volume my-volume
consuela --report
```

With group flags, consuela scans only those groups.

consuela exits 0 after a dry run or report, when nothing needs cleaning, or when every step succeeds. It exits 1 for a usage error, a declined prompt, a failed step, or when it cannot start, for example outside macOS. When a step fails, consuela runs the remaining steps and lists the failed ones on stderr. If consuela cannot scan something, such as Docker with the daemon stopped, it prints a warning and skips it. The exit status does not change.

Disk Utility may still report the old free space until Time Machine local snapshots expire. The delay is not a failed cleanup. consuela notes local snapshots after a cleanup, and `consuela --report` lists them along with deletes macOS has not finished yet. To free the snapshots right away, run `tmutil deletelocalsnapshots /`. That also removes these local restore points, and consuela never runs it.

## Cleanup policy

Each plan line names the target that will be cleaned. A `~` before a size marks an estimate. The command on that line can free more or less than shown. The `Plan:` line shows the combined total with estimated sizes broken out.

- **Wipe directory contents** (`clear_dir`): delete everything inside a cache directory, keep the directory. Used for DerivedData, CoreSimulator caches, simulator logs, xcodebuild, SwiftPM, Bun's install cache, Homebrew's download cache, and for npm/Yarn/pip/uv/CocoaPods when the tool is not on PATH.
- **Allowlist**: consuela resolves symlinks before it wipes a directory or deletes XCTestDevices. The resolved path must match one of these entries:
  - Inside only: `~/Library/Caches`, `~/.cache`
  - The directory itself or inside: `~/Library/Developer/Xcode/DerivedData`, `~/Library/Developer/CoreSimulator/Caches`, `~/Library/Developer/XCTestDevices`, `~/Library/Logs/CoreSimulator`, `~/.npm`, `~/.bun/install/cache`, `~/.yarn/cache`
  - Exactly this directory: `~/Library/Developer/Xcode/UserData/Previews/Simulator Devices`, and `~/Library/Developer/XcodeBuildMCP/workspaces/<one name>/DerivedData`
  - Any other path is skipped with a warning during the scan. `/` and `$HOME` are never allowed.
  - Test products are checked against their exact parent folder, and refused when they are symlinks.
- **Ownership**: when a folder to wipe holds a top-level entry that another user owns, such as a root-owned node-gyp folder left by `sudo npm`, consuela skips the whole folder with a warning. `rm` cannot delete it without sudo, and consuela never runs sudo.
- **No double counting**: when two plan lines would cover the same folder, or one inside the other, the later one skips it with a warning.
- **npm / Yarn / pip / uv / CocoaPods**: when the tool is installed, run its own cache command (`npm cache clean --force`, `yarn cache clean`, `pip cache purge`, `uv cache clean`, `pod cache clean --all`).
- **npx**: `npm cache clean --force` empties only `_cacache`, so consuela also wipes the contents of `_npx` in npm's cache directory. npx downloads a package again the next time you run it. The npm line counts `_cacache` only.
- **pnpm**: `pnpm store prune` only. That removes packages no project references. It does not delete the store directory. The size shown is the whole store, marked `~` as an estimate. If pnpm is not installed, consuela leaves the store alone.
- **Homebrew**: delete the contents of `brew --cache` (downloaded bottles and source archives). A custom `brew --cache` outside the allowlist is skipped. Then run `brew cleanup`, which removes old installed formula versions, cask staging folders, old portable Ruby versions, and Homebrew logs. Its size comes from `brew cleanup -n`, without the paths inside `brew --cache`, and is marked `~`. The line appears only when brew is installed.
- **Node and tool caches**: wipe the contents of `~/Library/Caches/typescript`, `~/Library/Caches/node-gyp`, `~/.cache/node-gyp`, `~/.cache/node/corepack`, `~/Library/Caches/pnpm`, `~/Library/Caches/next-swc`, `~/.cache/prisma`, `~/Library/Caches/electron`, `~/Library/Caches/electron-builder`, and `~/Library/Caches/deno`. Each tool downloads what it needs again, so the first install or build afterwards needs a network connection.
- **Docker**: `docker system prune -af` for `--docker` / `--docker-all`, or `docker system prune -f` for `--docker-dangling`. Neither command removes volumes.

npm, Yarn, pnpm, pip, uv, and Poetry commands run from your home directory. consuela sets `npm_config_logs_max=0`, `npm_config_update_notifier=false`, and `PYTHONDONTWRITEBYTECODE=1`, so scans leave no npm logs or Python bytecode behind. Config files in the current directory, such as `.npmrc` or `.yarnrc.yml`, do not change what gets cleaned. Config in your home directory and environment variables such as `UV_CACHE_DIR` still apply. These commands use your global tool versions.

## Contributing

Pull requests are welcome if you have a command that you think would be useful to add to the collection.

These are commands that I use with my development setup, so commands for other setups, languages, and tools may be missing. You are welcome to add them, but please include a description of the command and why it is useful in the pull request.

## License

MIT. This is a collection of scripts, so do what you want with it.
