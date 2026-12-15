# MiniCut

Public update manifest and release catalogue for **MiniCut**.

## Update API Endpoint

- **Manifest JSON:**
  https://raw.githubusercontent.com/vantu03/minicut/main/manifest.json

## Schema Overview

### Top-Level Fields

| Field | Type | Description |
| --- | --- | --- |
| `schema_version` | `int` | Manifest schema version (`1`). |
| `app_id` | `string` | Application identifier (`com.example.minicut`). |
| `app_name` | `string` | Display name (`MiniCut`). |
| `updated_at` | `string` (ISO-8601) | Last manifest update timestamp. |
| `channels` | `object` | Per-channel pointers (`stable`, `beta`) with `latest_version` and `min_supported_version`. |
| `releases` | `array` | Ordered list of releases (newest first). |

### Release Entry Fields

| Field | Type | Description |
| --- | --- | --- |
| `version` | `string` (SemVer) | Release version (e.g. `1.0.0`, `1.1.0-beta.1`). |
| `build_number` | `int` | Strictly monotonic integer build number. |
| `channel` | `string` | `"stable"` or `"beta"`. |
| `status` | `string` | `"active"` (offered to clients) or `"inactive"` (hidden/yanked from update checks while keeping history). |
| `update_mode` | `string` | `"optional"` (update available, user can defer) or `"required"` (mandatory update, blocks all app interaction until updated). |
| `published_at` | `string` (ISO-8601) | Release publish timestamp. |
| `notes` | `object \| string` | Localized release notes map (`en`, `vi`, …) or plain text. |
| `notes_url` | `string` | Link to full release notes / changelog. |
| `platforms` | `object` | Per-target package entries (`windows-x64`, `windows-arm64`, `macos-arm64`, `macos-x64`, `linux-x64`, `linux-arm64`, plus optional `android` / `ios` / `web`). |

### Platform Package Fields

| Field | Type | Description |
| --- | --- | --- |
| `format` | `string` | Package format (e.g. `distpkg`, `setup`, `dmg`, `appimage`, `apk`). |
| `download_url` | `string` | Direct URL (or path relative to `manifest.json`) to the full update package. |
| `installer_url` | `string` | Optional standalone installer or store URL for manual downloads (`in_app_install: false`). |
| `sha256` | `string` | Lowercase 64-character SHA-256 hex digest of `download_url`. |
| `size` | `int` | File size in bytes. |
| `signature` | `string` | Base64 Ed25519 signature (compatible with custom `distributor` verification). |
| `key_id` | `string` | Signing key identifier (hex SHA-256 of public key). |
| `in_app_install` | `bool` | `true` for desktop in-app updater support; `false` for check-only/manual download targets. |
| `min_os_version` | `string` | Minimum OS version supported by this build. |
| `deltas` | `array` | Optional incremental patch list (`from_version`, `download_url`, `sha256`, `size`, `signature`). |

## Client Evaluation Rules

1. Filter `releases` where `channel` matches the app track, `status == "active"`, `version > current_version`, and `platforms[target]` has a non-empty `download_url` or `installer_url`.
2. Select the highest eligible release as the target update. If none exists, the app is **up to date**.
3. Determine enforcement state:
   - **`required` (blocking — no app interaction allowed)** if:
     - `current_version < channels[channel].min_supported_version`, **OR**
     - target release (or platform override) has `update_mode == "required"`, **OR**
     - any intermediate active release in `(current_version, target_version]` has `update_mode == "required"`.
   - **`optional` (deferrable)** otherwise — show update prompt with "Update" and "Later" actions.

## Changelog

Release history is tracked in [CHANGELOG.md](CHANGELOG.md).
