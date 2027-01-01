# AI Automation Guide (Built-In MCP)

MiniCut Desktop includes a built-in **Model Context Protocol (MCP)** Streamable HTTP server so AI coding and creative assistants (such as **Claude**, **Cursor**, **Antigravity**, **Codex**, or custom MCP clients) can inspect your open project, build timelines, apply effects/Chroma Key/masks/keyframes, inspect live preview frames, and export finished videos.

---

## 1. Enable & Connect

The MCP server is **disabled by default** and initially listens on your local machine (`127.0.0.1`).

1. Open MiniCut and go to **Settings → MCP**.
2. Toggle **Enable MCP server** on (MiniCut remembers your preference across restarts).
3. *(Optional)* Change the local port (`1024–65535`, default `47831`) or click **Rotate token** to generate a new secret access token.
4. Click **Copy MCP config** and paste it into your AI client's MCP configuration file:

```json
{
  "mcpServers": {
    "minicut": {
      "url": "http://127.0.0.1:47831/mcp",
      "headers": {
        "Authorization": "Bearer <your-token-from-settings>"
      }
    }
  }
}
```

---

## 2. Security & Privacy

- **Opt-in only:** Disabled until you explicitly turn it on in **Settings → MCP**.
- To connect from another device, enable LAN access in **Settings → MCP** and copy the LAN configuration. Use a trusted network. HTTP sends your token and project data without encryption. Turn off LAN access to return to local connections only.
- **Token-protected:** Every request requires your `Authorization: Bearer <token>` header, which you can rotate at any time with one click.
- **Strict origin validation:** Rejects unauthorized cross-origin browser requests.

---

## 3. Live Resources (4)

MCP clients can read live MiniCut state directly via resource URIs:

| Resource URI | Description |
| --- | --- |
| `minicut://status` | Current MiniCut version, mode, and open project IDs. |
| `minicut://projects` | List of all projects in your local MiniCut library. |
| `minicut://project/{projectId}/timeline` | Active tracks, clips, transitions, playhead position, aspect ratio, and selection for an open project. |
| `minicut://project/{projectId}/assets` | Media assets and folders associated with a project. |

---

## 4. Available MCP Tools (34)

### Projects & Windows
| Tool | Description |
| --- | --- |
| `project_list` | List local MiniCut projects (with optional search filter). |
| `project_create` | Create and open a new project in the desktop editor. |
| `project_open` | Open an existing project in the editor. |
| `project_close` | Close one or all video editors. Edits are saved by default. Before using `save=false` to discard video edits, close the Shape editor with `window_manage`. Closing it saves the drawing. |
| `project_save` | Save pending edits for an open project. |
| `project_manage` | Rename or delete a project. |
| `window_manage` | List or focus windows, open the Shape editor or its Animation Manager, close windows and dismiss dialogs. |

### Media Library & Asset Catalogue
| Tool | Description |
| --- | --- |
| `asset_list` | List Library, project or folder assets. Use `type="shape"` to find editable drawings. |
| `asset_import` | Import local video, audio, image, subtitle files, or folders into a project. |
| `asset_shape` | Create a Library shape, link an existing clip, read a drawing, or update a shared source. |
| `asset_manage` | Rename, delete, move or relink assets and scan for missing files. |
| `asset_folder` | List, create, rename, or delete library folders. |
| `catalogue_search` | Search available effects, transitions, filters, stickers, shapes, fonts, mattes, captions, motions, voice changers, and mask presets. |

### Timeline, Keyframes & Visual Styling
| Tool | Description |
| --- | --- |
| `timeline_state` | Inspect tracks, clips, transitions, duration, playhead, aspect ratio, selection, or full timeline state. |
| `timeline_set` | Replace a root timeline using its current revision and Format 4 document. Use `dryRun` to inspect changes first. |
| `timeline_shape_paths` | Read a shape’s path tree or edit paths on a project-local drawing. |
| `timeline_shape_animations` | Inspect and edit source animations or set and delete playback switch keyframes per clip. |
| `timeline_add_clip` | Add a media, text, shape, sticker, effect, or filter clip to the active timeline. |
| `timeline_edit_clip` | Edit clip timing, trim, transform, `pivotX`/`pivotY`, opacity, audio, text, word timings, shape geometry, or appearance. |
| `timeline_split_clip` | Split a clip at an exact timeline position. |
| `timeline_delete_clip` | Remove a clip from the timeline. |
| `timeline_manage` | Undo, redo, group/ungroup compound clips, enter/exit compound scope, configure tracks, set aspect ratio/color space, zoom, or execute atomic batch edits. |
| `timeline_keyframe` | Add or delete keyframes on clip properties or shape paths. |
| `timeline_transition` | Add or remove a transition between two adjacent clips. |
| `timeline_mask` | List, add, edit, toggle, or delete geometric and vector matte masks on a clip. |
| `timeline_color` | Inspect, adjust, or reset Basic, HSL, and Curves color grading on a clip. |
| `timeline_clip_effect` | Configure clip effects: `background` (`auto` or `chroma` with `color`, `intensity`, `shadow`, `edgeSmooth`, `spill`), `caption`, `motion`, `stroke`, or `voice_changer`. |

