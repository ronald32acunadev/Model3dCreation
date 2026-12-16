# Model3dCreation Engine API

Reference documentation for integrating external applications with the `model3d_engine` FastAPI service (3D generation, rigging, library management, format conversion, walk animation, characters, voices, and text-to-speech).

## Documentation Map

| File | What it covers |
|---|---|
| [README.md](README.md) | Quick start, networking, auth, environment variables, error matrix, full endpoint index, integration flows |
| [contracts.md](contracts.md) | Every Pydantic request/response model, enum, WebSocket event union, `.m3dchar` manifest, ID formats, and limits |
| [endpoints-jobs-health.md](endpoints-jobs-health.md) | `GET /v1/health`, `/v1/jobs`, `/v1/rig-jobs`, and `WS /v1/jobs/{job_id}/events` |
| [endpoints-library.md](endpoints-library.md) | `/v1/library`, file downloads, mesh exports (`fbx`/`obj`/`stl`/`usdz`), body detection, and walk animation |
| [endpoints-characters-voices.md](endpoints-characters-voices.md) | `/v1/characters`, `.m3dchar` import/export, `/v1/voices`, `/v1/speech-jobs`, and `/v1/voice-previews` |

---

## Quick Start

1. **Start the engine** (loopback only by default on `http://127.0.0.1:8765`):

   ```bash
   # Localhost only
   (cd engine && uv run python -m model3d_engine)

   # Localhost + LAN access (API key is mandatory when MODEL3D_LAN_HOST is set)
   MODEL3D_LAN_HOST=192.168.90.10 \
   MODEL3D_API_KEYS=my-secret-key \
   MODEL3D_PORT=8765 \
   (cd engine && uv run python -m model3d_engine)
   ```

2. **Discover port/hosts (optional)**: after binding, the engine writes `$MODEL3D_HOME/engine.json`:

   ```json
   {
     "port": 8765,
     "hosts": ["127.0.0.1", "192.168.90.10"]
   }
   ```

3. **Check readiness and enabled features**:

   ```bash
   curl -s http://127.0.0.1:8765/v1/health
   ```

   Wait until `"ready": true` and `"error": null` before submitting GPU jobs. Check feature flags (`mode.texture`, `rig`, `detailed_face`, `sharper_texture`, `voice`) before requesting optional stages.

4. **Submit an image-to-3D job and download the GLB**:

   ```bash
   # 1) Submit job -> 202 Accepted (returns job_id)
   curl -s -X POST http://127.0.0.1:8765/v1/jobs \
     -F "image=@character.png" \
     -F 'options={"texture":true,"quality":"final","rig":false}'

   # 2) Poll GET /v1/jobs/<job_id> (or connect WS /v1/jobs/<job_id>/events) until state == "succeeded"
   curl -s http://127.0.0.1:8765/v1/jobs/<job_id>

   # 3) Download GLB result
   curl -s -o model.glb http://127.0.0.1:8765/v1/jobs/<job_id>/result
   ```

---

## Networking, Auth, and Security (`LoopbackGuard`)

Every HTTP and WebSocket request passes through `LoopbackGuard` (`engine/src/model3d_engine/api/app.py`):

| Check | Rule | Rejection |
|---|---|---|
| `Host` header (DNS rebinding guard) | Must be a loopback host (`localhost`, `127.0.0.1`, `::1`, or any loopback IP) or match `MODEL3D_LAN_HOST`. | HTTP `403` `forbidden_origin` / WS close `4403` |
| LAN authentication | Connections arriving on a non-loopback address MUST send `Authorization: Bearer <key>` matching one entry in `MODEL3D_API_KEYS` (constant-time compare). Loopback connections do not require a key. | HTTP `401` `unauthorized` / WS close `4401` |
| Browser `Origin` (CSRF guard) | Applies to `POST` and `DELETE` requests that include an `Origin` header. The normalized origin must be in `MODEL3D_ALLOWED_ORIGINS`. Non-browser clients omitting `Origin` are unaffected. | HTTP `403` `forbidden_origin` |

> Note: API keys travel only in the `Authorization: Bearer <key>` header (including WebSocket handshakes) and are never accepted as query parameters. The engine is intended for loopback and LAN use; it does not provide HTTPS, user accounts, or rate limiting.

---

## Environment Configuration

