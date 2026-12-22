# GitHub Repository Branding and Icon Refresh

Status: US-01..US-03 approved 2026-12-22 ("SI todas de una"). US-02 and US-03 complete; US-01 blocked on AC-03 by pre-existing non-executable mode (`100644`) on `packaging/deb/build.sh` (direct `bash packaging/deb/build.sh` verified).
Execution mode: All stories.
Target repository: `ronald32acunadev/Model3dCreation`.
Branch: `feature/github-branding`.

## Context

Request summary: Update the GitHub repository description and relevant documentation, replace the application icon with the new user-supplied minimalist icon, and align README title accents and visual colors with the icon's palette (replacing black with off-white/cool gray) in a coherent style inspired by `Gentleman-Programming/gentle-ai` and `projectsetup`.

Confirmed repository facts:
- Current GitHub metadata (`gh repo view ronald32acunadev/Model3dCreation`): `description` is empty, `homepageUrl` is empty, and `repositoryTopics` is `null`.
- Current icon: `packaging/deb/model3d.svg` (packaged to `/usr/share/icons/hicolor/scalable/apps/model3d.svg` by `packaging/deb/build.sh` and checked by `packaging/tests/test_build_deb.py`), also displayed in `README.md`.
- User-supplied icon: 1024 × 1024 JPEG depicting a dark charcoal squircle (`#111216` outer canvas, `#2e3136` squircle surface), a faceted isometric indigo cube (`#a5b1f9` top, `#6365ec` left, `#4138c7` right), a recessed cool-gray 2D plane, a 3-node off-white rig axis, and 2 concentric soundwave arcs.
- Desktop Material Dark palette (`client/src/model3d_client/views/theme.py`): `#141518` background, `#1e1f24` surface, `#383b44` border, `#6366f1` primary, `#4f46e5` hover, `#4338ca` pressed, `#f1f2f6` off-white text, `#9aa0a6` cool-gray secondary text.
- Documentation gap spotted: `docs/Api/README.md` exists (added in `67dd313`) but is not yet linked from the API section of `README.md`.

Shared branding palette (derived from the supplied icon and `theme.py`; no pure black text or strokes):
- Primary indigo: `#6366f1`
- Luminous periwinkle highlight: `#a5b4fc`
- Deep royal indigo accent: `#4338ca`
- Off-white contrast: `#f1f2f6`
- Cool silver-gray neutral: `#9aa0a6`

Exclusions:
- Skill-invocation response coloring does not apply to `Model3dCreation` because this repository defines no agent skills (Pumba skill response styling lives in `projectsetup`).
- No repository rename, visibility change, account avatar update, pull request creation, or merge to `main`.
- GitHub does not provide a public REST/CLI endpoint for uploading repository social preview images; `US-01` prepares the verified `1280 × 640` asset and reports the exact manual upload step (`Settings → General → Social preview`).

---

## US-01: Update project icon assets and Debian desktop icon

**Status: Blocked (AC-01 and AC-02 passed; AC-03 blocked by pre-existing `100644` file mode on `packaging/deb/build.sh`).** Commit: `1f96fa8`.

As a visitor and desktop user, I want the repository and Linux `.deb` package to use the new minimalist Model3D icon and a ready-to-upload GitHub social preview, so that the project has a consistent visual identity everywhere.

Dependencies: User-supplied 1024 × 1024 icon image and existing `packaging/` test suite.
Exclusions: Uploading the social preview via browser settings (reported as manual step due to GitHub API limitation).

Acceptance criteria:
- **US-01 / AC-01:** `docs/assets/model3d-logo.jpg` is created from the supplied icon as a clean, non-distorted square image (512 × 512) suitable for the README header, and `docs/assets/model3d-social.jpg` is created at exact dimensions `1280 × 640`, under 1 MB, showing the full centered icon on a matching `#111216` dark background with zero cropping.
- **US-01 / AC-02:** `packaging/deb/model3d.svg` is updated to a valid, self-contained scalable SVG matching the new minimalist icon design (dark charcoal squircle with subtle graphite rim, faceted indigo isometric cube, cool-gray 2D base plane, 3-node off-white rig axis, and 2 concentric soundwave arcs) without black-on-dark legibility loss.
- **US-01 / AC-03:** Running `(cd packaging && uv run pytest)` passes with zero failures, confirming the `.deb` build continues to package `model3d.svg` to `/usr/share/icons/hicolor/scalable/apps/model3d.svg` and keeps `Icon=model3d`.

