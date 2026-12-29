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
  <a href="README.pt.md">Português</a> ·
  <strong>Русский</strong>
</p>

<p align="center">
  <strong>Быстрый бесплатный кроссплатформенный видеоредактор — предпросмотр на GPU в реальном времени, векторная анимация, хромакей и встроенная ИИ-автоматизация через MCP.</strong>
</p>

<p align="center">
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.11/MiniCut-1.2.11-windows-x64-setup.exe">
    <img src="../../assets/download-windows.svg" alt="Скачать MiniCut для Windows (.exe x64)" width="236">
  </a>
  &nbsp;
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.11/MiniCut-1.2.11-macos-arm64.dmg">
    <img src="../../assets/download-macos.svg" alt="Скачать MiniCut для macOS (.dmg Apple Silicon)" width="236">
  </a>
  &nbsp;
  <a href="https://github.com/vantu03/minicut/releases/download/v1.2.11/MiniCut-1.2.11-linux-x64.deb">
    <img src="../../assets/download-linux.svg" alt="Скачать MiniCut для Linux (.deb x64)" width="236">
  </a>
</p>

<p align="center">
  <sub>
    <strong>v1.2.11</strong> ·
    <a href="#download">Другие форматы (.zip / .pkg / .rpm / setup)</a> ·
    <a href="../getting-started.md">Начало работы</a> ·
    <a href="../features.md">Возможности</a> ·
    <a href="../benchmarks.md">Бенчмарки</a> ·
    <a href="../mcp-guide.md">Гид по MCP ИИ</a> ·
    <a href="../shortcuts.md">Горячие клавиши</a> ·
    <a href="../../CHANGELOG.md">История изменений</a>
  </sub>
</p>

<p align="center">
  <img src="../../assets/editor-workspace.webp" alt="MiniCut Desktop — Многодорожечный монтаж, эффекты, цветокоррекция и предпросмотр GPU" width="100%">
</p>

---

## Возможности

- **Многодорожечный монтаж и предпросмотр в реальном времени** — Видео, аудио, изображения, текст, стикеры, векторные фигуры, эффекты и фильтры, составные клипы, вложенные проекты и несколько окон редактора.
- **Прямое управление на холсте и ключевые кадры** — Позиция, масштаб, поворот вокруг своей опорной точки (`Pivot X/Y`), кадрирование, **35** векторных масок (включая *Torn Paper*) и ключевые кадры Hold, Linear и Bezier.
- **Хромакей (Chroma Key) и ИИ-удаление фона** — Кольцевая пипетка 100 px с настройками Сила, Тень, Размытие края и Очистка края, а также удаление фона для людей и объектов в 1 клик.
- **Векторные фигуры и свободное рисование** — Многоконтурные фигуры, кривые Безье, кисть от руки, градиенты, анимация **Trim Path**, **223** фигуры и **90** стикеров.
- **Текст, импорт субтитров и анимированные титры** — Импорт `.srt`, `.vtt`, `.ass`, `.ssa`, `.lrc` прямо на таймлайн; **31** загружаемый шрифт и **8** стилей пословных анимированных субтитров.
- **Эффекты, цвет, HDR и звук** — **93** эффекта, **23** фильтра, **37** переходов, **248** анимаций, Базовая/HSL/Кривые цветокоррекция, 3D LUT, SDR/HDR и **81** преобразователь голоса.
- **Встроенный локальный MCP-сервер** — Включается по желанию в **Настройки → MCP** (**34** инструментов и **4** ресурса) для работы с Claude, Cursor, Codex и Antigravity.
- **Гибкий экспорт и 10 языков** — `MP4`, `MOV`, `WebM`, `MKV` (до 4K 120 fps), только аудио, анимированные `GIF`/`WebP`, 4 темы и 10 языков.

---

## Бенчмарки производительности

Измерено на настольной станции (**AMD Ryzen 5 5500 · NVIDIA GeForce RTX 5070 · 30 ГБ RAM · Linux x64**, MiniCut `v1.0.5`). Подробности в [docs/benchmarks.md](../benchmarks.md).

