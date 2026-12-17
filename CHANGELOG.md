# Changelog

All notable changes to official **MiniCut** releases will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.3] - 2026-12-17

### Added
- Remote **Mattes** mask catalogue (35 curated vector mask presets including hand-drawn **Torn Paper** `torn-paper`) backed by `minicut-assets`, Drift DB schema v5, on-demand Inspector Mask download/apply, and full `minicut` CLI support (`catalogue list --type matte`, `timeline mask presets`, remote matte `--preset`).
- **Text Captions** workflow with word-level timings, animated caption presets, and mutually exclusive Motion/Caption toggles in the Text Inspector.
- Remote **Fonts** catalogue, **Shape** canvas width/height controls, doodle shapes, and clip-level transform anchor point (**`pivotX` / `pivotY`**) support across UI, native engine, and CLI.
- Expanded **`minicut` CLI** commands for asset/folder management, sequential track placement, and animated **WebP** export.
- Compact signed binary delta patches (`.distdelta`) upgrading directly from `1.0.2` to `1.0.3` across Windows, macOS, and Linux.

### Changed
- Upgraded native **MC Engine** to **C ABI v2** (pure C++26, HDR BT.2390/BT.2408 pipeline, RGBA16 compositing, animated WebP muxing, `mc-libtess2` vector tessellation, and clip-level transform pivots).
- Upgraded packaging & native updater runtime to **Distributor `1.0.4`**.

## [1.0.2] - 2026-12-16

### Improved
- Compact **540×320** macOS drag-and-drop `.dmg` Finder layout (`MiniCut.app` on the left → `Applications` on the right, toolbar/sidebar hidden) with embedded HFS+ custom volume icon (`kHasCustomIcon`).
- Native installer, updater, and uninstaller progress, already-installed, confirmation, and error dialogs on **Windows** (`TaskDialogIndirect`) and **Linux** (`zenity`/`kdialog`), plus clean self-uninstall & automatic remnant recovery on Windows.
- Ultra-compact signed binary delta patches (`.distdelta`) upgrading directly from `1.0.1` to `1.0.2`.

## [1.0.1] - 2026-12-16

### Added
- Recursive **folder media import** (picker & drag-and-drop) with resilient batch reporting across desktop editors.
- Native **Firebase Analytics** telemetry on macOS via official FlutterFire `firebase_analytics` SDK (app launches, export outcomes/timing, project lifecycle, and core feature usage; privacy-safe, offline-resilient, and disabled/no-op on Windows/Linux).
- Binary delta packages (`.distdelta`) upgrading directly from `1.0.0` to `1.0.1` with automatic full-package fallback.

### Changed
- Consolidated catalogue/app SQLite schema baseline to clean **v1**.
- Upgraded native updater & installers to **Distributor `1.0.3`**:
  - Clean release artifact naming (`MiniCut-1.0.1-...`).
  - macOS drag-and-drop `.dmg` with `Applications` shortcut & custom volume icon (`.VolumeIcon.icns`) and non-relocatable `.pkg`.
  - Windows GUI subsystem `setup.exe` & launcher with embedded MiniCut icon, `VERSIONINFO` metadata, and `asInvoker` manifest.
  - Linux `.deb` and `.rpm` installing standard hicolor icons (`/usr/share/icons/hicolor/scalable/apps/com.vantu.minicut.svg`).

## [1.0.0] - 2026-12-16

### Added
- Initial public release of **MiniCut** for **Windows (x64)**, **macOS (Apple Silicon `arm64`)**, and **Linux (x64)**.
- Multi-track desktop video editor powered by the native **MC Engine `1.0.0`** (hardware-accelerated preview, keyframes, bezier curves, vector ShapeClips & freehand drawing, masks, effects, transitions, color grading, audio/voice changers, and MP4/MOV/WebM/MKV export).
- Bundled **`minicut` CLI** for programmatic project inspection, timeline editing, and headless export (installed automatically via `/usr/bin/minicut` on Linux `.deb`/`.rpm`, `~/.local/bin/minicut` on Linux per-user setup, `/usr/local/bin/minicut` on macOS `.pkg`, and `<install_root>\bin\minicut.exe` on Windows).
- Native Ed25519-verified in-app updates with HTTP Range resume, binary delta support (`.distdelta` with automatic full `.distpkg` fallback), and automatic rollback via **Distributor `1.0.2`**.
- Unified v1 catalogue database schema, v1 project document schema, and v1 remote asset packages (414 effects, 90 stickers, 25 shapes).
