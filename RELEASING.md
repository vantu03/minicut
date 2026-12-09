# Releasing MiniCut

This document describes the structure, asset contract, and publishing guarantees for official **MiniCut** releases hosted in `vantu03/minicut`.

## Repository Policy

- Compiled installers, Velopack packages, feeds, checksums, and manifests are attached **only** as assets on [GitHub Releases](https://github.com/vantu03/minicut/releases).
- Never commit binaries, installers, signing keys, certificates, credentials, or private source code to Git branches.
- Publishing is executed strictly via the manual-dispatch release workflow (`release.yml`) in the private `vantu03/minicut2` repository.

## Toolchain Separation

- **End-user machines:** require zero dev or packaging tools.
- **Developer machines:** require only Flutter / CMake / Ninja / vcpkg / Python+Meson when developing locally; **never** require `.NET SDK`, `vpk`, or installer packagers.
- **GitHub Actions:** automatically installs official toolchains (`Flutter`, `CMake`, `Ninja`, `vcpkg`, `Python/Meson`) and installs `.NET SDK` + pinned `vpk` CLI (`1.2.161`) strictly inside packaging and publish jobs.

## Versioning & Tags

MiniCut follows strict Semantic Versioning 2.0.0 with a `v` tag prefix and a strictly monotonic integer `build_number`:

- **Stable release:** `vMAJOR.MINOR.PATCH` (for example, `v1.0.0`) — published as GitHub **Latest** (`--latest`).
- **Beta pre-release:** `vMAJOR.MINOR.PATCH-beta.N` (for example, `v1.0.0-beta.1`) — published as GitHub **Pre-release** (`--prerelease --latest=false`) so it never replaces `/releases/latest`.
- Existing tags and published releases are never overwritten; the release planner rejects any version collision before building.

## Release Assets & Channel Feeds

Desktop releases are packaged and uploaded per isolated OS/architecture channel via `vpk pack` and `vpk upload github --merge`:

| Platform | Stable Channel | Beta Channel | Published Assets |
| --- | --- | --- | --- |
| **Windows x64** | `win-x64` | `win-x64-beta` | Setup `.exe`, Portable `.zip`, `*-full.nupkg`, optional `*-delta.nupkg`, `releases.<channel>.json` |
| **Windows ARM64** | `win-arm64` | `win-arm64-beta` | Setup `.exe`, Portable `.zip`, `*-full.nupkg`, optional `*-delta.nupkg`, `releases.<channel>.json` |
| **macOS ARM64** *(13.0+)* | `osx-arm64` | `osx-arm64-beta` | Velopack `.pkg`, `*-full.nupkg`, optional `*-delta.nupkg`, `releases.<channel>.json` |
| **macOS x64** *(13.0+)* | `osx-x64` | `osx-x64-beta` | Velopack `.pkg`, `*-full.nupkg`, optional `*-delta.nupkg`, `releases.<channel>.json` |
| **Linux x64** | `linux-x64` | `linux-x64-beta` | Velopack `.AppImage`, `*-full.nupkg`, optional `*-delta.nupkg`, `releases.<channel>.json` |
| **Linux ARM64** | `linux-arm64` | `linux-arm64-beta` | Velopack `.AppImage`, `*-full.nupkg`, optional `*-delta.nupkg`, `releases.<channel>.json` |
| **Release Metadata** | *(all releases)* | *(all releases)* | `SHA256SUMS.txt`, `release-manifest.json` |
| **Android** *(optional)* | — | — | `MiniCut-<version>-android.apk` (when Android is included) |

Because every desktop target has its own `releases.<channel>.json` feed, releasing a subset of platforms leaves unbuilt platforms' existing feeds untouched on earlier releases.

## Atomic Publishing Flow (`vantu03/minicut2` -> `vantu03/minicut`)

1. **Plan & Pin:** Resolves immutable `minicut_commit_sha`, pinned `mc_commit_sha` / `mc_version` / `mc_c_abi_version`, Flutter SDK version, Velopack SDK/CLI version, and next SemVer + monotonic `build_number`.
2. **Build, Verify & Package:** Builds each selected platform, audits desktop bundles (`verify_desktop_bundle.py`: required native libs, `minos <= 13.0` on macOS app bundles / `<= 12.0` on MC Engine SDK, no leaked dev tools or source files), downloads the prior channel release for delta generation, and packs via `vpk pack`.
3. **Fail-Closed Gate:** The publish job runs only if every selected platform job succeeds.
4. **Draft -> Upload -> Verify -> Publish:**
   - Creates a hidden **Draft** GitHub Release on `vantu03/minicut` (`--target main`).
   - Uploads each built desktop channel using `vpk upload github --merge`.
   - Uploads `SHA256SUMS.txt`, `release-manifest.json`, and optional APK.
   - Verifies that every expected `releases.<channel>.json`, non-empty `*-full.nupkg`, `SHA256SUMS.txt`, and `release-manifest.json` exists on the Draft Release.
   - Atomically publishes the Draft (`--draft=false`, `--latest` for Stable or `--prerelease --latest=false` for Beta).
5. **Dry Run:** Setting `dry_run=true` executes the full build, verification, and packaging pipeline without modifying GitHub Releases, stores, or web hosting.
