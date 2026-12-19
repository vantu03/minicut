# Changelog

All notable user-facing updates to official **MiniCut** releases are documented in this file.

## [1.0.5] - 2026-12-18

> **Required Update:** This release is mandatory across Windows, macOS, and Linux. Existing `v1.0.4` users upgrade smoothly in-app using compact incremental updates (`4.7–5.5 MB`).

### Added
- **Chroma Key (Green Screen)** under **Video → Background** with a 100 px hollow-ring preview color picker, keyframeable **Strength**, **Shadow**, **Feather edge**, and **Clean up edge** sliders, 10-language support, and MCP automation support.
- **Subtitle File Import (`.srt`, `.vtt`, `.ass`, `.ssa`, `.lrc`)** into the Media Library with automatic duration detection and drag-to-timeline expansion into sequential timed text clips.
- Compact incremental updates (`4.7–5.5 MB`) upgrading directly from `v1.0.4` to `v1.0.5` on Windows, macOS, and Linux.

### Improved & Fixed
- **Faster Playback, HDR & Video Export:** Significantly faster multi-clip video export, improved 10-bit HDR color accuracy and export speed, smoother 4K preview and scrubbing/seeking, sharper background cutout edges, cleaner audio mixing and crossfades, and faster timeline editing responsiveness.
- **Desktop Usability & Visual Polish:**
  - File picker dialogs on Windows and Linux now stay cleanly in front of the MiniCut window instead of slipping behind it.
  - Replaced Color **HSL** and **Curves** channel selectors with crisp horizontal color dots and continuous drag handling across curves and shape handles.
  - Updated **Pivot** targeting to single-click placement on the preview canvas and unified collapsible headers and master keyframe controls across the Inspector.

## [1.0.4] - 2026-12-18

> **Required Update:** This release is mandatory across Windows, macOS, and Linux. Existing macOS `v1.0.3` users install via the `v1.0.4` `.dmg` so all subsequent macOS releases update seamlessly in-app.

### Added
- **Built-In Local MCP Server for AI Assistants** in **Settings → MCP** (disabled by default) with **29** tools (including multi-window and modal controls), **4** live project/timeline resources, inline PNG frame and editor screenshots, Bearer token protection, port customization, token rotation, and 1-click **Copy MCP config**.
- **Download installer** fallback button inside the update dialog whenever an external download is needed.
- Compact incremental updates (`4.2–4.7 MB`) from `v1.0.3` to `v1.0.4`.

### Changed & Improved
- Replaced the legacy separate command-line tool with the built-in **MCP** server.
- Unified all 5 **Settings** tabs (*General*, *Editor*, *System*, *MCP*, *Updates*) with clean collapsible sections and consistent disabled styling.
- Improved Windows live preview stability, image scaling quality, and vector shape rendering reliability.
- Enabled seamless in-app updates for macOS starting from `v1.0.4` onward.

## [1.0.3] - 2026-12-17

### Added
- **35 Downloadable Vector Matte Masks** (including hand-drawn **Torn Paper**) available on demand under **Video → Mask**.
- **Word-Timed Animated Captions** with karaoke-style word highlighting and **8** caption presets.
- **31 Downloadable Fonts**, custom **Shape** canvas `W/H` sizing, new vector shapes, clip-level **Pivot X/Y** anchors, and **Animated WebP** export.
- Compact incremental updates from `v1.0.2` to `v1.0.3` across Windows, macOS, and Linux.

### Improved
- Added HDR (`Rec.2100 HLG` / `Rec.2100 PQ`) color pipeline support, richer 16-bit compositing precision, and smoother vector rendering.

## [1.0.2] - 2026-12-16

### Improved
- Refined the macOS `.dmg` installer window into a compact `540×320` left-to-right drag-and-drop layout (**MiniCut.app → Applications**) with custom volume icon.
- Added polished progress, repair, uninstall confirmation, and error dialogs on Windows and Linux installers, plus Desktop shortcuts and cleaner uninstallation on Windows.
- Compact incremental updates from `v1.0.1` to `v1.0.2`.

## [1.0.1] - 2026-12-16

### Added
- **Recursive Folder Import:** Import entire media folders via the folder picker or drag-and-drop with clear batch import summaries.
- Compact incremental in-app updates from `v1.0.0` to `v1.0.1`.

### Improved
- Cleaner release filenames (`MiniCut-1.0.1-...`), improved Windows/macOS/Linux installers and app icons, and more reliable local project and library storage.

## [1.0.0] - 2026-12-16

### Added
- Initial public release of **MiniCut** for **Windows (`x64`)**, **macOS (Apple Silicon `arm64`)**, and **Linux (`x64`)**.
- Multi-track desktop video editor with real-time hardware-accelerated preview, keyframes and Bezier curves, vector shapes and freehand drawing, masks, effects, filters, transitions, color grading, audio controls and voice changers, and `MP4` / `MOV` / `WebM` / `MKV` / `GIF` export.
- Cryptographically verified in-app updates with resumable downloads, incremental updates, and automatic rollback protection.
