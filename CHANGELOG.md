# Changelog

All notable user-facing updates to official **MiniCut** releases are documented in this file.

## [1.2.16] - 2027-01-02

**More undo history and smoother timeline navigation**

- Undo up to 100 recent edits, including changes made through MCP.
- Scroll more smoothly across desktop panels and the timeline. The playhead now stays at the exact end of a project when you scrub or play to the end.
- Connect an MCP client from another device on a trusted local network. LAN access is off by default. HTTP sends the access token and project data without encryption.
- MP4 exports can keep compatible AAC audio when video needs re-encoding. On macOS, MiniCut releases unused image memory more promptly.

## [1.2.15] - 2026-12-31

**Smoother reverse scrubbing and safer project saves**

- Drag the playhead backward across several video layers with fewer pauses. On Windows, MiniCut keeps more decoded frames in the same cache on supported GPUs.
- If you open the same project in two editors, an older copy can no longer overwrite newer saved edits. Timeline thumbnails now refresh when you edit a linked Library shape.
- Windows checks reserved file names before export. MiniCut also handles Vietnamese and other Unicode characters in image paths more reliably.
- Web preview uses a smaller image while you play or scrub and restores full resolution when you pause.

## [1.2.14] - 2026-12-30

**Paste clips from empty timeline space**

- After copying clips, right-click empty timeline space and choose Paste to insert at the playhead. In the Library, choose Return to go up one folder.
- In the Shape Editor, click the timeline to clear a Draw or Library preview and return to the drawing.
- MiniCut rechecks framing, audio and pattern images after you relink media before export. This update also improves how editor windows release resources on close.
- Web preview reduces transfers between the GPU and CPU and falls back to FFmpeg if WebCodecs fails.

## [1.2.13] - 2026-12-30

**Organize animations in the Shape Editor**

- Create an empty animation in the Animations window. It starts disabled and leaves existing keyframes in place. To assign one or more keyframes, select them on the timeline, right-click, and choose the destination under Animation.
- Groups and Path properties start collapsed. The delete button now sits on the right of the animation header and stays accessible when collapsed.
- On Windows, MiniCut stays in the taskbar and Task View while the Shape Editor is open. Switching back brings the active editor forward.

## [1.2.12] - 2026-12-30

**Recover Library shapes and check media through MCP**

- Project scans report affected clip counts and distinguish short media from missing files. You can relink a Library shape before using it on a timeline.
- MCP tools share the same Shape schema and require an explicit enabled flag for each animation. Pending requests can stop before committing changes when cancelled.
- MiniCut protects pending drawing edits when closing a window and preserves animation timing during timeline edits. Preview and export refresh relinked resources.

## [1.2.11] - 2026-12-29

**Edit shapes in the live editor over MCP**

- AI assistants can open a shape from a clip or the Library, edit paths, set keyframes and preview changes in the same window you see. Closing the Shape editor saves the drawing.
- New animations start off. The Animations window sets the switches for new timeline clips. Existing clips keep their own settings.
- MCP reads each animation switch at the playhead and can set or remove switch keyframes on individual clips. Reuse one drawing with different animation cues across the timeline.

## [1.2.10] - 2026-12-29

**Manage shapes in the Library and through MCP**

- Find edited shapes in the main Library, rename them, move them into folders and reuse them across projects.
- Removing a Library shape keeps its clips in place with their original timing. Relink the missing source with a shape.json file.
- The new MCP tool `asset_shape` lets AI assistants create drawings, save timeline shapes to the Library and edit shared sources. MiniCut checks the source version before saving to protect newer edits.

## [1.2.9] - 2026-12-29

**Edit shapes and animate their paths in a dedicated window.**

- Right-click a shape clip and choose **Edit**. Closing the shape editor saves your changes and refreshes the video preview.
- Use **Draw** and **Library** to add paths. Group them, combine them with Boolean operations, or use the timeline toolbar to flip and rotate them by 90°.
- Select keyframes and open **Animations** next to the layout button to create an animation. The last keyframe sets the duration. Dragging the playhead keeps it within that range.
- On the video timeline, use the clip’s own keyframes to turn animations on and off.

