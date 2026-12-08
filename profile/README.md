# Flaming Chicken

Collaborative engineering workspace for Spodeian projects.

## Repositories

### Public Projects (Upstream on Spodeian)

These repositories mirror `Spodeian/*`. Open issues and pull requests directly on the upstream `Spodeian` repository:

| Project | Fork | Upstream (Issues & PRs) |
|---|---|---|
| `spodeian-core` | [Flaming-Chicken/spodeian-core](https://github.com/Flaming-Chicken/spodeian-core) | [Spodeian/spodeian-core](https://github.com/Spodeian/spodeian-core) |
| `efficient-egui-template` | [Flaming-Chicken/efficient-egui-template](https://github.com/Flaming-Chicken/efficient-egui-template) | [Spodeian/efficient-egui-template](https://github.com/Spodeian/efficient-egui-template) |
| `efficient-leptos-template` | [Flaming-Chicken/efficient-leptos-template](https://github.com/Flaming-Chicken/efficient-leptos-template) | [Spodeian/efficient-leptos-template](https://github.com/Spodeian/efficient-leptos-template) |

> **Note:** [`efficient-leptos-edge-template`](https://github.com/Flaming-Chicken/efficient-leptos-edge-template) is **archived** and replaced by `efficient-leptos-template` edge mode (`cargo generate ... -d include_tauri_desktop=false`).

### Private / Member Projects (Collaborate in Flaming Chicken)

Upstream `Spodeian` mirrors for these repositories are private, so issues and pull requests happen directly here in `Flaming-Chicken`:

| Project | Repository | Scope |
|---|---|---|
| `RainAI` | [Flaming-Chicken/RainAI](https://github.com/Flaming-Chicken/RainAI) | Real-time neural spatial soundscape synthesis studio (Rust, WebGPU, WASM) |
| `algebra-engine` | [Flaming-Chicken/algebra-engine](https://github.com/Flaming-Chicken/algebra-engine) | Unified Rust Algebra Engine (URAE): symbolic CAS, rewriting, LP, ODE/PDE |
| `Risky-Business` | [Flaming-Chicken/Risky-Business](https://github.com/Flaming-Chicken/Risky-Business) | Quantitative factor trading, cross-sectional engine, offline AI alpha, backtesting |

## Member Quick Start

1. **Target `dev`** for all pull requests (`main` is reserved for reviewed releases).
2. **Enable local git hooks & CI** once per clone:
   ```bash
   git config core.hooksPath .githooks
   bash tools/local-ci.sh
   ```
3. **Sign off commits** (`git commit -s`) — DCO sign-off is required across the organisation.
4. **Need help or want to discuss ideas?** Start a thread in [Flaming-Chicken/Meta Discussions](https://github.com/Flaming-Chicken/Meta/discussions).
