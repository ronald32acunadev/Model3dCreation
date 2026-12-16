# Data Contracts & Wire Schemas

Authoritative contract reference derived from `contracts/src/model3d_contracts/` and `engine/src/model3d_engine/`.

All JSON request models marked **`extra="forbid"`** reject unknown fields with `422 Unprocessable Entity` (or `400` when parsed manually in `options` / `POST /v1/voices`).

---

## Global Conventions

| Topic | Specification |
|---|---|
| `UtcDatetime` (Job & Event timestamps) | ISO 8601 UTC string with `Z` suffix: `YYYY-MM-DDTHH:MM:SSZ` (e.g. `2026-10-20T19:05:00Z`) |
| `datetime` (Library, Character, Phrase, Voice) | Pydantic ISO 8601 UTC timestamp (e.g. `2026-10-20T19:05:00.123456Z`) |
| `job_id` format | 26-character Crockford base32 ULID (`0-9A-HJKMNP-TV-Z`), sortable by creation time |
| `entry_id` / `character_id` / `voice_id` format | Generated as `YYYYMMDDTHHMMSS-<6 hex chars>`; validated by `^[0-9A-Za-z][0-9A-Za-z-]*$` |
| `phrase_id` format | Matches the originating speech `job_id`; validated by `^[0-9A-Za-z][0-9A-Za-z_-]{0,63}$` |
| File upload limits | Image: `20 MiB` (`20971520` B), Model GLB: `200 MiB` (`209715200` B), Voice audio: `20 MiB` (`20971520` B), Character package: `2 GiB` (`2147483648` B) |
| Text length limits | Speech `text`: `1..2000` chars; Voice preview `description`: `1..1000` chars; Voice preview `sample_text`: `1..500` chars |
| Supported languages (`Language`) | `"es"` \| `"en"` |
| Supported export formats | `"fbx"` \| `"obj"` \| `"stl"` \| `"usdz"` |
| Supported walk body types | `"biped"` \| `"quadruped"` |
| Supported recorded audio extensions | `.wav`, `.mp3`, `.ogg`, `.flac` |

---

## Error Models

### `JobError` & `ErrorBody`

```json
{
  "error": {
    "code": "string",
    "message": "string"
  }
}
```

| Model | Field | Type | Required | Description |
|---|---|---|---|---|
| `ErrorBody` | `error` | `JobError` | Yes | Wrapper returned on all `ApiError` and `LoopbackGuard` HTTP responses |
| `JobError` | `code` | `string` | Yes | Stable machine-readable error code |
| `JobError` | `message` | `string` | Yes | Human-readable explanation |

---

## Health Contracts

Source: `contracts/src/model3d_contracts/health.py`

### `Health`

| Field | Type | Default | Description |
|---|---|---|---|
| `ready` | `boolean` | — | `true` when the scheduler is ready to accept jobs |
| `mode` | `HealthMode` | — | Active GPU execution mode and rationale |
| `gpus` | `list[HealthGpu]` | — | All detected GPUs (even those unused by the engine) |
| `error` | `JobError \| null` | — | Startup error if the engine failed to initialize (e.g. unsupported GPU) |
| `rig` | `boolean` | `false` | Whether `rig: true` and `POST /v1/rig-jobs` are available |
| `rig_reason` | `string \| null` | `null` | Why rigging is unavailable (`null` when available) |
| `detailed_face` | `boolean` | `false` | Whether `detailed_face: true` is available |
| `detailed_face_reason` | `string \| null` | `null` | Why Detailed face is unavailable |
| `voice` | `boolean` | `false` | Whether speech/voice endpoints are available |
| `voice_reason` | `string \| null` | `null` | Why voice generation is unavailable |
| `sharper_texture` | `boolean` | `false` | Whether `sharper_texture: true` is available |
| `sharper_texture_reason` | `string \| null` | `null` | Why Sharper texture is unavailable |

### `HealthMode`

| Field | Type | Description |
|---|---|---|
| `name` | `"dual_gpu" \| "single_gpu_resident" \| "single_gpu_swap" \| "shape_only" \| "unsupported"` | Selected GPU strategy |
| `texture` | `boolean` | Whether texture/paint generation is enabled |
| `reason` | `string` | Human-readable explanation of mode selection |

### `HealthGpu`

