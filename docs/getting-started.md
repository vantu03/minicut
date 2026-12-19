# Getting Started & Installation

This guide walks you through installing MiniCut, understanding the editor workspace, importing your first media or subtitle files, and exporting a finished video.

---

## 1. Install MiniCut

Download the latest release (`v1.0.5`) from the [MiniCut Releases page](https://github.com/vantu03/minicut/releases/latest).

### Windows (`x64` — Windows 10 19041+ / Windows 11)
- **Recommended (`setup.exe`):** Download `MiniCut-1.0.5-windows-x64-setup.exe` and double-click to install. Creates Start Menu and Desktop shortcuts and enables seamless in-app updates.
- **Portable (`.zip`):** Extract `MiniCut-1.0.5-windows-x64-portable.zip` to any writable folder and run `minicut.exe`.
- **First-run SmartScreen prompt:** Because MiniCut is a free independent app without a paid Windows signing certificate yet, click **More info** → **Run anyway**.

### macOS (`arm64` — Apple Silicon M1/M2/M3/M4, macOS 13.3+)
- **Recommended (`.dmg`):** Open `MiniCut-1.0.5-macos-arm64.dmg` and drag **MiniCut.app** into **Applications**.
- **Package installer (`.pkg`):** Double-click `MiniCut-1.0.5-macos-arm64.pkg` to install directly into `/Applications`.
- **Portable (`.zip`):** Extract `MiniCut-1.0.5-macos-arm64-portable.zip` and move `MiniCut.app` to `/Applications` or `~/Applications`.
- **First-run Gatekeeper prompt:** If macOS blocks launching MiniCut on first open, go to **System Settings → Privacy & Security** and click **Open Anyway**, or run:
  ```sh
  xattr -cr /Applications/MiniCut.app
  ```

### Linux (`x64` — Ubuntu 20.04+ / Debian / Fedora / Arch / equivalent)
- **Ubuntu / Debian (`.deb`):**
  ```sh
  sudo apt install ./MiniCut-1.0.5-linux-x64.deb
  ```
- **Fedora / RHEL (`.rpm`):**
  ```sh
  sudo dnf install ./MiniCut-1.0.5-linux-x64.rpm
  ```
- **Universal Per-User Installer (`-setup`, no `sudo` needed):**
  ```sh
  chmod +x MiniCut-1.0.5-linux-x64-setup
  ./MiniCut-1.0.5-linux-x64-setup
  ```
- **Portable (`.tar.zst`):** Extract `MiniCut-1.0.5-linux-x64-portable.tar.zst` and run `minicut`.

---

## 2. Workspace Tour

When you create or open a project, MiniCut displays four dedicated panels designed to stay visible side by side:

1. **Top-Left — Library & Asset Browser:** Switch between **Library** (imported videos, audio, images, subtitles, folders), **Projects** (nested projects), **Text**, **Shape**, **Stickers**, **Effects**, **Filters**, and **Transitions**.
2. **Top-Center — Live Preview Canvas:** Real-time playback with direct canvas handles to move, scale, rotate, adjust pivot points, draw vector shapes, edit masks, or pick Chroma Key colors. Use the aspect-ratio selector in the top-right corner (`16:9`, `9:16`, `1:1`, `4:3`, or custom).
3. **Top-Right — Inspector:** Context-aware property editor for the selected clip (**Video**, **Audio**, **Speed**, **Motion**, **Color**, **Text**, **Shape**, **Mask**, **Background**, **Stroke**).
4. **Bottom — Multi-Track Timeline:** Arrange clips across unlimited tracks with snapping, trimming, splitting, keyframe lanes, audio waveforms, zoom controls, and compound clip navigation.

You can open multiple projects simultaneously in separate editor windows from the **Home** window.

---

## 3. Your First Edit in 5 Steps

1. **Create a project:** On the **Home** screen, click **Create project** to open a fresh timeline.
2. **Import media or folders:** Click the import button in **Library** or drag and drop video, audio, image, subtitle files, or entire folders directly from your file manager.
3. **Build your timeline:** Drag clips from the Library onto the timeline (or click **+**). Drag clip edges to trim, press `Ctrl+B` / `Cmd+B` to split at the playhead, and press `Space` to play/pause.
4. **Add polish:**
   - Select any clip to adjust transform, keyframes, Chroma Key, masks, color grading, or motion presets in the **Inspector**.
   - Drag an `.srt`, `.vtt`, or `.ass` subtitle file onto the timeline to generate sequential timed text clips automatically.
   - Drag transitions onto the seam between two adjacent clips.
5. **Export:** Click **Export** in the top-right corner, choose your format (`MP4`, `MOV`, `WebM`, `MKV`, `GIF`, `WebP`, or standalone audio), resolution (up to `4K`), frame rate (up to `120 fps`), and destination folder, then click **Export**.

---

## 4. Settings & Personalization

Open **Settings** from the Home screen to customize:
- **General:** Language (10 languages) and theme (*Light*, *Graphite*, *Midnight*, *Forest*).
- **Editor:** Default export/editing preferences and cache management.
- **System:** Hardware acceleration and system options.
- **MCP:** Opt-in local AI automation server (see [MCP Guide](mcp-guide.md)).
- **Updates:** Check for updates, switch between **Stable** and **Beta** channels, and install compact incremental updates in-app.

---

## Next Steps

- Explore every tool in [Complete Feature Guide](features.md)
- Speed up editing with [Keyboard Shortcuts](shortcuts.md)
- Automate editing with AI in [MCP Guide](mcp-guide.md)
- Review real-world speed in [Performance Benchmarks](benchmarks.md)
