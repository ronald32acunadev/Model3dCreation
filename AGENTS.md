# Repository Guidelines

## Project Structure

- `client/src/model3d_client/` contains the PySide6 desktop app. Its `viewer/` directory holds the embedded 3D viewer and bundled JavaScript assets.
- `engine/src/model3d_engine/` contains the generation engine and GPU pipelines. Keep hardware-specific code in the engine rather than the client.
- `contracts/src/model3d_contracts/` contains the shared Pydantic models. Check both client and engine behavior when changing a shared model.
- Each Python project keeps tests in its own `tests/` directory. Platform setup scripts live in `scripts/setup/`, Debian packaging in `packaging/deb/`, and feature specifications in `docs/userstories/`.

## Development Commands

Use Python 3.11 and run `uv` from the relevant project directory. Run these examples from the repository root:

- `(cd client && uv run python -m model3d_client)` starts the desktop app.
- `(cd engine && uv run python -m model3d_engine)` starts the engine. Prepare its Linux/CUDA environment and vendor dependencies with the setup tooling first.
- `(cd contracts && uv build)` builds the shared contracts distribution.
- `(cd client && uv run pytest)` runs the default client suite. Repeat from `contracts/`, `engine/`, or `packaging/` for changes in those projects.

## Style and Testing

Use four-space Python indentation, `snake_case` for functions and modules, and `PascalCase` for classes. Match the surrounding code. Name pytest modules `test_*.py` and test functions `test_*`. Prefer focused regression tests that can run without a model or GPU. Default client tests use offscreen Qt and exclude `gpu` and `webengine`; default engine tests exclude `gpu`. Run GPU tests explicitly with `uv run pytest -m gpu` on a configured host. Run WebEngine tests with `QT_QPA_PLATFORM=xcb uv run pytest -m webengine` from `client/` on a real display.

## Commits and Pull Requests

Use Conventional Commits, for example `fix(client): handle a missing model`. In the PR, explain the user-visible behavior, link the relevant issue or user story when available, and list the checks you ran. Include screenshots for visible UI changes. Keep generated outputs, model weights, and local settings out of commits.