| Field | Type | Description |
|---|---|---|
| `bus_id` | `string` | Normalized PCI bus ID (e.g. `0000:01:00.0`) |
| `stage` | `"shape" \| "paint" \| "shape+paint" \| null` | Stage assigned to this card, or `null` if unused |
| `ready` | `boolean` | Whether the worker assigned to this card is ready |
| `memory_used_mib` | `int \| null` | Live used VRAM in MiB from `nvidia-smi` (`null` if unreadable) |
| `memory_total_mib` | `int \| null` | Total VRAM in MiB (`null` if unreadable) |
| `memory_free_mib` | `int \| null` | Free VRAM measured at engine startup before workers loaded |

---

## Job Contracts

Source: `contracts/src/model3d_contracts/jobs.py`, `engine/src/model3d_engine/jobs/store.py`

### Enums & Literals

- **`JobKind`**: `"model" | "speech"`
- **`Quality`**: `"draft" | "final" | "high"`
- **`Stage`**: `"shape" | "paint" | "rig" | "texture" | "face" | "voice"`
- **`JobState`**:
  - Active: `"queued"`, `"shaping"`, `"painting"`, `"rigging"`, `"texturing"`, `"detailing"`, `"speaking"`
  - Terminal (`FINAL_STATES`): `"succeeded"`, `"failed"`, `"cancelled"`

### Job State Machine

| From State | Allowed Next States | Active `stage` |
|---|---|---|
| `queued` | `shaping`, `rigging`, `speaking`, `failed`, `cancelled` | `null` |
| `shaping` | `painting`, `rigging`, `succeeded`, `failed`, `cancelled` | `"shape"` |
| `painting` | `rigging`, `succeeded`, `failed`, `cancelled` | `"paint"` |
| `rigging` | `texturing`, `detailing`, `succeeded`, `failed`, `cancelled` | `"rig"` |
| `texturing` | `detailing`, `succeeded`, `failed`, `cancelled` | `"texture"` |
| `detailing` | `succeeded`, `failed`, `cancelled` | `"face"` |
| `speaking` | `succeeded`, `failed`, `cancelled` | `"voice"` |
| `succeeded` / `failed` / `cancelled` | *(none — terminal)* | `null` |

### `JobOptions` (`extra="forbid"`)

Sent as a JSON-encoded string in the `options` form field of `POST /v1/jobs`.

| Field | Type | Default | Constraints |
|---|---|---|---|
| `texture` | `boolean` | `true` | Must be `false` if engine runs in `shape_only` mode |
| `quality` | `Quality` | `"final"` | `"draft"`, `"final"`, or `"high"` |
| `seed` | `int \| null` | `null` | `0 <= seed < 2^32`; auto-generated if `null` |
| `remove_background` | `boolean` | `true` | Whether to strip input image background |
| `target_faces` | `int \| null` | `null` | When non-null, must be `>= 1000` |
| `rig` | `boolean` | `false` | Add UniRig skeleton after generation (requires `health.rig == true`) |
| `detailed_face` | `boolean` | `false` | Sculpt detailed head after rigging. **Requires `rig: true`** and `health.detailed_face == true` (TRELLIS.2) |
| `sharper_texture` | `boolean` | `false` | Retexture skeleton parts after rigging. **Requires `rig: true`** and `health.sharper_texture == true` (TRELLIS.2) |

### `Job` & `JobLinks`

```json
{
  "job_id": "01JABCDEF1234567890ABCDEFG",
  "kind": "model",
  "state": "queued",
  "stage": null,
  "progress": 0.0,
  "queue_position": 0,
  "seed": 123456789,
  "created_at": "2026-12-15T19:05:00Z",
  "finished_at": null,
  "error": null,
  "notice": null,
  "links": {
    "self": "/v1/jobs/01JABCDEF1234567890ABCDEFG",
    "events": "/v1/jobs/01JABCDEF1234567890ABCDEFG/events",
    "result": "/v1/jobs/01JABCDEF1234567890ABCDEFG/result"
  }
}
```

