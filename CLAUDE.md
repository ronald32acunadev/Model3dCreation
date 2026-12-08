# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Model3D: a local desktop app that turns an image into a textured (optionally rigged and animated) GLB, plus a voice studio (TTS) for characters. Everything runs on the user's own NVIDIA GPUs. Linux x86_64 is the primary target.

## Layout: four independent uv projects

There is no root `pyproject.toml`. Each folder is its own uv project with its own `uv.lock` and `.venv`; always run commands from (or with `--project`) the right folder.

| Project | Python | Role |
| --- | --- | --- |
| `contracts/` | >=3.11 | Pydantic models (jobs, events, health, library, characters, voices) shared by engine and client. Both depend on it as an editable path source. |
| `engine/` | ==3.11.* | FastAPI + uvicorn GPU server (`python -m model3d_engine`). Heavy pinned ML stack (torch cu130, Hunyuan3D 2.1, bpy 4.5). |
| `client/` | >=3.11 | PySide6 desktop app (`python -m model3d_client`, or `client/launch.sh`). Starts the engine itself. |
| `packaging/` | >=3.11 | Builds the `.deb` (`packaging/deb/build.sh [--out DIR]`); the uv project only runs its tests. |

`vendor/` holds third-party clones (Hunyuan3D-2.1, TRELLIS.2, UniRig, Qwen3-TTS), several with their own `.venv`. `data/` holds runtime data (HF cache in `data/hf`, downloads, logs). Both are gitignored and populated by setup.

## Commands

```bash
# Tests (each project separately)
cd contracts && uv run pytest
cd engine    && uv run pytest            # excludes `gpu` marker by default
cd client    && uv run pytest            # excludes `webengine` and `gpu` markers by default
cd packaging && uv run pytest

# Single test
cd engine && uv run pytest tests/test_scheduler.py::test_name -q

# Opt into hardware tests (needs the real GPUs / display)
cd engine && uv run pytest -m gpu
cd client && uv run pytest -m webengine

# Client tests against apt's system PySide6/pydantic, as the .deb runs them
client/scripts/test_system_python.sh

# Run the app (starts the engine if none answers on the port)
client/launch.sh

# Full install into this checkout (engine env, weights, UniRig, TRELLIS.2, voice); supports --dry-run
scripts/setup/setup-ubuntu.sh     # also setup-macos.sh / setup-windows.ps1

# After changing user-facing strings in the client
client/scripts/update_translations.sh   # regenerates i18n/model3d_es.ts and the committed .qm
```

Headless client tests need `QT_QPA_PLATFORM=offscreen`. No linter/formatter is configured in the repo.

## Architecture

### Engine (`engine/src/model3d_engine`)

- `__main__.py` probes GPUs (`gpu/probe.py`, `nvidia-smi`), picks a run mode (`gpu/modes.py`: dual-GPU vs single-card swap, placement of shape/paint/voice stages using measured VRAM constants), builds the stage runners, and serves `api/app.py`.
- `config.py` reads all settings from `MODEL3D_*` env vars (`MODEL3D_HOME`, `MODEL3D_PORT` incl. `auto`, `MODEL3D_GENERATOR` = `hunyuan` | `trellis2`, `MODEL3D_MODE`, `MODEL3D_SHAPE_BUS`/`MODEL3D_PAINT_BUS`, `MODEL3D_API_KEYS`, `MODEL3D_LAN_HOST`, `MODEL3D_ALLOWED_ORIGINS`, `MODEL3D_STAGE_TIMEOUT_S`, vendor dir overrides). Validation errors are raised here, not in callers.
- `jobs/scheduler.py` owns the pipeline: shape → paint → (optional) rig/head pass, plus voice/speech jobs. It persists every transition through `jobs/store.py` and publishes events on `jobs/events.py` (streamed to clients over WebSocket). Stages sharing a card are unloaded before another loads (`_free_card`).
- `stages/protocol.py` defines the `StageRunner` protocol (`start`/`run`/`unload`/`stop`), `StageTask`/`StageResult`, `StageError(code, message)` (codes surface in the API), and the job-folder file convention (`shape.glb` → `model.glb`, `rig_input.glb`).
- `stages/process.py` `ProcessStageRunner` hosts each GPU stage in a **spawned** worker process (own CUDA context, crash isolation) built from a `"module:factory"` string; it respawns dead workers and kills stuck ones on timeout. Factories: `stages/hunyuan.py`, `stages/trellis.py`, `stages/voice.py`.
- Stages that live in another venv (UniRig rig, TRELLIS.2, Qwen3-TTS) run as subprocesses of that venv's Python via `*_worker.py` / `unirig_job.py` scripts, in their own process group so timeouts kill children too.
- `api/` holds the FastAPI routers: `/v1/jobs`, `/v1/rig-jobs`, `/v1/health`, library, characters, voices, speech.

### Client (`client/src/model3d_client`) — MVVM

- `views/` (Qt widgets) bind to `viewmodels/` (Qt-free-ish state + logic), which use `services/` (`engine_api.py` HTTP/WebSocket client, `supervisor.py`, `library.py`, `settings.py`, `audio.py`, `recorder.py`).
- `services/supervisor.py` reuses an engine already answering on the port, otherwise spawns `engine/.venv/bin/python -m model3d_engine` with `MODEL3D_HOME`/`MODEL3D_PORT` set, preferring `trellis2` when TRELLIS.2 is installed. It only stops an engine it started.
- `setup/` is the in-app install wizard's logic; `setup/recipe.py` holds the pinned versions/URLs and is the **single source of truth** shared with `scripts/setup/setup_repo.py` (which imports it), so the wizard and the scripts cannot drift.
- `viewer/` is a three.js GLB viewer loaded in QtWebEngine; `viewer/vendor/` is vendored three.js (see `VENDOR.md`).
- `paths.py` resolves repo root, data dir, and venv Pythons.

### Tests

Tests never need real models: engine tests use stub workers (`tests/*_stub.py`, `*_fake_worker.py`, `fakes.py`); client tests run a real FastAPI fake engine (`tests/fake_engine.py`, `fake_engine_process.py`). Hardware-dependent tests carry the `gpu` / `webengine` markers.

## Conventions worth knowing

- Dependency pins in `engine/pyproject.toml` carry inline comments explaining *why* (CUDA 13 / RTX 5070 sm_120, bpy↔numpy, trimesh 4.x API, onnxruntime vs glibc). Keep the reasoning comment when changing a pin.
- VRAM constants in `gpu/modes.py` are measured values (`scripts/measure_stage_vram.py`) with dates; re-measure rather than guess.
- `engine/patches/` holds patches applied to the vendored Hunyuan3D checkout during setup.
- `docs/userstories/<feature>/README.md` records the intent and evidence behind each feature; check the matching story before changing a feature's behavior. Some code comments still point to `docs/setup.md` / `docs/architecture.md`, which were removed.
- Shell scripts under `scripts/setup/`, `client/*.sh`, and `packaging/deb/` must keep their executable bit.
