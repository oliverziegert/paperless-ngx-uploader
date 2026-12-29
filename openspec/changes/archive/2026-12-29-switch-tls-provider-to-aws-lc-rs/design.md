# Design

## Context

See proposal.md for motivation. Constraints that shape the approach:

- reqwest 0.13 with the feature `rustls-no-provider` requires the application to install a provider. With the feature `rustls` it uses aws-lc-rs whenever no provider is installed.
- Releases are built by GoReleaser on `ubuntu-latest`: cargo-zigbuild for Linux and macOS, cargo-xwin for Windows. The macOS SDK is downloaded from `MACOS_SDK_URL`.
- `release.yaml` pushes the version tag before GoReleaser builds, so a build failure there leaves a tag without binaries.
- `ci.yaml` runs on pull requests, on pushes to `main`, and through `workflow_call` from `release.yaml`.

Trial result on a copy of the repository (macOS arm64 host, SDK 26.5, zig 0.17.1, `aws-lc-rs` 1.20.0, `aws-lc-sys` 0.48.0): all five release targets cross-built, the unit tests passed, and `cargo deny check` passed. The Linux host with SDK 26.1 is not covered by this trial.

## Goals / Non-Goals

**Goals:**
- Use the provider rustls supports by default, with less code than today.
- Prove the macOS cross-build on the same kind of host as the release, before the merge.

**Non-Goals:**
- FIPS mode, which would need CMake and Go.
- Choosing cipher suites or key exchange groups ourselves.

## Decisions

### Use reqwest's `rustls` feature instead of installing aws-lc-rs ourselves
The provider then follows reqwest and rustls, and the start-up code with its error path disappears. Alternative: keep `rustls-no-provider` and install `aws_lc_rs::default_provider()`. That keeps a direct dependency and code whose only purpose was to deviate from the default.

### Do not keep ring with `#[allow(deprecated)]`
It would unblock CI with one line, but leaves the tool on a provider that upstream is retiring and without post-quantum key exchange.

### A pull-request job in `ci.yaml` for macOS only
macOS is the only target with a known failure. The job repeats the zig, SDK and `SDKROOT` setup of `release.yaml` and runs `cargo zigbuild --release --locked` for both targets. It runs only if the event is `pull_request` and the head repository is this repository. `workflow_call` runs report the caller's `push` event, so releases skip it and no secret has to be passed on. Alternatives: a one-off workflow run (does not protect later dependency updates) and a full GoReleaser snapshot (slower, also needs Docker and Windows tooling).

### Jitter entropy: rely on upstream detection, with a conditional fallback
`CoreServices.h` is needed only by the CPU jitter entropy source of aws-lc. For Apple targets, `aws-lc-sys` 0.48.0 probes for the header and, if it is missing, prints a warning and builds without that source. Seeding then uses the operating system's random source, plus the CPU's hardware random instructions where available. This is acceptable for a TLS client.

Only if the new job still fails on `CoreServices.h`, set `AWS_LC_SYS_NO_JITTER_ENTROPY=1` in that job and in the GoReleaser step, with a `# Reason:` comment. If it fails after that, or for another reason, stop and decide again. The variable is not set in advance, because it would change a crypto default without need.

## Risks / Trade-offs

- [The macOS build fails on the Ubuntu host although the trial passed] → The new job runs on the pull request itself; do not merge until it is green.
- [Linux or Windows builds fail only at release time] → Both cross-built in the trial; accepted, as today.
- [Compile time grows] → `Swatinem/rust-cache` caches the C build; the new job runs in parallel to the others.
- [The SDK version is written down in two workflow files] → A comment in the job points to `release.yaml`.

## Migration Plan

Nothing to migrate: config files, keyring entry and command line stay the same, and unattended runs continue unchanged. Rollback is a revert of the commit, together with `#[allow(deprecated)]` on the ring call, as the lint would otherwise fail again.