| Field | Type | Description |
|---|---|---|
| `job_id` | `string` | ULID of the job |
| `kind` | `"model" \| "speech"` | Job category (`model` for image/rig jobs, `speech` for TTS/preview/transcribe jobs) |
| `state` | `JobState` | Current execution state |
| `stage` | `Stage \| null` | Current stage while running; `null` when queued or finished |
| `progress` | `float` | Progress within current stage (`0.0` to `1.0`) |
| `queue_position` | `int \| null` | 0-based position in the shape queue when queued; `null` for rig/speech/running/finished jobs |
| `seed` | `int` | Concrete uint32 seed used for the job |
| `created_at` | `UtcDatetime` | UTC creation timestamp |
| `finished_at` | `UtcDatetime \| null` | UTC completion timestamp once in a terminal state |
| `error` | `JobError \| null` | Populated when `state == "failed"` |
| `notice` | `string \| null` | Non-fatal informational note (e.g. why an optional pass did not apply) |
| `links` | `JobLinks` | Relative URLs: `self` (`/v1/jobs/{id}`), `events` (`/v1/jobs/{id}/events`), `result` (`/v1/jobs/{id}/result` or `/v1/speech-jobs/{id}/result` for `kind == "speech"`) |

---

## WebSocket Event Contracts

Source: `contracts/src/model3d_contracts/events.py`

Discriminated union on `"type"`. Every event includes `job_id: string` and `ts: UtcDatetime`.

| Event Type | Extra Fields | Meaning |
|---|---|---|
| `snapshot` | `state: JobState`, `stage: Stage \| null`, `progress: float` | Always sent first immediately after WebSocket accept |
| `progress` | `stage: Stage`, `progress: float`, `message: string` | Incremental update during a stage (`0.0..1.0`) |
| `completed` | `result_url: string`, `stats: ResultStats \| null` | Terminal: job succeeded (`stats` is `null` for speech jobs) |
| `failed` | `error: JobError` | Terminal: job failed |
| `cancelled` | *(none)* | Terminal: job cancelled |

### `ResultStats`

```json
{
  "vertices": 48120,
  "faces": 96236,
  "textured": true,
  "duration_s": 74.2
}
```

---

## Library Contracts

Source: `contracts/src/model3d_contracts/library.py`, `engine/src/model3d_engine/api/library.py`

### `Outcome`

`"running" | "succeeded" | "failed" | "cancelled" | "interrupted"`

### `EntryView` (extends `Entry`)

| Field | Type | Default | Description |
|---|---|---|---|
| `entry_id` | `string` | — | Library folder ID |
| `name` | `string` | — | Display name |
| `created_at` | `datetime` | — | UTC creation timestamp |
| `options` | `JobOptions` | — | Generation options (`options.rig == true` indicates a rigged model) |
| `seed` | `int \| null` | `null` | Seed used to generate the model |
| `job_id` | `string \| null` | `null` | Source job ID (if saved from a job) |
| `outcome` | `Outcome` | — | Entry completion state |
| `error` | `JobError \| null` | `null` | Populated if a derived task (e.g. walk) failed |
| `stats` | `ResultStats \| null` | `null` | Mesh statistics when available |
| `input_file` | `string` | — | Filename of the reference input image (e.g. `input.png`) |
| `source_entry_id` | `string \| null` | `null` | Parent `entry_id` for derived entries (e.g. rigged or walk versions) |
| `files` | `list[str]` | — | Sorted filenames present directly in the entry folder (`entry.json` excluded), e.g. `["input.png", "model.glb", "model_original.glb"]` |

### Library Request & Response Payloads

- **`SaveRequest`** (`extra="forbid"`): `{ "job_id": string, "name"?: string | null }`
- **`ExportRequest`** (`extra="forbid"`): `{ "format": "fbx" | "obj" | "stl" | "usdz" }`
- **`ExportAccepted`**: `{ "format": string, "state": "running" }`
- **`WalkRequest`** (`extra="forbid"`): `{ "body": "biped" | "quadruped" }`
- **`BodyDetection`** (`GET /v1/library/{entry_id}/body`):
  ```json
  {
    "body": "biped",
    "legs": [["thigh.L", "shin.L", "foot.L"], ["thigh.R", "shin.R", "foot.R"]],
    "arms": [["upper_arm.L", "forearm.L"], ["upper_arm.R", "forearm.R"]],
    "up": 2
  }
  ```
  - `body`: `"biped"` (2 legs), `"quadruped"` (4 legs), or `"unknown"`
  - `legs` / `arms`: list of bone-name chains (root to tip)
  - `up`: axis index of tallest mesh extent (`0` = X, `1` = Y, `2` = Z)

---

## Character Contracts

