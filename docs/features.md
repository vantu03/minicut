# Complete Feature Guide

MiniCut packs a full non-linear desktop video editing workflow into a clean, lightweight application. This guide summarizes every tool available in MiniCut `v1.0.6`.

---

## Supported Media Formats

| Category | Supported Extensions |
| --- | --- |
| **Video** | `.mp4`, `.mov`, `.mkv`, `.webm`, `.avi`, `.m4v`, `.mpeg`, `.mpg`, `.ogv`, `.wmv`, `.asf`, `.flv`, `.ts`, `.m2ts` |
| **Audio** | `.wav`, `.mp3`, `.aac`, `.flac`, `.ogg`, `.opus`, `.m4a`, `.oga`, `.spx`, `.wma`, `.aiff`, `.aif` |
| **Images & Animations** | `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.apng`, `.bmp`, `.tiff`, `.tif` (animated GIF/WebP/APNG automatically play as video clips) |
| **Subtitles** | `.srt`, `.vtt`, `.ass`, `.ssa`, `.lrc` |

You can import individual files or entire folders recursively via the file picker or drag-and-drop, and organize assets into custom folders inside the **Library**.

---

## Timeline & Project Editing

- **Multi-Track Composition:** Unlimited stacked tracks for video, images, audio, text/captions, vector shapes, stickers, adjustment effects, and color filters.
- **Precision Editing:** Snap-to-playhead and snap-to-clip edges, trim handles, split (`Ctrl+B` / `Cmd+B`), copy/paste/duplicate, multi-select, and full multi-step Undo/Redo.
- **Compound Clips & Nested Projects:** Group multiple tracks and clips into a single compound clip (`Ctrl+G` / `Cmd+G`), double-click or open to edit inside the compound scope, or drop another MiniCut project onto the timeline as a reusable clip.
- **Multi-Window Editing:** Keep the Home library open alongside multiple independent editor windows.
- **Canvas Aspect Ratios:** One-click switching between `16:9`, `9:16`, `1:1`, `4:3`, or custom project dimensions.

---

## Direct Canvas Manipulation & Keyframes

- **Transform Controls:** Position (`X`/`Y`), uniform or independent Scale, Rotation dial, Flip Horizontal/Vertical, Opacity, and **11** Blend Modes.
- **Custom Pivot Anchor (`Pivot X/Y`):** Click the crosshair button and click anywhere on the preview canvas to reposition a clip's rotation and scaling center—fully keyframeable.
- **Keyframe Animation:** Add keyframes to transform, opacity, color, Chroma Key, masks, text, and vector shape properties. Right-click keyframes on the timeline to switch interpolation between **Linear**, **Hold**, and **Cubic Bezier** easing, or toggle master section keyframes directly from Inspector headers.

---

## Background Removal & Chroma Key

Located under **Video → Background** in the Inspector:

- **Chroma Key (Green / Blue / Any Color Screen):**
  - Click the eyedropper button and hover the **100 px hollow preview ring** over your video canvas; click/release to lock the target key color (press `Esc` or right-click to cancel).
  - Fine-tune with four keyframeable sliders: **Strength**, **Shadow**, **Feather edge**, and **Clean up edge**.
- **Automatic AI Background Removal:**
  - **Human:** Isolate people cleanly without a green screen.
  - **Object:** Isolate foreground subjects and products.
  - Both modes support edge feathering and expansion controls and can coexist with Chroma Key.

---

## Masks & Matte Library

Located under **Video → Mask**:

- **Geometric Masks:** Rectangle (with adjustable corner radius), Circle/Ellipse, Split/Linear, Mirror, Star, Heart, and custom vector shapes—all directly draggable on the preview canvas.
- **35 Downloadable Vector Mattes:** Curated on-demand matte masks including hand-drawn **Torn Paper**, brush reveals, ink frames, and organic cutouts.
- **Fine Controls:** Feather, Invert mask, Expand/Contract, Position, Scale, Rotation, and full keyframe animation.

---

## Vector Shapes & Freehand Drawing

MiniCut includes a built-in 2D vector editor right on the preview canvas:

