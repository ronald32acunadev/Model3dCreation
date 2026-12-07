<div align="center">

<img src="packaging/deb/model3d.svg" alt="Model3D Logo" width="96">

# Model3D

**Local AI-powered 3D asset generation, skeletal rigging, and neural voice synthesis for Linux workstations.**

[![Platform](https://img.shields.io/badge/platform-Linux%20x86__64-6366f1)](https://github.com/ronald32acunadev/Model3dCreation)
![Python](https://img.shields.io/badge/python-3.11%2B-6366f1)
![Client](https://img.shields.io/badge/client-0.2.0-4f46e5)
![Engine](https://img.shields.io/badge/engine-0.1.0-4f46e5)

</div>

**Model3D** (repository `Model3dCreation`) is a local, GPU-accelerated pipeline that turns single 2D images into textured, rigged binary glTF 2.0 (`.glb`) 3D assets and pairs them with neural voice synthesis. Built around **Hunyuan3D 2.1** and **TRELLIS.2** for geometry and PBR texturing, **UniRig** for skeletal rigging and skinning, and **Qwen3-TTS** plus **Whisper** for voice design, voice cloning, and speech synthesis, it runs entirely on your own NVIDIA hardware without cloud services or telemetry.

The repository ships four `uv`-managed subprojects: shared Pydantic v2 contracts (`model3d-contracts`), a FastAPI/WebSocket inference engine with dynamic multi-GPU orchestration (`model3d-engine`), a PySide6 desktop client with a custom dark Fusion theme and embedded Three.js viewer (`model3d-client`), and a Debian `.deb` package builder (`model3d-packaging`).

---

## Table of Contents

- [Key Features](#key-features)
- [Architecture & Workflow](#architecture--workflow)
- [How It Works & GPU Run Modes](#how-it-works--gpu-run-modes)
- [Prerequisites & Installation](#prerequisites--installation)
- [Usage](#usage)
  - [Desktop Application](#desktop-application)
  - [Local Inference Engine](#local-inference-engine)
  - [REST & WebSocket API Reference](#rest--websocket-api-reference)
  - [Environment Variables](#environment-variables)
  - [Diagnostic & Packaging Scripts](#diagnostic--packaging-scripts)
- [Development & Testing](#development--testing)
- [Troubleshooting & Platform Notes](#troubleshooting--platform-notes)
- [Support & Maintainer](#support--maintainer)

---

## Key Features

- **100% Local Image-to-3D Pipeline**: Converts input images (`PNG`/`JPEG` up to 20 MB) into textured `.glb` assets using Hunyuan3D 2.1 (`shape` + `paint`) or TRELLIS.2, with optional UniRig rigging and post-rigging `detailed_face` and `sharper_texture` passes.
- **Voice Studio & Character Packaging**: Designs synthetic voices from natural-language descriptions or clones voices from audio recordings (`WAV`, `MP3`, `OGG`, `FLAC` up to 20 MB) via Qwen3-TTS 1.7B and Whisper (`openai/whisper-large-v3-turbo`), synthesizes Spanish or English speech (`.wav`), and exports portable `.m3dchar` character archives.
- **Native PySide6 Dark Desktop Client**: Uses a custom dark Fusion palette (`#6366f1` indigo accent, `#141518` / `#1e1f24` dark surfaces), real-time engine supervision and health diagnostics, Spanish/English localization, and an embedded Three.js 3D viewer.
- **Standalone Skeletal Rigging & Walk Animations**: Rigs existing `.glb` models (up to 200 MB) with UniRig and smoothed skin weights, detects biped or quadruped morphology, and generates procedural looping walk animations.
- **Headless-First Multi-GPU Orchestration**: Probes visible NVIDIA GPUs at startup, prioritizing headless cards over display-attached GPUs, then free VRAM and PCIe bandwidth, and adapts between dual-GPU split execution and single-GPU resident or swap modes.
- **Resumable Setup Wizard & Repo Installers**: First-run desktop Setup Wizard installs modular components (`base`, `skeletons`, `voice`) with SHA-256 step fingerprinting; repository scripts automate full Linux setup and client setup on Windows and macOS.

---

## Architecture & Workflow

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#6366f1", "primaryTextColor": "#ffffff", "primaryBorderColor": "#6366f1", "lineColor": "#4f46e5"}}}%%
flowchart LR
    Input["Input Image (PNG/JPEG)"] --> Gen["3D Generation (Hunyuan3D / TRELLIS.2)"]
    Gen --> Model["Textured Mesh (.glb)"]
    Model --> Rig["Skeletal Rigging (UniRig)"]
    Rig --> Enhance["Optional Passes (Face / Texture / Walk)"]
    Model --> Viewer["PySide6 Desktop Viewer (Three.js)"]
    Enhance --> Viewer
    VoiceIn["Voice Prompt or Audio"] --> Voice["Voice Studio (Qwen3-TTS & Whisper)"]
    Voice --> Speech["Speech Audio (.wav)"]
    Model --> Package["Character Package (.m3dchar)"]
    Speech --> Package
```

### Subprojects Layout

The repository contains four independent [`uv`](https://docs.astral.sh/uv/) projects, each with its own `pyproject.toml` and `pytest` suite:

| Subproject | Package Name & Version | Python Requirement | Role |
| :--- | :--- | :--- | :--- |
| [`contracts/`](contracts) | `model3d-contracts@0.1.0` | `>=3.11` | Shared Pydantic v2 schemas (`jobs`, `events`, `health`, `library`, `characters`, `voices`). Editable dependency of `engine` and `client`. |
| [`engine/`](engine) | `model3d-engine@0.1.0` | `==3.11.*` | FastAPI/WebSocket server (`python -m model3d_engine`), GPU probe, stage runners, job scheduler, library/character/voice APIs, and `bpy` conversion/animation tools. |
| [`client/`](client) | `model3d-client@0.2.0` | `>=3.11` | PySide6 MVVM desktop application (`python -m model3d_client`), dark Fusion theme, setup wizard, Voice Studio, and embedded Three.js viewer. |
| [`packaging/`](packaging) | `model3d-packaging@0.1.0` | `>=3.11` | Debian `.deb` package builder ([`packaging/deb/build.sh`](packaging/deb/build.sh)) and packaging test suite. |

```text
Model3dCreation/
├── contracts/               # Shared Pydantic v2 schemas (model3d_contracts)
├── engine/                  # FastAPI inference engine (model3d_engine)
│   ├── patches/             # hunyuan3d-paint-device.patch (multi-GPU device routing)
│   └── src/model3d_engine/  # api/, gpu/, jobs/, stages/, tools/, config.py, __main__.py
├── client/                  # PySide6 desktop application (model3d_client)
│   ├── launch.sh            # Universal shell launcher script
│   ├── scripts/             # update_translations.sh, test_system_python.sh
│   └── src/model3d_client/  # services/, setup/, viewmodels/, views/, viewer/, i18n/
├── packaging/               # Debian package build pipeline (packaging/deb/build.sh)
├── scripts/                 # Setup scripts, GPU checks, VRAM benchmarks, and kit_assembly/
└── docs/userstories/        # Feature backlogs, user stories, and QA traceability
```

### Runtime Storage Paths

| Path | Purpose |
| :--- | :--- |
| `$XDG_CONFIG_HOME/model3d/config.json` (fallback `~/.config/model3d/config.json`) | Install pointer written by the setup wizard storing the active `install_dir`. |
| `<install_or_repo>/install.json` | Step fingerprint state recorded by the setup wizard for resume, update, and repair. |
| `$MODEL3D_HOME` (default `<install_or_repo>/data`) | Root runtime data directory shared by the engine and desktop client. |
| `$MODEL3D_HOME/engine.json` | Active listening port and bound host list written by the engine on startup. |
| `$MODEL3D_HOME/settings.json` | Desktop client settings (language and generation preferences). |
| `$MODEL3D_HOME/jobs/` | Submitted images, job metadata, and generated `.glb` / `.wav` outputs. |
| `$MODEL3D_HOME/library/` | Saved 3D models, derived walk animations, exported formats, and character data. |
| `$MODEL3D_HOME/voices/` | Engine `VoiceStore` holding saved synthetic and cloned voice profiles and reference `.wav` clips. |
| `$MODEL3D_HOME/voice_cache/` | Client-side audio playback cache for voice previews and synthesized phrases. |
| `$MODEL3D_HOME/hf/` | Local Hugging Face cache for 3D, UniRig, Qwen3-TTS, and Whisper weights. |
| `$MODEL3D_HOME/logs/engine.log` | Merged stdout/stderr log for the engine when supervised by the desktop client. |

---

## How It Works & GPU Run Modes

At startup, `model3d_engine.gpu.probe` and `model3d_engine.gpu.modes` inspect all supported NVIDIA GPUs (ordering headless cards first, then by free VRAM and PCIe bandwidth) and choose one of five run modes using a `512 MiB` safety margin above measured peaks:

### Hunyuan3D 2.1 Modes (`MODEL3D_GENERATOR=hunyuan`, engine default)

| Run Mode | Minimum Free VRAM (with 512 MiB margin) | Behavior |
| :--- | :--- | :--- |
| `dual_gpu` | Two GPUs (`>= 10.4 GiB` each for `shape` and `paint`) | Runs `shape` on one GPU and `paint` on the other; `rig` shares the `paint` card and `voice` shares the `shape` card. |
| `single_gpu_resident` | One GPU (`>= 17.5 GiB` free) | Keeps `shape` and `paint` loaded on the same GPU while running one task at a time. |
| `single_gpu_swap` | One GPU (`>= 10.4 GiB` free) | Runs `shape` and `paint` sequentially on one GPU, stopping each worker between stages to free VRAM. |
| `shape_only` | One GPU (`>= 10.4 GiB` for `shape`, below `paint` threshold) | Generates untextured meshes (`"texture": false`) and optional rigging when `paint` cannot fit. |
| `unsupported` | Below `10.4 GiB` free or no supported GPU | Starts the HTTP API in diagnostic mode so `/v1/health` reports the cause; job endpoints return `503 engine_not_ready`. |

### TRELLIS.2 Mode (`MODEL3D_GENERATOR=trellis2`)

When `MODEL3D_GENERATOR=trellis2` is set—or automatically when the desktop client detects `vendor/TRELLIS.2/.venv/bin/python` and `MODEL3D_GENERATOR` is unset—the engine replaces Hunyuan3D `shape` + `paint` with [TRELLIS.2](https://github.com/microsoft/TRELLIS.2):

- **Dual GPU (`dual_gpu`)**: Splits generation (`>= 5.6 GiB` free) and decoding/CuMesh baking (`>= 10.4 GiB` free) across two cards.
- **Single GPU (`single_gpu_resident`)**: Runs full TRELLIS.2 generation and decoding on one card (`>= 10.9 GiB` free).
- **Post-Rigging Enhancement Passes**: With `MODEL3D_GENERATOR=trellis2` and UniRig installed, jobs with `"rig": true` can also enable `"detailed_face": true` (head sculpt/swap via [`scripts/kit_assembly/run.py`](scripts/kit_assembly/README.md)) and `"sharper_texture": true` (per-part retexturing via `scripts/kit_assembly/texture_pass.py`).

### Generation Quality Presets

| Preset (`quality`) | Description |
| :--- | :--- |
| `draft` | Faster preview generation with reduced steps. |
| `final` | Balanced default quality. |
| `high` | Maximum geometry resolution and texture detail. |

> [!NOTE]
> `scripts/setup/setup-ubuntu.sh` installs TRELLIS.2 automatically unless `--no-trellis` is passed, including compiled CUDA kernels (`nvdiffrast`, `CuMesh`, `FlexGEMM`). Downloading the gated `facebook/dinov3-vitl16-pretrain-lvd1689m` checkpoint requires requesting access on Hugging Face and providing a token.

---

## Prerequisites & Installation

### Hardware & System Requirements

- **Operating System**: Linux `x86_64` for the local inference engine (Ubuntu 24.04 / 26.04 recommended). Windows and macOS setup scripts install the desktop client environment only; `engine/pyproject.toml` currently targets Linux `x86_64`.
- **GPU**: NVIDIA GPU(s) with CUDA 13 driver support (`sm_120` / RTX 50-series tested with PyTorch `2.9.1+cu130`).
- **Build Toolchain**: CUDA Toolkit 13 (`nvcc`), `build-essential` (`gcc`, `g++`), and `patch` to compile native rasterizer and inpainting extensions (`setup-ubuntu.sh` can install a local CUDA 13.2 toolchain in `~/.local/share/model3d/cuda-13.2`).
- **Storage**: Setup wizard components require ~31 GB for `base` (Hunyuan3D 2.1 + DINOv2 + BiRefNet), ~8 GB for `skeletons` (UniRig), and ~9 GB for `voice` (Qwen3-TTS + Whisper) (~48 GB total). Full repository setup including TRELLIS.2 checks for at least `100 GB` of free disk space.

### Option 1: Debian Package (`.deb`)

Build and install the standalone package:

```bash
packaging/deb/build.sh
sudo apt install ./dist/model3d_0.2.0_amd64.deb
```

Launch `model3d` from your application menu or terminal. On first run, the Setup Wizard checks your GPU/toolchain and installs selected components into a directory of your choice.

### Option 2: Automated Repository Setup Script

Install system dependencies, `uv`, the engine, vendor repositories, weights, and dev test environments from the repository root:

```bash
# Full Linux installation (system packages, CUDA 13.2 if needed, engine, UniRig, TRELLIS.2, Voice, dev tools)
scripts/setup/setup-ubuntu.sh
```

Supported flags (forwarded to `scripts/setup/setup_repo.py`): `--dry-run`, `--no-rig`, `--no-trellis`, `--no-voice`.

### Option 3: Manual Development Setup with `uv`

1. Install [`uv`](https://docs.astral.sh/uv/) and ensure Python 3.11 and `nvcc` (CUDA 13) are available on `PATH`.
2. Clone and patch Hunyuan3D 2.1:
   ```bash
   git clone --depth 1 https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1.git vendor/Hunyuan3D-2.1
   git apply --directory=vendor/Hunyuan3D-2.1 engine/patches/hunyuan3d-paint-device.patch
   ```
3. Sync the subprojects:
   ```bash
   (cd contracts && uv sync)
   (cd client && uv sync)
   (cd engine && uv sync)
   (cd packaging && uv sync)
   ```

> [!TIP]
> When running from a checkout, launching `./client/launch.sh` opens directly in development mode and also exposes the Setup Wizard (for installing or repairing `base`, `skeletons`, and `voice`) whenever a stage is missing.

---

## Usage

### Desktop Application

Launch the client (which connects to an already-running engine or spawns and supervises one automatically):

```bash
# Using the launcher script from anywhere
./client/launch.sh

# Or directly via uv from the repository root
uv run --project client python -m model3d_client
```

#### 1. 3D Generation & Embedded Viewer
- Drag and drop a `PNG` or `JPEG` image, select quality (`draft`, `final`, `high`), toggle PBR texturing, UniRig skeletal rigging, and (with TRELLIS.2 + rig) `detailed_face` or `sharper_texture`.
- Inspect generated models in the embedded QtWebEngine Three.js viewer with OrbitControls, texture toggle, camera reset, and walk animation Play/Pause controls.

#### 2. Voice Studio
- Design voices from text descriptions via Qwen3-TTS VoiceDesign previews, or record/upload audio clips transcribed automatically with Whisper (`openai/whisper-large-v3-turbo`).
- Synthesize Spanish (`es`) or English (`en`) speech audio as `.wav` and trigger in-app voice model installation if the voice stage is not yet installed.

#### 3. Model Library, Characters & Multi-Format Export
- Regenerate variations with a new seed, rig existing library models on demand, detect body morphology (`biped` or `quadruped`), attach procedural walk cycles, and bundle models, voices, and phrases into `.m3dchar` character packages.
- Export saved models using `bpy` conversion:

| Format | Textures | Skeleton | Animation | Files Written |
| :--- | :--- | :--- | :--- | :--- |
| **GLB** | Yes | Yes | Yes | 1 (`.glb`) |
| **FBX** | Yes (embedded) | Yes | Yes | 1 (`.fbx`) |
| **OBJ + MTL** | Yes | No | No | `.obj`, `.mtl`, texture images (`.zip` over API) |
| **STL** | No | No | No | 1 (`.stl`) |
| **USDZ** | Yes | Yes | Viewer-dependent | 1 (`.usdz`) |

### Local Inference Engine

Run the FastAPI server standalone (binds to `127.0.0.1:8765` by default):

```bash
uv run --project engine python -m model3d_engine
```

To expose the engine on a LAN address in addition to loopback, set both `MODEL3D_LAN_HOST` and `MODEL3D_API_KEYS`. Remote clients must send `Authorization: Bearer <key>`.

### REST & WebSocket API Reference

`LoopbackGuard` blocks non-loopback `Host` headers (unless matching `MODEL3D_LAN_HOST`), enforces Bearer authentication on LAN connections, and rejects cross-origin `POST`/`DELETE` requests whose `Origin` is not in `MODEL3D_ALLOWED_ORIGINS`.

| Method & Path | Description | Payload / Notes |
| :--- | :--- | :--- |
| `GET /v1/health` | Engine readiness, active run mode, per-GPU VRAM, and availability of `rig`, `detailed_face`, `sharper_texture`, and `voice`. | None |
| `POST /v1/jobs` | Submit an image for 3D generation (`202 Accepted`). | `multipart/form-data`: `image` (`PNG`/`JPEG`, `<= 20 MB`), `options` (JSON string) |
| `POST /v1/rig-jobs` | Submit an existing `.glb` model (`<= 200 MB`) for standalone UniRig rigging (`202 Accepted`). | `multipart/form-data`: `model` |
| `GET /v1/jobs/{job_id}` | Poll job status (`queued`, `shaping`, `painting`, `rigging`, `texturing`, `detailing`, `speaking`, `succeeded`, `failed`, `cancelled`). | Path param: `job_id` |
| `GET /v1/jobs/{job_id}/result` | Download result (`model/gltf-binary` or `audio/wav` for speech jobs). | Optional query param: `?variant=original` |
| `DELETE /v1/jobs/{job_id}` | Cancel a queued or running job (`202 Accepted`). | Path param: `job_id` |
| `WS /v1/jobs/{job_id}/events` | Stream live JSON `JobEvent` progress updates. | Path param: `job_id` |
| `POST /v1/voice-previews` | Queue a designed-voice audio preview (`202 Accepted`). | JSON: `description`, `language` (`es`/`en`), `sample_text` |
| `POST /v1/voices` | Save a designed voice (`application/json`) or clone a recorded voice (`multipart/form-data`) (`201 Created`). | JSON: `name`, `kind: "designed"`, `preview_id`; or Form: `name`, `language`, `audio` (`<= 20 MB`) |
| `POST /v1/speech-jobs` | Queue TTS speech synthesis for a saved voice (`202 Accepted`). | JSON: `voice_id`, `language`, `text` (`<= 2000` chars) |
| `GET /v1/speech-jobs/{job_id}/result` | Download generated speech (`audio/wav`). | Path param: `job_id` |

<details>
<summary>Additional Library, Voice, and Character Endpoints</summary>

| Group | Endpoints |
| :--- | :--- |
| **Library** | `GET /v1/library`, `POST /v1/library` (save finished job), `GET /v1/library/{entry_id}`, `GET /v1/library/{entry_id}/files/{name}`, `POST /v1/library/{entry_id}/exports` (`fbx`, `obj`, `stl`, `usdz`), `GET /v1/library/{entry_id}/exports/{fmt}`, `GET /v1/library/{entry_id}/body` (detect `biped`/`quadruped`), `POST /v1/library/{entry_id}/walk` |
| **Voices** | `GET /v1/voices`, `GET /v1/voices/{voice_id}`, `GET /v1/voices/{voice_id}/sample`, `PATCH /v1/voices/{voice_id}` (rename), `DELETE /v1/voices/{voice_id}` |
| **Characters** | `GET /v1/characters`, `GET /v1/characters/{character_id}`, `PATCH /v1/characters/{character_id}`, `PUT /v1/characters/{character_id}/voice`, `DELETE /v1/characters/{character_id}/voice`, `POST /v1/characters/{character_id}/speech`, `GET /v1/characters/{character_id}/phrases`, `GET /v1/characters/{character_id}/phrases/{phrase_id}/audio`, `DELETE /v1/characters/{character_id}/phrases/{phrase_id}`, `GET /v1/characters/{character_id}/package` (`.m3dchar`), `POST /v1/characters/import` (`multipart/form-data`: `package`) |

</details>

#### `JobOptions` Schema (`POST /v1/jobs`)

```json
{
  "texture": true,
  "quality": "final",
  "seed": 1234,
  "remove_background": true,
  "target_faces": 50000,
  "rig": false,
  "detailed_face": false,
  "sharper_texture": false
}
```

Both `detailed_face` and `sharper_texture` require `"rig": true` and `MODEL3D_GENERATOR=trellis2`.

### Environment Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `MODEL3D_HOME` | `<repo_or_install>/data` | Root runtime directory (`jobs/`, `library/`, `voices/`, `voice_cache/`, `hf/`, `logs/`). |
| `MODEL3D_HUNYUAN_DIR` | `<repo_or_install>/vendor/Hunyuan3D-2.1` | Path to patched Hunyuan3D 2.1 checkout. |
| `MODEL3D_UNIRIG_DIR` | `<repo_or_install>/vendor/UniRig` | Path to UniRig checkout with its `.venv`. |
| `MODEL3D_TRELLIS_DIR` | `<repo_or_install>/vendor/TRELLIS.2` | Path to TRELLIS.2 checkout with its `.venv`. |
| `MODEL3D_QWEN_TTS_DIR` | `<repo_or_install>/vendor/Qwen3-TTS` | Path to Qwen3-TTS checkout with its `.venv`. |
| `MODEL3D_GENERATOR` | `hunyuan` (engine) / `trellis2` (client when installed) | 3D generator backend: `hunyuan` or `trellis2`. |
| `MODEL3D_HOST` | `127.0.0.1` | Loopback bind address (`127.0.0.1`, `::1`, or `localhost`). |
| `MODEL3D_PORT` | `8765` | TCP port (`0`–`65535`) or `auto` to bind a free port recorded in `engine.json`. |
| `MODEL3D_LAN_HOST` | *(unset)* | Optional non-loopback network IP address to bind alongside loopback. Requires `MODEL3D_API_KEYS`. |
| `MODEL3D_API_KEYS` | `""` | Comma-separated Bearer keys required for LAN requests when `MODEL3D_LAN_HOST` is set. |
| `MODEL3D_ALLOWED_ORIGINS` | `""` | Comma-separated browser `Origin` headers permitted for `POST` and `DELETE` requests. |
| `MODEL3D_MODE` | *(auto-detected)* | Force Hunyuan run mode (`dual_gpu`, `single_gpu_resident`, `single_gpu_swap`, `shape_only`). Only for `hunyuan`. |
| `MODEL3D_SHAPE_BUS` | *(auto-detected)* | Explicit PCI bus ID for Hunyuan `shape` worker (e.g., `0000:01:00.0`). Must be set with `MODEL3D_PAINT_BUS`. |
| `MODEL3D_PAINT_BUS` | *(auto-detected)* | Explicit PCI bus ID for Hunyuan `paint` worker (e.g., `0000:29:00.0`). Must be set with `MODEL3D_SHAPE_BUS`. |
| `MODEL3D_STAGE_TIMEOUT_S` | `900` | Maximum execution timeout (seconds) per stage task before recycling the worker. |
| `MODEL3D_SETUP_CUDA_DIR` | `~/.local/share/model3d/cuda-13.2` | Custom install path for the managed CUDA 13.2 toolchain used by `scripts/setup/setup_repo.py`. |

### Diagnostic & Packaging Scripts

| Command | Arguments / Flags | Description |
| :--- | :--- | :--- |
| `uv run --project engine python scripts/verify_gpus.py` | None | Verifies PyTorch CUDA 13 build, `sm_120` support, PCIe topology, `nvcc` major match, and compiled rasterizers. |
| `uv run --project engine python scripts/measure_stage_vram.py` | `[--bus BUS_ID] [--image PATH] [--qualities Q] [--no-resident]` | Benchmarks idle, loaded, and peak VRAM across quality presets on a target GPU. |
| `scripts/setup/setup-ubuntu.sh` | `[--dry-run] [--no-rig] [--no-trellis] [--no-voice]` | Automated full workstation setup for Linux `x86_64` (apt packages, `uv`, CUDA 13.2, engine, vendor repos, models). |
| `scripts\setup\setup-windows.ps1` | `[--dry-run] [--no-rig] [--no-trellis] [--no-voice]` | Windows client environment setup (forwards flags to `scripts/setup/setup_repo.py`; engine remains Linux-only). |
| `scripts/setup/setup-macos.sh` | `[--dry-run]` | macOS client environment setup (engine requires NVIDIA CUDA and is not available on macOS). |
| `packaging/deb/build.sh` | `[--out DIR]`, `UV_BINARY=/path/to/uv` | Builds standalone `model3d_<version>_amd64.deb` package into `dist/` (or `--out`). |
| `client/scripts/update_translations.sh` | None | Extracts strings into `model3d_es.ts` and compiles `model3d_es.qm` via `pyside6-lupdate`/`pyside6-lrelease`. |
| `client/scripts/test_system_python.sh` | `[pytest args...]` | Runs the client test suite against system `/usr/bin/python3` and apt-installed PySide6/Pydantic packages. |
| `python3 scripts/ask_local_llm.py` | `--user REQ.md --out ANS.md [--system FILE] [--code-out FILE] [--provider lmstudio\|ollama] [--think] [--timeout S]` | Sends a code synthesis prompt to local LM Studio or Ollama with `.agents/local-llm-prompt-rules.md`. |
| `sudo sh scripts/configure_ollama_models.sh` | None | Configures a local systemd drop-in for system Ollama model storage. |

Experimental head-swap and part-retexturing CLI tools live in [`scripts/kit_assembly/`](scripts/kit_assembly/README.md). Feature backlogs and design records live in [`docs/userstories/`](docs/userstories).

---

## Development & Testing

Unit and mock integration tests run deterministically without GPU hardware:

```bash
uv run --project contracts pytest
uv run --project engine pytest
uv run --project client pytest
uv run --project packaging pytest
```

### Hardware, System-Python & Kit-Assembly Suites

```bash
# GPU acceptance tests (requires supported NVIDIA GPUs and full engine environment)
uv run --project engine pytest -m gpu
uv run --project client pytest -m gpu

# QtWebEngine viewer tests (requires an active display with GPU-backed rendering)
uv run --project client pytest -m webengine

# Client suite against system Python + apt PySide6 (matches .deb runtime)
client/scripts/test_system_python.sh

# Kit-assembly unit tests (requires engine environment)
(cd scripts/kit_assembly && ../../engine/.venv/bin/python -m pytest tests)
```

---

## Troubleshooting & Platform Notes

- **`gpu_busy` / Insufficient VRAM**: Unload other GPU workloads (such as LM Studio, Ollama, or games) before running generation jobs or VRAM benchmarks.
- **`CUDA_DEVICE_ORDER` Consistency**: The engine and verification scripts enforce `CUDA_DEVICE_ORDER=PCI_BUS_ID` so PyTorch device indices match physical `nvidia-smi` bus IDs.
- **Pinned Native Dependencies**: `engine/pyproject.toml` pins `Python ==3.11.*` (for `bpy==4.5.*` wheels), `numpy==1.26.4`, `trimesh==4.4.7` (positional `simplify_quadric_decimation`), `onnxruntime>=1.20` (glibc 2.41+ compatibility), and `setuptools<81` (`pkg_resources`). See [`engine/pyproject.toml`](engine/pyproject.toml) for rationale comments.
- **Windows & macOS**: Only the desktop client environment is supported natively on Windows and macOS today; local GPU generation requires Linux `x86_64` with NVIDIA CUDA 13.

---

## Support & Maintainer

- **Issues & Questions**: Report bugs or open questions on the [GitHub issue tracker](https://github.com/ronald32acunadev/Model3dCreation/issues).
- **Maintainer**: Ronald Daniel Acuña Arias ([@ronald32acunadev](https://github.com/ronald32acunadev)).
