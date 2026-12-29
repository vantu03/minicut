# AI Automation Guide (Built-In MCP)

MiniCut Desktop includes a built-in **Model Context Protocol (MCP)** Streamable HTTP server so AI coding and creative assistants (such as **Claude**, **Cursor**, **Antigravity**, **Codex**, or custom MCP clients) can inspect your open project, build timelines, apply effects/Chroma Key/masks/keyframes, inspect live preview frames, and export finished videos.

---

## 1. Enable & Connect

The MCP server is **disabled by default** and listens strictly on your local machine (`127.0.0.1`).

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
- **Localhost only (`127.0.0.1`):** Never exposed to your local network or the internet.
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
| `project_close` | Close an open editor window (or all open editor windows), optionally saving or discarding unsaved edits. |
| `project_save` | Save pending edits for an open project. |
| `project_manage` | Rename or delete a project. |
| `window_manage` | List open desktop windows, focus a window, close an editor window, or dismiss open dialogs/modals. |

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
| `timeline_shape_animations` | List animations, switch clip playback or edit animation definitions on local drawings. |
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

## 5. Example AI Prompts

Once connected, you can ask your AI assistant things like:

- *"Create a 16:9 project, import all videos and `subtitles.srt` from `~/Videos/trip`, arrange the clips in order with cross-dissolve transitions, add the subtitles, and preview frame 120."*
- *"Enable Chroma Key on the green-screen clip with `#00B140`, set Strength to 35 and Feather edge to 20, capture a preview frame so we can verify the edges, and export 1080p 60fps MP4."*
- *"Animate a vector callout arrow pointing at the center using Trim Path keyframes from 0% to 100% over 0.8 seconds."*
