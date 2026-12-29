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
  <a href="README.de.md">Deutsch</a> ·
  <strong>Español</strong> ·
  <a href="README.pt.md">Português</a> ·
  <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <strong>Editor de vídeo multiplataforma rápido y gratuito — vista previa GPU en tiempo real, gráficos vectoriales animados, Chroma Key y automatización con IA vía MCP integrado.</strong>
</p>

<p align="center">
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.10/MiniCut-1.2.10-windows-x64-setup.exe">
    <img src="../../assets/download-windows.svg" alt="Descargar MiniCut para Windows (.exe x64)" width="236">
  </a>
  &nbsp;
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.10/MiniCut-1.2.10-macos-arm64.dmg">
    <img src="../../assets/download-macos.svg" alt="Descargar MiniCut para macOS (.dmg Apple Silicon)" width="236">
  </a>
  &nbsp;
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.10/MiniCut-1.2.10-linux-x64.deb">
    <img src="../../assets/download-linux.svg" alt="Descargar MiniCut para Linux (.deb x64)" width="236">
  </a>
</p>

<p align="center">
  <sub>
    <strong>v1.2.10</strong> ·
    <a href="#download">Otros formatos (.zip / .pkg / .rpm / setup)</a> ·
    <a href="../getting-started.md">Primeros pasos</a> ·
    <a href="../features.md">Funciones</a> ·
    <a href="../benchmarks.md">Benchmarks</a> ·
    <a href="../mcp-guide.md">Guía MCP IA</a> ·
    <a href="../shortcuts.md">Atajos</a> ·
    <a href="../../CHANGELOG.md">Cambios</a>
  </sub>
</p>

<p align="center">
  <img src="../../assets/editor-workspace.webp" alt="MiniCut Desktop — Línea de tiempo multipista, efectos, color y vista previa GPU" width="100%">
</p>

---

## Características principales

- **Edición multipista y vista previa en tiempo real** — Combina vídeo, audio, imágenes, texto, stickers, formas vectoriales, efectos y filtros con clips compuestos, proyectos anidados y edición multiventana.
- **Control directo en lienzo y fotogramas clave** — Posición, escala, rotación con pivote personalizado (`Pivot X/Y`), recorte, **35** máscaras vectoriales (*Torn Paper* incluida) y fotogramas clave Hold, Lineal y Bézier.
- **Chroma Key y eliminación de fondo con IA** — Cuentagotas circular de 100 px con Intensidad, Sombra, Difuminar borde y Limpiar borde, además de recorte inteligente de Personas y Objetos.
- **Formas vectoriales y dibujo libre** — Formas multitrazado, curvas Bézier, dibujo a mano alzada, degradados, animación **Trim Path**, **223** formas y **90** stickers.
- **Texto, subtítulos importados y subtítulos animados** — Importa `.srt`, `.vtt`, `.ass`, `.ssa`, `.lrc` y arrastra a la línea de tiempo; **31** fuentes descargables y **8** estilos animados palabra por palabra.
- **Efectos, color, HDR y audio** — **93** efectos, **23** filtros, **37** transiciones, **248** animaciones, ajustes Básico/HSL/Curvas, LUT 3D, SDR/HDR y **81** cambiadores de voz.
- **Servidor MCP local integrado** — Actívalo en **Ajustes → MCP** (**29** herramientas y **4** recursos en vivo) para conectar Claude, Cursor, Codex o Antigravity.
- **Exportación versátil y 10 idiomas** — Exporta `MP4`, `MOV`, `WebM`, `MKV` (hasta 4K 120 fps), solo audio, `GIF`/`WebP` animados, 4 temas y 10 idiomas.

---

## Benchmarks de rendimiento

Medidos en estación de escritorio (**AMD Ryzen 5 5500 · NVIDIA GeForce RTX 5070 · 30 GB RAM · Linux x64**, MiniCut `v1.0.5`). Detalles en [docs/benchmarks.md](../benchmarks.md).

