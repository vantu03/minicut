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
  <a href="README.es.md">Español</a> ·
  <strong>Português</strong> ·
  <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <strong>Editor de vídeo multiplataforma rápido e gratuito — pré-visualização GPU em tempo real, gráficos vetoriais animados, Chroma Key e automação com IA via MCP integrado.</strong>
</p>

<p align="center">
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.15/MiniCut-1.2.15-windows-x64-setup.exe">
    <img src="../../assets/download-windows.svg" alt="Baixar MiniCut para Windows (.exe x64)" width="236">
  </a>
  &nbsp;
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.15/MiniCut-1.2.15-macos-arm64.dmg">
    <img src="../../assets/download-macos.svg" alt="Baixar MiniCut para macOS (.dmg Apple Silicon)" width="236">
  </a>
  &nbsp;
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.15/MiniCut-1.2.15-linux-x64.deb">
    <img src="../../assets/download-linux.svg" alt="Baixar MiniCut para Linux (.deb x64)" width="236">
  </a>
</p>

<p align="center">
  <sub>
    <strong>v1.2.15</strong> ·
    <a href="#download">Outros formatos (.zip / .pkg / .rpm / setup)</a> ·
    <a href="../getting-started.md">Primeiros passos</a> ·
    <a href="../features.md">Recursos</a> ·
    <a href="../benchmarks.md">Benchmarks</a> ·
    <a href="../mcp-guide.md">Guia MCP IA</a> ·
    <a href="../shortcuts.md">Atalhos</a> ·
    <a href="../../CHANGELOG.md">Changelog</a>
  </sub>
</p>

<p align="center">
  <img src="../../assets/editor-workspace.webp" alt="MiniCut Desktop — Linha do tempo multifixas, efeitos, cor e pré-visualização GPU" width="100%">
</p>

---

## Principais recursos

- **Edição multifaixas e pré-visualização em tempo real** — Combine vídeo, áudio, imagens, texto, stickers, formas vetoriais, efeitos e filtros com clipes compostos, projetos aninhados e múltiplas janelas.
- **Manipulação direta e keyframes** — Posição, escala, rotação com pivô personalizado (`Pivot X/Y`), recorte, **35** máscaras vetoriais (incluindo *Torn Paper*) e keyframes Hold, Linear e Bézier.
- **Chroma Key e remoção de fundo com IA** — Conta-gotas anelar de 100 px com Intensidade, Sombra, Suavizar borda e Limpar borda, além de recorte automático de Pessoas e Objetos.
- **Formas vetoriais e desenho livre** — Formas multicaminhos, curvas Bézier, pincel livre, gradientes, animação **Trim Path**, **223** formas e **90** stickers.
- **Texto, legendas e legendas animadas** — Importe `.srt`, `.vtt`, `.ass`, `.ssa`, `.lrc` diretamente para a linha do tempo; **31** fontes para download e **8** estilos animados palavra por palavra.
- **Efeitos, cor, HDR e áudio** — **93** efeitos, **23** filtros, **37** transições, **248** animações, ajustes Básico/HSL/Curvas, LUT 3D, SDR/HDR e **81** modificadores de voz.
- **Servidor MCP local integrado** — Ative em **Configurações → MCP** (**34** ferramentas e **4** recursos ao vivo) para conectar Claude, Cursor, Codex ou Antigravity.
- **Exportação flexível e 10 idiomas** — Exporte `MP4`, `MOV`, `WebM`, `MKV` (até 4K 120 fps), áudio, `GIF`/`WebP` animados, 4 temas e 10 idiomas.

---

## Benchmarks de desempenho

Medidos em estação desktop (**AMD Ryzen 5 5500 · NVIDIA GeForce RTX 5070 · 30 GB RAM · Linux x64**, MiniCut `v1.0.5`). Veja detalhes em [docs/benchmarks.md](../benchmarks.md).

