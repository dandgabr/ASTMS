# ASTMS

ASTMS is a Rust project in the early design stage. This repository is where contributors discuss the problems ASTMS could address, evaluate proposals, and establish the development workflow.

## Project status

The repository contains a minimal Cargo package and automated checks. The problem statement, requirements, public interfaces, and architecture are open for discussion.

## Getting started

Install [Rust with rustup](https://rustup.rs/), then run these commands from the repository root:

```sh
cargo build --locked
cargo test --locked
```

The root `Cargo.toml` defines the package, `Cargo.lock` records dependency resolution, and `src/lib.rs` is the library entry point. As the project grows, use `src/main.rs` or `src/bin/` for executables, `tests/` for integration tests, `examples/` for runnable examples, and `benches/` for benchmarks. See the [Cargo package layout](https://doc.rust-lang.org/cargo/guide/project-layout.html).

## Participate

- Start with the [contribution guide](CONTRIBUTING.md) and [code of conduct](CODE_OF_CONDUCT.md).
- [Open an issue](https://github.com/dandgabr/ASTMS/issues/new/choose) to propose a direction, report a bug, or suggest a documentation improvement.
- Use the [security policy](SECURITY.md) to report a vulnerability privately.

## License

Copyright © 2026 Daniel Gonçalves Araujo.

Licensed under the [GNU Affero General Public License v3.0](LICENSE) (`AGPL-3.0-only`).
