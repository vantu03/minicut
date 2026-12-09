# MiniCut

**MiniCut** is a fast, modern cross-platform video editor for Windows, macOS, and Linux.

This repository is the official public distribution hub for MiniCut installers, Velopack auto-update feeds, checksums, release manifests, and release notes.

> **Note:** This repository hosts official releases and public documentation only. Application and engine source code are maintained privately.

## Download

Official installers for Windows, macOS, and Linux are published through GitHub Releases:

- **Latest Stable Release:** https://github.com/vantu03/minicut/releases/latest
- **All Releases (Stable & Beta):** https://github.com/vantu03/minicut/releases

> **Status:** Official releases are published exclusively through the verified CI/CD release pipeline. Check the [Releases](https://github.com/vantu03/minicut/releases) page for availability.

### Supported Desktop Platforms & Update Channels

End-user installations are completely self-contained and require **no** developer runtimes or packaging tools (no Flutter SDK, CMake, vcpkg, Python, `.NET SDK`, or `vpk`).

| Platform | Architecture | Official Installer / Package | Velopack Channel (Stable / Beta) |
| --- | --- | --- | --- |
| **Windows** | `x64` | Velopack Setup Installer (`.exe`) + Portable Archive (`.zip`) | `win-x64` / `win-x64-beta` |
| **Windows** | `arm64` | Velopack Setup Installer (`.exe`) + Portable Archive (`.zip`) | `win-arm64` / `win-arm64-beta` |
| **macOS** *(13.0+)* | Apple Silicon (`arm64`) | Velopack Installer Package (`.pkg`) | `osx-arm64` / `osx-arm64-beta` |
| **macOS** *(13.0+)* | Intel (`x64`) | Velopack Installer Package (`.pkg`) | `osx-x64` / `osx-x64-beta` |
| **Linux** | `x64` | Velopack `AppImage` | `linux-x64` / `linux-x64-beta` |
| **Linux** | `arm64` | Velopack `AppImage` | `linux-arm64` / `linux-arm64-beta` |

*(Optional Android APKs may also be attached alongside mobile store releases.)*

## Auto-Updates

Desktop auto-updates are powered by official **Velopack** (`1.2.161`) via isolated per-OS / per-architecture channel feeds attached to GitHub Releases:

- **Feed metadata:** `releases.<channel>.json`
- **Packages:** `*-full.nupkg` and incremental delta `*-delta.nupkg` packages
- **Release tracks:** Stable releases mark GitHub's `/releases/latest`; Beta releases are marked as GitHub **Pre-releases** (`-beta` channels) and never hijack `/releases/latest`.
- **User data safety:** Updating replaces only the application installation/AppImage; user projects, databases, settings, and caches in OS user-data directories are preserved.

## Verify Downloads

Every official release includes `SHA256SUMS.txt` and machine-readable `release-manifest.json` so you can verify artifact integrity before installation:

- **Linux:** `sha256sum <installer-file>`
- **macOS:** `shasum -a 256 <installer-file>`
- **Windows (PowerShell):** `Get-FileHash <installer-file> -Algorithm SHA256`

Compare the computed digest against the matching entry in `SHA256SUMS.txt` or `release-manifest.json`.

## Changelog

Release history and notable changes are tracked in [CHANGELOG.md](CHANGELOG.md).

## Issues & Feedback

To report bugs or share feedback about an official MiniCut release, please open an issue at:

https://github.com/vantu03/minicut/issues