| Teste | Resultado | Observações |
| --- | --- | --- |
| **Reprodução 1080p 30 fps (1 faixa)** | **300 / 300 quadros (0 perdidos)** | 1º quadro `38,4 ms` · média `2,11 ms/q` · CPU `23,2%` · RAM `380 MB` |
| **Reprodução 1080p 30 fps (2 camadas)** | **300 / 300 quadros (0 perdidos)** | 1º quadro `40,1 ms` · média `2,13 ms/q` · CPU `23,4%` · RAM `381 MB` |
| **Reprodução 4K UHD 30 fps** | **300 / 300 quadros (0 perdidos)** | 1º quadro `130,1 ms` · média `7,73 ms/q` (`~129 fps`) · RAM `598 MB` |
| **Exportação MP4 1080p 30 fps** | **299 – 473 fps (`10,0× – 15,8×` tempo real)** | Sequência de 16 s em `1,61 s` (frio) / `1,02 s` (quente) |
| **Exportação 4K → 1080p 30 fps MP4** | **318 – 409 fps (`10,6× – 13,6×` tempo real)** | Sequência 4K de 16 s em `1,51 s` / `1,17 s` |
| **Gráficos vetoriais (1080p, 64 caminhos)** | **0,22 ms / quadro (`4.533 fps`)** | Trim Path `0,14 ms` (`7.151 fps`) · Zoom 16× `0,14 ms` |
| **Texto e legendas animadas (1080p)** | **0,075 – 0,091 ms / quadro** | Estático `0,077 ms` · Palavra `0,075 ms` · Caractere `0,091 ms` |
| **Efeitos de áudio e voz (20 s estéreo)** | **`35,6× – 2.168×` tempo real** | Reverb `272×` · Compressor `543×` · Cadeia voz `61,8×` |
| **Tamanho do instalador e atualização** | **~53 – 55 MB completo · 2,8 – 3,1 MB patch** | Independente; atualização v1.0.5 → v1.0.6 = `5,0% – 6,6%` |

---

<a id="download"></a>
## Download (v1.2.15)

| Plataforma | Instalador recomendado | Outros formatos | Requisitos |
| --- | --- | --- | --- |
| **Windows (`x64`)** | [**Setup `.exe`** (58.9 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.15/MiniCut-1.2.15-windows-x64-setup.exe) | [Portátil `.zip` (63.7 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.15/MiniCut-1.2.15-windows-x64-portable.zip) | Windows 10 (19041+) / 11 (`x64`) |
| **macOS (`arm64`)** | [**Imagem `.dmg`** (57.8 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.15/MiniCut-1.2.15-macos-arm64.dmg) | [`.pkg` (57.9 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.15/MiniCut-1.2.15-macos-arm64.pkg) · [Portátil `.zip` (57.9 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.15/MiniCut-1.2.15-macos-arm64-portable.zip) | macOS 13.3+ (Apple Silicon) |
| **Linux (`x64`)** | [**Ubuntu/Debian `.deb`** (59.7 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.15/MiniCut-1.2.15-linux-x64.deb) | [`.rpm` (59.7 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.15/MiniCut-1.2.15-linux-x64.rpm) · [`setup` (63.6 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.15/MiniCut-1.2.15-linux-x64-setup) · [`.tar.zst` (59.7 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.15/MiniCut-1.2.15-linux-x64-portable.tar.zst) | Linux `x64` (Ubuntu 26.04+) |

> **Aviso de primeira execução:** MiniCut é um lançamento gratuito independente sem certificado pago do SO. No Windows: **Mais informações → Executar mesmo assim**. No macOS: **Ajustes do Sistema → Privacidade e Segurança → Abrir Mesmo Assim** ou `xattr -cr /Applications/MiniCut.app`.

**Documentação:** [Primeiros passos](../getting-started.md) · [Recursos](../features.md) · [Benchmarks](../benchmarks.md) · [Atalhos](../shortcuts.md) · [Guia MCP IA](../mcp-guide.md) · [Solução de problemas](../troubleshooting.md) · [Changelog](../../CHANGELOG.md)
