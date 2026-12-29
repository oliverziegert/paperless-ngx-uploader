# Proposal

## Why

rustls 0.23.48 deprecated its ring crypto provider because ring has no post-quantum algorithms. CI runs clippy with `-D warnings`, so the `lint` job fails on `main`, and since the release workflow requires CI to pass, no version can ship.

ring was chosen in commit `b8ec9af` because `aws-lc-sys` 0.37.0 failed the macOS cross-build on a missing `CoreServices.h`. That reason no longer applies: `aws-lc-sys` 0.48.0 detects the missing header itself, and all five release targets cross-built with it in a trial.

## What Changes

- HTTPS connections use the aws-lc-rs crypto provider instead of ring. They additionally offer post-quantum hybrid key exchange; servers without it keep working.
- The manual provider installation at program start and in the client tests is removed, together with the direct `rustls` dependency.
- Pull requests get a CI job that cross-builds both macOS targets on Ubuntu with the SDK used for releases, so a dependency that breaks the macOS build is found before the merge rather than after the release tag is pushed.

No CLI option, config file or output changes. The HTTPS/localhost endpoint check is not weakened, and the token is stored and sent as before.

**Commit subject:** `fix(deps): switch TLS crypto provider from ring to aws-lc-rs`

This causes a **patch bump** (0.4.13 → 0.4.14). It is not breaking.

## Capabilities

### New Capabilities

- `https-transport`: how the tool establishes secure connections to a Paperless-ngx instance, and the guarantee that this keeps building for the released platforms.

### Modified Capabilities

None.

## Impact

- `Cargo.toml`, `Cargo.lock`: the reqwest feature `rustls-no-provider` becomes `rustls`; the direct `rustls` dependency is removed.
- New transitive crates `aws-lc-rs` and `aws-lc-sys`. They are the default provider of rustls and replace ring, which is deprecated there; std has no TLS. `aws-lc-sys` bundles its C sources: it needs a C compiler, as ring does, but no system C library and no CMake.
- `src/main.rs`, `src/cmd/client/tests.rs`: provider installation removed.
- `.github/workflows/ci.yaml`: new pull-request job; it reads the existing `MACOS_SDK_URL` secret.
- `CLAUDE.md`: the HTTP client notes name the TLS provider.
- Compile time rises, since `aws-lc-sys` compiles more C code than ring.
- Out of scope: cross-building Linux and Windows in CI, the order of tagging and building in `release.yaml`, and the base image of the Docker image.
