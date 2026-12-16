# Characters, Voices & Speech

Sources:
- `engine/src/model3d_engine/api/characters.py`
- `engine/src/model3d_engine/api/voices.py`
- `engine/src/model3d_engine/api/speech.py`

See [contracts.md](contracts.md) for full `Character`, `Phrase`, `Voice`, `Job`, and `.m3dchar` `Manifest` schemas.

---

## Characters

A character represents a root library entry (`character_id == root entry_id`) grouped with all its derived versions (rigged, walk, etc.), an optional linked voice, and saved spoken phrases.

### `GET /v1/characters`

Lists all characters, sorted newest first.

- **Success**: `200 OK` → `list[Character]`

---

### `POST /v1/characters/import`

Imports a `.m3dchar` character package ZIP into the library, restoring its versions, optional linked voice, and saved phrases with freshly generated IDs.

- **Content-Type**: `multipart/form-data`
- **Form fields**:
  | Field | Type | Required | Description |
  |---|---|---|---|
  | `package` | file | Yes | `.m3dchar` ZIP archive matching [`Manifest`](contracts.md#character-package-format-m3dchar). Max `2 GiB`. |
- **Success**: `201 Created` → [`Character`](contracts.md#character)
- **Errors**:
  | Status | `error.code` | Cause |
  |---|---|---|
  | `400` | `invalid_package` | Missing file, corrupt zip, invalid/unsupported manifest, missing referenced files, or unsafe paths |
  | `413` | `package_too_large` | File exceeds `2 GiB` |

```bash
curl -s -X POST http://127.0.0.1:8765/v1/characters/import \
  -F "package=@hero.m3dchar"
```

---

### `GET /v1/characters/{character_id}`

Returns a single character.

- **Success**: `200 OK` → [`Character`](contracts.md#character)
- **Errors**: `404` `character_not_found`

---

### `PATCH /v1/characters/{character_id}`

Renames a character (updates the root library entry's name).

- **Content-Type**: `application/json`
- **Body** (`RenameRequest`, `extra="forbid"`): `{"name": "Hero"}`
- **Success**: `200 OK` → [`Character`](contracts.md#character)
- **Errors**: `400` `invalid_name` (empty after trim), `404` `character_not_found`

---

### `GET /v1/characters/{character_id}/package`

Exports the character, all of its version entries, its linked voice (if still present), and its saved phrases as a `.m3dchar` ZIP archive.

- **Success**: `200 OK`, `Content-Type: application/zip`, `Content-Disposition: attachment; filename="<sanitized_name>.m3dchar"`
- **Errors**: `404` `character_not_found`

```bash
curl -s -o hero.m3dchar http://127.0.0.1:8765/v1/characters/20261215T120000-a1b2c3/package
```

---

### `PUT /v1/characters/{character_id}/voice`

Links an existing saved voice to the character.

- **Content-Type**: `application/json`
- **Body** (`VoiceLink`, `extra="forbid"`): `{"voice_id": "20261215T121000-d4e5f6"}`
- **Success**: `200 OK` → [`Character`](contracts.md#character)
- **Errors**: `404` `character_not_found`, `404` `voice_not_found`

---

### `DELETE /v1/characters/{character_id}/voice`

Unlinks any voice assigned to the character (idempotent).

- **Success**: `204 No Content`
- **Errors**: `404` `character_not_found`

---

### `POST /v1/characters/{character_id}/speech`

Queues a speech job using the character's currently linked voice. **Side effect**: when the speech job succeeds, the engine automatically saves the resulting WAV as a character phrase (`phrase_id == job_id`).

- **Content-Type**: `application/json`
- **Body** (`CharacterSpeechRequest`, `extra="forbid"`):
  ```json
  {
    "text": "Hello from my 3D character!",
    "language": "en"
  }
  ```
  - `text`: `1..2000` characters after trimming.
  - `language`: `"en"` or `"es"`.
- **Success**: `202 Accepted` → [`Job`](contracts.md#job--joblinks) (`kind: "speech"`)
- **Errors**:
  | Status | `error.code` | Cause |
  |---|---|---|
  | `400` | `invalid_text` | Empty or > 2000 chars |
  | `400` | `voice_unavailable` | Qwen3-TTS / GPU voice stage unavailable |
  | `404` | `character_not_found` | Unknown `character_id` |
  | `409` | `voice_not_assigned` | Character has no linked voice (or linked voice was deleted) |
  | `503` | `engine_not_ready` | Engine failed to start or is still loading |

---

### `GET /v1/characters/{character_id}/phrases`

Lists all saved phrases for a character, newest first.

- **Success**: `200 OK` → `list[Phrase]`
- **Errors**: `404` `character_not_found`

---

### `GET /v1/characters/{character_id}/phrases/{phrase_id}/audio`

Downloads the WAV audio file of a saved character phrase.

- **Success**: `200 OK`, `Content-Type: audio/wav`, filename `<phrase_id>.wav`
- **Errors**: `404` `character_not_found`, `404` `phrase_not_found`

---

### `DELETE /v1/characters/{character_id}/phrases/{phrase_id}`

Deletes a saved phrase's metadata and WAV file from the character.

- **Success**: `204 No Content`
- **Errors**: `404` `character_not_found`, `404` `phrase_not_found`

---

## Voices

Saved voices live under `$MODEL3D_HOME/voices/<voice_id>/` and can be created either from a voice-design preview (`designed`) or from an uploaded audio recording (`recorded`).

### `GET /v1/voices`

Lists all saved voices, sorted newest first.

- **Success**: `200 OK` → `list[Voice]`

---

### `POST /v1/voices`

Dual-mode endpoint dispatched by `Content-Type`:

#### Variant 1: Save a Designed Voice (`application/json`)

Persists a completed `POST /v1/voice-previews` job as a reusable saved voice.

- **Body** (`DesignedVoiceRequest`, `extra="forbid"`):
  ```json
  {
    "name": "Warm Narrator",
    "kind": "designed",
    "preview_id": "01JABCDEF1234567890ABCDEFG"
  }
  ```
- **Success**: `201 Created` → [`Voice`](contracts.md#voice)
- **Errors**:
  | Status | `error.code` | Cause |
  |---|---|---|
  | `400` | `invalid_request` | Invalid JSON or schema validation failure |
  | `400` | `invalid_name` | Empty name after trim |
  | `404` | `preview_not_found` | `preview_id` does not exist or is not a voice-design preview job |
  | `409` | `preview_not_finished` | Preview job has not reached `state == "succeeded"` |

#### Variant 2: Create a Recorded Voice (`multipart/form-data`)

Uploads a reference audio clip, **synchronously waits** for the voice stage to transcribe it (up to `600s`), and saves the voice with its transcript.

- **Form fields**:
  | Field | Type | Required | Description |
  |---|---|---|---|
  | `name` | text | Yes | Non-empty display name |
  | `language` | text | Yes | `"en"` or `"es"` |
  | `audio` | file | Yes | `.wav`, `.mp3`, `.ogg`, or `.flac` file. Max `20 MiB`. |
- **Success**: `201 Created` → [`Voice`](contracts.md#voice) (`kind: "recorded"`)
- **Errors**:
  | Status | `error.code` | Cause |
  |---|---|---|
  | `400` | `invalid_name` | Empty name |
  | `400` | `invalid_language` | Language not `es` or `en` |
  | `400` | `invalid_audio` | Missing file, unsupported extension, unreadable audio, or no speech detected |
  | `400` | `voice_unavailable` | Voice stage unavailable |
  | `413` | `audio_too_large` | Upload exceeds `20 MiB` |
  | `415` | `unsupported_media_type` | `Content-Type` is neither `application/json` nor `multipart/form-data` |
  | `500` | `transcription_failed` (or worker code) | Transcription job failed |
  | `503` | `engine_not_ready` | Engine failed to start or is loading |
  | `504` | `transcription_timeout` | Transcription did not finish within `600s` |

```bash
# Designed voice (JSON)
curl -s -X POST http://127.0.0.1:8765/v1/voices \
  -H "Content-Type: application/json" \
  -d '{"name":"Warm Narrator","kind":"designed","preview_id":"01J..."}'

# Recorded voice (Multipart)
curl -s -X POST http://127.0.0.1:8765/v1/voices \
  -F "name=My Voice" \
  -F "language=es" \
  -F "audio=@sample.wav"
```

---

### `GET /v1/voices/{voice_id}`

Returns metadata for a single saved voice.

- **Success**: `200 OK` → [`Voice`](contracts.md#voice)
- **Errors**: `404` `voice_not_found`

---

### `GET /v1/voices/{voice_id}/sample`

Downloads the reference WAV clip stored for a saved voice.

- **Success**: `200 OK`, `Content-Type: audio/wav`, filename `sample.wav`
- **Errors**: `404` `voice_not_found`

---

### `PATCH /v1/voices/{voice_id}`

Renames a saved voice.

- **Content-Type**: `application/json`
- **Body** (`RenameRequest`, `extra="forbid"`): `{"name": "New Voice Name"}`
- **Success**: `200 OK` → [`Voice`](contracts.md#voice)
- **Errors**: `400` `invalid_name`, `404` `voice_not_found`

---

### `DELETE /v1/voices/{voice_id}`

Deletes a saved voice and its `sample.wav`. **Side effect**: automatically clears `voice_id` on every character that referenced it.

- **Success**: `204 No Content`
- **Errors**: `404` `voice_not_found`

---

## Speech & Voice Previews

### `POST /v1/speech-jobs`

Queues a standalone text-to-speech job with a saved voice (does not attach to any character).

- **Content-Type**: `application/json`
- **Body** (`SpeechRequest`, `extra="forbid"`):
  ```json
  {
    "voice_id": "20261215T121000-d4e5f6",
    "language": "en",
    "text": "Hello from the model3d engine!"
  }
  ```
- **Success**: `202 Accepted` → [`Job`](contracts.md#job--joblinks) (`kind: "speech"`)
- **Errors**: `400` (`invalid_text`, `voice_unavailable`), `404` (`voice_not_found`), `503` (`engine_not_ready`)

---

### `POST /v1/voice-previews`

Queues a voice-design preview job from a natural-language description and sample text. Poll `GET /v1/jobs/{job_id}` (or `WS /v1/jobs/{job_id}/events`), audition via `GET /v1/speech-jobs/{job_id}/result`, and optionally save via `POST /v1/voices` (JSON).

- **Content-Type**: `application/json`
- **Body** (`PreviewRequest`, `extra="forbid"`):
  ```json
  {
    "description": "Warm, calm narrator with a slight rasp",
    "language": "en",
    "sample_text": "Welcome to the 3D workshop."
  }
  ```
  - `description`: `1..1000` chars after trimming.
  - `sample_text`: `1..500` chars after trimming.
  - `language`: `"en"` or `"es"`.
- **Success**: `202 Accepted` → [`Job`](contracts.md#job--joblinks) (`kind: "speech"`)
- **Errors**: `400` (`invalid_description`, `invalid_text`, `voice_unavailable`), `503` (`engine_not_ready`)

---

### `GET /v1/speech-jobs/{job_id}/result`

Downloads the finished `speech.wav` of a speech or voice-preview job. (Equivalent to `GET /v1/jobs/{job_id}/result` for `kind == "speech"`, except this route returns `404` if `job_id` belongs to a non-speech job.)

- **Success**: `200 OK`, `Content-Type: audio/wav`, filename `speech.wav`
- **Errors**:
  | Status | `error.code` | Cause |
  |---|---|---|
  | `404` | `job_not_found` | Unknown `job_id` or job is not `kind == "speech"` |
  | `409` | `job_not_finished` | Job is still active, failed, or cancelled |
