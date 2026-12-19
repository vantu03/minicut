# Performance Benchmarks

All numbers below are **real measurements** recorded on release builds of **MiniCut `v1.0.5`**. Results vary with CPU, GPU, media codec, and timeline complexity.

---

## Reference Test Hardware

| Component | Specification |
| --- | --- |
| **CPU** | AMD Ryzen 5 5500 (6 cores / 12 threads) |
| **GPU** | NVIDIA GeForce RTX 5070 |
| **Memory** | 30 GB DDR4 RAM |
| **OS** | Linux (`x64`) |

---

## 1. Real-Time Timeline Playback & Preview

Workload: 10-second `H.264 + AAC 48 kHz` video sequences played back at full native resolution (`30 fps`, `300` total frames), measuring dropped frames, time-to-first-frame, average frame render time, CPU usage, audio stability, and peak memory.

| Scenario | Frames Delivered | Dropped Frames | First Frame | Avg Frame Render | Avg CPU | Peak RAM | Audio Underruns | Max A/V Offset |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **1080p 30 fps (1 Video Track)** | `300 / 300` | `0` | `38.4 ms` | `2.11 ms` | `23.2%` | `380 MB` | `0` | `10.7 ms` |
| **1080p 30 fps (2-Track Composite)** | `300 / 300` | `0` | `40.1 ms` | `2.13 ms` | `23.4%` | `381 MB` | `0` | `10.7 ms` |
| **4K UHD 30 fps (1 Video Track)** | `300 / 300` | `0` | `130.1 ms` | `7.73 ms` | `74.0%` | `598 MB` | `0` | `10.7 ms` |

- **Smooth 4K headroom:** At `7.73 ms/frame` average render time, 4K UHD playback sustains well above `30 fps` with zero skipped frames and zero audio dropouts.
- **Tight A/V sync:** Peak audio/video clock offset stayed at `10.7 ms` across all three runs (well below human perceptual threshold).

---

## 2. Video Export Throughput (`MP4` H.264 + AAC 192 kbps)

Workload: 16-second (`480` frames) multi-clip timeline combining 3 sequential clips with stereo audio exported to `1080p 30 fps MP4` (adaptive bitrate, automatic quality preset, hardware-accelerated encoding enabled). Both cold (first export) and warm (subsequent export) timings are reported.

| Export Workload | Pass | Total Time | Effective Throughput | Speed vs. Realtime |
| --- | --- | ---: | ---: | ---: |
| **1080p 30 fps → 1080p 30 fps MP4** | Cold | `1.61 s` | **`299 fps`** | **`10.0×` realtime** |
| **1080p 30 fps → 1080p 30 fps MP4** | Warm | `1.02 s` | **`473 fps`** | **`15.8×` realtime** |
| **4K UHD 30 fps → 1080p 30 fps MP4** | Cold | `1.51 s` | **`318 fps`** | **`10.6×` realtime** |
| **4K UHD 30 fps → 1080p 30 fps MP4** | Warm | `1.17 s` | **`409 fps`** | **`13.6×` realtime** |

> A 1-minute 1080p 30 fps timeline exports in roughly **4 to 6 seconds** under comparable hardware acceleration.

---

## 3. Vector Shapes & Motion Graphics (`1080p`)

Workload: Full-HD (`1920×1080`) anti-aliased rendering of dense multi-path vector scenes (up to `96,559` triangles per frame) measured on both GPU-accelerated mode and pure-CPU fallback mode.

| Vector Scene (1080p) | GPU Mode (Warm) | GPU Equivalent FPS | CPU Fallback Mode | CPU Equivalent FPS |
| --- | ---: | ---: | ---: | ---: |
| **64-Path Animated Scene** | `0.22 ms / frame` | **`4,533 fps`** | `29.28 ms / frame` | `34.2 fps` |
| **12-Curve Animated Trim Path (Round Caps)** | `0.14 ms / frame` | **`7,151 fps`** | `13.09 ms / frame` | `76.4 fps` |
| **16× Camera Zoom on Smooth Curves** | `0.14 ms / frame` | **`7,218 fps`** | `14.14 ms / frame` | `70.7 fps` |

Even without GPU acceleration, animated Trim Path and curved vector scenes maintain **70+ fps** in pure CPU fallback mode.

---

## 4. Rich Text & Animated Captions (`1080p`)

Workload: Rendering `48` styled glyphs per frame at `1920×1080` across `120` consecutive frames (reporting median per-frame total render time after initial font warm-up).

| Text Workload (1080p, 48 Glyphs) | Cold First Frame | Steady-State Median / Frame | p95 Frame Time |
| --- | ---: | ---: | ---: |
| **Static Styled Title** | `6.95 ms` | **`0.077 ms`** | `0.197 ms` |
| **Word-Timed Animated Captions** | `5.46 ms` | **`0.075 ms`** | `0.162 ms` |
| **Character-by-Character Animation** | `5.28 ms` | **`0.091 ms`** | `0.250 ms` |

---

## 5. Audio Effects & Voice Changers

Workload: Processing a **20-second stereo 48 kHz** audio clip end-to-end through each audio effect and full voice-changer chain.

| Audio Effect (20 s Stereo, 48 kHz) | Processing Time | Speed vs. Realtime |
| --- | ---: | ---: |
| **Limiter** | `9.23 ms` | **`2,168×` realtime** |
| **Bitcrush / Distortion** | `5.81 – 22.90 ms` | **`874× – 3,440×` realtime** |
| **Compressor** | `36.81 ms` | **`543×` realtime** |
| **Reverb** | `73.59 ms` | **`272×` realtime** |
| **Phaser** | `181.33 ms` | **`110×` realtime** |
| **Full Voice Changer Chain** | `323.36 ms` | **`61.8×` realtime** |
| **Pitch & Formant Shift** | `561.41 ms` | **`35.6×` realtime** |

---

## 6. App Footprint & Update Bandwidth (`v1.0.6`)

MiniCut ships as a compact, self-contained desktop download with small incremental updates so updating never requires re-downloading the entire app.

| Platform | Full Installer Size | Portable Archive Size | Incremental Update (`v1.0.5 → v1.0.6`) | Update Bandwidth Saved |
| --- | ---: | ---: | ---: | ---: |
| **Windows (`x64`)** | `54.0 MB` (`.exe`) | `58.2 MB` (`.zip`) | **`2.91 MB`** | **`94.3%` smaller** |
| **macOS (`arm64`)** | `53.2 MB` (`.dmg`) | `54.4 MB` (`.zip`) | **`3.10 MB`** | **`93.4%` smaller** |
| **Linux (`x64`)** | `54.9 MB` (`.deb`) | `54.9 MB` (`.tar.zst`) | **`2.77 MB`** | **`95.0%` smaller** |
