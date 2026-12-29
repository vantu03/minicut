<p align="center">
  <img src="../../assets/app-icon.svg" alt="MiniCut Logo" width="76" height="76">
</p>

<h1 align="center">MiniCut</h1>

<p align="center">
  <a href="../../README.md">English</a> ·
  <a href="README.vi.md">Tiếng Việt</a> ·
  <a href="README.zh.md">中文</a> ·
  <strong>日本語</strong> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt.md">Português</a> ·
  <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <strong>高速・無料のクロスプラットフォーム動画エディター — リアルタイム GPU プレビュー、ベクターモーショングラフィックス、クロマキー、内蔵 MCP AI 自動化を 1 つに。</strong>
</p>

<p align="center">
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.12/MiniCut-1.2.12-windows-x64-setup.exe">
    <img src="../../assets/download-windows.svg" alt="Windows 版 MiniCut をダウンロード (.exe x64)" width="236">
  </a>
  &nbsp;
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.12/MiniCut-1.2.12-macos-arm64.dmg">
    <img src="../../assets/download-macos.svg" alt="macOS 版 MiniCut をダウンロード (.dmg Apple Silicon)" width="236">
  </a>
  &nbsp;
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.12/MiniCut-1.2.12-linux-x64.deb">
    <img src="../../assets/download-linux.svg" alt="Linux 版 MiniCut をダウンロード (.deb x64)" width="236">
  </a>
</p>

<p align="center">
  <sub>
    <strong>v1.2.12</strong> ·
    <a href="#download">その他の形式 (.zip / .pkg / .rpm / setup)</a> ·
    <a href="../getting-started.md">はじめに</a> ·
    <a href="../features.md">機能一覧</a> ·
    <a href="../benchmarks.md">ベンチマーク</a> ·
    <a href="../mcp-guide.md">MCP AI ガイド</a> ·
    <a href="../shortcuts.md">ショートカット</a> ·
    <a href="../../CHANGELOG.md">変更履歴</a>
  </sub>
</p>

<p align="center">
  <img src="../../assets/editor-workspace.webp" alt="MiniCut デスクトップエディター — マルチトラックタイムライン、エフェクト、カラーグレーディング、リアルタイム GPU プレビュー" width="100%">
</p>

---

## 主な機能

- **マルチトラック編集＆リアルタイムプレビュー** — 動画・音声・画像・テキスト・ステッカー・ベクターシェイプ・エフェクト・フィルターを自在に重ね合わせ、複合クリップ、ネストプロジェクト、複数ウィンドウ編集に対応。
- **直接キャンバス操作＆キーフレーム** — 移動・拡大縮小・カスタムピボット回転（`Pivot X/Y`）、トリミング、**35** 種のベクターマスク（手描き破れ紙 *Torn Paper* を含む）、Hold / Linear / Cubic Bezier キーフレーム。
- **クロマキー＆AI 背景透過** — 100 px リング型スポイトと強度・影・エッジフェザー・エッジ補正の 4 パラメータによるグリーンバック合成に加え、ワンクリックの人物・オブジェクト背景透過を搭載。
- **ベクターシェイプ＆フリーハンド描画** — マルチパス編集、ベジェ曲線、フリーハンド描画、グラデーション塗り、**Trim Path** アニメーション、**223** 種のシェイプ、**90** 種のステッカー。
- **テキスト・字幕インポート・単語連動キャプション** — `.srt` / `.vtt` / `.ass` / `.ssa` / `.lrc` を取り込み、タイムラインへドラッグするだけで連続字幕を展開。**31** 種のフォントと **8** 種のアニメーション字幕スタイルを収録。
- **エフェクト・カラーグレーディング・オーディオ** — **93** 種のエフェクト、**23** 種のフィルター、**37** 種のトランジション、**248** 種のモーション、基本/HSL/カーブ調整、3D LUT、SDR/HDR 出力、**81** 種のボイスチェンジャー。
- **内蔵ローカル MCP サーバー** — **設定 → MCP** から有効化（デフォルト無効）し、**34** 種類のツールと **4** 種のライブリソースで Claude・Cursor・Codex・Antigravity などと連携可能。
- **柔軟な書き出し＆多言語対応** — `MP4` / `MOV` / `WebM` / `MKV`（最大 4K 120 fps）、音声のみ、アニメーション `GIF` / `WebP` 書き出し、4 テーマ、10 言語に対応。

---

## パフォーマンスベンチマーク

