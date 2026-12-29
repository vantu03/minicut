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
  <strong>Français</strong> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt.md">Português</a> ·
  <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <strong>Éditeur vidéo multiplateforme rapide et gratuit — aperçu GPU en temps réel, graphismes vectoriels animés, Chroma Key et automatisation IA via MCP intégré.</strong>
</p>

<p align="center">
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-windows-x64-setup.exe">
    <img src="../../assets/download-windows.svg" alt="Télécharger MiniCut pour Windows (.exe x64)" width="236">
  </a>
  &nbsp;
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-macos-arm64.dmg">
    <img src="../../assets/download-macos.svg" alt="Télécharger MiniCut pour macOS (.dmg Apple Silicon)" width="236">
  </a>
  &nbsp;
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-linux-x64.deb">
    <img src="../../assets/download-linux.svg" alt="Télécharger MiniCut pour Linux (.deb x64)" width="236">
  </a>
</p>

<p align="center">
  <sub>
    <strong>v1.2.14</strong> ·
    <a href="#download">Autres formats (.zip / .pkg / .rpm / setup)</a> ·
    <a href="../getting-started.md">Démarrage</a> ·
    <a href="../features.md">Fonctionnalités</a> ·
    <a href="../benchmarks.md">Benchmarks</a> ·
    <a href="../mcp-guide.md">Guide MCP IA</a> ·
    <a href="../shortcuts.md">Raccourcis</a> ·
    <a href="../../CHANGELOG.md">Historique</a>
  </sub>
</p>

<p align="center">
  <img src="../../assets/editor-workspace.webp" alt="MiniCut Desktop — Montage multipiste, effets, étalonnage couleur et aperçu GPU" width="100%">
</p>

---

## Points forts

