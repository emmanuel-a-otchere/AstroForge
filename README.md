# AstroForge
A cross-platform app that turns raw smart-telescope data into publication-ready deep-sky images through an interactive, AI-augmented pipeline.

**Automated, AI-augmented astrophotography processing for the smart telescope era.**

## The Origin
This project began as a solo endeavor driven by my personal hobby. As an hobbist astrophotographer using modern smart telescopes (Dwarf, Seestar, iPhone ...), I constantly navigated the frustrating gap between basic native stacking apps and highly complex professional software. AstroForge is the tool I wanted to exist: a bridge between one-click simplicity and expert-level control, built specifically for the unique quirks of modern automated hardware.

## Unique Positioning
How does AstroForge compare to existing solutions in the astrophotography ecosystem?

* **Professional Closed Source (e.g., PixInsight):** Unmatched power and flexibility; however, it carries a steep learning curve, high financial cost, and requires heavy manual workflow overhead.
* **Traditional Open Source (e.g., Siril, DeepSkyStacker):** Fantastic calibration and stacking engines; yet, they often require exporting to general-purpose photo editors for final polishing and lack integrated, modern AI restoration models.
* **Native Smart Telescope Apps:** Provide instant gratification and ease of use; but they operate as locked black boxes, failing to support advanced narrowband compositions, custom AI enhancement, or expert parameter tweaking.
* **The AstroForge Advantage:** Purpose-built for the modern smart telescope output. It natively handles raw Bayer PNG and JPG files without relying on missing metadata, features a lightweight AI-augmented processing graph, and scales its interface from beginner-friendly wizards to expert parameter panels. Furthermore, it is explicitly engineered to run advanced AI models on modest 4GB to 8GB RAM systems.