デスクトップ環境（**AMD Ryzen 5 5500 · NVIDIA GeForce RTX 5070 · 30 GB RAM · Linux x64**）での **MiniCut `v1.0.5`** 実測値です。詳細は [docs/benchmarks.md](../benchmarks.md) をご覧ください。

| ワークロード | 実測値 | 補足 |
| --- | --- | --- |
| **1080p 30 fps 再生（1 トラック）** | **300 / 300 フレーム（ドロップ 0）** | 初回フレーム `38.4 ms` · 平均描画 `2.11 ms/f` · CPU `23.2%` · 最大メモリ `380 MB` |
| **1080p 30 fps 再生（2 レイヤー合成）** | **300 / 300 フレーム（ドロップ 0）** | 初回フレーム `40.1 ms` · 平均描画 `2.13 ms/f` · CPU `23.4%` · 最大メモリ `381 MB` |
| **4K UHD 30 fps 再生** | **300 / 300 フレーム（ドロップ 0）** | 初回フレーム `130.1 ms` · 平均描画 `7.73 ms/f`（`~129 fps` 相当）· 最大メモリ `598 MB` |
| **1080p 30 fps マルチクリップ MP4 書き出し** | **299 – 473 fps（実時間の `10.0× – 15.8×`）** | 16 秒（3 クリップ）を `1.61 秒`（初回）/ `1.02 秒`（2 回目）で書き出し |
| **4K → 1080p 30 fps MP4 書き出し** | **318 – 409 fps（実時間の `10.6× – 13.6×`）** | 16 秒の 4K タイムラインを `1.51 秒` / `1.17 秒` で書き出し |
| **ベクターグラフィックス（1080p・64 パス）** | **0.22 ms / フレーム（`4,533 fps`）** | Trim Path: `0.14 ms/f`（`7,151 fps`）· 16× 曲線ズーム: `0.14 ms/f` |
| **テキスト＆アニメーション字幕（1080p）** | **0.075 – 0.091 ms / フレーム** | 静止タイトル `0.077 ms` · 単語字幕 `0.075 ms` · 文字単位 `0.091 ms` |
| **音声エフェクト＆ボイスチェンジャー（20 秒）** | **実時間の `35.6× – 2,168×`** | リバーブ `272×` · コンプレッサー `543×` · ボイスチェンジャー `61.8×` |
| **インストーラー＆差分アップデート容量** | **本体 ~53 – 55 MB · 更新 2.8 – 3.1 MB** | 外部依存なし。v1.0.5 → v1.0.6 の更新は本体のわずか `5.0% – 6.6%` |

---

<a id="download"></a>
## ダウンロード（v1.0.5）

| プラットフォーム | 推奨インストーラー | その他の形式 | 動作要件 |
| --- | --- | --- | --- |
| **Windows (`x64`)** | [**インストーラー `.exe`** (54.1 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.12/MiniCut-1.2.12-windows-x64-setup.exe) | [ポータブル `.zip` (58.4 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.12/MiniCut-1.2.12-windows-x64-portable.zip) | Windows 10 (19041+) / 11 (`x64`) |
| **macOS (`arm64`)** | [**ディスクイメージ `.dmg`** (55.1 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.12/MiniCut-1.2.12-macos-arm64.dmg) | [`.pkg` (55.2 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.12/MiniCut-1.2.12-macos-arm64.pkg) · [ポータブル `.zip` (55.2 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.12/MiniCut-1.2.12-macos-arm64-portable.zip) | macOS 13.3+ (Apple Silicon) |
| **Linux (`x64`)** | [**Ubuntu/Debian `.deb`** (56.9 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.12/MiniCut-1.2.12-linux-x64.deb) | [`.rpm` (56.9 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.12/MiniCut-1.2.12-linux-x64.rpm) · [`setup` (60.7 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.12/MiniCut-1.2.12-linux-x64-setup) · [`.tar.zst` (56.9 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.12/MiniCut-1.2.12-linux-x64-portable.tar.zst) | Linux `x64` (Ubuntu 26.04+) |

> **初回起動時のセキュリティ警告について：** MiniCut は有料コード署名証明書を未取得の無料リリースです。Windows では「詳細情報 → 実行」、macOS では「システム設定 → プライバシーとセキュリティ → このまま開く」または `xattr -cr /Applications/MiniCut.app` で起動できます。

**詳細ドキュメント：** [はじめに](../getting-started.md) · [機能ガイド](../features.md) · [ベンチマーク](../benchmarks.md) · [ショートカット](../shortcuts.md) · [MCP AI ガイド](../mcp-guide.md) · [トラブルシューティング](../troubleshooting.md) · [変更履歴](../../CHANGELOG.md)
