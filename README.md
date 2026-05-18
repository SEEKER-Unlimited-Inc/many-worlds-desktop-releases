# Many Worlds Desktop — Releases

Public release artifacts for [Many Worlds Desktop](https://manyworlds.work).

Source code is maintained in a separate private repository. This repo exists only to host signed, notarized `.dmg` files and the `latest-mac.yml` auto-update manifest consumed by installed builds.

## Downloads

Latest stable release: see [Releases](../../releases/latest).

Prereleases (beta / rc) are tagged with `-rc.N` or `-beta.N` suffixes and marked accordingly.

## Auto-update

Installed builds of Many Worlds Desktop poll this repo's `latest-mac.yml` for new versions via [electron-updater](https://www.electron.build/auto-update). No action is needed from users.