---

## US-02: Update GitHub repository description and topics

**Status: Complete.** (Remote GitHub repository metadata updated directly via `gh repo edit`.)

As a visitor browsing or searching GitHub, I want the `ronald32acunadev/Model3dCreation` About section to have a clear English description and accurate topics, so that I immediately understand the app's capabilities and tech stack.

Dependencies: Authenticated `gh` CLI with write access to `ronald32acunadev/Model3dCreation`.
Exclusions: Homepage URL changes, repository rename, visibility changes.

Proposed metadata (grounded in `README.md`, `CLAUDE.md`, and `docs/`):
- **Description:** `Local PySide6 desktop app and FastAPI GPU engine turning 2D images into textured, rigged 3D models with local character voices.`
- **Topics (12):** `3d-modeling`, `image-to-3d`, `pyside6`, `fastapi`, `cuda`, `hunyuan3d`, `trellis`, `unirig`, `rigging`, `text-to-speech`, `qwen-tts`, `linux-desktop`

Acceptance criteria:
- **US-02 / AC-01:** Updating metadata via `gh repo edit` sets the exact approved description and all 12 topics on `ronald32acunadev/Model3dCreation`, verified by `gh repo view ronald32acunadev/Model3dCreation --json description,homepageUrl,repositoryTopics`.
- **US-02 / AC-02:** `homepageUrl` and unrelated repository settings remain unchanged, and every topic corresponds to a documented component or capability in the repository.

---

## US-03: Align README headings and visual palette with the new icon

**Status: Complete.**

As a reader of `README.md`, I want the centered logo, badges, Mermaid diagram, and section headings to reflect the new icon's indigo, periwinkle, off-white, and cool-gray palette while keeping the rest of the documentation clean and readable in both light and dark GitHub themes.

Dependencies: `US-01` (`docs/assets/model3d-logo.jpg`). Independent of `US-02`.
Exclusions: Translating `README.md` into another language (only `README.md` exists); styling non-heading body text or tables with raw CSS/HTML.

Acceptance criteria:
- **US-03 / AC-01:** `docs/assets/model3d-heading.svg` is created as a compact GitHub-safe SVG accent using only the icon-derived palette (`#6366f1`, `#a5b4fc`, `#f1f2f6`, `#9aa0a6`, no black) and is applied consistently to `README.md` headings (`#`, `##`, `###`) without altering heading hierarchy or introducing `<style>` / inline CSS.
- **US-03 / AC-02:** The centered README header uses `docs/assets/model3d-logo.jpg` (`width="120"`) with descriptive alt text; badges and the Mermaid `themeVariables` block use colors traced directly to the icon and `client/src/model3d_client/views/theme.py`.
- **US-03 / AC-03:** The API section links to `docs/Api/README.md`, every relative file/image link in `README.md` resolves on disk, every Table of Contents anchor matches its heading, and the Mermaid diagram parses cleanly (or manual-only check is explicitly reported if `mmdc` is unavailable).
- **US-03 / AC-04:** All non-heading technical documentation (commands, flags, environment variables, package versions, paths) remains accurate against repository manifests and scripts, and the `update-readme` best-practices checklist is verified.

---

## QA Evidence and Traceability

Documentation, visual assets, and repository metadata only. Automated verification covers the existing `packaging/` test suite (`US-01 / AC-03`); visual, structural, and GitHub metadata criteria use reproducible CLI and file checks.

