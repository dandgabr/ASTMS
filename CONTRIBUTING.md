# Contributing to ASTMS

Ideas, feedback, documentation improvements, and code contributions are welcome. Please follow the [Code of Conduct](CODE_OF_CONDUCT.md) and use the [security policy](SECURITY.md) for vulnerability reports.

## Propose or report a change

Find an [existing issue](https://github.com/dandgabr/ASTMS/issues) or [start a new one](https://github.com/dandgabr/ASTMS/issues/new/choose). For a design proposal, describe the problem, who it affects, the outcome you want, and any questions still open. Documentation and small fixes can go directly into a pull request.

## Develop locally

Install Rust with [rustup](https://rustup.rs/). The repository selects the stable toolchain with rustfmt and Clippy. Run the checks from the repository root:

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo build --workspace --all-features --locked
cargo test --workspace --all-features --locked
RUSTDOCFLAGS="-D warnings" cargo doc --workspace --all-features --no-deps --locked
```

Keep `Cargo.lock` versioned and include any dependency changes it records in the same pull request. Follow the [Cargo package layout](https://doc.rust-lang.org/cargo/guide/project-layout.html) when adding targets.

## Open a pull request

Explain the problem, the proposed change, and how you verified it. Link related issues and call out changes to public interfaces, dependencies, or automation. For behavior changes, include a regression test where practical.

[GitHub Actions](.github/workflows/ci.yml) runs Rust quality checks, Cargo dependency and license analysis with cargo-deny, Rust SAST with Semgrep Community Edition, secret detection over Git history with Gitleaks, and workflow checks with actionlint and zizmor. The [local SAST rules](.github/semgrep.yml) start with checks for explicitly disabled TLS verification. If a check flags a problem, fix it or explain a proposed exception in the pull request. Keep credentials and sensitive output out of issues, pull requests, and commits.

Dependabot proposes Cargo and GitHub Actions updates. For the tools pinned directly in the workflow, update their release versions and upstream checksums or image digests together.
