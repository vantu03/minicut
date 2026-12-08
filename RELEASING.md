# Releasing MiniCut

This guide documents the structure and publishing workflow for distributing official **MiniCut** desktop installers through GitHub Releases.

## Repository Policy

- Upload compiled installers and checksums **only** as assets on a [GitHub Release](https://github.com/vantu03/minicut/releases).
- Never commit binary installers, archives, signing keys, certificates, credentials, or private source code to Git branches.
- Only publish a release once verified official installers are ready.

## Versioning & Tags

MiniCut releases use Semantic Versioning with a `v` prefix:

- Stable release: `vMAJOR.MINOR.PATCH` (for example, `v1.0.0`)
- Pre-release: `vMAJOR.MINOR.PATCH-beta.1` or `vMAJOR.MINOR.PATCH-rc.1`

Stable releases are served automatically by the latest-release endpoint:

```text
https://api.github.com/repos/vantu03/minicut/releases/latest
```

Mark pre-releases with the GitHub Release **pre-release** flag so they do not override `/releases/latest`.

## Recommended Asset Naming

Use consistent filenames across platforms so users and future update clients can identify the right package reliably:

| Platform | Example Asset Names |
| --- | --- |
| **Windows (x64)** | `MiniCut-<version>-windows-x64-setup.exe`, `MiniCut-<version>-windows-x64.msi`, `MiniCut-<version>-windows-x64.zip` |
| **macOS (Apple Silicon / Intel / Universal)** | `MiniCut-<version>-macos-arm64.dmg`, `MiniCut-<version>-macos-x64.dmg`, `MiniCut-<version>-macos-universal.dmg` |
| **Linux (x64)** | `MiniCut-<version>-linux-x64.AppImage`, `MiniCut-<version>-linux-x64.deb`, `MiniCut-<version>-linux-x64.tar.gz` |
| **Checksums** | `SHA256SUMS.txt` |

Replace `<version>` with the semantic version without the leading `v` (for example, `1.0.0`).

## Release Checklist

1. **Prepare verified installers** for Windows, macOS, and Linux in a local staging folder outside Git tracking.
2. **Generate checksums** for all release assets:
   ```sh
   sha256sum MiniCut-* > SHA256SUMS.txt
   ```
3. **Update `CHANGELOG.md`** on `main` by moving relevant entries from `[Unreleased]` into a new version section (`## [X.Y.Z] - YYYY-MM-DD`) and push `main`.
4. **Create a draft GitHub Release** (via the GitHub web UI or GitHub CLI `gh release create vX.Y.Z --draft ...`):
   - Tag: `vX.Y.Z` targeting `main`
   - Title: `MiniCut vX.Y.Z`
   - Notes: summary of changes matching `CHANGELOG.md`
   - Assets: upload all platform installers and `SHA256SUMS.txt`
5. **Verify the draft release** (asset filenames, file sizes, checksums, and release notes).
6. **Publish the release** and confirm that `https://api.github.com/repos/vantu03/minicut/releases/latest` returns the expected tag and assets.
