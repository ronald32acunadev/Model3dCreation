<div align="center">

<img src="docs/assets/model3d-logo.jpg" alt="Model3D minimalist 3D cube and voice icon" width="120" />

# <img src="docs/assets/model3d-heading.svg" alt="" width="36">Model3D

**Local desktop app and GPU engine that turn an image into a textured, rigged 3D model and character voice.**

![Client 0.2.0](https://img.shields.io/badge/client-0.2.0-6366f1)
![Engine 0.1.0](https://img.shields.io/badge/engine-0.1.0-6366f1)
![Python 3.11](https://img.shields.io/badge/python-3.11-4338ca)
![Platform Linux x86_64](https://img.shields.io/badge/platform-Linux%20x86__64-4338ca)

</div>

Model3D (developed in the `Model3dCreation` repository) is a PySide6 desktop application paired with a local FastAPI GPU engine that converts PNG/JPEG images into textured, optionally rigged and walk-animated 3D models, alongside a local Voice Studio for character speech. It solves the problem of generating, rigging, inspecting, exporting, and voicing 3D characters entirely on your own NVIDIA GPUs without cloud uploads or external rendering services. The repository contains four independent `uv` Python packages: `model3d-client`, `model3d-engine`, `model3d-contracts`, and `model3d-packaging`.

## <img src="docs/assets/model3d-heading.svg" alt="" width="30">Contents

- [Key Features](#key-features)
- [Architecture and How It Works](#architecture-and-how-it-works)
- [Prerequisites and Installation](#prerequisites-and-installation)
- [Usage](#usage)
- [Project Structure and Storage Paths](#project-structure-and-storage-paths)
- [Development and Testing](#development-and-testing)
- [Troubleshooting and Platform Notes](#troubleshooting-and-platform-notes)
- [Support and Contributing](#support-and-contributing)

## <img src="docs/assets/model3d-heading.svg" alt="" width="30">Key Features

- **Local image-to-3D generation**: Supports both **Hunyuan3D 2.1** (separate shape and paint stages) and **TRELLIS.2** (combined shape + texture generation, preferred automatically by the desktop client when installed) with `draft`, `final`, and `high` quality presets.
- **Automatic rigging, detailing, and animation**: Adds skeletons with **UniRig**, supports optional `detailed_face` and `sharper_texture` refinement passes (with `MODEL3D_GENERATOR=trellis2` and `rig: true`), and generates walk animations via the engine's animation tool.
- **Embedded 3D viewer and multi-format export**: Inspects generated models inside a bundled Three.js QtWebEngine viewer and exports library models to `.glb`, `.fbx`, `.obj`, `.stl`, and `.usdz`.
- **Local Voice Studio and characters**: Designs, clones, previews, and synthesizes character speech locally using **Qwen3-TTS** and **Whisper** (`whisper-large-v3-turbo`), and packages character assets and saved phrases.
- **Automatic GPU topology and VRAM management**: Probes NVIDIA GPUs with `nvidia-smi`, prefers headless cards, and automatically selects dual-GPU split, single-GPU resident, single-GPU swap, or shape-only execution modes.
- **Desktop UX, setup wizard, and packaging**: Includes an MVVM PySide6 dark Fusion interface with English and Spanish UI translations, a first-run setup wizard, optional LAN API access with Bearer token auth, and Debian `.deb` packaging.

## <img src="docs/assets/model3d-heading.svg" alt="" width="30">Architecture and How It Works

The desktop client manages the engine lifecycle automatically: if an engine is already answering on the configured port, the client reuses it; otherwise, `EngineSupervisor` spawns `engine/.venv/bin/python -m model3d_engine` and streams job progress over WebSockets. Each heavy GPU stage runs in an isolated worker process or dedicated vendor virtual environment (`vendor/Hunyuan3D-2.1`, `vendor/TRELLIS.2`, `vendor/UniRig`, `vendor/Qwen3-TTS`) so CUDA contexts stay clean and timeouts can terminate stuck subprocess trees.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#6366f1", "primaryTextColor": "#f1f2f6", "primaryBorderColor": "#a5b4fc", "lineColor": "#9aa0a6"}}}%%
flowchart LR
  Client["PySide6 Client + Three.js Viewer"] -->|"REST & WebSocket (/v1/*)"| API["FastAPI Engine"]
  API --> Scheduler["Job Scheduler & Store"]
  Scheduler --> Gen["Shape & Paint (Hunyuan3D / TRELLIS.2)"]
  Scheduler --> Rig["Skeleton & Refinement (UniRig / Kit Pass)"]
  Scheduler --> Voice["Voice Studio (Qwen3-TTS / Whisper)"]
  Gen --> Library["Local Library & Exports (GLB/FBX/OBJ/STL/USDZ)"]
  Rig --> Library
  Voice --> Library
```

### <img src="docs/assets/model3d-heading.svg" alt="" width="24">Workspace Packages

There is no root `pyproject.toml`. Each subproject has its own `pyproject.toml`, `uv.lock`, and `.venv`:

| Subproject | Package Name | Version | Python | Role |
| :--- | :--- | :--- | :--- | :--- |
| [`contracts/`](contracts/pyproject.toml) | `model3d-contracts` | `0.1.0` | `>=3.11` | Shared Pydantic v2 models for jobs, events, health, library, characters, and voices |
| [`engine/`](engine/pyproject.toml) | `model3d-engine` | `0.1.0` | `==3.11.*` | FastAPI + Uvicorn local GPU server (`python -m model3d_engine`), Linux x86_64 CUDA 13 stack |
| [`client/`](client/pyproject.toml) | `model3d-client` | `0.2.0` | `>=3.11` | PySide6 MVVM desktop application (`python -m model3d_client`) and Three.js viewer |
| [`packaging/`](packaging/pyproject.toml) | `model3d-packaging` | `0.1.0` | `>=3.11` | Debian `.deb` build scripts and packaging test suite |

### <img src="docs/assets/model3d-heading.svg" alt="" width="24">Automatic GPU Run Modes

At startup, [`engine/src/model3d_engine/gpu/modes.py`](engine/src/model3d_engine/gpu/modes.py) inspects free VRAM (with a 512 MiB safety margin) and picks a run mode:

| Mode | Condition | Behavior |
| :--- | :--- | :--- |
| `dual_gpu` | Two usable NVIDIA GPUs fit their stage peaks | Hunyuan3D splits shape (~10.1 GiB) and paint (~10.2 GiB); TRELLIS.2 splits generation (~5.2 GiB) and decode/bake (~10.1 GiB) |
| `single_gpu_resident` | One GPU has enough VRAM to keep stages loaded (or run TRELLIS.2 ~10.7 GiB peak) | Stages stay resident on one card |
| `single_gpu_swap` | One GPU fits shape and paint individually (~10.2 GiB), not simultaneously | Unloads one Hunyuan3D stage before loading the other |
| `shape_only` | One GPU fits shape only | Generates untextured meshes (`"texture": false` required) |
| `unsupported` | No supported NVIDIA GPU or insufficient free VRAM | Engine starts in error state and returns HTTP `503` for generation jobs |

## <img src="docs/assets/model3d-heading.svg" alt="" width="30">Prerequisites and Installation

> [!IMPORTANT]
> **Linux x86_64 with an NVIDIA GPU** is the primary target. The engine requires **Python 3.11**, an NVIDIA driver (`nvidia-smi`), **CUDA 13** (installed automatically by `setup-ubuntu.sh` into `~/.local/share/model3d/cuda-13.2`), and at least **100 GB of free disk space** next to the repository for virtual environments and downloaded model weights. On macOS and Windows, the setup scripts install the desktop client only (engine support on Windows is not enabled in `engine/pyproject.toml`).

### <img src="docs/assets/model3d-heading.svg" alt="" width="24">1. Clone and Run Platform Setup

From the repository root, run the setup script for your operating system. The wrapper installs [`uv`](https://docs.astral.sh/uv/) if missing, prepares `client/.venv`, and runs [`scripts/setup/setup_repo.py`](scripts/setup/setup_repo.py):

```bash
git clone https://github.com/ronald32acunadev/Model3dCreation.git
cd Model3dCreation

# Ubuntu / Debian (Linux x86_64 — full engine, weights, UniRig, TRELLIS.2, Voice)
scripts/setup/setup-ubuntu.sh
```

On macOS or Windows (client environment):

```bash
# macOS (client only)
scripts/setup/setup-macos.sh
```

```powershell
# Windows (PowerShell)
scripts\setup\setup-windows.ps1
```

All setup wrappers forward flags directly to [`scripts/setup/setup_repo.py`](scripts/setup/setup_repo.py):

| Flag | Description |
| :--- | :--- |
| `--dry-run` | Print the installation plan without modifying environments or downloading files |
| `--no-rig` | Skip installing UniRig and its skeleton weights |
| `--no-trellis` | Skip installing TRELLIS.2, its CUDA extensions, and its weights |
| `--no-voice` | Skip installing Qwen3-TTS and Whisper voice weights |

> [!NOTE]
> **TRELLIS.2 gated weights**: Downloading `facebook/dinov3-vitl16-pretrain-lvd1689m` requires Hugging Face access approval and a token. When run interactively, `setup-ubuntu.sh` prompts for your token; otherwise request access on Hugging Face and log in with `engine/.venv/bin/huggingface-cli login`, then re-run setup.

### <img src="docs/assets/model3d-heading.svg" alt="" width="24">2. Build and Install the Debian Package (`.deb`)

To build a Debian package for Ubuntu/Debian (`amd64`), run [`packaging/deb/build.sh`](packaging/deb/build.sh). The packaged app installs to `/opt/model3d` and launches a first-run setup wizard to install the engine and models into a folder you choose:

```bash
packaging/deb/build.sh
# Optional custom output directory or pre-downloaded uv binary:
UV_BINARY="$(command -v uv)" packaging/deb/build.sh --out dist
```

Install the resulting package from `dist/model3d_0.2.0_amd64.deb`:

```bash
sudo apt install ./dist/model3d_0.2.0_amd64.deb
```

## <img src="docs/assets/model3d-heading.svg" alt="" width="30">Usage

### <img src="docs/assets/model3d-heading.svg" alt="" width="24">Launch the Desktop App

Start the desktop app from the repository checkout (it automatically connects to an existing engine on the port or starts `engine/.venv/bin/python -m model3d_engine`):

```bash
# Recommended launcher from anywhere in the repo
client/launch.sh

# Or run directly via uv
(cd client && uv run python -m model3d_client)
```

If installed via the `.deb` package, launch `model3d` from your terminal or application menu.

### <img src="docs/assets/model3d-heading.svg" alt="" width="24">Run the Engine Standalone and Verify GPUs

You can run the GPU server directly without launching the GUI:

```bash
# Verify NVIDIA driver, PCIe topology, CUDA/nvcc alignment, and PyTorch GPU visibility
uv run --project engine python scripts/verify_gpus.py

# Start the FastAPI engine on http://127.0.0.1:8765 (default)
(cd engine && uv run python -m model3d_engine)
```

With TRELLIS.2 installed, set `MODEL3D_GENERATOR=trellis2` when starting the engine manually (the desktop app selects `trellis2` automatically when `vendor/TRELLIS.2/.venv/bin/python` exists and `MODEL3D_GENERATOR` is unset):

```bash
(cd engine && MODEL3D_GENERATOR=trellis2 uv run python -m model3d_engine)
```

### <img src="docs/assets/model3d-heading.svg" alt="" width="24">Local REST and WebSocket API

By default, the engine listens on `http://127.0.0.1:8765` and enforces a `LoopbackGuard` against DNS rebinding and unauthorized browser origins. Core routes exposed in [`engine/src/model3d_engine/api/`](engine/src/model3d_engine/api/app.py) (see [`docs/Api/README.md`](docs/Api/README.md) for the complete endpoint and contract reference):

| Route | Method | Purpose |
| :--- | :--- | :--- |
| `/v1/health` | `GET` | Readiness, active GPU mode, VRAM usage, and feature availability (`rig`, `detailed_face`, `sharper_texture`, `voice`) |
| `/v1/jobs` | `POST` | Submit a PNG/JPEG image with JSON `options` (`texture`, `quality`, `seed`, `remove_background`, `target_faces`, `rig`, `detailed_face`, `sharper_texture`) |
| `/v1/rig-jobs` | `POST` | Upload an existing `.glb` model for UniRig skeleton generation |
| `/v1/jobs/{job_id}` | `GET` / `DELETE` | Inspect job status or cancel a running/queued job |
| `/v1/jobs/{job_id}/result` | `GET` | Download `model.glb` (or `?variant=original` / speech output) once succeeded |
| `/v1/jobs/{job_id}/events` | `WS` | Stream real-time job progress and state transition events |
| `/v1/library` | `GET` / `POST` | List, inspect, export (`/v1/library/{entry_id}/exports`), or animate (`/v1/library/{entry_id}/walk`) saved models |
| `/v1/characters` | `GET` / `POST` / `PATCH` | Manage characters, packages, voice assignments, and synthesized phrases |
| `/v1/voices`, `/v1/speech-jobs`, `/v1/voice-previews` | `GET` / `POST` / `PATCH` / `DELETE` | Manage voices, generate previews, and run Qwen3-TTS speech jobs |

### <img src="docs/assets/model3d-heading.svg" alt="" width="24">Environment Variables Reference

<details>
<summary>Show all supported <code>MODEL3D_*</code> environment variables</summary>

| Variable | Default | Description |
| :--- | :--- | :--- |
| `MODEL3D_HOME` | `<repo>/data` | Data directory for `jobs/`, `library/`, `voices/`, `hf/`, `logs/`, and `settings.json` |
| `MODEL3D_HOST` | `127.0.0.1` | Loopback bind address for the engine (`localhost` or loopback IP only) |
| `MODEL3D_PORT` | `8765` | Engine TCP port number (`0`–`65535`) or `auto` to bind a free port |
| `MODEL3D_LAN_HOST` | *(unset)* | Optional LAN IP address to listen on alongside loopback (requires `MODEL3D_API_KEYS`) |
| `MODEL3D_API_KEYS` | *(empty)* | Comma-separated Bearer keys required for non-loopback requests (`Authorization: Bearer <key>`) |
| `MODEL3D_ALLOWED_ORIGINS` | *(empty)* | Comma-separated browser `Origin` URLs permitted to send `POST`/`DELETE` requests |
| `MODEL3D_GENERATOR` | `hunyuan` | Generator backend: `hunyuan` or `trellis2` |
| `MODEL3D_MODE` | *(auto)* | Force Hunyuan3D mode: `dual_gpu`, `single_gpu_resident`, `single_gpu_swap`, or `shape_only` |
| `MODEL3D_SHAPE_BUS` | *(auto)* | PCI bus ID for the Hunyuan3D shape GPU (must be set together with `MODEL3D_PAINT_BUS`) |
| `MODEL3D_PAINT_BUS` | *(auto)* | PCI bus ID for the Hunyuan3D paint GPU (must be set together with `MODEL3D_SHAPE_BUS`) |
| `MODEL3D_STAGE_TIMEOUT_S` | `900` | Maximum seconds a GPU stage worker may run a single task before being killed |
| `MODEL3D_HUNYUAN_DIR` | `<repo>/vendor/Hunyuan3D-2.1` | Override path to the vendored Hunyuan3D 2.1 checkout |
| `MODEL3D_UNIRIG_DIR` | `<repo>/vendor/UniRig` | Override path to the vendored UniRig checkout |
| `MODEL3D_TRELLIS_DIR` | `<repo>/vendor/TRELLIS.2` | Override path to the vendored TRELLIS.2 checkout |
| `MODEL3D_QWEN_TTS_DIR` | `<repo>/vendor/Qwen3-TTS` | Override path to the vendored Qwen3-TTS checkout |
| `MODEL3D_SETUP_CUDA_DIR` | `~/.local/share/model3d/cuda-13.2` | Override CUDA 13.2 toolkit installation path used by `scripts/setup/setup_repo.py` |

</details>

## <img src="docs/assets/model3d-heading.svg" alt="" width="30">Project Structure and Storage Paths

```text
Model3dCreation/
├── client/                  # PySide6 desktop app (MVVM), Three.js viewer, i18n, launch.sh
│   ├── scripts/             # test_system_python.sh, update_translations.sh
│   └── src/model3d_client/  # views/, viewmodels/, services/, setup/, viewer/, i18n/
├── contracts/               # Shared Pydantic models (jobs, events, health, library, characters, voices)
├── engine/                  # FastAPI + Uvicorn GPU server, stage runners, patches/
│   └── src/model3d_engine/  # api/, gpu/, jobs/, stages/, tools/
├── packaging/               # Debian .deb build scripts (packaging/deb/) and tests
├── scripts/                 # Platform setup scripts (scripts/setup/), verify_gpus.py, kit_assembly/
├── docs/userstories/        # Feature specifications, design rationale, and experiment reports
├── vendor/                  # Gitignored third-party checkouts populated by setup
└── data/                    # Gitignored runtime data populated at run/setup time
```

### <img src="docs/assets/model3d-heading.svg" alt="" width="24">Runtime Data and Configuration Paths

| Path | Purpose |
| :--- | :--- |
| `${XDG_CONFIG_HOME:-~/.config}/model3d/config.json` | Pointer file recording `install_dir` for `.deb` / wizard-managed installations |
| `<MODEL3D_HOME>/settings.json` | Desktop client preferences (including UI language `en` / `es`) |
| `<MODEL3D_HOME>/library/` | Saved 3D models, exported formats, characters, and voice phrases |
| `<MODEL3D_HOME>/jobs/` | Per-job inputs, intermediate meshes, and finished outputs |
| `<MODEL3D_HOME>/voices/` | Saved custom voices and reference samples |
| `<MODEL3D_HOME>/hf/` | Hugging Face model cache (`HF_HOME`) |
| `<MODEL3D_HOME>/logs/engine.log` | Combined stdout/stderr log for the client-managed engine process |
| `<MODEL3D_HOME>/setup-logs/` | Per-step installation logs written by `scripts/setup/setup_repo.py` |

## <img src="docs/assets/model3d-heading.svg" alt="" width="30">Development and Testing

Default test suites mock GPU workers and use a local fake FastAPI engine, so they run without model weights or physical GPUs:

```bash
# Run default unit and integration tests for each subproject
(cd contracts && uv run pytest)
(cd engine    && uv run pytest)
(cd client    && QT_QPA_PLATFORM=offscreen uv run pytest)
(cd packaging && uv run pytest)

# Build the shared contracts wheel/sdist
(cd contracts && uv build)

# Verify client tests against system apt PySide6 and pydantic (matches the .deb runtime)
client/scripts/test_system_python.sh
```

Opt-in hardware and display tests:

```bash
# Real GPU end-to-end tests (requires configured NVIDIA GPUs and downloaded weights)
(cd engine && uv run pytest -m gpu)
(cd client && uv run pytest -m gpu)

# QtWebEngine Three.js viewer tests (requires a real display)
(cd client && QT_QPA_PLATFORM=xcb uv run pytest -m webengine)
```

When updating user-facing strings in the desktop client, regenerate and compile the Spanish translation files (`model3d_es.ts` and `model3d_es.qm`):

```bash
client/scripts/update_translations.sh
```

For feature specifications, architecture notes, and experimental kit-assembly workflows, see [`docs/userstories/`](docs/userstories/) and [`scripts/kit_assembly/README.md`](scripts/kit_assembly/README.md).

## <img src="docs/assets/model3d-heading.svg" alt="" width="30">Troubleshooting and Platform Notes

- **Headless client tests fail to connect to display**: Prefix `pytest` with `QT_QPA_PLATFORM=offscreen` when running `client/` tests without an X11/Wayland session.
- **LAN engine startup exits with code `2`**: Setting `MODEL3D_LAN_HOST` requires at least one key in `MODEL3D_API_KEYS`, and `MODEL3D_HOST` must remain a loopback address.
- **TRELLIS.2 config validation errors**: `MODEL3D_MODE`, `MODEL3D_SHAPE_BUS`, and `MODEL3D_PAINT_BUS` apply only when `MODEL3D_GENERATOR=hunyuan`; unset them when running `MODEL3D_GENERATOR=trellis2`.
- **Cross-OS `.venv` mismatch on shared drives**: `setup-ubuntu.sh` and `setup-windows.ps1` refuse to delete a `.venv` created by another operating system (`client/.venv/Scripts` vs `client/.venv/bin`); remove or move the foreign `.venv` manually and re-run setup.
- **macOS and Windows GPU generation**: `engine/pyproject.toml` currently restricts the engine environment to `linux` `x86_64`. On macOS and Windows, setup installs the desktop client only.
- **Existing `.deb` install pointer when developing from a checkout**: If `~/.config/model3d/config.json` points to another install folder, launch with `XDG_CONFIG_HOME="$PWD/data/repo-xdg-config"` so the checkout runs against its own `data/` and `engine/.venv`.

## <img src="docs/assets/model3d-heading.svg" alt="" width="30">Support and Contributing

- **Issues and questions**: Report bugs or request features in the [GitHub issue tracker](https://github.com/ronald32acunadev/Model3dCreation/issues).
- **Maintainer**: Ronald Daniel Acuña Arias (`@ronald32acunadev`).
- **Contributions**: Pull requests are welcome. Follow the repository guidelines in [`AGENTS.md`](AGENTS.md): use Conventional Commits (for example, `fix(client): handle a missing model`), add focused regression tests that run without requiring a GPU, include screenshots for visible UI changes, and keep generated outputs, model weights, and local settings out of commits.
