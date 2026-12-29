<p align="center">
  <img src="../../assets/app-icon.svg" alt="MiniCut Logo" width="76" height="76">
</p>

<h1 align="center">MiniCut</h1>

<p align="center">
  <a href="../../README.md">English</a> ·
  <a href="README.vi.md">Tiếng Việt</a> ·
  <strong>中文</strong> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt.md">Português</a> ·
  <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <strong>快速、免费的跨平台桌面视频编辑器 — 支持 GPU 实时预览、矢量动态图形、色度抠像（Chroma Key）与内置 MCP AI 自动化。</strong>
</p>

<p align="center">
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-windows-x64-setup.exe">
    <img src="../../assets/download-windows.svg" alt="下载 Windows 版 MiniCut (.exe x64)" width="236">
  </a>
  &nbsp;
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-macos-arm64.dmg">
    <img src="../../assets/download-macos.svg" alt="下载 macOS 版 MiniCut (.dmg Apple Silicon)" width="236">
  </a>
  &nbsp;
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-linux-x64.deb">
    <img src="../../assets/download-linux.svg" alt="下载 Linux 版 MiniCut (.deb x64)" width="236">
  </a>
</p>

<p align="center">
  <sub>
    <strong>v1.2.13</strong> ·
    <a href="#download">其他格式 (.zip / .pkg / .rpm / setup)</a> ·
    <a href="../getting-started.md">快速入门</a> ·
    <a href="../features.md">完整功能</a> ·
    <a href="../benchmarks.md">性能基准</a> ·
    <a href="../mcp-guide.md">MCP AI 指南</a> ·
    <a href="../shortcuts.md">快捷键</a> ·
    <a href="../../CHANGELOG.md">更新日志</a>
  </sub>
</p>

<p align="center">
  <img src="../../assets/editor-workspace.webp" alt="MiniCut 桌面编辑器 — 多轨道时间线、特效库、调色与 GPU 实时预览" width="100%">
</p>

---

## 功能亮点

- **多轨道剪辑与实时预览** — 支持视频、音频、图片、文字、贴纸、矢量图形、特效与滤镜多轨道编排、复合片段、嵌套项目与多窗口并行编辑。
- **画布直操与关键帧动画** — 支持位置、缩放、自定义锚点旋转（`Pivot X/Y`）、裁剪、**35** 款矢量遮罩（含手绘*撕纸*效果）以及定格、线性与贝塞尔关键帧。
- **色度抠像（Chroma Key）与智能抠图** — 配备 100 px 环形画布取色器与强度、阴影、边缘羽化、边缘清理四项关键帧调节，同时支持一键人像与物体智能去背景。
- **矢量图形与手绘工具** — 内置多路径矢量编辑、贝塞尔曲线、自由画笔、渐变填充、自定义画布宽高与 **Trim Path** 路径描边动画，含 **223** 款预置图形与 **90** 款贴纸。
- **富文本、字幕导入与逐词动态字幕** — 支持导入 `.srt`、`.vtt`、`.ass`、`.ssa`、`.lrc` 字幕并拖入时间线自动展开；提供 **31** 款可下载字体与 **8** 款逐词高亮动态字幕样式。
- **特效、滤镜、转场、动效与调色** — 内置 **93** 款视觉特效、**23** 款滤镜、**37** 款转场、**248** 款入场/出场/组合动效、基础/HSL/曲线调色、3D LUT、SDR/HDR 输出及 **81** 款变声器。
- **内置本地 MCP 服务器** — 在 **设置 → MCP** 中按需开启（默认关闭），通过 **34** 个工具与 **4** 项实时资源让 Claude、Cursor、Codex、Antigravity 等 AI 助手协同剪辑与预览。
- **灵活导出与多语言体验** — 支持 `MP4`、`MOV`、`WebM`、`MKV`（最高 4K 120 fps）、纯音频及动态 `GIF`/`WebP`；提供 4 套主题与 10 种界面语言。

---

## 性能基准测试

在桌面工作站（**AMD Ryzen 5 5500 · NVIDIA GeForce RTX 5070 · 30 GB RAM · Linux x64**）上实测 **MiniCut `v1.0.5`**，详见 [docs/benchmarks.md](../benchmarks.md)。

