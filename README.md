# MiniCut

**MiniCut** is a fast, modern desktop video editor designed for Windows, macOS, and Linux.

This repository is the official distribution hub for MiniCut application installers, release notes, version history, and update metadata.

> **Note:** This repository hosts official releases and documentation only. Application source code is maintained privately.

## Download

Official installers for Windows, macOS, and Linux are published through GitHub Releases:

- **Latest Release:** https://github.com/vantu03/minicut/releases/latest
- **All Releases:** https://github.com/vantu03/minicut/releases

> **Status:** Official installers are currently being prepared. Check the [Releases](https://github.com/vantu03/minicut/releases) page for availability.

### Supported Platforms

| Platform | Architecture | Planned Installer Formats |
| --- | --- | --- |
| **Windows** | x64 | Installer (`.exe` / `.msi`) or portable archive (`.zip`) |
| **macOS** | Apple Silicon (`arm64`), Intel (`x64`) | Disk image (`.dmg`) |
| **Linux** | x64 | `AppImage`, `.deb`, or `.tar.gz` |

## Verify Downloads

Each official release will include a `SHA256SUMS.txt` file attached to the GitHub Release so you can verify installer integrity before installation:

- **Linux:** `sha256sum <installer-file>`
- **macOS:** `shasum -a 256 <installer-file>`
- **Windows (PowerShell):** `Get-FileHash <installer-file> -Algorithm SHA256`

Compare the computed hash against the matching entry in `SHA256SUMS.txt`.

## Changelog

Release history and notable changes for each version are tracked in [CHANGELOG.md](CHANGELOG.md).

## Update Check API

MiniCut uses the GitHub Releases API to check for the latest stable version:

```text
https://api.github.com/repos/vantu03/minicut/releases/latest
```

## Issues & Feedback

To report bugs or share feedback about an official MiniCut release, please open an issue at:

https://github.com/vantu03/minicut/issues
