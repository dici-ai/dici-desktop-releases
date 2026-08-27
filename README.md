# dici desktop — installer downloads

This repository exists to **host files, not code**. It carries no source: every release here
is a set of installers for the dici desktop app, published from the private
`dici-ai/dici-control` repository by a human running `npm run release`.

## If you are looking for the app

Go to the download page: **https://dici-privacy.netlify.app/downloads/desktop/**

Those four buttons always point at the current build. The releases in the sidebar are the
archive — every version ever published, kept forever, if you need to go back to an older one.

dici is an internal tool for one team, handed out by invitation only. Installing it without
an invitation gets you nothing usable: the app talks to a *Brain* that your team provisions
for you, and it refuses to do any work until someone has issued you an access code. The
download page says the same thing at more length.

## What a release contains

Each `v<version>` tag carries the installers for that build, under the names electron-builder
produced them with:

| platform | file |
|---|---|
| macOS (Apple Silicon) | `dici-<version>-arm64.dmg` |
| macOS (auto-update) | `dici-<version>-arm64-mac.zip` |
| Linux (Debian/Ubuntu) | `dici_<version>_amd64.deb` |
| Linux (AppImage) | `dici-<version>-x86_64.AppImage` |
| Windows | `dici-Setup-<version>.exe` |

A release may legitimately be missing a platform — a Windows-less build is a normal state, and
the download page greys that platform out for that version rather than offering a broken link.

The app's own updater does **not** read this repository's release list. It reads three feed
files at `https://dici-privacy.netlify.app/updates/desktop/`, and those feeds name the asset
URLs above. That split is deliberate: the feed address is compiled into every installed copy
of the app and can never move, while the installers themselves are large and are much better
served from here.

## Why the assets are not in `dici-ai/dici-control`

That repository is private, and a private repository's release assets require a token to
download — which makes for a download page nobody can download from. This one is public and
holds nothing but the files.
