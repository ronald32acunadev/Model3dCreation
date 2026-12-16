# Library, Exports & Walk Animation

Source: `engine/src/model3d_engine/api/library.py`

Library entries are persisted on disk under `$MODEL3D_HOME/library/<entry_id>/` and shared with the desktop app.

> **Per-entry tool lock**: At most one CPU tool (`export`, `body`, or `walk`) can run on a given `entry_id` at a time. Concurrent tool calls on the same `entry_id` return `409 Conflict` with `error.code = "entry_busy"`.

---

## `GET /v1/library`

Lists all readable library entries, sorted newest first, including the filenames stored inside each entry folder.

- **Success**: `200 OK` → `list[EntryView]` (see [`EntryView`](contracts.md#entryview-extends-entry))
- **Side effects**: None.

### Example

```bash
curl -s http://127.0.0.1:8765/v1/library
```

---

## `POST /v1/library`

Copies a finished image-based generation job's input image, `model.glb`, optional `model_original.glb`, seed, options, and stats into a new persistent library entry.

- **Content-Type**: `application/json`
- **Body** (`SaveRequest`, `extra="forbid"`):
  ```json
  {
    "job_id": "01JABCDEF1234567890ABCDEFG",
    "name": "Cyberpunk Knight"
  }
  ```
  - `job_id` (required): ULID of a succeeded image-to-3D job.
  - `name` (optional): Display name; if omitted or blank after trimming, defaults to `job_id`.
- **Success**: `201 Created` → [`EntryView`](contracts.md#entryview-extends-entry)
- **Errors**:
  | Status | `error.code` | Cause |
  |---|---|---|
  | `404` | `job_not_found` | Unknown `job_id` |
  | `409` | `job_not_finished` | Job is not `succeeded` or `model.glb` is missing |
  | `409` | `job_has_no_image` | Job has no `input.*` file (e.g., rig-only or speech job) |
  | `422` | *(FastAPI detail)* | Invalid body or unexpected extra field |

### Example

```bash
curl -s -X POST http://127.0.0.1:8765/v1/library \
  -H "Content-Type: application/json" \
  -d '{"job_id":"01JABCDEF1234567890ABCDEFG","name":"Cyberpunk Knight"}'
```

---

## `GET /v1/library/{entry_id}`

Returns a single library entry and its file list.

- **Path parameters**: `entry_id` (`^[0-9A-Za-z][0-9A-Za-z-]*$`)
- **Success**: `200 OK` → [`EntryView`](contracts.md#entryview-extends-entry)
- **Errors**: `404` `entry_not_found`

---

## `GET /v1/library/{entry_id}/files/{name}`

Downloads a top-level file from a library entry folder (any filename listed in `entry.files`, such as `model.glb`, `model_original.glb`, or `input.png`). `entry.json` is never exposed here.

- **Path parameters**: `entry_id`, `name`
- **Success**: `200 OK` → file stream
- **Errors**:
  | Status | `error.code` | Cause |
  |---|---|---|
  | `404` | `entry_not_found` | Unknown `entry_id` |
  | `404` | `file_not_found` | `name` is not in the entry's direct files |

### Example

```bash
curl -s -o model.glb http://127.0.0.1:8765/v1/library/20261215T120000-a1b2c3/files/model.glb
```

---

## `POST /v1/library/{entry_id}/exports`

Starts an asynchronous Blender/CPU conversion of the entry's `model.glb` into another 3D format. Any prior export for the same `(entry_id, format)` is replaced.

- **Content-Type**: `application/json`
- **Body** (`ExportRequest`, `extra="forbid"`):
  ```json
  {
    "format": "fbx"
  }
  ```
  - `format` (required): one of `"fbx"`, `"obj"`, `"stl"`, `"usdz"`.
- **Success**: `202 Accepted` → `{"format": "fbx", "state": "running"}`
- **Errors**:
  | Status | `error.code` | Cause |
  |---|---|---|
  | `404` | `entry_not_found` | Unknown `entry_id` |
  | `409` | `model_not_ready` | Entry `outcome != "succeeded"` or `model.glb` missing |
  | `409` | `entry_busy` | Another tool is currently running for this `entry_id` |
  | `422` | `invalid_format` | `format` is not one of `fbx`, `obj`, `stl`, `usdz` |

---

## `GET /v1/library/{entry_id}/exports/{fmt}`

Downloads a completed export for `(entry_id, fmt)` or reports that it is not ready yet.

- **Path parameters**: `entry_id`, `fmt` (`fbx` | `obj` | `stl` | `usdz`)
- **Success**: `200 OK`
  - If conversion produced a single file (e.g. `model.stl`, `model.usdz`, `model.fbx`): returns that file directly.
  - If conversion produced multiple files (e.g. `.obj` + `.mtl` + textures): returns `application/zip` with `Content-Disposition: attachment; filename="<entry_id>-<fmt>.zip"`.
- **Errors**:
  | Status | `error.code` | Cause |
  |---|---|---|
  | `404` | `entry_not_found` | Unknown `entry_id` |
  | `409` | `export_not_ready` | Export is still running (`Export <fmt> is running`), failed (`Export <fmt> failed: ...`), or was never started |
  | `422` | `invalid_format` | `fmt` is not one of `fbx`, `obj`, `stl`, `usdz` |

> **Polling pattern**: Call `POST /v1/library/{entry_id}/exports`, then poll `GET /v1/library/{entry_id}/exports/{fmt}`. Retry while `409` message says `is running`; stop and inspect the error message if it says `failed: ...`. Exports persisted on disk from previous runs remain downloadable across restarts.

---

## `GET /v1/library/{entry_id}/body`

Synchronously inspects a rigged model's armature (using bone geometry and hierarchy, independent of bone names) and returns the detected body type and limb chains.

- **Path parameters**: `entry_id`
- **Success**: `200 OK` → [`BodyDetection`](contracts.md#library-request--response-payloads)
  ```json
  {
    "body": "biped",
    "legs": [["bone_1", "bone_2"], ["bone_3", "bone_4"]],
    "arms": [["bone_5", "bone_6"], ["bone_7", "bone_8"]],
    "up": 2
  }
  ```
- **Errors**:
  | Status | `error.code` | Cause |
  |---|---|---|
  | `404` | `entry_not_found` | Unknown `entry_id` |
  | `409` | `no_skeleton` | Entry does not have `options.rig == true` |
  | `409` | `model_not_ready` | Entry is not `succeeded` or `model.glb` missing |
  | `409` | `entry_busy` | Another tool is currently running on `entry_id` |
  | `500` | `detect_failed` | Blender/script execution failed |

---

## `POST /v1/library/{entry_id}/walk`

Starts generating a procedural walk animation on a rigged library entry. Creates a **new derived library entry** named `"<source.name> (walk)"` with `source_entry_id = entry_id`, leaving the source entry untouched.

- **Content-Type**: `application/json`
- **Body** (`WalkRequest`, `extra="forbid"`):
  ```json
  {
    "body": "biped"
  }
  ```
  - `body` (required): `"biped"` or `"quadruped"`.
- **Success**: `202 Accepted` → [`EntryView`](contracts.md#entryview-extends-entry) of the newly created derived entry (initially `outcome: "running"`).
- **Completion tracking**: Poll `GET /v1/library/{derived_entry_id}` until `outcome` becomes `"succeeded"` (then download `GET /v1/library/{derived_entry_id}/files/model.glb`) or `"failed"` (inspect `error.code == "walk_failed"` and `error.message`).
- **Errors**:
  | Status | `error.code` | Cause |
  |---|---|---|
  | `404` | `entry_not_found` | Unknown `entry_id` |
  | `409` | `no_skeleton` | Source entry has no skeleton (`options.rig == false`) |
  | `409` | `model_not_ready` | Source entry has no finished model |
  | `409` | `entry_busy` | Another tool is currently running on `entry_id` |
  | `422` | `invalid_body` | `body` is not `biped` or `quadruped` |