| Prueba | Resultado | Notas |
| --- | --- | --- |
| **Reproducción 1080p 30 fps (1 pista)** | **300 / 300 fotogramas (0 perdidos)** | 1er frame `38,4 ms` · prom. `2,11 ms/f` · CPU `23,2%` · RAM `380 MB` |
| **Reproducción 1080p 30 fps (2 capas)** | **300 / 300 fotogramas (0 perdidos)** | 1er frame `40,1 ms` · prom. `2,13 ms/f` · CPU `23,4%` · RAM `381 MB` |
| **Reproducción 4K UHD 30 fps** | **300 / 300 fotogramas (0 perdidos)** | 1er frame `130,1 ms` · prom. `7,73 ms/f` (`~129 fps`) · RAM `598 MB` |
| **Exportación MP4 1080p 30 fps** | **299 – 473 fps (`10,0× – 15,8×` tiempo real)** | Secuencia de 16 s en `1,61 s` (frío) / `1,02 s` (caliente) |
| **Exportación 4K → 1080p 30 fps MP4** | **318 – 409 fps (`10,6× – 13,6×` tiempo real)** | Secuencia 4K de 16 s en `1,51 s` / `1,17 s` |
| **Gráficos vectoriales (1080p, 64 trazos)** | **0,22 ms / frame (`4.533 fps`)** | Trim Path `0,14 ms` (`7.151 fps`) · Zoom 16× `0,14 ms` |
| **Texto y subtítulos animados (1080p)** | **0,075 – 0,091 ms / frame** | Estático `0,077 ms` · Palabra `0,075 ms` · Carácter `0,091 ms` |
| **Efectos de audio y voz (20 s estéreo)** | **`35,6× – 2.168×` tiempo real** | Reverb `272×` · Compresor `543×` · Cadena voz `61,8×` |
| **Tamaño del instalador y actualización** | **~53 – 55 MB completo · 2,8 – 3,1 MB parche** | Autónomo; actualización v1.0.5 → v1.0.6 = `5,0% – 6,6%` |

---

<a id="download"></a>
## Descarga (v1.2.10)

| Plataforma | Instalador recomendado | Otros formatos | Requisitos |
| --- | --- | --- | --- |
| **Windows (`x64`)** | [**Setup `.exe`** (54.1 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.10/MiniCut-1.2.10-windows-x64-setup.exe) | [Portable `.zip` (58.3 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.10/MiniCut-1.2.10-windows-x64-portable.zip) | Windows 10 (19041+) / 11 (`x64`) |
| **macOS (`arm64`)** | [**Imagen `.dmg`** (55.0 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.10/MiniCut-1.2.10-macos-arm64.dmg) | [`.pkg` (55.1 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.10/MiniCut-1.2.10-macos-arm64.pkg) · [Portable `.zip` (55.2 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.10/MiniCut-1.2.10-macos-arm64-portable.zip) | macOS 13.3+ (Apple Silicon) |
| **Linux (`x64`)** | [**Ubuntu/Debian `.deb`** (56.8 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.10/MiniCut-1.2.10-linux-x64.deb) | [`.rpm` (56.9 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.10/MiniCut-1.2.10-linux-x64.rpm) · [`setup` (60.6 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.10/MiniCut-1.2.10-linux-x64-setup) · [`.tar.zst` (56.8 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.10/MiniCut-1.2.10-linux-x64-portable.tar.zst) | Linux `x64` (Ubuntu 26.04+) |

> **Aviso de primer inicio:** MiniCut es una versión gratuita independiente sin certificado de firma pago del SO. En Windows: **Más información → Ejecutar de todas formas**. En macOS: **Ajustes del Sistema → Privacidad y seguridad → Abrir igualmente** o `xattr -cr /Applications/MiniCut.app`.

**Documentación:** [Primeros pasos](../getting-started.md) · [Funciones](../features.md) · [Benchmarks](../benchmarks.md) · [Atajos](../shortcuts.md) · [Guía MCP IA](../mcp-guide.md) · [Solución de problemas](../troubleshooting.md) · [Cambios](../../CHANGELOG.md)
