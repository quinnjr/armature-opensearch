# Changelog — `armature-opensearch`

All notable changes to this crate will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this crate adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Earlier changes are recorded in the workspace [`CHANGELOG.md`](../CHANGELOG.md).

## [Unreleased]

## [0.9.0] - 2026-12-04

### Changed

- AWS dependencies moved to the aws-config 1.13 generation (aws-types 1.7, aws-credential-types 1.3.1); the `aws-smithy-types` `<1.7` cap is gone, so the AWS stack resolves aws-smithy-types 1.9 / aws-smithy-runtime 1.16 / aws-sigv4 1.6. This removes `pin-utils` (RUSTSEC-2026-0441) and the AWS path to `crypto-bigint` 0.5 (RUSTSEC-2026-0387) from the dependency graph. The `aws-auth` feature no longer pulls a direct `aws-smithy-types` dependency.

## [0.8.0] - 2026-12-04

### Changed

- Requires `armature-log` 0.4.
- Raised the MSRV to Rust 1.100 (`rust-version = "1.100"`); the CI MSRV job now checks on 1.100.0.

### Removed

- Dropped unused dependencies: `armature-core`, `async-trait`, `aws-config`.

## [0.7.0] - 2026-10-29

### Changed

- Requires `armature-core` 0.12 (was `0.11`).

## [0.6.0] - 2026-10-17

### Removed

- **Breaking:** The `native-tls` feature is removed (it pulled in OpenSSL; Armature is rustls-only). Use the default `rustls` feature.

### Added

- `SearchBuilder::simple_query_string` / `simple_query_string_fields`: the `simple_query_string` query, safe for end-user search input (limited operators, no field targeting/regex/ranges, never errors on malformed input).

### Security

- `OpenSearchConfig`'s `Debug` output and the client's "Initializing" log line no longer print credentials: `password` (and the AWS credentials provider) print as `<redacted>` and `user:pass@` userinfo in `urls` is masked as `***@`.
- Documented that `SearchBuilder::query_string` / `QueryStringQuery` (full Lucene syntax) must not receive untrusted input; the crate example now uses `simple_query_string`.

## [0.5.0] - 2026-09-15

### Changed

- **Breaking:** requires `armature-core` 0.10 (was `0.9`); its types appear in this crate's API, so the requirement change is breaking here and the minor moves. Part of the `armature-core` 0.10 release train.
- The `aws-auth` feature's AWS SDK dependencies updated to their newest releases (`aws-config 1.12`, `aws-types 1.6`, `aws-credential-types 1.3`).
- A direct `aws-smithy-types >=1.6.3, <1.7` requirement keeps a fresh resolve on the `aws-smithy-types` 1.6 line; without it the resolver picks `aws-sdk-*`/`aws-runtime` releases that need `aws-smithy-types` 1.7 and fail to build against `aws-config` 1.12.
- The MSRV CI job also checks `--all-features`, so the optional AWS SDK dependencies are built on the MSRV toolchain.
- AWS SDK dependencies no longer enable their default features, dropping the SDK's legacy hyper-0.14 client and its `h2 0.3` (RUSTSEC-2026-0258); the hyper-1 `default-https-client` and `rt-tokio` (plus `sigv4a`/`http-1x` where the SDK enabled them by default) are kept.

## [0.4.0] - 2026-08-05

### Changed

- **Requires `armature-core` 0.9 (breaking).** The requirement moved `0.8` →
  `0.9`. `armature-core 0.9.0` itself moves `armature-h1` across a breaking
  0.x boundary; because `armature-core` types appear in this crate's own
  public API, the requirement change is breaking here too and the minor moves
  with it. Under Cargo's 0.x caret rules the 0.8 and 0.9 types are distinct
  and do not unify, so a consumer holding an `armature-core 0.8` type cannot
  pass it to this crate. Part of the `armature-core 0.9.0` release train; see
  `armature-core`'s CHANGELOG for the publish order.

## [0.3.1] - 2026-08-04

### Fixed

- Requirements on sibling armature crates name a minor instead of `0`. Under
  Cargo's 0.x rules `version = "0"` matches any release ever made, and edition
  2024 selects the MSRV-aware resolver, so a consumer declaring an older
  `rust-version` was handed the oldest version satisfying it — resolving
  `armature-core = "0"` on Rust 1.89 produced `armature-core 0.2.3` while an
  explicit `armature-core = "0.8"` elsewhere in the same graph pulled 0.8.2.
  Two copies of core, and a build failing on symbols the older one lacks. Each
  0.x minor in this family is a breaking change, so the requirement now names
  one. No API change.