| 测试场景 | 实测成绩 | 说明 |
| --- | --- | --- |
| **1080p 30 fps 实时播放（单轨）** | **300 / 300 帧（0 丢帧）** | 首帧 `38.4 ms` · 平均渲染 `2.11 ms/帧` · CPU `23.2%` · 峰值内存 `380 MB` |
| **1080p 30 fps 实时播放（双轨合成）** | **300 / 300 帧（0 丢帧）** | 首帧 `40.1 ms` · 平均渲染 `2.13 ms/帧` · CPU `23.4%` · 峰值内存 `381 MB` |
| **4K UHD 30 fps 实时播放** | **300 / 300 帧（0 丢帧）** | 首帧 `130.1 ms` · 平均渲染 `7.73 ms/帧`（`~129 fps` 余量）· 峰值内存 `598 MB` |
| **1080p 30 fps 多片段 MP4 导出** | **299 – 473 fps（`10.0× – 15.8×` 实时）** | 16 秒 3 片段工程：`1.61 s`（首次）/ `1.02 s`（热导出） |
| **4K → 1080p 30 fps MP4 导出** | **318 – 409 fps（`10.6× – 13.6×` 实时）** | 16 秒 4K 工程缩放导出：`1.51 s`（首次）/ `1.17 s`（热导出） |
| **矢量图形（1080p，64 条动画路径）** | **0.22 ms / 帧（`4,533 fps`）** | Trim Path 动画 `0.14 ms/帧`（`7,151 fps`）· 16× 曲线缩放 `0.14 ms/帧` |
| **文字与动态字幕（1080p）** | **0.075 – 0.091 ms / 帧** | 静态标题 `0.077 ms` · 逐词字幕 `0.075 ms` · 逐字动画 `0.091 ms` |
| **音频特效与变声（20 秒立体声）** | **35.6× – 2,168× 实时** | 混响 `272×` · 压缩器 `543×` · 完整变声链 `61.8×` · 变调/共振峰 `35.6×` |
| **安装包与增量更新体积** | **~53 – 55 MB 完整版 · 2.8 – 3.1 MB 更新** | 独立免依赖安装；v1.0.5 → v1.0.6 仅需下载完整包的 `5.0% – 6.6%` |

---

<a id="download"></a>
## 下载（v1.0.5）

| 平台 | 推荐安装包 | 其他格式 | 系统要求 |
| --- | --- | --- | --- |
| **Windows (`x64`)** | [**安装程序 `.exe`** (54.1 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-windows-x64-setup.exe) | [便携版 `.zip` (58.4 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-windows-x64-portable.zip) | Windows 10 (19041+) / 11 (`x64`) |
| **macOS (`arm64`)** | [**磁盘镜像 `.dmg`** (55.1 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-macos-arm64.dmg) | [安装包 `.pkg` (55.2 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-macos-arm64.pkg) · [便携版 `.zip` (55.2 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-macos-arm64-portable.zip) | macOS 13.3+ (Apple Silicon) |
| **Linux (`x64`)** | [**Ubuntu/Debian `.deb`** (56.9 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-linux-x64.deb) | [`.rpm` (56.9 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-linux-x64.rpm) · [`setup` (60.7 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-linux-x64-setup) · [`.tar.zst` (56.9 MB)](https://github.com/vantu03/minicut/releases/download/v1.2.13/MiniCut-1.2.13-linux-x64-portable.tar.zst) | Linux `x64` (Ubuntu 26.04+) |

> **首次启动提示：** MiniCut 目前为免费独立发行版，尚未购买商业代码签名证书。Windows 请点击「更多信息 → 仍要运行」；macOS 请在「系统设置 → 隐私与安全性」点击「仍要打开」或执行 `xattr -cr /Applications/MiniCut.app`。

**完整文档：** [快速入门](../getting-started.md) · [功能指南](../features.md) · [性能基准](../benchmarks.md) · [快捷键](../shortcuts.md) · [MCP AI 指南](../mcp-guide.md) · [常见问题](../troubleshooting.md) · [更新日志](../../CHANGELOG.md)