## [1.2.8] - 2026-12-28

**On macOS, playing a project no longer makes memory use grow without end.**

![A little mechanic cat updating MiniCut with a wrench](https://raw.githubusercontent.com/vantu03/minicut/main/assets/update-1.1.3.webp)

- **Playback on macOS:** MiniCut used more and more memory for as long as a project was playing. This is fixed.
- **Folders and files in one selection:** Hold Ctrl or Cmd to select and delete several folders and files at once.
- **Zoom for the preview:** It has its own button, right before the aspect ratio button.
- **Default marks on sliders:** While the magnet is on, a slider dragged close to its mark goes right to the default.
- **Other small fixes** in the library and in motion settings.

## [1.2.7] - 2026-12-28

**Export the frame you are looking at as a picture.**

![A little mechanic cat updating MiniCut with a wrench](https://raw.githubusercontent.com/vantu03/minicut/main/assets/update-1.1.3.webp)

- **Export the current frame:** The ☰ button at the top right of the preview can now save the frame at the playhead as a JPEG or PNG picture, from SD up to 4K.
- **Straight into the project:** The exported picture can be added to the project library right away, ready to use.
- **PNG keeps transparency:** Empty areas of the frame stay transparent, handy for reusing the picture elsewhere.
- **The Export window shows your project:** Its picture is now the project you have open instead of a black box or the first file.
- **Esc key:** Closes dialog windows even when no field has been clicked.

## [1.2.6] - 2026-12-27

**The loading icon in the preview is now easy to see on every background.**

![A little mechanic cat updating MiniCut with a wrench](https://raw.githubusercontent.com/vantu03/minicut/main/assets/update-1.1.3.webp)

- **Loading icon on Linux:** With a checkerboard or white preview background, the loading icon could not be seen and the preview only looked black. This is fixed.
- **Longer waits:** The preview now also shows the loading icon in some longer waits where it used to show nothing.

## [1.2.5] - 2026-12-27

**Large projects open and close more smoothly, and the preview tells you right away that it is loading.**

![A little mechanic cat updating MiniCut with a wrench](https://raw.githubusercontent.com/vantu03/minicut/main/assets/update-1.1.3.webp)

- **Opening and closing projects:** The window hardly freezes any more when you open, save or close a project with many clips.
- **Preview:** A loading icon appears as soon as you open a project, instead of a black frame. Picking a file in the library no longer makes the picture load again.
- **Memory on Linux:** After you close a large project, MiniCut gives more memory back to your computer.
- **AI tools:** Capturing many frames needs less memory in large projects. When a tool cancels a command, MiniCut stops it. Horizontal and vertical flip can have keyframes.

## [1.2.4] - 2026-12-27

**A small map when you zoom into the preview, compound clips you can leave almost instantly, and exports that are seamless with truer colours.**

![A little mechanic cat updating MiniCut with a wrench](https://raw.githubusercontent.com/vantu03/minicut/main/assets/update-1.1.3.webp)

- **Small map when zoomed in:** Zoom into the preview and a small frame in the lower right corner shows where you are. Click or drag on it to move around.
- **Compound clips:** Going back out after an edit inside no longer makes you wait, even in large projects.
- **Projects with a missing file:** Moving and trimming clips stays smooth when the project uses many files.
- **Videos joined from several parts:** Pictures after a cut are no longer broken or out of order with some video files.
- **Sound where parts meet:** Exports no longer have tiny gaps between the parts.
- **HDR:** HDR clips keep their brightness while they fade in and out. Some exported HDR videos are no longer slightly too dark.
- **Colours on Mac:** Some videos looked brighter or darker than they are. They now look right in the preview and in exports.
- **AV1 export:** Needs much less memory on computers whose graphics card cannot make AV1.
- **Cancelling or quitting during an export:** Cancelling no longer closes MiniCut on some Linux computers. When you quit halfway, MiniCut closes completely and removes the unfinished file.
- **Thumbnails on the timeline:** Appear faster for 4K video.

## [1.2.3] - 2026-12-26

**Finds files again after you rename or move them, exports faster, scrubs and scrolls more smoothly, and always exports sound in full, at the right length.**

![A little mechanic cat updating MiniCut with a wrench](https://raw.githubusercontent.com/vantu03/minicut/main/assets/update-1.1.3.webp)

- **Files linked again by themselves:** Rename a file or move it to a folder nearby, and MiniCut finds it when you open the project. It only takes the exact same file, so nothing gets mixed up.
- **Find missing files:** For files further away, choose **Locate file** and pick one file or a folder. Other missing files in there are linked at the same time. Open it from the library, the preview, the right-click menu of a clip, or right after an export.
- **Same name, changed file:** MiniCut only suggests it. It is used when you choose it.
- **Rename, move or delete videos on Windows:** This works as soon as you close the project. You no longer have to quit MiniCut.
- **Sound export:** When you choose WAV or another sound format, you always get that file. Gaps, muted tracks and clips whose file is missing become silence.
- **Exact length:** The sound file is as long as the project and keeps the sample rate and channels you chose.
- **MP4 together with WAV:** You always get both files.
- **Projects without sound:** The Audio section in the export window is dimmed and cannot be ticked, since there is nothing to export.
- **Original sound kept in video exports:** Sound you did not change keeps its quality instead of being compressed again.
- **Faster export:** Much faster when you only changed the volume, edited a short part of a long video, or export a compound clip with nothing changed inside. GIFs, 10-bit 4K camera files, ProRes and HDR video with colour changes export faster too.
- **Preview:** The picture follows closely when you drag the playhead. Soft masks and strong blur run lighter, and strong blur no longer leaves stripes on text and thin lines. AV1 video plays on older graphics cards too.
- **Timeline:** Scrolls more smoothly with many clips. It no longer goes blank when you zoom out near the end of a project. Double clicks are recognized more reliably.
- **Exports match the preview:** The blend mode of a clip that stands alone, and HDR clips with changed opacity, now come out right.
- **Music files with a cover:** MP4 or MOV files that hold only music and a cover are recognized as sound.
- **More reliable:** When the graphics card runs out of memory or cannot read a video, MiniCut keeps playing and exporting instead of showing an error. Some projects with compound clips that could not be exported now can.

## [1.2.2] - 2026-12-25

**Slowing a clip is no longer blocked, paths can be duplicated, and exporting several formats is more reliable.**

![A little mechanic cat updating MiniCut with a wrench](https://raw.githubusercontent.com/vantu03/minicut/main/assets/update-1.1.3.webp)

- **Slower clips:** A clip that grows into the next one moves to a new track by itself; the other clips stay where they are.
- **Transitions:** When you shorten a clip that has a transition, the transition gets shorter too, or is removed when there is no room left.
- **Duplicate paths:** Right-click a path in the list and choose Duplicate.
- **Shape editing:** Delete, choosing keyframes, adding points and resetting parameters now act only on what you selected.
- **Exporting several formats at once:** If a project has no sound or no picture for a format, that format is left out and named; the others, such as MP4, are still exported.
- **Missing files:** The playhead can move through a clip whose file is missing. A missing voice file no longer hides its clip, and one damaged file no longer takes away the preview of the whole project.
- **Importing:** MP4, MOV, MKV and WebM files that contain only sound are recognized as audio.
- **Sliders and dials:** Undo works even while you are dragging.
- **Older projects:** Fixed a picture and sound problem in projects saved with 1.2.0.
- **AI assistants:** Applying presets in a batch of changes works correctly, and you are told when a project could not be saved.

## [1.2.1] - 2026-12-25

**Steadier preview, and projects that keep working when a file is missing.**

![A little mechanic cat updating MiniCut with a wrench](https://raw.githubusercontent.com/vantu03/minicut/main/assets/update-1.1.3.webp)

- **Steadier preview:** On Linux, the picture no longer flickers or loses its background for a moment while you edit or play.
- **Seeking and playback:** Fixed some cases where seeking and playback stayed stuck until you reopened the editor.
- **Keep working with missing files:** A clip whose file is gone, or is now shorter than the clip, is marked as missing. The project still opens and exports; the export leaves the missing parts out.
- **Try items in the Library:** Click any card to play it. Still images, shapes and stickers play for 5 seconds; everything else plays for its own length.
- **Exact pause:** Pausing stays on the frame you stopped at.
- **Path editing:** Points that remain after Delete stay selected.
- **Smoother shapes:** Shapes with gradients or patterns display faster while they move.
- **AI assistants:** Changing many clips at once through an AI assistant no longer freezes the window.
- **macOS:** Fixed the portable `.zip`, which was damaged in 1.2.0.

## [1.2.0] - 2026-12-24

**Animation groups for shapes, smoother point editing, and pause/resume updates.**

![A little mechanic cat updating MiniCut with a wrench](https://raw.githubusercontent.com/vantu03/minicut/main/assets/update-1.1.3.webp)

- **Shape animations:** Create, rename, toggle, and time animation groups directly in the properties panel; right-click keyframes to assign a group or change easing.
- **Independent shape size:** Adjust and animate a shape's width and height independently from transform scale.
- **Easier vector point editing:** Double-click an anchor point to switch between corner and smooth, or right-click to choose Corner, Smooth, or Delete.
- **Clearer timeline controls:** Expand path lists on multiple clips independently, click a group's label or icon to expand or collapse it, and see consistent fade-in and fade-out cutouts across all clip types.
- **Pause and resume updates:** Pause an in-progress update download and continue whenever you are ready.
- **Pinned Home header & stability polish:** Keep the New Project button and search bar visible while scrolling, enjoy refreshed built-in effects and assets, and open existing projects with automatic safe upgrades.

## [1.1.4] - 2026-12-21

**Faster preview zoom, easier path editing and a steadier Linux preview.**

![A little mechanic cat updating MiniCut with a wrench](https://raw.githubusercontent.com/vantu03/minicut/main/assets/update-1.1.3.webp)

- Ctrl/Cmd + scroll in the preview now zooms in clear steps, and stops at exactly 100% on the way through.
- Double-clicking the selected path on the canvas opens it for editing, even where another path lies on top of it.
- The timeline's path list is tidier: text and icons are one size, and groups and Booleans start collapsed. Drag a path out of a group or Boolean and it leaves it when you drop it.
- Inside a compound clip's timeline, Undo and Redo share the project's history instead of keeping a separate one.
- An empty library shows an Upload button. You can also drag files into the library.
- Linux: fixed the editor window sometimes showing only a black screen after you opened a project.
- Linux: the preview hands frames over more safely and recovers from errors by itself, instead of needing the editor reopened.
- On Linux with Wayland, your desktop decides where windows open. MiniCut still remembers the editor's size and whether it was maximized.

## [1.1.3] - 2026-12-21

**Pick up where you left off.**

![A little mechanic cat updating MiniCut with a wrench](https://raw.githubusercontent.com/vantu03/minicut/main/assets/update-1.1.3.webp)

- The editor remembers where you moved the window and how you resized it on Windows and Linux.
- On macOS, the editor reopens maximized or in full screen when you left it that way.

## [1.1.2] - 2026-12-21

- Resize selected clips with the trackpad, or zoom the preview when no clip is selected.
- Drag clips in from outside the frame and set position keyframes.
- See an on-screen prompt when you select Freehand.
- Settings groups now have dividers, and the MCP label is shorter.
- Catalogue names follow your MiniCut language.

## [1.1.1] - 2026-12-21

- Settings now has two tabs, General and Editing.
- Choose a workspace layout to rearrange the library, preview, inspector, and timeline.
- Improved restoration of the editor window position on Windows and fullscreen mode on macOS.
- Fixed a macOS installer issue that sent installed copies to the download page for updates.

## [1.1.0] - 2026-12-21

**Choose a layout for the way you edit.** Use the button next to **Export** to switch between five layouts. Drag the dividers to resize panels. MiniCut remembers your layout when you return.

![Five MiniCut layouts](https://raw.githubusercontent.com/vantu03/minicut/main/assets/workspace-1.1.0.webp)

- Zoom into the center of the preview and pan with a mouse or trackpad.
- Click the empty space around the picture to deselect a clip.
- Collapsing the Paths list now shrinks the track too.

## [1.0.9] - 2026-12-21

- Moved the time display to the left and simplified fullscreen preview controls.
- The Editor remembers its window position, size, and state.
- Opening the export folder selects the file when a single file was exported.
- Pen and Freehand work at the end of the timeline.
- Simplified the Vietnamese labels for grouping and ungrouping clips.

## [1.0.8] - 2026-12-21

> **Required update** for Windows, macOS, and Linux. Incremental packages are available from 1.0.7.

- Edit Shape paths directly on the timeline. Group, combine with Boolean operations, extract, and move paths between clips.
- Browse a localized catalogue that loads more resources as you scroll.
- Zoom the Preview, monitor stereo audio levels, and seek directly in media cards.
- Use MCP to edit Shape paths and inspect the Preview, including its stereo peak levels.

## [1.0.7] - 2026-12-20

> **Recommended update** for Windows, macOS, and Linux.

- Draw vector paths directly on the Preview with Pen and Freehand. Confirm a Pen path with Enter, double-click, or by closing on the first anchor. Escape discards the draft; one completed path is one Undo step.
- Expanded MCP timeline tools for replacing the timeline, batch editing, duplicate, replace source, move to new track, and roll edits.
- Refined Inspector, waveform, timeline and preview interactions.

## [1.0.6] - 2026-12-19

> **Recommended Update:** Existing `v1.0.5` users upgrade smoothly in-app using compact incremental updates (`2.8–3.1 MB`, only `5.0%–6.6%` of the full installer). Users on `v1.0.4` or older remain required to update.

### Improved & Fixed
- **Uninterrupted Timeline Interactions:** Clip trimming, roll edits, transition duration resizing, and numeric value steppers now keep drag capture and resize cursor feedback even when the mouse pointer moves outside the timeline area.
- **Preview Canvas & Focus Reliability:**
  - Automatically hides corner resize dots on very small selected clips on the preview canvas so moving stays effortless without accidental corner grabs.
  - Enabled two-finger trackpad pinch-to-zoom anywhere inside the Preview panel for the selected clip, not just over its bounding box.
  - Unified editor focus and keyboard shortcut routing so **Delete**, **Undo**, and **Redo** work consistently after editing Inspector properties or adding clips from the Media Library.
- **Inspector Defaults, Chroma Key & Layout Polish:**
  - Optional effect sections (**Background**, **Mask**, **Stroke**, **Voice Changer**, **Caption**) now start off and collapsed until enabled, while the **Motion** tab remains open by default for quick browsing with **None** selected.
  - **Chroma Key** now defaults to green screen (`#00B140`) with all four refinement sliders ready immediately upon enabling, and removes extra overlay hint text from the color picker ring.
  - Added consistent **Reset (`↺`)** buttons across every editable Inspector section, aligned **Pivot** keyframe controls cleanly after the `X` / `Y` inputs, and replaced the wide **Scale** mode tab with a compact uniform-lock toggle button.
- **Updater Dialog:** Pinned the download progress bar outside the scrollable release notes so progress stays visible during updates.

## [1.0.5] - 2026-12-18

> **Required Update:** This release is mandatory across Windows, macOS, and Linux. Existing `v1.0.4` users upgrade smoothly in-app using compact incremental updates (`4.7–5.5 MB`).

### Added
- **Chroma Key (Green Screen)** under **Video → Background** with a 100 px hollow-ring preview color picker, keyframeable **Strength**, **Shadow**, **Feather edge**, and **Clean up edge** sliders, 10-language support, and MCP automation support.
- **Subtitle File Import (`.srt`, `.vtt`, `.ass`, `.ssa`, `.lrc`)** into the Media Library with automatic duration detection and drag-to-timeline expansion into sequential timed text clips.
- Compact incremental updates (`4.7–5.5 MB`) upgrading directly from `v1.0.4` to `v1.0.5` on Windows, macOS, and Linux.

### Improved & Fixed
- **Faster Playback, HDR & Video Export:** Significantly faster multi-clip video export, improved 10-bit HDR color accuracy and export speed, smoother 4K preview and scrubbing/seeking, sharper background cutout edges, cleaner audio mixing and crossfades, and faster timeline editing responsiveness.
- **Desktop Usability & Visual Polish:**
  - File picker dialogs on Windows and Linux now stay cleanly in front of the MiniCut window instead of slipping behind it.
  - Replaced Color **HSL** and **Curves** channel selectors with crisp horizontal color dots and continuous drag handling across curves and shape handles.
  - Updated **Pivot** targeting to single-click placement on the preview canvas and unified collapsible headers and master keyframe controls across the Inspector.

## [1.0.4] - 2026-12-18

> **Required Update:** This release is mandatory across Windows, macOS, and Linux. Existing macOS `v1.0.3` users install via the `v1.0.4` `.dmg` so all subsequent macOS releases update seamlessly in-app.

### Added
- **Built-In Local MCP Server for AI Assistants** in **Settings → MCP** (disabled by default) with **29** tools (including multi-window and modal controls), **4** live project/timeline resources, inline PNG frame and editor screenshots, Bearer token protection, port customization, token rotation, and 1-click **Copy MCP config**.
- **Download installer** fallback button inside the update dialog whenever an external download is needed.
- Compact incremental updates (`4.2–4.7 MB`) from `v1.0.3` to `v1.0.4`.

### Changed & Improved
- Replaced the legacy separate command-line tool with the built-in **MCP** server.
- Unified all 5 **Settings** tabs (*General*, *Editor*, *System*, *MCP*, *Updates*) with clean collapsible sections and consistent disabled styling.
- Improved Windows live preview stability, image scaling quality, and vector shape rendering reliability.
- Enabled seamless in-app updates for macOS starting from `v1.0.4` onward.

## [1.0.3] - 2026-12-17

### Added
- **35 Downloadable Vector Matte Masks** (including hand-drawn **Torn Paper**) available on demand under **Video → Mask**.
- **Word-Timed Animated Captions** with karaoke-style word highlighting and **8** caption presets.
- **31 Downloadable Fonts**, custom **Shape** canvas `W/H` sizing, new vector shapes, clip-level **Pivot X/Y** anchors, and **Animated WebP** export.
- Compact incremental updates from `v1.0.2` to `v1.0.3` across Windows, macOS, and Linux.

### Improved
- Added HDR (`Rec.2100 HLG` / `Rec.2100 PQ`) color pipeline support, richer 16-bit compositing precision, and smoother vector rendering.

## [1.0.2] - 2026-12-16

### Improved
- Refined the macOS `.dmg` installer window into a compact `540×320` left-to-right drag-and-drop layout (**MiniCut.app → Applications**) with custom volume icon.
- Added polished progress, repair, uninstall confirmation, and error dialogs on Windows and Linux installers, plus Desktop shortcuts and cleaner uninstallation on Windows.
- Compact incremental updates from `v1.0.1` to `v1.0.2`.

## [1.0.1] - 2026-12-16

### Added
- **Recursive Folder Import:** Import entire media folders via the folder picker or drag-and-drop with clear batch import summaries.
- Compact incremental in-app updates from `v1.0.0` to `v1.0.1`.

### Improved
- Cleaner release filenames (`MiniCut-1.0.1-...`), improved Windows/macOS/Linux installers and app icons, and more reliable local project and library storage.

## [1.0.0] - 2026-12-16

### Added
- Initial public release of **MiniCut** for **Windows (`x64`)**, **macOS (Apple Silicon `arm64`)**, and **Linux (`x64`)**.
- Multi-track desktop video editor with real-time hardware-accelerated preview, keyframes and Bezier curves, vector shapes and freehand drawing, masks, effects, filters, transitions, color grading, audio controls and voice changers, and `MP4` / `MOV` / `WebM` / `MKV` / `GIF` export.
- Cryptographically verified in-app updates with resumable downloads, incremental updates, and automatic rollback protection.
