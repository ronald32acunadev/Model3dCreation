# Health, Jobs & WebSocket Events

Source: `engine/src/model3d_engine/api/app.py`

All endpoints are served under `http://127.0.0.1:8765` by default (or `http://<MODEL3D_LAN_HOST>:<port>` with `Authorization: Bearer <key>`). See [contracts.md](contracts.md) for full schemas.

---

## `GET /v1/health`

Returns engine readiness, selected GPU run mode, detected GPUs with live VRAM readings, startup error (if any), and feature availability flags.

- **Success**: `200 OK` → [`Health`](contracts.md#health)
- **Side effects**: None (read-only; runs `nvidia-smi` in a threadpool).

### Example

```bash
curl -s http://127.0.0.1:8765/v1/health
```

```json
{
  "ready": true,
  "mode": {
    "name": "dual_gpu",
    "texture": true,
    "reason": "Two GPUs available: shape on 0000:01:00.0, paint on 0000:02:00.0"
  },
  "gpus": [
    {
      "bus_id": "0000:01:00.0",
      "stage": "shape",
      "ready": true,
      "memory_used_mib": 8420,
      "memory_total_mib": 24576,
      "memory_free_mib": 23800
    }
  ],
  "error": null,
  "rig": true,
  "rig_reason": null,
  "detailed_face": true,
  "detailed_face_reason": null,
  "voice": true,
  "voice_reason": null,
  "sharper_texture": false,
  "sharper_texture_reason": "TRELLIS.2's texturing weights are missing (...)"
}
```

---

## `POST /v1/jobs`

Queues an image-to-3D generation job.

- **Content-Type**: `multipart/form-data`
- **Form fields**:
  | Field | Type | Required | Description |
  |---|---|---|---|
  | `image` | file | Yes | Valid PNG or JPEG image (verified via Pillow). Max `20 MiB` (`20971520` bytes). |
  | `options` | text | No | JSON string matching [`JobOptions`](contracts.md#joboptions-extraforbid). Defaults to `"{}"`. |
- **Success**: `202 Accepted` → [`Job`](contracts.md#job--joblinks) (`kind: "model"`, `state: "queued"`)
- **Errors**:
  | Status | `error.code` | Cause |
  |---|---|---|
  | `400` | `invalid_image` | Missing file, unreadable image, or format other than PNG/JPEG |
  | `400` | `invalid_options` | Invalid JSON, unknown key, `target_faces < 1000`, or `detailed_face`/`sharper_texture` without `rig: true` |
  | `400` | `texture_unavailable` | `texture: true` requested while engine runs in `shape_only` mode |
  | `400` | `rig_unavailable` | `rig: true` requested when UniRig/GPU rigging is unavailable |
  | `400` | `detailed_face_unavailable` | `detailed_face: true` requested when TRELLIS.2 or head-pass tools are unavailable |
  | `400` | `sharper_texture_unavailable` | `sharper_texture: true` requested when TRELLIS.2 texturing weights/tools are unavailable |
  | `413` | `image_too_large` | Upload exceeds `20 MiB` |
  | `503` | `engine_not_ready` | Engine failed to start or is still loading models |

### Example

```bash
curl -s -X POST http://127.0.0.1:8765/v1/jobs \
  -F "image=@character.png" \
  -F 'options={"texture":true,"quality":"final","remove_background":true,"rig":true,"detailed_face":false,"sharper_texture":false}'
```

---

## `POST /v1/rig-jobs`

Queues a rig-only job that adds a UniRig skeleton to an existing binary glTF 2.0 (`.glb`) model.

- **Content-Type**: `multipart/form-data`
- **Form fields**:
  | Field | Type | Required | Description |
  |---|---|---|---|
  | `model` | file | Yes | Complete binary glTF 2.0 (`.glb`) file (magic header, length, and JSON chunk are validated). Max `200 MiB` (`209715200` bytes). |
- **Success**: `202 Accepted` → [`Job`](contracts.md#job--joblinks) (`kind: "model"`, `state: "queued"`, `queue_position: null`)
- **Errors**:
  | Status | `error.code` | Cause |
  |---|---|---|
  | `400` | `invalid_model` | Missing file or invalid binary glTF 2.0 structure |
  | `400` | `rig_unavailable` | Rigging is not available on this engine |
  | `413` | `model_too_large` | Upload exceeds `200 MiB` |
  | `503` | `engine_not_ready` | Engine failed to start or is still loading models |

### Example

```bash
curl -s -X POST http://127.0.0.1:8765/v1/rig-jobs \
  -F "model=@mesh.glb"
```

---

## `GET /v1/jobs/{job_id}`

Returns the current state of any job (generation, rig, speech, or voice preview).

- **Path parameters**: `job_id` (ULID)
- **Success**: `200 OK` → [`Job`](contracts.md#job--joblinks)
- **Errors**:
  | Status | `error.code` | Cause |
  |---|---|---|
  | `404` | `job_not_found` | No in-memory job record with `job_id` (note: job records are stored in memory per engine process) |

### Example

```bash
curl -s http://127.0.0.1:8765/v1/jobs/01JABCDEF1234567890ABCDEFG
```

---

## `GET /v1/jobs/{job_id}/result`

Downloads the output file of a succeeded job.

- **Path parameters**: `job_id` (ULID)
- **Query parameters**:
  | Name | Required | Values | Behavior |
  |---|---|---|---|
  | `variant` | No | `original` | For model jobs that ran a post-pass (e.g. `detailed_face` / `sharper_texture`), returns the pre-pass `model_original.glb` instead of `model.glb`. Ignored for speech jobs. |
- **Success**: `200 OK`
  - Model/rig job: `Content-Type: model/gltf-binary`, filename `model.glb` (or `model_original.glb` with `?variant=original`)
  - Speech job (`kind == "speech"`): `Content-Type: audio/wav`, filename `speech.wav`
- **Errors**:
  | Status | `error.code` | Cause |
  |---|---|---|
  | `404` | `job_not_found` | Unknown `job_id` |
  | `404` | `result_not_found` | `?variant=original` requested, but the job has no `model_original.glb` |
  | `409` | `job_not_finished` | Job is still active, failed, or cancelled (`state != "succeeded"`) |

### Example

```bash
# Final model
curl -s -o model.glb http://127.0.0.1:8765/v1/jobs/01JABCDEF1234567890ABCDEFG/result

# Original pre-pass model (when available)
curl -s -o model_original.glb "http://127.0.0.1:8765/v1/jobs/01JABCDEF1234567890ABCDEFG/result?variant=original"
```

---

## `DELETE /v1/jobs/{job_id}`

Requests cancellation of a queued or running job.

- **Path parameters**: `job_id` (ULID)
- **Success**: `202 Accepted` → [`Job`](contracts.md#job--joblinks) (if queued, transitions immediately to `cancelled`; if running, cancellation is signaled to the active stage)
- **Errors**:
  | Status | `error.code` | Cause |
  |---|---|---|
  | `404` | `job_not_found` | Unknown `job_id` |
  | `409` | `job_finished` | Job already reached a terminal state (`succeeded`, `failed`, or `cancelled`) |

### Example

```bash
curl -s -X DELETE http://127.0.0.1:8765/v1/jobs/01JABCDEF1234567890ABCDEFG
```

---

## `WS /v1/jobs/{job_id}/events`

Streams JSON lifecycle events for a single job until it reaches a terminal state.

- **URL**: `ws://127.0.0.1:8765/v1/jobs/{job_id}/events`
- **Authentication**: On LAN, send `Authorization: Bearer <key>` during the WebSocket handshake.
- **Delivery guarantees**:
  1. Immediately after accepting, the server always sends a `snapshot` event with the current `state`, `stage`, and `progress`.
  2. If the job already finished before subscribing, the server immediately replays the cached final event (`completed`, `failed`, or `cancelled`) and closes with code `1000`.
  3. Otherwise, the server streams `progress` events as they occur, followed by the final event, and then closes cleanly with code `1000`.
- **Close codes**:
  | Code | Meaning |
  |---|---|
  | `1000` | Normal closure after delivering the final event |
  | `4401` | Unauthorized (missing or invalid LAN Bearer key, closed before accept) |
  | `4403` | Forbidden `Host` header (closed before accept) |
  | `4404` | Job not found |

### Example Event Stream

```json
{"type":"snapshot","job_id":"01J...","ts":"2026-12-15T19:05:00Z","state":"shaping","stage":"shape","progress":0.15}
{"type":"progress","job_id":"01J...","ts":"2026-12-15T19:05:12Z","stage":"shape","progress":0.6,"message":"Decoding mesh"}
{"type":"completed","job_id":"01J...","ts":"2026-12-15T19:06:14Z","result_url":"/v1/jobs/01J.../result","stats":{"vertices":48120,"faces":96236,"textured":true,"duration_s":74.2}}
```