- **Montage multipiste & Aperçu temps réel** — Superposez vidéo, audio, images, texte, stickers, formes vectorielles, effets et filtres avec clips composés, projets imbriqués et édition multi-fenêtres.
- **Manipulation directe & Images clés** — Position, échelle, rotation autour d'un point d'ancrage (`Pivot X/Y`), recadrage, **35** masques vectoriels (*Torn Paper* inclus) et images clés Maintien, Linéaire et Bézier.
- **Chroma Key & Suppression d'arrière-plan IA** — Pipette annulaire 100 px avec Intensité, Ombre, Contour progressif et Nettoyage des bords, plus détourage IA Personne et Objet en un clic.
- **Formes vectorielles & Dessin à main levée** — Formes multi-tracés, courbes de Bézier, dessin libre, dégradés, animation **Trim Path**, **223** formes et **90** stickers.
- **Texte, Import de sous-titres & Sous-titres animés** — Importez `.srt`, `.vtt`, `.ass`, `.ssa`, `.lrc` directement sur la timeline ; **31** polices téléchargeables et **8** styles de sous-titres animés mot à mot.
- **Effets, Couleur, HDR & Audio** — **93** effets, **23** filtres, **37** transitions, **248** animations, étalonnage Basique/HSL/Courbes, LUT 3D, sortie SDR/HDR et **81** modificateurs de voix.
- **Serveur MCP local intégré** — Activé à la demande dans **Paramètres → MCP** (**34** outils et **4** ressources en direct) pour piloter MiniCut avec Claude, Cursor, Codex ou Antigravity.
- **Export polyvalent & 10 langues** — Export `MP4`, `MOV`, `WebM`, `MKV` (jusqu'à 4K 120 ips), audio seul, `GIF`/`WebP` animés, 4 thèmes et 10 langues.

---

## Benchmarks de performance

Mesurés sur station de travail (**AMD Ryzen 5 5500 · NVIDIA GeForce RTX 5070 · 30 Go RAM · Linux x64**, MiniCut `v1.0.5`). Détails dans [docs/benchmarks.md](../benchmarks.md).

| Scénario | Résultat mesuré | Notes |
| --- | --- | --- |
| **Lecture 1080p 30 ips (1 piste)** | **300 / 300 images (0 perdue)** | 1re image `38,4 ms` · moy. `2,11 ms/im.` · CPU `23,2%` · RAM `380 Mo` |
| **Lecture 1080p 30 ips (2 pistes)** | **300 / 300 images (0 perdue)** | 1re image `40,1 ms` · moy. `2,13 ms/im.` · CPU `23,4%` · RAM `381 Mo` |
| **Lecture 4K UHD 30 ips** | **300 / 300 images (0 perdue)** | 1re image `130,1 ms` · moy. `7,73 ms/im.` (`~129 ips`) · RAM `598 Mo` |
| **Export MP4 1080p 30 ips (multi-clips)** | **299 – 473 ips (`10,0× – 15,8×` temps réel)** | Séquence 16 s en `1,61 s` (froid) / `1,02 s` (chaud) |
| **Export 4K → 1080p 30 ips MP4** | **318 – 409 ips (`10,6× – 13,6×` temps réel)** | Séquence 4K 16 s en `1,51 s` / `1,17 s` |
| **Graphismes vectoriels (1080p, 64 tracés)** | **0,22 ms / image (`4 533 ips`)** | Trim Path `0,14 ms` (`7 151 ips`) · Zoom 16× `0,14 ms` |
| **Texte & Sous-titres animés (1080p)** | **0,075 – 0,091 ms / image** | Statique `0,077 ms` · Mot à mot `0,075 ms` · Caractère `0,091 ms` |
| **Effets audio & Voix (20 s stéréo)** | **`35,6× – 2 168×` temps réel** | Réverbe `272×` · Compresseur `543×` · Chaîne voix `61,8×` |
| **Taille installateur & Mise à jour** | **~53 – 55 Mo complet · 2,8 – 3,1 Mo patch** | Autonome ; mise à jour v1.0.5 → v1.0.6 = `5,0% – 6,6%` |

---

<a id="download"></a>
## Téléchargement (v1.2.14)

| Plateforme | Installateur recommandé | Autres formats | Prérequis |
| --- | --- | --- | --- |
| **Windows (`x64`)** | [**Setup `.exe`** (53,8 Mo)](https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-windows-x64-setup.exe) | [Portable `.zip` (58,0 Mo)](https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-windows-x64-portable.zip) | Windows 10 (19041+) / 11 (`x64`) |
| **macOS (`arm64`)** | [**Image `.dmg`** (54,7 Mo)](https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-macos-arm64.dmg) | [`.pkg` (54,9 Mo)](https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-macos-arm64.pkg) · [Portable `.zip` (55,1 Mo)](https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-macos-arm64-portable.zip) | macOS 13.3+ (Apple Silicon) |
| **Linux (`x64`)** | [**Ubuntu/Debian `.deb`** (56,5 Mo)](https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-linux-x64.deb) | [`.rpm` (56,5 Mo)](https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-linux-x64.rpm) · [`setup` (60,2 Mo)](https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-linux-x64-setup) · [`.tar.zst` (56,5 Mo)](https://github.com/vantu03/minicut/releases/download/v1.2.14/MiniCut-1.2.14-linux-x64-portable.tar.zst) | Linux `x64` (Ubuntu 26.04+) |

> **Premier lancement :** MiniCut est un logiciel indépendant gratuit sans certificat payant OS. Sur Windows : **Informations complémentaires → Exécuter quand même**. Sur macOS : **Réglages Système → Confidentialité et sécurité → Ouvrir quand même** ou `xattr -cr /Applications/MiniCut.app`.

**Documentation :** [Démarrage](../getting-started.md) · [Fonctionnalités](../features.md) · [Benchmarks](../benchmarks.md) · [Raccourcis](../shortcuts.md) · [Guide MCP IA](../mcp-guide.md) · [Dépannage](../troubleshooting.md) · [Historique](../../CHANGELOG.md)
