<p align="center">
  <img src="../../assets/app-icon.svg" alt="MiniCut Logo" width="76" height="76">
</p>

<h1 align="center">MiniCut</h1>

<p align="center">
  <a href="../../README.md">English</a> ·
  <a href="README.vi.md">Tiếng Việt</a> ·
  <a href="README.zh.md">中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.fr.md">Français</a> ·
  <strong>Deutsch</strong> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt.md">Português</a> ·
  <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <strong>Schneller, kostenloser plattformübergreifender Video-Editor — GPU-Echtzeitvorschau, Vektor-Motion-Graphics, Chroma Key und integrierte MCP-KI-Automatisierung.</strong>
</p>

<p align="center">
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-windows-x64-setup.exe">
    <img src="../../assets/download-windows.svg" alt="MiniCut für Windows herunterladen (.exe x64)" width="236">
  </a>
  &nbsp;
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-macos-arm64.dmg">
    <img src="../../assets/download-macos.svg" alt="MiniCut für macOS herunterladen (.dmg Apple Silicon)" width="236">
  </a>
  &nbsp;
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-linux-x64.deb">
    <img src="../../assets/download-linux.svg" alt="MiniCut für Linux herunterladen (.deb x64)" width="236">
  </a>
</p>

<p align="center">
  <sub>
    <strong>v1.2.13</strong> ·
    <a href="#download">Weitere Formate (.zip / .pkg / .rpm / setup)</a> ·
    <a href="../getting-started.md">Erste Schritte</a> ·
    <a href="../features.md">Funktionen</a> ·
    <a href="../benchmarks.md">Benchmarks</a> ·
    <a href="../mcp-guide.md">MCP-KI-Guide</a> ·
    <a href="../shortcuts.md">Tastenkürzel</a> ·
    <a href="../../CHANGELOG.md">Changelog</a>
  </sub>
</p>

<p align="center">
  <img src="../../assets/editor-workspace.webp" alt="MiniCut Desktop — Mehrspur-Timeline, Effekte, Farbkorrektur und GPU-Echtzeitvorschau" width="100%">
</p>

---

## Funktionsumfang

- **Mehrspur-Schnitt & Echtzeitvorschau** — Video, Audio, Bilder, Text, Sticker, Vektorformen, Effekte und Filter mit Compound-Clips, verschachtelten Projekten und mehreren Editor-Fenstern.
- **Direkte Canvas-Steuerung & Keyframes** — Position, Skalierung, benutzerdefinierter Ankerpunkt (`Pivot X/Y`), Zuschnitt, **35** Vektormasken (inkl. *Torn Paper*) sowie Hold-, Linear- und Bezier-Keyframes.
- **Chroma Key & KI-Hintergrundentfernung** — 100-px-Ringpipette mit Stärke, Schatten, Kante weichzeichnen und Kantenbereinigung sowie 1-Klick-Freistellung für Personen und Objekte.
- **Vektorformen & Freihandzeichnen** — Mehrpfad-Formen, Bezier-Kurven, Freihand-Pinsel, Verläufe, animiertes **Trim Path**, **223** Formen und **90** Sticker.
- **Text, Untertitel-Import & animierte Captions** — `.srt`, `.vtt`, `.ass`, `.ssa`, `.lrc` direkt auf die Timeline ziehen; **31** Schriftarten und **8** wortgenaue Caption-Stile.
- **Effekte, Farbkorrektur, HDR & Audio** — **93** Effekte, **23** Filter, **37** Übergänge, **248** Motion-Animationen, Basis/HSL/Kurven, 3D-LUTs, SDR/HDR und **81** Stimmenverzerrer.
- **Integrierter lokaler MCP-Server** — Opt-in unter **Einstellungen → MCP** (**34** Tools & **4** Live-Ressourcen) für Claude, Cursor, Codex oder Antigravity.
- **Flexibler Export & 10 Sprachen** — `MP4`, `MOV`, `WebM`, `MKV` (bis 4K 120 fps), Audio-Export, animiertes `GIF`/`WebP`, 4 Themes und 10 Sprachen.

---

## Performance-Benchmarks

