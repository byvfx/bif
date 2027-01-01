# BIF

[![CI/CD](https://github.com/byvfx/bif/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/byvfx/bif/actions/workflows/ci.yml)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20BIF-ff5e5b?logo=ko-fi&logoColor=white)](https://ko-fi.com/byvfx)

> USD Orchestration Tool for VFX. Compose layers. Instance massively. Render.

![Animal Logic's ALab scene, textured, in BIF's Vulkan viewport](assets/screenshots/alabs_vulkan_texture_clean.png)

*Animal Logic's ALab USD scene in BIF's Vulkan viewport.*

**[Documentation](https://byvfx.github.io/bif/)** · **[Download for Windows](https://github.com/byvfx/bif/releases/latest)** · **[Build from source](#building-from-source)**

---

## What is BIF?

BIF is a USD orchestration tool for VFX — open a USD stage, browse the layer stack, pick your working layer, scatter and instance geometry, override materials, and render production-quality images. All edits author clean USD opinions directly.

Built from scratch in Rust with a USD-native pipeline. Inspired by Katana's layer awareness and Houdini's procedural power, in one tool.

**BIF is not** a general-purpose 3D package. It doesn't model, rig, or animate. It orchestrates scenes authored in Houdini, Maya, or Blender — composing, overriding, instancing, and rendering them.

---

## Features

| Feature | Description |
|---------|-------------|
| **USD-Native** | Full C++ bridge — USDA/USDC, references, payloads, deferred loading |
| **Massive Instancing** | 10K-1M instances with GPU LOD culling |
| **Dual Rendering** | Vulkan viewport (60 FPS) + Ivar CPU path tracer (OpenPBR Surface v1.1) |
| **Node Graph** | 13 node types — scatter, instance, export, cache, graft |
| **Materials** | OpenPBR + UsdPreviewSurface + MaterialX import |
| **Batch Render** | EXR sequences with AOVs, camera animation, OIDN denoising |
| **Persistence** | .bif/.bifa project files, auto/manual eval modes, cache nodes |
| **Embree 4** | Production ray tracing with subdivision surfaces |
| **HDRI Lighting** | GPU-computed IBL (irradiance + prefiltered + BRDF LUT) |
| **USD Export** | Round-trip with dual material export (UsdPreviewSurface + OpenPBR MaterialX) |

---

## Quick Start

```bash
# Qt shell
. .\setup_qt_env.ps1
cargo run -p bif_viewer

# Same shell, with USD scene support
. .\setup_usd_env.ps1
cargo run -p bif_viewer

# Optional features
cargo build --features oidn    # Intel OIDN denoising
cargo build --features oiio    # OpenImageIO .tx conversion
cargo run -p bif_viewer --features oiio,oidn  # Viewer with OIIO + OIDN
```

### Viewport Controls

| Input | Action |
|-------|--------|
| Left drag | Orbit |
| Middle drag | Pan |
| Scroll | Dolly |
| WASD + QE | Fly |
| F | Frame selection |

---

## Architecture

```text
bif/
├── crates/
│   ├── bif_math/       # Vec3, Ray, AABB, Camera, Transform
│   ├── bif_core/       # Scene graph, USD bridge, materials, textures
│   ├── bif_renderer/   # "Ivar" CPU path tracer (Embree, OpenPBR)
│   ├── bif_viewport/   # GPU viewport + interaction engine
│   ├── bif_viewer/     # Thin entry point (main.rs) → bif_qt::run()
│   ├── bif_maketx/     # Standalone .tx converter
│   └── bif_qt/         # Qt 6 shell (cxx-qt, docks, panels)
├── cpp/usd_bridge/     # C++ FFI to Pixar USD
└── benchmarks/         # bif_perf performance harness
```

---

## Stats

| Metric | Value |
|--------|-------|
| Rust LOC | ~74,000 |
| Tests | 700+ |
| Node types | 13 |
| Viewport FPS | 60+ (VSync) |
| Max instances | 1M+ with LOD |
| Embree BVH build | 28ms |

---

## Tech Stack

**Rust** · Qt 6.8 + cxx-qt · wgpu 22 (Vulkan/DX12/Metal) · Intel Embree 4 · Pixar USD 25.11 (C++) · glam (SIMD) · OpenImageIO (optional) · Intel OIDN (optional)

---

## Performance Benchmarking (bif_perf)

Modular USD performance metrics, best-practice auditing, and cross-tool comparison.

```bash
. .\setup_usd_env.ps1

cargo run -p bif_perf -- list                          # show metrics, scenes, targets
cargo run -p bif_perf -- run all -n 10                 # quick test, all local scenes
cargo run -p bif_perf -- run medium -n 50 --save       # save YAML to benchmarks/results/
cargo run -p bif_perf -- run assets/scene.usdc -n 100  # specific file
cargo run -p bif_perf -- run all --metrics stage_open,full_load -f yaml
cargo run -p bif_perf -- audit assets/scene.usdc       # maxperf.html best-practice checks
cargo run -p bif_perf -- compare baseline.yaml current.yaml  # regression detection
cargo run -p bif_perf -- download                      # show missing official USD assets
```

**Flags:** `-n` iterations, `-w` warmup, `-t` target (bif/usdview/houdini), `-f` format (terminal/yaml/csv), `-o` file, `--save`, `-m` metric filter

**Custom scenes:** Edit `benchmarks/src/scenes/mod.rs` or pass any USD path directly.

---

## Roadmap

See **[GitHub Milestones](https://github.com/byvfx/bif/milestones)** for the full roadmap.

| Version | Theme |
|------|-------|
| v0.16.9 | First working Windows release CI *(latest, 2026-06-04)* |
| v0.17.0 | Node Graph Parity *(next)* |
| v0.17.5 | Viewport performance |
| v0.18.0 | Scene Authoring — layer-aware USD editing, round-trip |
| v0.19.0 | MaterialX integration |
| v0.20.0 | Volumes / OpenVDB |
| ... | [Full roadmap](https://github.com/byvfx/bif/milestones) |

---

## Building from Source

### Prerequisites

- Rust 1.86+ ([rustup](https://rustup.rs/))
- Visual Studio 2022 C++ workload (Windows) or cmake + pkg-config (Linux)
- Pixar USD 25.11 (for USD features)

```bash
git clone https://github.com/byvfx/bif.git
cd bif
cargo build
cargo test
```

See **[CLAUDE.md](CLAUDE.md)** for detailed build instructions and feature flags.

---

## Documentation

| Doc | Description |
|-----|-------------|
| [BIF docs](https://byvfx.github.io/bif/) | Manual and USD reference |
| [CHANGELOG.md](CHANGELOG.md) | Release notes |
| [HOUDINI_EXPORT.md](docs/archive/HOUDINI_EXPORT.md) | USD export best practices |
| [devlog/](devlog/) | Session-by-session development logs |

---

## Contributing

BIF is in active development. No contributions at this time, but feel free to open issues.

---

## Related projects

- [Floki](https://github.com/byvfx/floki) — Inspect multilayer EXR renders and compare passes.
- [Bjorn](https://github.com/byvfx/bjorn) — Coordinate VFX tasks across OpenUSD, Blender, Nuke, and ComfyUI.

[More experiments and software](https://byvfx.github.io/)

## License

Copyright (C) Brandon Young.

Licensed under the [GNU Affero General Public License v3.0 or later](LICENSE) (AGPL-3.0-or-later).
You may use, change and share it, commercially too, provided that whatever you distribute, or run
for others over a network, with this code in it is released under the same licence, with its source.

Releases made before 2026-12-30 were under the MIT licence, and those copies stay MIT.

Commercial licences, for use in a closed-source product or service, are available: contact
Brandon Young through [byvfx.com](https://byvfx.com).

## Acknowledgments

Inspired by **Isotropix Clarisse**, **Foundry Katana**, and **Image Engine Gaffer**. Built with Rust, Qt 6, wgpu, USD, and Embree.
