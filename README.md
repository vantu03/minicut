<p align="center">
  <img src="assets/app-icon.svg" alt="MiniCut Logo" width="76" height="76">
</p>

<h1 align="center">MiniCut</h1>

<p align="center">
  <strong>Fast, free cross-platform video editor with GPU-accelerated MC Engine &amp; built-in MCP AI automation.</strong><br>
  <sub>Trình chỉnh sửa video đa nền tảng miễn phí — tăng tốc GPU (MC Engine) &amp; điều khiển bằng AI qua MCP.</sub>
</p>

<p align="center">
  <a href="https://github.com/vantu03/minicut/releases/download/v1.0.5/MiniCut-1.0.5-windows-x64-setup.exe">
    <img src="assets/download-windows.svg" alt="Download MiniCut for Windows (.exe x64)" width="236">
  </a>
  &nbsp;
  <a href="https://github.com/vantu03/minicut/releases/download/v1.0.5/MiniCut-1.0.5-macos-arm64.dmg">
    <img src="assets/download-macos.svg" alt="Download MiniCut for macOS (.dmg Apple Silicon)" width="236">
  </a>
  &nbsp;
  <a href="https://github.com/vantu03/minicut/releases/download/v1.0.5/MiniCut-1.0.5-linux-x64.deb">
    <img src="assets/download-linux.svg" alt="Download MiniCut for Linux (.deb x64)" width="236">
  </a>
</p>

<p align="center">
  <sub>
    <strong>v1.0.5</strong> ·
    <a href="#download">Portable &amp; Other Formats (.zip / .pkg / .rpm / setup)</a> ·
    <a href="https://github.com/vantu03/minicut/releases">All Releases</a> ·
    <a href="CHANGELOG.md">Changelog</a> ·
    <a href="https://github.com/vantu03/minicut/issues">Report an Issue</a>
  </sub>
</p>

<p align="center">
  <img src="assets/editor-workspace.webp" alt="MiniCut Desktop Editor — Multi-Track Timeline, Effects Catalogue, Color Grading & Real-Time GPU Preview" width="100%">
</p>

---

## Feature Showcase

<table>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center">Effects, Filters, Transitions, Motion &amp; Matte Masks</h3>
      <p align="center">
        <img src="assets/effects-filters-motion.webp" alt="Effects, Filters, Transitions, Motion Presets, and 35+ Matte Masks" width="100%">
      </p>
      <p>Browse 90+ visual effects, color filters, transitions, 240+ In/Out/Combo motion animations, and 35+ remote vector <strong>Mattes</strong> (including hand-drawn <em>Torn Paper</em>) with live GPU preview.</p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center">Vector Shapes &amp; Word-Timed Captions</h3>
      <p align="center">
        <img src="assets/shapes-captions.webp" alt="Procedural Multi-Path Vector Shapes, Trim Path, Pivot Keyframes, and Word-Timed Animated Captions" width="100%">
      </p>
      <p>Author multi-path vector graphics with solid/gradient fills, Trim Path, clip-level pivot anchors (<code>Pivot X/Y</code>), and Bezier keyframes alongside karaoke-style word-timed animated captions and 90+ stickers.</p>
    </td>
  </tr>
</table>

---

## Highlights

- **Multi-Track Editing & Real-Time GPU Preview** — Edit video, audio, image, text, sticker, shape, effect, and filter tracks with smooth GPU-accelerated playback, compound clips, and nested projects.
- **Direct Canvas Manipulation & Keyframes** — Move, scale, rotate around custom pivot anchors (`Pivot X/Y`), mask with 35+ vector **Mattes** (including hand-drawn *Torn Paper*), and animate clips with hold, linear, and cubic Bezier keyframes.
- **Vector Shapes & Freehand Drawing** — Author multi-path vector graphics, Bezier contours, and freehand strokes with solid/gradient fills, customizable strokes, canvas W/H controls, and animated Trim Path.
- **Rich Text, Remote Fonts, Subtitles & Word-Timed Captions** — Import `.srt` / `.vtt` / `.ass` subtitle files directly into sequential timeline captions, style titles with remote fonts, per-range formatting, outlines, shadows, backgrounds, and animated word-timed caption presets.
- **Effects, Filters, Transitions, Motion & Chroma Key** — Combine visual effects, clip transitions, in/out/combo motion animations, stickers, real-time 3-pass GPU/CPU **Chroma Key** (green screen) with ring eyedropper, and AI background/object removal.
- **Built-In MCP Server for AI Assistants** — Opt-in loopback **Model Context Protocol (MCP) Streamable HTTP** server (`127.0.0.1:<port>/mcp`) built right into **Settings → MCP** with 29 typed tools (including multi-window & modal lifecycle control), 4 live project/timeline resources, Bearer token auth, and inline PNG frame/screenshot capture for visual AI workflows.
- **Color Grading, HDR & Audio Control** — Fine-tune color with 3D LUTs and HDR pipelines (BT.2390 / BT.2408), control clip speed, mix audio tracks, apply voice changers, and export MP4, MOV, WebM, MKV, GIF, or animated WebP.
- **Organized Media Library & Multilingual Themes** — Manage assets with recursive folder import, instant hover/click preview, *Light* / *Graphite* / *Midnight* / *Forest* themes, and 10 languages: English, Tiếng Việt, 中文, 日本語, 한국어, Français, Deutsch, Español, Português, and Русский.

