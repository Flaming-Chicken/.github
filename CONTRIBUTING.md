# Contributing to Flaming Chicken

Thank you for contributing to Flaming Chicken projects!

## Where to Open Issues & Pull Requests

- **Public projects** (`spodeian-core`, `efficient-egui-template`, `efficient-leptos-template`):
  Open issues and pull requests upstream on [`github.com/Spodeian`](https://github.com/Spodeian).
- **Private / member projects** (`RainAI`, `algebra-engine`, `Risky-Business`):
  Upstream `Spodeian` repos are private, so open issues and pull requests directly in the corresponding `Flaming-Chicken` repository.

## Branching & Pull Requests

- Target the `dev` branch for all pull requests (`main` is reserved for reviewed releases).
- Keep PRs focused, small, and linked to an issue or [Meta discussion](https://github.com/Flaming-Chicken/Meta/discussions) when relevant.

## Local Checks & CI

Checks run locally before pushing; GitHub Actions only repeats checks on `main` (and is not available on private repos on the Free plan).

Run once per clone:

```bash
git config core.hooksPath .githooks   # blocks pushing unchecked commits to main
bash tools/local-ci.sh                # runs checks and records the result for HEAD
```

Standard Rust checks run across repositories:

```bash
cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --workspace
cargo test --workspace
```

## Sign-off & Licensing (DCO / CLA)

- **DCO sign-off is required:** Commit with `git commit -s` so each commit includes a `Signed-off-by: Name <email>` trailer.
- **License & CLA:** Repositories are governed by each repo's `LICENSE.md` and `CONTRIBUTING.md` (typically **PolyForm Noncommercial 1.0.0** and the Spodeian Noncommercial Contributor Agreement). By submitting a contribution, you certify you have the right to grant those terms.
