# Nuvola releases

Installers for the Nuvola desktop app. Download them from [getnuvola.com/download](https://getnuvola.com/download).

Each release has the same files, so `releases/latest/download/<file>` always gets the newest build:

| File | For |
|---|---|
| `Nuvola-setup.exe` | Windows 10 or 11, 64-bit |
| `Nuvola.dmg` | macOS 12 or later, Apple silicon |
| `Nuvola.AppImage` | Linux, 64-bit |
| `Nuvola.deb` | Debian and Ubuntu, 64-bit |

`latest.json`, the `.sig` files and `Nuvola.app.tar.gz` are for the app's built-in updater. Installed apps update themselves.

Releases are published automatically from the desktop app's release workflow. This repository holds no source code.

## Publishing a release

The `release` workflow builds the app from its private source and publishes here. Tag the version in the desktop repository (`vX.Y.Z`, matching `Cargo.toml`), then open **Actions → release → Run workflow** and enter the version without the `v`.

It needs these repository secrets:

| Secret | What |
| --- | --- |
| `NUVOLA_DESKTOP_READ_TOKEN` | fine-grained token with Contents read-only on the desktop repository |
| `CARGO_PACKAGER_SIGN_PRIVATE_KEY` | the update signing key |
| `CARGO_PACKAGER_SIGN_PRIVATE_KEY_PASSWORD` | its password |
| `NUVOLA_GOOGLE_CLIENT_SECRET` | Google sign-in client secret for the desktop client |
| `NUVOLA_SENTRY_DSN` | Sentry desktop project DSN |

## Publishing the Android app

Build the APK with EAS (`preview` profile), put its version and link in `android-release.env`, and push to main. The `android` workflow checks it and publishes it as `android-v<version>`, never as the latest release: that one must stay the desktop app, whose downloads and updater use it.
