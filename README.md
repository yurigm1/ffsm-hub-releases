# FFSM Hub: Releases

**One homebrew for every FFSM save manager** on a modded Nintendo Switch (custom firmware). Open it to see which FFSM apps
exist, which ones are on your SD card and whether they are up to date, and install or update them in one step. It runs
straight on the console with no PC needed.

This repository only hosts the downloads. Get `ffsm-hub.nro` from the [Releases](../../releases) page, or let
[sphaira](https://github.com/ITotalJustice/sphaira) install and update it (see below).

> **Unofficial fan project.** Not affiliated with or endorsed by Square Enix or Nintendo. Always keep your own backups.
> Use at your own risk.

## What it does

- Lists every FFSM save manager (the list is `index.json` in this repository, so new games appear without a new hub release).
  Apps that have no release yet are shown as **COMING SOON**.
- Shows what is installed in `sdmc:/switch/ffsm/` and which version, and whether a newer one is available (stable and dev builds).
- Installs or updates one app: the file is downloaded, checked (size and SHA-256) and only then put in place; the old file is kept
  until the new one is verified. Your saves, backups and settings are never touched.
- Installs the diagnostic builds of an app (a zip of test NROs) and can **uninstall** any installed NRO (only that file; saves, backups
  and settings stay).
- Asks you when a newer FFSM Hub is available; the hub is always first in the list.
- **Tools** tab: a health check of `/switch/ffsm/` (leftover files of interrupted installs, broken NRO files, the folders of the older
  layout) with a cleanup that only ever removes `.part` / `.bak` files and old NRO copies.
- **Options** tab: auto check for hub updates (on by default: one request at startup) and auto check for updates on startup (off by
  default; the saved answers show until you press Refresh). Unchanged answers cost nothing against GitHub's hourly limit.
- Shows the release page address and notes of each app (no browser needed).
- Works offline: the installed list always shows; the last answers from GitHub are kept on the SD card.

GitHub allows about 60 requests per hour without logging in; the hub keeps its answers, asks only whether they changed, and tells you when the limit is reached.

## Install

**With sphaira (recommended), for automatic updates:**

1. Download [`ffsm-hub.json`](ffsm-hub.json) and copy it to `sdmc:/config/sphaira/github/ffsm-hub.json` on the SD card.
2. Open sphaira, go to the GitHub menu and pick **FFSM Hub**, then the latest release.
3. It installs to `/switch/ffsm/ffsm-hub.nro`.

**Manually:** download `ffsm-hub.nro` from the latest release and copy it to `sdmc:/switch/ffsm/`.

**Test builds** (not stable): [`ffsm-hub-dev.json`](ffsm-hub-dev.json) installs the rolling dev build,
[`ffsm-hub-diag.json`](ffsm-hub-diag.json) the diagnostic binaries, both into `/switch/ffsm/`. Use them the same way.

All FFSM apps share the folder `sdmc:/switch/ffsm/`; the hub keeps its own files in `sdmc:/switch/ffsm/ffsm-hub/`.

## Using it

Open **FFSM Hub** from sphaira or the homebrew menu. The **Apps** tab lists the apps; press A on one to see its versions and to
install or update it. **Refresh** asks GitHub again. Press + to quit.

## License

GPL-3.0-or-later, see [LICENSE](LICENSE).