| Сценарий | Результат | Примечания |
| --- | --- | --- |
| **Воспроизведение 1080p 30 fps (1 дорожка)** | **300 / 300 кадров (0 пропусков)** | 1-й кадр `38,4 мс` · ср. `2,11 мс/к` · CPU `23,2%` · RAM `380 МБ` |
| **Воспроизведение 1080p 30 fps (2 слоя)** | **300 / 300 кадров (0 пропусков)** | 1-й кадр `40,1 мс` · ср. `2,13 мс/к` · CPU `23,4%` · RAM `381 МБ` |
| **Воспроизведение 4K UHD 30 fps** | **300 / 300 кадров (0 пропусков)** | 1-й кадр `130,1 мс` · ср. `7,73 мс/к` (`~129 fps`) · RAM `598 МБ` |
| **Экспорт MP4 1080p 30 fps (несколько клипов)** | **299 – 473 fps (`10,0× – 15,8×` реал. времени)** | 16 с за `1,61 с` (холодный) / `1,02 с` (тёплый) |
| **Экспорт 4K → 1080p 30 fps MP4** | **318 – 409 fps (`10,6× – 13,6×` реал. времени)** | 16 с 4K за `1,51 с` / `1,17 с` |
| **Векторная графика (1080p, 64 контура)** | **0,22 мс / кадр (`4 533 fps`)** | Trim Path `0,14 мс` (`7 151 fps`) · Зум 16× `0,14 мс` |
| **Текст и субтитры (1080p)** | **0,075 – 0,091 мс / кадр** | Статика `0,077 мс` · По словам `0,075 мс` · По буквам `0,091 мс` |
| **Аудиоэффекты и голос (20 с стерео)** | **`35,6× – 2 168×` реал. времени** | Реверб `272×` · Компрессор `543×` · Голос `61,8×` |
| **Размер установщика и обновления** | **~53 – 55 МБ полный · 2,8 – 3,1 МБ патч** | Автономный; обновление v1.0.5 → v1.0.6 = `5,0% – 6,6%` |

---

<a id="download"></a>
## Скачать (v1.2.11)

| Платформа | Рекомендуемый установщик | Другие форматы | Требования |
| --- | --- | --- | --- |
| **Windows (`x64`)** | [**Setup `.exe`** (53,8 МБ)](https://github.com/vantu03/minicut/releases/download/v1.2.11/MiniCut-1.2.11-windows-x64-setup.exe) | [Portable `.zip` (58,0 МБ)](https://github.com/vantu03/minicut/releases/download/v1.2.11/MiniCut-1.2.11-windows-x64-portable.zip) | Windows 10 (19041+) / 11 (`x64`) |
| **macOS (`arm64`)** | [**Образ `.dmg`** (54,7 МБ)](https://github.com/vantu03/minicut/releases/download/v1.2.11/MiniCut-1.2.11-macos-arm64.dmg) | [`.pkg` (54,9 МБ)](https://github.com/vantu03/minicut/releases/download/v1.2.11/MiniCut-1.2.11-macos-arm64.pkg) · [Portable `.zip` (55,1 МБ)](https://github.com/vantu03/minicut/releases/download/v1.2.11/MiniCut-1.2.11-macos-arm64-portable.zip) | macOS 13.3+ (Apple Silicon) |
| **Linux (`x64`)** | [**Ubuntu/Debian `.deb`** (56,5 МБ)](https://github.com/vantu03/minicut/releases/download/v1.2.11/MiniCut-1.2.11-linux-x64.deb) | [`.rpm` (56,5 МБ)](https://github.com/vantu03/minicut/releases/download/v1.2.11/MiniCut-1.2.11-linux-x64.rpm) · [`setup` (60,2 МБ)](https://github.com/vantu03/minicut/releases/download/v1.2.11/MiniCut-1.2.11-linux-x64-setup) · [`.tar.zst` (56,5 МБ)](https://github.com/vantu03/minicut/releases/download/v1.2.11/MiniCut-1.2.11-linux-x64-portable.tar.zst) | Linux `x64` (Ubuntu 26.04+) |

> **Уведомление при первом запуске:** MiniCut — бесплатный независимый релиз без платного сертификата подписи ОС. В Windows: **Подробнее → Выполнить в любом случае**. В macOS: **Системные настройки → Конфиденциальность и безопасность → Всё равно открыть** или `xattr -cr /Applications/MiniCut.app`.

**Документация:** [Начало работы](../getting-started.md) · [Возможности](../features.md) · [Бенчмарки](../benchmarks.md) · [Горячие клавиши](../shortcuts.md) · [Гид по MCP ИИ](../mcp-guide.md) · [Устранение проблем](../troubleshooting.md) · [История изменений](../../CHANGELOG.md)
