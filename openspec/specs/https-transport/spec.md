# https-transport Specification

## Purpose

Describes how the tool establishes secure connections to a Paperless-ngx instance, and ensures that this keeps building for the platforms the project releases for.

## Requirements

### Requirement: HTTPS works without setup
The tool SHALL connect to `https://` endpoints on every released platform without the user installing or configuring a TLS library. It SHALL verify the server certificate and SHALL NOT send the API token when verification fails.

#### Scenario: Server with a trusted certificate
- **WHEN** a user runs `status` or `upload` against an `https://` endpoint whose certificate is trusted
- **THEN** the connection is established and the request is sent

#### Scenario: Server with an untrusted certificate
- **WHEN** a user runs `status` or `upload` against an `https://` endpoint whose certificate is not trusted
- **THEN** the command fails with a connection error
- **AND** the API token is not sent

### Requirement: Post-quantum key exchange is offered
The tool SHALL offer a post-quantum hybrid key exchange on HTTPS connections and SHALL still connect to servers that only support classical key exchange.

#### Scenario: Server supports hybrid key exchange
- **WHEN** the tool connects to a server that prefers a post-quantum hybrid key exchange
- **THEN** the connection uses the hybrid key exchange

#### Scenario: Server supports only classical key exchange
- **WHEN** the tool connects to a server without post-quantum support
- **THEN** the connection is established with a classical key exchange

### Requirement: Pull requests prove the macOS build
Every pull request from a branch of the project repository SHALL cross-build the macOS x86_64 and aarch64 binaries on Linux with the SDK version used for releases. A failing build SHALL fail the pull request's checks.

#### Scenario: Dependency update breaks the macOS build
- **WHEN** a pull request updates a dependency so that a macOS target no longer cross-builds
- **THEN** a check on that pull request fails

#### Scenario: Pull request from a fork
- **WHEN** a pull request comes from a fork, which has no access to the SDK location
- **THEN** the macOS cross-build is skipped and does not fail the pull request

#### Scenario: Release run
- **WHEN** the CI checks run as part of a release
- **THEN** the macOS cross-build check is skipped, because the release builds these binaries itself