![Screenshot](https://raw.githubusercontent.com/emmanuel-a-otchere/AstroForge/main/screen.png)

## Core Capabilities
* **Intelligent Ingestion:** Automatically detects raw Bayer patterns in FITS, DNG, PNG, and JPG formats using statistical analysis and autocorrelation when camera metadata is absent.
* **Target-Aware Routing:** Dynamically switches between deep-sky stacking and planetary lucky-imaging pipelines based on exposure time and frame count heuristics.
* **Narrowband Composition:** Seamlessly extracts and combines Ha, OIII, and SII channels from OSC sensors into HOO, SHO, or custom palettes.
* **AI Model Hub:** Integrates lightweight, tile-based models like SwinIR for denoising and super-resolution, alongside Deep Image Prior for zero-shot deconvolution. 
* **Interactive Pipeline:** Every processing stage offers a preview dialog. Users can choose a global verbosity level: Auto for beginners; Confirm for intermediates; and Manual for experts.
* **Recipe Sharing:** Exports sanitized JSON sidecar files, allowing users to share exact processing workflows and parameter sets with the community.

## Forward-Looking Vision and Delivery
AstroForge is designed to evolve alongside hardware capabilities and community needs. 

* **Primary Delivery:** A lightweight, cross-platform desktop application built on Tauri and Rust. This ensures a tiny memory footprint, native GPU access, and avoids the heavy overhead of Electron-based frameworks.
* **Headless and CLI Modes:** Future support for command-line execution is planned to enable automated processing on remote observatories, Raspberry Pi setups, and cloud instances.
* **Plugin Ecosystem:** Future architecture will support Python and WASM plugins; this will allow the community to add custom calibration steps, experimental AI models, or direct integrations with telescope control software.
* **Community Model Training:** As the project grows, we intend to release open datasets and training scripts, allowing users to fine-tune restoration models on their specific camera sensors and local light pollution conditions.

## Call for Contributions
While this started as a solo hobby project, building a robust astrophotography engine requires a community. Contributions are highly encouraged and welcomed across all skill levels!

* **Test Data:** Donate your raw smart telescope sessions (especially unusual PNG and JPG raw Bayer files) to help train and test our ingestion heuristics.
* **AI Optimization:** Help quantize, prune, and optimize ONNX models to run smoothly on low-memory integrated GPUs.
* **Frontend and UX:** Assist in designing intuitive Svelte-based wizard dialogs, interactive histogram tools, and live-preview canvases.
* **Backend Engineering:** Contribute to the Rust-based DAG orchestrator, FITS parsing, and high-performance image math routines.
* **Documentation and Translation:** Help write user guides, document the pipeline stages, and translate the interface for the global astrophotography community.

## Documentation

AstroForge's architecture is established by a sequence of Change Requests. Each one answers a distinct question.

* **[CR-01 — Product & UX Foundation](docs/specs/):** How should AstroForge work? The product journey, the three user modes (Auto / Guided / Expert), and the principle that the image is the primary object.
* **[CR-02 — Project, Session & Artifact Architecture](docs/CR-02-PROJECT-SESSION-ARTIFACT-ARCHITECTURE.md):** What does AstroForge own and remember? The durable Project / Session / Pipeline Run / Artifact / Image Version / Export hierarchy. SQLite for lineage, content-addressed filesystem for artifacts.
* **[CR-03 — Application Shell & Studio Workspace](docs/CR-03-APPLICATION-SHELL-STUDIO.md):** How does the user interact with the persistent model? The two navigation contexts (Application and Studio), the three-zone workspace, AI as intelligence throughout the workflow.
* **[CR-04 — Intelligent Import, Session Understanding & Target Detection](docs/CR-04-INTELLIGENT-IMPORT.md):** How does AstroForge understand what the user has given it? Drop-folder scan, metadata extraction, frame classification, target/session grouping, deep-sky vs planetary routing, narrowband detection, and a recommendation engine with explicit confidence + evidence + user override.
* **[CR-05 — Intelligent Processing Workspace & Adaptive Pipeline Execution](docs/CR-05-INTELLIGENT-PROCESSING.md):** How does AstroForge turn a Session Understanding into a real, observable processing experience? Human-readable pipelines, Auto / Guided / Expert modes, preview-before-commit, checkpoints with visible recovery, quality feedback loop, branching, resource-aware execution, and explainable AI boundaries.

New visitors: start with **[docs/ORIENTATION.md](docs/ORIENTATION.md)** for a plain-language summary of how these CRs fit together.

For the durable data model, the application shell, the intelligent import, and the intelligent processing implementation plans: `docs/plans/`.

For small clean-up work that should land as standalone PRs (wizard dead code, ingest/import-scan consolidation): `docs/HOUSEKEEPING.md`.

## Getting Started

AstroForge is a [Tauri 2](https://tauri.app) app: a Rust workspace (three crates) behind a Svelte 5 + TypeScript frontend.

### Prerequisites

- **Rust 1.98.1** — the repo pins the toolchain in [`rust-toolchain.toml`](rust-toolchain.toml); install via [rustup](https://rustup.rs) and it will be picked up automatically.
- **Node.js 22+** with pnpm 10 (`corepack enable`).
- Platform webview dependencies:
  - **Linux (Debian/Ubuntu):** `libgtk-3-dev`, `libwebkit2gtk-4.1-dev`, `libappindicator3-dev`, `librsvg2-dev` (the same list CI installs in [`.github/workflows/ci.yml`](.github/workflows/ci.yml))
  - **macOS:** Xcode Command Line Tools (`xcode-select --install`)
  - **Windows:** [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) (pre-installed on Windows 10/11) and the MSVC build tools (bundled with Visual Studio Build Tools / rustup's default `x86_64-pc-windows-msvc` target)

### Build & run

**Native egui app** (the migration target — see
[`docs/EGUI_MIGRATION.md`](docs/EGUI_MIGRATION.md); shares the same data
directory as the Tauri app):

```bash
cargo run -p astroforge-ui
```

**Tauri + Vue app** (the shipping front-end; the Vue tree in `src-vite/`):

```bash
pnpm --dir src-vite install   # frontend dependencies
npm run tauri dev             # launch the desktop app in dev mode (Vite on port 3580 + Rust shell)
```

For a production build (installers land in `src-tauri/target/release/bundle/`):

```bash
npm run tauri build   # bundles src-vite/dist via src-tauri/tauri.conf.json
```

### Tests

```bash
pnpm --dir src-vite test           # frontend unit tests (node --test)
cargo test --workspace             # Rust unit + integration tests (incl. egui crates)
cargo clippy --workspace --all-targets -- -D warnings
python3 scripts/parity_audit.py    # egui api vs Tauri command parity (CI-gated)
```

CI runs all of the above on Linux, macOS, and Windows ([`ci.yml`](.github/workflows/ci.yml)).

### Orientation for contributors

- Start with [`docs/ORIENTATION.md`](docs/ORIENTATION.md) for the plain-language architecture summary, and [`CONTRIBUTING.md`](CONTRIBUTING.md) for the spec-driven workflow.
- Work happens in one-slice-per-PR tranches (see the `docs/plans/` CR plans for the pattern). Good first slices are small, CI-green, and reference an issue or plan doc.
- Housekeeping items suitable for standalone PRs are listed in [`docs/HOUSEKEEPING.md`](docs/HOUSEKEEPING.md).

## License
Licensed under **MIT OR Apache-2.0** at your option — see [`LICENSE-MIT`](LICENSE-MIT) and [`LICENSE-APACHE`](LICENSE-APACHE). This matches the `license` field already declared in the Rust workspace manifest.

**Bundled AI models:** the builtin ONNX kernels shipped under `crates/astroforge-ai/models/builtin/` are generated in-repo by `scripts/generate_builtin_models.py` and carry the same dual license; their SHA-256 digests and per-model license are pinned in [`MANIFEST.json`](crates/astroforge-ai/models/builtin/MANIFEST.json) and verified in CI. Any third-party model added to the bundle must be recorded there with a permissive license and a pinned digest before release.