Gemessen auf einer Desktop-Workstation (**AMD Ryzen 5 5500 · NVIDIA GeForce RTX 5070 · 30 GB RAM · Linux x64**, MiniCut `v1.0.5`). Details siehe [docs/benchmarks.md](../benchmarks.md).

| Benchmark | Messwert | Hinweise |
| --- | --- | --- |
| **1080p 30 fps Wiedergabe (1 Spur)** | **300 / 300 Frames (0 übersprungen)** | 1. Frame `38,4 ms` · Ø `2,11 ms/f` · CPU `23,2%` · RAM `380 MB` |
| **1080p 30 fps Wiedergabe (2 Spuren)** | **300 / 300 Frames (0 übersprungen)** | 1. Frame `40,1 ms` · Ø `2,13 ms/f` · CPU `23,4%` · RAM `381 MB` |
| **4K UHD 30 fps Wiedergabe** | **300 / 300 Frames (0 übersprungen)** | 1. Frame `130,1 ms` · Ø `7,73 ms/f` (`~129 fps`) · RAM `598 MB` |
| **1080p 30 fps Multi-Clip MP4-Export** | **299 – 473 fps (`10,0× – 15,8×` Echtzeit)** | 16-s-Timeline in `1,61 s` (kalt) / `1,02 s` (warm) |
| **4K → 1080p 30 fps MP4-Export** | **318 – 409 fps (`10,6× – 13,6×` Echtzeit)** | 16-s-4K-Timeline in `1,51 s` / `1,17 s` |
| **Vektorgrafik (1080p, 64 Pfade)** | **0,22 ms / Frame (`4.533 fps`)** | Trim Path `0,14 ms` (`7.151 fps`) · 16× Zoom `0,14 ms` |
| **Text & animierte Captions (1080p)** | **0,075 – 0,091 ms / Frame** | Statisch `0,077 ms` · Wortweise `0,075 ms` · Zeichen `0,091 ms` |
| **Audio-Effekte & Voice-Changer (20 s)** | **`35,6× – 2.168×` Echtzeit** | Reverb `272×` · Kompressor `543×` · Voice-Chain `61,8×` |
| **Installer- & Update-Größe** | **~53 – 55 MB gesamt · 2,8 – 3,1 MB Update** | Eigenständig; Update v1.0.5 → v1.0.6 nur `5,0% – 6,6%` |

---

<a id="download"></a>
## Download (v1.2.13)

| Plattform | Empfohlener Installer | Weitere Formate | Anforderungen |
| --- | --- | --- | --- |
| **Windows (`x64`)** | [**Setup `.exe`** (54.1 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-windows-x64-setup.exe) | [Portabel `.zip` (58.4 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-windows-x64-portable.zip) | Windows 10 (19041+) / 11 (`x64`) |
| **macOS (`arm64`)** | [**Disk Image `.dmg`** (55.1 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-macos-arm64.dmg) | [`.pkg` (55.2 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-macos-arm64.pkg) · [Portabel `.zip` (55.2 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-macos-arm64-portable.zip) | macOS 13.3+ (Apple Silicon) |
| **Linux (`x64`)** | [**Ubuntu/Debian `.deb`** (56.9 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-linux-x64.deb) | [`.rpm` (56.9 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-linux-x64.rpm) · [`setup` (60.7 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-linux-x64-setup) · [`.tar.zst` (56.9 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-linux-x64-portable.tar.zst) | Linux `x64` (Ubuntu 26.04+) |

> **Hinweis beim ersten Start:** MiniCut ist ein kostenloses unabhängiges Release ohne kostenpflichtiges OS-Signaturzertifikat. Windows: **Weitere Informationen → Trotzdem ausführen**. macOS: **Systemeinstellungen → Datenschutz & Sicherheit → Dennoch öffnen** oder `xattr -cr /Applications/MiniCut.app`.

**Dokumentation:** [Erste Schritte](../getting-started.md) · [Funktionen](../features.md) · [Benchmarks](../benchmarks.md) · [Tastenkürzel](../shortcuts.md) · [MCP-KI-Guide](../mcp-guide.md) · [Fehlerbehebung](../troubleshooting.md) · [Changelog](../../CHANGELOG.md)