Source: `contracts/src/model3d_contracts/characters.py`, `engine/src/model3d_engine/api/characters.py`

A **Character** groups a root library entry (`source_entry_id == null`) together with all entries derived from it, an optional linked voice, and saved spoken phrases. Its `character_id` equals the root `entry_id`.

### `Character`

| Field | Type | Description |
|---|---|---|
| `character_id` | `string` | Root library entry ID |
| `name` | `string` | Character display name (stored on root entry) |
| `created_at` | `datetime` | Creation timestamp of root entry |
| `input_file` | `string` | Root entry's input image filename |
| `versions` | `list[str]` | Ordered list of `entry_id`s: `[root_id, ...derived_ids_by_created_at]` |
| `voice_id` | `string \| null` | Currently linked saved voice ID, or `null` |
| `phrase_count` | `int` | Number of saved phrases stored for this character |

### `Phrase`

| Field | Type | Description |
|---|---|---|
| `phrase_id` | `string` | Speech job ULID |
| `text` | `string` | Spoken text |
| `language` | `"es" \| "en"` | Language used for synthesis |
| `created_at` | `datetime` | UTC timestamp when saved |

### Character Request Payloads (all `extra="forbid"`)

- **`RenameRequest`**: `{ "name": string }` (non-empty after trimming)
- **`VoiceLink`**: `{ "voice_id": string }`
- **`CharacterSpeechRequest`**: `{ "text": string, "language": "es" | "en" }`

---

## Voice & Speech Contracts

Source: `contracts/src/model3d_contracts/voices.py`, `engine/src/model3d_engine/api/speech.py`, `engine/src/model3d_engine/api/voices.py`

### `VoiceKind`

`"designed" | "recorded"`

### `Voice`

| Field | Type | Description |
|---|---|---|
| `voice_id` | `string` | Voice ID (`YYYYMMDDTHHMMSS-<hex>`) |
| `name` | `string` | Display name |
| `kind` | `VoiceKind` | `"designed"` (from voice preview) or `"recorded"` (from uploaded audio) |
| `language` | `"es" \| "en"` | Reference language |
| `created_at` | `datetime` | UTC creation timestamp |
| `transcript` | `string` | Text spoken in the reference WAV sample (used for voice cloning) |

### Voice & Speech Request Payloads (all `extra="forbid"`)

- **`SpeechRequest`** (`POST /v1/speech-jobs`): `{ "voice_id": string, "language": "es" | "en", "text": string }`
- **`PreviewRequest`** (`POST /v1/voice-previews`): `{ "description": string, "language": "es" | "en", "sample_text": string }`
- **`DesignedVoiceRequest`** (`POST /v1/voices` with `Content-Type: application/json`): `{ "name": string, "kind": "designed", "preview_id": string }`
- **`RenameRequest`** (`PATCH /v1/voices/{voice_id}`): `{ "name": string }`

---

## Character Package Format (`.m3dchar`)

Source: `engine/src/model3d_engine/packages.py`

Exported by `GET /v1/characters/{character_id}/package` and imported by `POST /v1/characters/import`. A `.m3dchar` file is a standard ZIP archive (`format: 1`, max `2 GiB`) with this layout:

```text
manifest.json
entries/<entry_id>/<file>       # e.g. input.png, model.glb, model_original.glb (no entry.json)
voice/sample.wav                # present only when manifest.voice != null
phrases/<phrase_id>.wav         # one per entry in manifest.phrases
```

### `Manifest` (`extra="forbid"`)

| Field | Type | Description |
|---|---|---|
| `format` | `int` | Must be `1` |
| `name` | `string` | Character name |
| `created_at` | `datetime` | Character creation timestamp |
| `entries` | `list[PackagedEntry]` | Non-empty; `entries[0]` must be the root (`source_entry_id: null`). Each `PackagedEntry` extends `Entry` with `files: list[str]` (must include `input_file`). |
| `voice` | `PackagedVoice \| null` | `{ name, kind, language, transcript, created_at }` or `null` |
| `phrases` | `list[Phrase]` | Saved phrases (each must have a matching `phrases/<phrase_id>.wav` in the zip) |

Import validates every ZIP path against path traversal (`/`, `\`, `:`, `.`, `..`), missing files, duplicate IDs, and cycles before writing anything to disk, and assigns fresh IDs on import.