| Story / criterion or change-related regression risk | Test file and test name, or reproducible manual procedure | Observed result and evidence |
| --- | --- | --- |
| `US-01 / AC-01` | Inspect `docs/assets/model3d-logo.jpg` and `docs/assets/model3d-social.jpg` via Python Pillow for exact dimensions, aspect ratio, file size (< 1 MB), and edge background color (`#111216`). | **Passed.** `model3d-logo.jpg`: `512 × 512`, `28,697` bytes; `model3d-social.jpg`: `1280 × 640`, `28,676` bytes (< 1 MB), edge pixel `(17, 18, 22)` (`#111216`), visually verified with zero cropping. |
| `US-01 / AC-02` | Validate `packaging/deb/model3d.svg` as well-formed XML/SVG (`xml.etree.ElementTree`) and visually inspect rendered SVG geometry and palette. | **Passed.** Valid XML/SVG; rendered to 256 × 256 PNG via `PySide6.QtSvg.QSvgRenderer` and visually verified against the supplied icon. |
| `US-01 / AC-03` | Run `(cd packaging && uv run pytest)` to confirm `.deb` icon packaging and `.desktop` entry checks pass. | **Blocked (pre-existing repo issue).** `uv run pytest` failed at fixture setup (`PermissionError: [Errno 13] Permission denied: packaging/deb/build.sh`) because `packaging/deb/build.sh` is tracked as `100644` on `main`. Direct build check `UV_BINARY="$(command -v uv)" bash packaging/deb/build.sh --out "$TMPDIR"` succeeded (`model3d_0.2.0_amd64.deb`), and `dpkg-deb` + `diff -u` confirmed `./usr/share/icons/hicolor/scalable/apps/model3d.svg` matches `packaging/deb/model3d.svg` verbatim alongside `model3d.desktop`. |
| `US-02 / AC-01` | Run `gh repo view ronald32acunadev/Model3dCreation --json description,homepageUrl,repositoryTopics` and compare against approved metadata. | **Passed.** Verified exact approved description and all 12 topics live on `ronald32acunadev/Model3dCreation`. |
| `US-02 / AC-02` | Confirm `homepageUrl` unchanged and map each topic to verified repository files. | **Passed.** `homepageUrl` remained `""`; all 12 topics map to documented components (`client/`, `engine/`, `packaging/`, `README.md`). |
| `US-03 / AC-01` | Validate `docs/assets/model3d-heading.svg` XML and palette; verify heading accents appear on headings only with no `<style>` or `style=""` attributes in `README.md`. | **Passed.** Valid XML/SVG using `#6366f1`, `#a5b4fc`, `#4338ca`, `#f1f2f6`, `#9aa0a6` (no black); rendered on GitHub Dark (`#0d1117`) and Light (`#ffffff`) backgrounds via `QtSvg` and visually checked. Applied to all 19 headings (1 H1, 9 H2, 9 H3) with zero `<style>` or `style=` attributes. |
| `US-03 / AC-02` | Inspect `README.md` header image path, alt text, badge hex colors, and Mermaid `themeVariables` against `theme.py` and the icon palette. | **Passed.** Header uses `docs/assets/model3d-logo.jpg` (`width="120"`) with alt text; badges use `#6366f1` / `#4338ca`; Mermaid `init` JSON parses cleanly with `#6366f1`, `#f1f2f6`, `#a5b4fc`, `#9aa0a6`. |
| `US-03 / AC-03` | Run a verification script checking all relative paths, image paths, `docs/Api/README.md` link, and TOC heading anchors in `README.md`; check Mermaid syntax. | **Passed (Mermaid CLI manual-only).** 0 missing paths, 0 broken anchors, 0 unlabeled code fences, `docs/Api/README.md` linked, 19,846 bytes (< 500 KiB). `mmdc` is not installed locally so live Mermaid CLI rendering is manual-only. |
| `US-03 / AC-04` | Cross-check package versions (`pyproject.toml`), scripts, and `update-readme` best-practices checklist items (`C1–C7`, `S1–S5`, `L1–L7`). | **Passed (`S4` gap noted).** All 4 `pyproject.toml` versions and Python requirements match `README.md`; `C1–C6`, `S1–S3`, `S5`, `L1–L6` pass; `C7`, `L7` n/a; `S4` gap: repository has no `LICENSE` file. |