- **Canvas Toolbar Tools:** Select/Transform, Node/Path Edit (Corner, Smooth, Detached Bezier handles), Pen tool, Freehand Brush drawing, Rectangle, Ellipse, Line, and Arrow.
- **Multi-Path Shape Clips:** Combine multiple sub-paths inside one shape clip with individual visibility toggles, ordering, solid or gradient fills, customizable strokes, custom canvas `W/H` dimensions, and **223** ready-to-use vector shapes in the **Shape** tab.
- **Animated Trim Path:** Keyframe `Start`, `End`, and `Offset` to create self-drawing outlines, callouts, charts, and hand-drawn explainer animations.

---

## Text, Subtitles & Animated Captions

- **Rich Styled Titles:** Per-range typography styling, **31** downloadable fonts plus all installed system fonts, fill/gradient, outline stroke, drop shadow, and background pill/box.
- **Subtitle File Import (`.srt`, `.vtt`, `.ass`, `.ssa`, `.lrc`):** Import subtitle files into the **Library** (with automatic duration probing), then drag onto the timeline to automatically expand into timed sequential text clips.
- **Word-Timed Animated Captions:** **8** built-in animated caption styles with word-level highlight timings for karaoke/social-media captions.

---

## Effects, Filters, Transitions, Motion & Stickers

All asset categories download cleanly on demand from the MiniCut catalogue and cache locally for offline reuse:

- **93 Visual Effects** (glows, blurs, glitches, shakes, stylize, cinematic overlays)
- **23 Color Filters** (film looks, cinematic grades, B&W, warm/cool palettes)
- **37 Video Transitions** (dissolves, slides, zooms, wipes, glitches, light leaks)
- **248 Motion Animations** (**169** In · **62** Out · **17** Combo) with adjustable duration
- **90 Stickers** (animated & graphic overlays)
- **7 Clip Stroke Styles** (outline borders around cutout subjects, PNGs, or video overlays)

---

## Color Grading & HDR

Located under the **Color** Inspector tab:

- **Basic:** Exposure, Contrast, Highlights, Shadows, Whites, Blacks, Temperature, Tint, Saturation, Vibrance, Sharpen, Vignette, and 3D LUTs.
- **HSL:** Horizontal color-dot picker with per-channel Hue, Saturation, and Luminance sliders.
- **Curves:** Interactive Luma, Red, Green, and Blue spline curves with continuous drag capture and intensity slider.
- **Color Spaces:** Work and export in **SDR (`Rec.709`)** or **HDR (`Rec.2100 HLG` / `Rec.2100 PQ`)**.

---

## Audio & Speed

- **Audio Mixing:** Per-clip volume, mute/solo track controls, fade-in/fade-out, waveform visualization on timeline, and audio extraction.
- **81 Voice Changers:** Studio, character, pitch/formant, reverb, radio, telephone, robot, and creative voice presets.
- **Speed Control:** Constant speed multiplier with optional pitch preservation.

---

## Export Options

| Output Type | Containers / Formats | Quality Controls |
| --- | --- | --- |
| **Video** | `MP4`, `MOV`, `WebM`, `MKV` | Resolutions: `480p` (SD), `720p` (HD), `1080p` (Full HD), `1440p` (2K), `2160p` (4K) · Frame rates: `24`, `25`, `30`, `50`, `60`, `120 fps` · Bitrate: Adaptive or `4–150 Mbps` · Presets: Auto, Speed, Balanced, Quality · SDR & HDR · Hardware acceleration |
| **Audio Only** | `MP3`, `WAV`, `AAC`, `FLAC`, `OGG` | Sample rates (`44.1 kHz`, `48 kHz`), Stereo/Mono, `128–320 kbps` |
| **Animated Image** | `GIF`, Animated `WebP` | `360p`–`1080p`, `10–30 fps`, palette size (`32–256` colors), infinite/single/custom loop |

---

## Personalization & Localization

- **4 Built-In Themes:** *Light*, *Graphite*, *Midnight*, and *Forest*.
- **10 Languages:** English, Tiếng Việt, 中文, 日本語, 한국어, Français, Deutsch, Español, Português, and Русский.