### Live Preview & Visual Inspection
| Tool | Description |
| --- | --- |
| `preview_diagnostics` | Check playback, frame delivery and preview state. |
| `preview_control` | Seek the playhead or play/pause live preview. |
| `preview_capture_frame` | Render a timeline frame and return it directly as an inline PNG image (or export multiple inspection frames). |
| `editor_screenshot` | Capture the live MiniCut editor window as an inline PNG image. |

### Export
| Tool | Description |
| --- | --- |
| `export_capabilities` | Query supported export formats, codecs, color spaces, and hardware encoders on the current computer. |
| `export_start` | Start exporting an open project to MP4, MOV, WebM, MKV, GIF, WebP, or audio. |
| `export_control` | Check export progress/status or cancel an active export job. |

---

### Working with Library shapes

Use `asset_list` with `type="shape"` to find reusable drawings. Pass the returned `id` as `assetId` to `timeline_add_clip` with the destination `projectId`. Each placement gets its own clip ID. Check `libraryAssetId` on the clip in `timeline_state` to identify its shared source.

- To create a new drawing, call `asset_shape` with `{"action":"create","name":"Badge","shapePreset":"rectangle"}`. You can include a `folderId` or supply a complete `shape` instead of a preset.
- To save an existing timeline drawing to the Library, call `asset_shape` with `action="from_clip"`, `projectId` and `clipId`. Repeating this action returns the same link.
- For a shared edit, call `asset_shape` with `action="get"` and `assetId`. Submit the complete edited `shape` with `action="update"`, the same `assetId` and the returned `sha256` as `expectedSha256`. If the drawing changed, read it again and merge your edits. Changes affect all projects using this asset.
- Use `timeline_delete_clip` for one placement. Using `asset_manage` with `action="delete"` removes the source. Find missing references with `action="scan_missing"` and `projectId`. Once the replacement is confirmed, use `action="relink"` with `projectId`, `assetId`, `allowDifferentContent=true` and either the complete `shape` or an absolute `path` to shape.json.

### Recover a missing drawing

Use `asset_manage` with `{"action":"scan_missing"}` for the Library. Include `projectId` to find deleted Library entries referenced by a project. Each project-scoped missing item includes `clipCount` and `tooShort`. A short media file still exists but cannot cover the clip range. Check the replacement before relinking.

For a missing Shape, call `asset_manage` with `action: "relink"`, the original `assetId`, and either an absolute `path` or a complete `shape` from a previous `asset_shape` get. Confirm the replacement before setting `allowDifferentContent: true`. A deleted entry also requires `projectId`. Check `scan_missing` again and read the restored drawing before making further edits.

If a client cancels a request, read the current state before retrying. Cancellation can stop pending work. Changes already published may persist.

### Live Shape editing over MCP

Use `window_manage` with `action: "list"` to find an open video editor or an existing Shape editor. A Shape window has `kind: "shape"`, a `windowId`, and an `ownerProjectId`. The user and the agent share its selection, preview, history, and unsaved drawing. Check the current selection before changing it.

#### Open a drawing

Call `window_manage` with the video project ID and exactly one of `clipId` or `assetId`. Use a ShapeClip in the active video timeline or a shape from `asset_list`. You can substitute the video window ID for the project ID.

```json
{"action":"open_shape","projectId":"VIDEO_PROJECT","clipId":"SHAPE_CLIP"}
```

Use the returned Shape `windowId` for subsequent calls. Omit `projectId` and `clipId`. Reopening the same target reuses the window. If another drawing is open for that video, check with the user before closing it. Closing saves changes.

#### Work in the draft

The following example uses one call per row. Replace the placeholders with IDs from the responses.