| Variable | Default | Purpose |
|---|---|---|
| `MODEL3D_HOST` | `127.0.0.1` | Loopback bind address (must be loopback; engine exits with code 2 otherwise) |
| `MODEL3D_PORT` | `8765` | Port number (`0..65535`) or `auto` (binds a free port and records it in `$MODEL3D_HOME/engine.json`) |
| `MODEL3D_LAN_HOST` | unset | Optional machine LAN IP (e.g. `192.168.90.10`). Refuses loopback/wildcard (`0.0.0.0`). Requires `MODEL3D_API_KEYS`. |
| `MODEL3D_API_KEYS` | empty | Comma-separated Bearer tokens required for LAN clients |
| `MODEL3D_ALLOWED_ORIGINS` | empty | Comma-separated browser origins allowed to send `POST`/`DELETE` with an `Origin` header |
| `MODEL3D_HOME` | `<repo>/data` | Root directory for `jobs/`, `library/`, `voices/`, `hf/`, and `engine.json` |
| `MODEL3D_GENERATOR` | `hunyuan` | `hunyuan` (shape + paint) or `trellis2` (required for `detailed_face` and `sharper_texture`) |
| `MODEL3D_MODE` | auto | Hunyuan-only run mode override: `dual_gpu`, `single_gpu_resident`, `single_gpu_swap`, `shape_only` |
| `MODEL3D_SHAPE_BUS` / `MODEL3D_PAINT_BUS` | auto | Hunyuan-only PCI bus IDs (set both or neither) |
| `MODEL3D_STAGE_TIMEOUT_S` | `900` | Max seconds per GPU stage before its worker is terminated |

---

## Endpoint Index

### Health & Jobs ([details](endpoints-jobs-health.md))

| Method | Path | Success | Summary |
|---|---|---|---|
| `GET` | `/v1/health` | `200` | Engine readiness, GPU topology, run mode, feature availability |
| `POST` | `/v1/jobs` | `202` | Submit image-to-3D generation job (`multipart/form-data`) |
| `POST` | `/v1/rig-jobs` | `202` | Submit rig-only job for an existing `.glb` (`multipart/form-data`) |
| `GET` | `/v1/jobs/{job_id}` | `200` | Get job state, stage, progress, queue position, links |
| `GET` | `/v1/jobs/{job_id}/result` | `200` | Download finished job output (`model/gltf-binary` or `audio/wav`); optional `?variant=original` |
| `DELETE` | `/v1/jobs/{job_id}` | `202` | Cancel a queued or running job |
| `WS` | `/v1/jobs/{job_id}/events` | `101` | Stream live JSON job events (`snapshot`, `progress`, `completed`, `failed`, `cancelled`) |

### Library, Exports & Walk Animation ([details](endpoints-library.md))

| Method | Path | Success | Summary |
|---|---|---|---|
| `GET` | `/v1/library` | `200` | List all library entries (newest first) with file names |
| `POST` | `/v1/library` | `201` | Save a finished image-based generation job into the library |
| `GET` | `/v1/library/{entry_id}` | `200` | Get one library entry and its files |
| `GET` | `/v1/library/{entry_id}/files/{name}` | `200` | Download a file from a library entry folder (e.g. `model.glb`, `input.png`) |
| `POST` | `/v1/library/{entry_id}/exports` | `202` | Start async conversion to `fbx`, `obj`, `stl`, or `usdz` |
| `GET` | `/v1/library/{entry_id}/exports/{fmt}` | `200` | Download completed export (single file or `.zip`) |
| `GET` | `/v1/library/{entry_id}/body` | `200` | Detect skeleton body type (`biped`, `quadruped`, `unknown`) and limb chains |
| `POST` | `/v1/library/{entry_id}/walk` | `202` | Create a derived `"<name> (walk)"` entry with procedural walk cycle |

### Characters ([details](endpoints-characters-voices.md#characters))

| Method | Path | Success | Summary |
|---|---|---|---|
| `GET` | `/v1/characters` | `200` | List characters (root library entries grouped with derived versions) |
| `POST` | `/v1/characters/import` | `201` | Import a `.m3dchar` character package zip (`multipart/form-data`) |
| `GET` | `/v1/characters/{character_id}` | `200` | Get one character |
| `PATCH` | `/v1/characters/{character_id}` | `200` | Rename a character |
| `GET` | `/v1/characters/{character_id}/package` | `200` | Export character (versions, voice, phrases) as `.m3dchar` zip |
| `PUT` | `/v1/characters/{character_id}/voice` | `200` | Link a saved voice to a character |
| `DELETE` | `/v1/characters/{character_id}/voice` | `204` | Unlink voice from a character |
| `POST` | `/v1/characters/{character_id}/speech` | `202` | Queue speech job using character's voice; auto-saves as phrase on success |
| `GET` | `/v1/characters/{character_id}/phrases` | `200` | List saved phrases for a character (newest first) |
| `GET` | `/v1/characters/{character_id}/phrases/{phrase_id}/audio` | `200` | Download WAV audio for a saved phrase |
| `DELETE` | `/v1/characters/{character_id}/phrases/{phrase_id}` | `204` | Delete a saved phrase and its WAV file |

### Voices, Speech & Voice Previews ([details](endpoints-characters-voices.md#voices))

