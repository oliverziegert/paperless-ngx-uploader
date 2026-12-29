# Tasks

## 1. Switch the provider

- [x] 1.1 Run `cargo clippy -- -D warnings` on the unchanged code and verify it fails on the deprecated `rustls::crypto::ring::default_provider`
- [x] 1.2 In `Cargo.toml`, replace the reqwest feature `rustls-no-provider` with `rustls` and remove the direct `rustls` dependency; verify `cargo tree --target all -i aws-lc-rs` lists it under rustls and `cargo tree --target all -i ring` prints no dependents
- [x] 1.3 Remove the provider installation and its comment from `src/main.rs`; verify `cargo build` succeeds without unused-import warnings
- [x] 1.4 Remove the provider installation from `setup_logger()` in `src/cmd/client/tests.rs` and adjust its doc comment; verify `cargo test client` passes, which shows that a client is created without an installed provider
- [x] 1.5 Add the TLS provider (aws-lc-rs through reqwest's `rustls` feature, no manual installation) to the HTTP client note in `CLAUDE.md`; verify no text in `CLAUDE.md` or `README.md` still names ring as the provider

## 2. macOS cross-build check

- [x] 2.1 Add a job `cross-macos` to `.github/workflows/ci.yaml` on `ubuntu-latest`, limited to pull requests from this repository, with rust-cache, the zig and macOS SDK setup from `release.yaml`, both Apple targets and cargo-zigbuild; verify the SDK path and the zig action version match `release.yaml`
- [x] 2.2 Let the job run `cargo zigbuild --release --locked` for `x86_64-apple-darwin` and `aarch64-apple-darwin`; verify the workflow file parses as YAML and the existing jobs are unchanged in `git diff`

## 3. Integration checks

- [x] 3.1 Run `cargo fmt --check`, `cargo clippy -- -D warnings` and `cargo test` and verify all three pass
- [x] 3.2 Run `cargo deny check` and `cargo audit` and verify both pass
- [x] 3.3 With a throwaway program outside the repository that uses the same reqwest features, request a public endpoint that reports the key exchange and verify it names a post-quantum hybrid; request a host with an untrusted certificate and verify it fails
- [x] 3.4 Run `cargo run -- status` against the user's configured `https://` instance, with the user's consent, and verify it reports a successful connection

## Workflow follow-up

- Commit as `fix(deps): switch TLS crypto provider from ring to aws-lc-rs` and check that `cog bump --auto --dry-run --skip-untracked` reports 0.4.14.
- Open the PR and wait until all checks are green, including `cross-macos`. Check that this job really ran and was not skipped.
- Only if `cross-macos` fails on `CoreServices.h`: apply the fallback from design.md to both workflows. For any other failure, stop and decide again.
- Archive the change on the feature branch once CI is green, then commit and push the archive.
- After the release: confirm that binaries for all five targets are attached to it.
