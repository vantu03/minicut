# Changelog

All notable changes to official **MiniCut** releases will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.5] - 2026-12-18

> **Required Update:** This release is marked mandatory across Windows, macOS, and Linux (`min_supported_version: 1.0.5`). Existing `v1.0.4` installations on all three platforms—including unsandboxed macOS—upgrade seamlessly in-app using compact `4.7–5.5 MB` signed binary delta patches (`.distdelta`).

### Added
- **Chroma Key (Green Screen)** (`Video → Background` / `background.removal.chroma`) powered by a built-in 3-pass GPU/CPU CapCut-compatible pipeline (**Strength**, **Shadow**, **Feather edge**, **Clean up edge**) with keyframe animation, live parameter fast-path, a 100px hollow-ring preview color picker (click/release confirm), 10-language localization, and MCP `mode: "chroma"` support.
- **Subtitle Import (`.srt` / `.vtt` / `.ass`)** into the Media Library with automatic duration probing and drag-to-timeline expansion into sequential `TextClip` captions.
- Compact signed binary delta patches (`.distdelta`, `4.7–5.5 MB`) upgrading directly from `1.0.4` to `1.0.5` on Windows, macOS, and Linux.

### Changed & Improved
- **Major Native MC Engine Upgrade (`d240dcd2`, C ABI v2 — 24 engine commits since v1.0.4):**
  - Cross-platform parallel GPU export pipeline, 1.5 B/px worker readback, and 10-bit GPU zero-copy HDR encoding with fast HDR LUTs.
  - GPU separable matte expansion, Metal render-pass compositing with `MTLSharedEvent` pipelining, and Apple/D3D11 resource lifecycle fixes.
  - Strict Windows ANGLE validation, persistent DXBC shader cache, and hardware decoder device binding + Open-GOP / Long-GOP seek fixes.
  - Audio processing stage ordering & dissolve crossfade, DSP denormal guards, AVX2/NEON SIMD optimizations, static shape/sticker caching, 120Hz preview command coalescing, RAM-aware 4K image cache, and O(1) incremental compilation.
- **Desktop UX & Reliability:**
  - Native parent-window modal file pickers on **Windows** (`IFileDialog`) and **Linux** (`GtkFileDialog` / `GtkFileChooserNative`) so dialogs never fall behind the editor window.
  - Crisp horizontal color dot selectors for **Color HSL** & **Curves**, unified continuous drag capture across Curves and Shape handles, click-to-place **Pivot**, and consistent Inspector master keyframe & collapsible section headers.

## [1.0.4] - 2026-12-18

> **Required Update:** This release is marked mandatory across Windows, macOS, and Linux. Existing macOS (`v1.0.3`) users are guided directly to the `v1.0.4` `.dmg` installer to migrate out of the legacy App Sandbox so future macOS updates apply seamlessly in-app.

### Added
- **Embedded MCP Streamable HTTP Server** (`127.0.0.1:<port>/mcp`) built directly into MiniCut Desktop with **29 typed AI tools** (including `project_close`, `window_manage` for multi-window editor & modal lifecycle control, and `project_manage(delete, closeIfOpen)`), **4 live resources**, inline PNG `ImageContent` frame/screenshot capture, strict loopback `Host`/`Origin` hardening, and constant-time Bearer token authentication.
- **Settings → MCP** tab (default **OFF**, persisted across restarts) with enable toggle, port selector (`1024–65535`), rotatable 64-hex access token, and 1-click **Copy MCP config** across all 10 languages.
- **Download installer** fallback action in the update modal when an in-app updater run cannot execute.
- Compact signed binary delta patches (`.distdelta`, `4.2–4.7 MB`) upgrading directly from `1.0.3` to `1.0.4`.

### Changed
- **Removed standalone `minicut` CLI** (`packages/minicut_cli/`, secondary CLI binary, and installer CLI shims) in favor of the embedded MCP server.
- Unified all 5 desktop **Settings** tabs (`General`, `Editor`, `System`, `MCP`, `Updates`) with collapsible Inspector-style sections (`SettingsSection`) and dimmed disabled states.
- Upgraded native **MC Engine** (`e0d9568c`, C ABI v2): hardened Windows D3D11 preview multithreading (`ID3D11Multithread`) & MSAA rasterizer/blend states, aligned `ImageResize` buffers, improved `PathTessellator` stability, and lock-free canvas vector geometry evaluation.
- Upgraded packaging & native updater runtime to **Distributor `1.0.5`** and disabled legacy macOS Release App Sandbox so future macOS releases self-update in-app cleanly.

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