| Method | Path | Success | Summary |
|---|---|---|---|
| `GET` | `/v1/voices` | `200` | List saved voices (newest first) |
| `POST` | `/v1/voices` | `201` | Create designed voice (`application/json`) or recorded voice (`multipart/form-data`) |
| `GET` | `/v1/voices/{voice_id}` | `200` | Get one saved voice |
| `GET` | `/v1/voices/{voice_id}/sample` | `200` | Download voice reference `sample.wav` |
| `PATCH` | `/v1/voices/{voice_id}` | `200` | Rename a saved voice |
| `DELETE` | `/v1/voices/{voice_id}` | `204` | Delete a saved voice and unlink it from all characters |
| `POST` | `/v1/speech-jobs` | `202` | Submit standalone TTS job with a saved voice |
| `GET` | `/v1/speech-jobs/{job_id}/result` | `200` | Download finished speech/preview `speech.wav` |
| `POST` | `/v1/voice-previews` | `202` | Queue voice-design preview job from text description |

---

## Error Envelope & Common Codes

All application errors (including `LoopbackGuard` rejections) return `ErrorBody`:

```json
{
  "error": {
    "code": "job_not_found",
    "message": "No job 01J..."
  }
}
```

> Note: FastAPI/Pydantic schema validation failures on typed JSON request bodies (e.g., missing required field, wrong JSON type, or unexpected extra field on models with `extra="forbid"`) return FastAPI's standard `422 Unprocessable Entity` with `{"detail": [...]}`.

| HTTP Status | Retryable? | Typical `error.code` values |
|---|---|---|
| `400` | No (fix input/config) | `invalid_image`, `invalid_model`, `invalid_options`, `invalid_request`, `invalid_name`, `invalid_text`, `invalid_description`, `invalid_language`, `invalid_audio`, `invalid_package`, `texture_unavailable`, `rig_unavailable`, `detailed_face_unavailable`, `sharper_texture_unavailable`, `voice_unavailable` |
| `401` | No (add/fix Bearer key) | `unauthorized` |
| `403` | No (fix Host/Origin) | `forbidden_origin` |
| `404` | No | `job_not_found`, `result_not_found`, `entry_not_found`, `file_not_found`, `character_not_found`, `phrase_not_found`, `voice_not_found`, `preview_not_found` |
| `409` | Yes for `*_not_ready` / `*_not_finished` / `entry_busy`; No for structural conflicts | `job_not_finished`, `job_finished`, `job_has_no_image`, `model_not_ready`, `entry_busy`, `export_not_ready`, `no_skeleton`, `voice_not_assigned`, `preview_not_finished` |
| `413` | No (shrink upload) | `image_too_large`, `model_too_large`, `audio_too_large`, `package_too_large` |
| `415` | No (fix Content-Type) | `unsupported_media_type` |
| `422` | No (fix format/body/schema) | `invalid_format`, `invalid_body`, or FastAPI `{"detail": [...]}` |
| `500` | Maybe | `detect_failed`, `transcription_failed` (or worker error code) |
| `503` | Yes (wait & retry) | `engine_not_ready` |
| `504` | Yes | `transcription_timeout` |

---

## Common Integration Flows

### Flow A: Image → Rigged 3D Model → Library → FBX Export & Walk Cycle

1. `GET /v1/health` → confirm `ready: true` and `rig: true`.
2. `POST /v1/jobs` with `image` + `options={"texture": true, "quality": "final", "rig": true}` → save `job_id`.
3. Subscribe to `WS /v1/jobs/{job_id}/events` (or poll `GET /v1/jobs/{job_id}`) until `state == "succeeded"`.
4. `POST /v1/library` with `{"job_id": "<job_id>", "name": "Hero"}` → save `entry_id` (this is also the `character_id`).
5. `POST /v1/library/{entry_id}/exports` with `{"format": "fbx"}` → poll `GET /v1/library/{entry_id}/exports/fbx` until `200 OK` (returns file or `.zip`; `409` while running).
6. `GET /v1/library/{entry_id}/body` → read `body` (`biped` or `quadruped`).
7. `POST /v1/library/{entry_id}/walk` with `{"body": "biped"}` → receives new derived `entry_id`; poll `GET /v1/library/{derived_entry_id}` until `outcome == "succeeded"`, then download `GET /v1/library/{derived_entry_id}/files/model.glb`.

### Flow B: Design a Voice → Link to Character → Speak & Replay Phrases

1. `POST /v1/voice-previews` with `description`, `language`, `sample_text` → save `preview_id` (`job_id`).
2. Wait for `GET /v1/jobs/{preview_id}` to reach `state == "succeeded"`; optionally audition via `GET /v1/speech-jobs/{preview_id}/result`.
3. `POST /v1/voices` (`application/json`) with `{"name": "Hero Voice", "kind": "designed", "preview_id": "<preview_id>"}` → save `voice_id`.
4. `PUT /v1/characters/{character_id}/voice` with `{"voice_id": "<voice_id>"}`.
5. `POST /v1/characters/{character_id}/speech` with `{"text": "Ready for adventure!", "language": "en"}` → save speech `job_id`.
6. Wait until `state == "succeeded"`. The engine automatically saves the phrase under the character (`phrase_id == job_id`): download via `GET /v1/characters/{character_id}/phrases/{phrase_id}/audio` or `GET /v1/speech-jobs/{job_id}/result`.