| Tool | Arguments |
| --- | --- |
| timeline_shape_paths | `{"windowId":"SHAPE","action":"list"}` |
| timeline_shape_paths | `{"windowId":"SHAPE","action":"select","pathIds":["PATH"]}` |
| timeline_shape_paths | `{"windowId":"SHAPE","action":"edit","pathIds":["PATH"],"name":"Arm"}` |
| window_manage | `{"windowId":"SHAPE","action":"open_animations"}` |
| timeline_shape_animations | `{"windowId":"SHAPE","action":"create","name":"Turn"}` |
| timeline_keyframe | `{"windowId":"SHAPE","action":"set","pathId":"PATH","property":"transform.rotation","at":{"value":0,"timescale":1},"value":0}` |
| timeline_keyframe | `{"windowId":"SHAPE","action":"set","pathId":"PATH","property":"transform.rotation","at":{"value":2,"timescale":1},"value":40}` |
| timeline_state | `{"windowId":"SHAPE"}` |
| preview_control | `{"windowId":"SHAPE","action":"seek","at":{"value":1,"timescale":1}}` |
| preview_capture_frame | `{"windowId":"SHAPE"}` |
| editor_screenshot | `{"windowId":"SHAPE"}` |

- `timeline_state` reports `selectedPathIds`, `activeAnimationId`, `previewAnimationIds`, `cursor`, `duration`, and history. Preview supports status, play, pause, and seek. Seeking stops at the last keyframe. Adding a later keyframe extends the active layer. A layer without keys has zero duration.
- `timeline_shape_paths` supports group, boolean, separate, reorder, delete, and import by `presetId`. To clear selection, call select without `pathIds`. Extract and cross-clip imports require the video editor.
- `timeline_shape_animations` supports list, create, select, rename, enable, set_timing, and delete. Creation selects a new, empty animation. It starts disabled unless explicitly enabled. Existing keyframes stay in their original layer. Check `activeAnimationId` before adding keys. To move existing keys in the editor, select the keys on the timeline, right-click, and choose an animation from the Animation submenu. Each animation in a full `shape.json` payload requires a boolean `enabled`. Select with an `animationId` to switch layers or omit it to return to the base pose. Keys default to the active layer. In Shape, enable updates the preview and saves `enabled` for new clips. Existing clips keep their own playback switches and keyframes. Video clip playback switches belong to the video timeline.
- `timeline_manage` supports undo, redo, and zoom in Shape. The owner video is disabled during editing. Keep video edits and batch operations outside the draft.

#### Close and verify

Close the optional Animation Manager independently with `window_manage` using `action: "close"` and its `animationWindowId` as `windowId`. Keep targeting the Shape window for editing.

To save, call `window_manage` with `{"action":"close","windowId":"SHAPE"}`. The editor uses the same save operation as the native close button. Discard is unavailable. On a save error, inspect the still-open draft before retrying. Never reuse a closed window ID.

For an edited local clip, read `libraryAssetId` from the video timeline after closing. Edits to a shared asset affect clips using that asset. `asset_shape` get reads the saved drawing. Direct asset updates and deletion are blocked while that asset is being edited.

### Keyframe playback on one video clip

With a video project and clip ID, `timeline_shape_animations` returns `scope: "clip"`, the current clip-local `at`, and each switch's sampled `enabled` and `switchKeyframes`. The drawing's `keyframeCount` describes animation content. Only `switchKeyframes` belong to the clip toggle. With a Shape window ID the same list returns `scope: "shape"`, the saved defaults in the draft and the duration of each layer through its last keyframe.

These calls use `timeline_shape_animations` on a video clip. The offsets are measured from the start of the clip, even when the source animation loops. Use an initial key at zero to hold a specific state before the first change.

```json
{"projectId":"VIDEO_PROJECT","clipId":"SHAPE_CLIP","action":"set_keyframe","animationId":"TURN","at":{"value":0,"timescale":1},"enabled":false}
{"projectId":"VIDEO_PROJECT","clipId":"SHAPE_CLIP","action":"set_keyframe","animationId":"TURN","at":{"value":2,"timescale":1},"enabled":true}
{"projectId":"VIDEO_PROJECT","clipId":"SHAPE_CLIP","action":"list"}
{"projectId":"VIDEO_PROJECT","clipId":"SHAPE_CLIP","action":"delete_keyframe","animationId":"TURN","at":{"value":2,"timescale":1}}
```

Writing twice at the same offset updates one key. The `enable` action follows the Inspector at the playhead when the switch already has keys. On an unkeyed clip it changes the constant value. Clip edits leave the Library drawing and other clips intact.

## 5. Example AI Prompts

Once connected, you can ask your AI assistant things like:

- *"Create a 16:9 project, import all videos and `subtitles.srt` from `~/Videos/trip`, arrange the clips in order with cross-dissolve transitions, add the subtitles, and preview frame 120."*
- *"Enable Chroma Key on the green-screen clip with `#00B140`, set Strength to 35 and Feather edge to 20, capture a preview frame so we can verify the edges, and export 1080p 60fps MP4."*
- *"Animate a vector callout arrow pointing at the center using Trim Path keyframes from 0% to 100% over 0.8 seconds."*