## AI Automation via Built-In MCP

Enable the local MCP server in **Settings → MCP** (disabled by default) and click **Copy MCP config** to connect any MCP Streamable HTTP client (Claude, Cursor, Antigravity, Codex, etc.):

```json
{
  "mcpServers": {
    "minicut": {
      "url": "http://127.0.0.1:47831/mcp",
      "headers": {
        "Authorization": "Bearer <your-token-from-settings>"
      }
    }
  }
}
```

<a id="download"></a>
## Download / Tải xuống (v1.0.5)

Official builds are distributed through [GitHub Releases](https://github.com/vantu03/minicut/releases). Every installation is self-contained and requires no external runtime or developer dependencies.

| Platform | Recommended Installer | Other Formats | Requirements |
| --- | --- | --- | --- |
| **Windows (`x64`)** | [**Setup `.exe`** (54 MB)](https://github.com/vantu03/minicut/releases/download/v1.0.5/MiniCut-1.0.5-windows-x64-setup.exe) | [Portable `.zip` (58 MB)](https://github.com/vantu03/minicut/releases/download/v1.0.5/MiniCut-1.0.5-windows-x64-portable.zip) | Windows 10 (19041+) / 11 (`x64`) |
| **macOS (`arm64`)** | [**Disk Image `.dmg`** (53 MB)](https://github.com/vantu03/minicut/releases/download/v1.0.5/MiniCut-1.0.5-macos-arm64.dmg) | [Installer `.pkg` (53 MB)](https://github.com/vantu03/minicut/releases/download/v1.0.5/MiniCut-1.0.5-macos-arm64.pkg) · [Portable `.zip` (54 MB)](https://github.com/vantu03/minicut/releases/download/v1.0.5/MiniCut-1.0.5-macos-arm64-portable.zip) | macOS 13.3+ (Apple Silicon M1/M2/M3/M4) |
| **Linux (`x64`)** | [**Ubuntu/Debian `.deb`** (55 MB)](https://github.com/vantu03/minicut/releases/download/v1.0.5/MiniCut-1.0.5-linux-x64.deb) | [Fedora/RHEL `.rpm` (55 MB)](https://github.com/vantu03/minicut/releases/download/v1.0.5/MiniCut-1.0.5-linux-x64.rpm) · [Universal `setup` (59 MB)](https://github.com/vantu03/minicut/releases/download/v1.0.5/MiniCut-1.0.5-linux-x64-setup) · [Portable `.tar.zst` (55 MB)](https://github.com/vantu03/minicut/releases/download/v1.0.5/MiniCut-1.0.5-linux-x64-portable.tar.zst) | glibc 2.31+ (Ubuntu 20.04+ / equivalent) |

<details>
<summary><strong>First-run security notice (Windows SmartScreen / macOS Gatekeeper) · Lưu ý khi mở lần đầu</strong></summary>

Because MiniCut is an independent free release not yet signed with a paid OS code-signing certificate, your OS may show an "unrecognized app" prompt on first launch:
- **Windows:** Click **More info** (*Thông tin khác*) → **Run anyway** (*Vẫn chạy*).
- **macOS:** If macOS blocks opening the app, go to **System Settings → Privacy & Security** and click **Open Anyway**, or run `xattr -cr /Applications/MiniCut.app` in Terminal.

</details>

- **Latest Stable:** https://github.com/vantu03/minicut/releases/latest
- **All Releases (Stable & Beta):** https://github.com/vantu03/minicut/releases

## Updates & Safety

- **Seamless In-App Updates** — MiniCut supports **Stable** and **Beta** release channels with compact signed binary delta patches (`.distdelta`) directly inside the app.
- **Verified Packages** — Every update package is verified with SHA-256 checksums and Ed25519 digital signatures before installation, with automatic rollback protection if a new version fails to launch.
- **Your Data Stays Safe** — Updating replaces only the application binaries; your projects, media catalogue, and preferences are always preserved.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for full release notes and version history.

## Feedback & Support

Found a bug or have a feature request? Open an issue on GitHub:

https://github.com/vantu03/minicut/issues

---

> **Note:** This repository is the official public landing page and release hub for **MiniCut**. Application and engine source code are maintained privately.
