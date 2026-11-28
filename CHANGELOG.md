<!--
This changelog should always be read on `master` branch. Its contents on other branches
does not necessarily reflect the changes.
-->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).


## [v0.1.0] - 2026-11-28

### Added
- Register the `mod_access_pb3` Reloader in the shipped `conf/conf-agent.toml`: the access log header whitelist config (`mod_access_pb.data`) is fetched from `/inner-api/v1/configs/mod-access-pb` and hot reloaded via `/reload/mod_access_pb3`, completing the access-log delivery chain (ai-gateway-api -> conf-agent -> BFE, bfenetworks/bfe#1506).

### Notes
- Configuration-only release: no Go code changes since v0.0.8. Reloaders are map-driven, so enabling the new one means merging the shipped `conf/conf-agent.toml` into the deployment config; existing Reloaders are unaffected.


## [v0.0.8] - 2026-10-20

### Added
- Register Reloaders for `mod_ai_cache`, `mod_traffic_mirror` and `mod_ai_intent` in the shipped `conf/conf-agent.toml`: their data-plane config (`ai_cache.data` / `mirror_rule.data` / `intent_questions.data`) is now fetched from `/inner-api/v1/configs/*` and pushed to BFE through the corresponding module reload API.
- Register the `mod_ai_context` Reloader (`context_rule.data`, fetched from `/inner-api/v1/configs/ai-context-rule` and hot reloaded via `/reload/mod_ai_context`), completing the AI context compression/trimming chain.

### Changed
- Comment out the `[Reloaders.tls_conf]` section in the shipped `conf/conf-agent.toml`: TLS material (server certificates, client CA/CRL) is not deployed and the control plane does not export that config yet, so polling it only produced ERROR-level logs on both conf-agent and BFE. Uncomment the section to re-enable it once TLS is rolled out.

### Notes
- Configuration-only release: no Go code changes since v0.0.7. All Reloaders are map-driven, so enabling the new ones means merging the shipped `conf/conf-agent.toml` into the deployment config; existing Reloaders are unaffected.


## [v0.0.7] - 2026-09-13

### Fixed
- Fix `CopyFiles` directory entries (e.g. `client_ca`/`client_crl` of tls_conf) being flattened into the version directory root, which broke BFE hot reload of the affected module (#19).
- Fix version-directory name collisions (same-second timestamp or dual-process race) silently dropping config files; the stale directory is now rebuilt in place.
- Self-heal from store-stage and trigger-stage stalls: validate the `.conf-agent-version` marker before switching the symlink, remove half-finished temp directories on store failure, sweep marker-less empty directories during cleanup, and count consecutive failures across both stages with a summary ERROR every 10 occurrences (#20).
- Wrap errors with `%w` in `xfile` so the reloader classifies missing-file errors from file_store correctly.


## [v0.0.6] - 2026-08-29

### Added
- Add `VersionKeepCount` config option to control how many old config directories to keep.
- Add `.conf-agent-version` marker files in versioned config directories.
- Add `Stop()` methods to `Reloader` and `Agent` for graceful shutdown.
- Add integration tests for config directory cleanup.
- Add system design documentation and `AGENTS.md`.

### Changed
- Harden `UpdateDefaultConfDir` to handle missing/broken symlinks, plain directories, and Windows junctions.
- Migrate module path and copyright from `infinity-ai-gateway` to `rainway-ai-gateway`.

### Fixed
- Fix `Reloader` log bug on `UpdateDefaultConfDir` failure.


## [v0.0.5] - 2026-08-01

### Added
- Support for `mod_ai_route` configuration loading in conf-agent.

### Fixed
- On Windows, use directory junctions instead of symbolic links to avoid symlink permission issues.
- Fixed `FileLink` relative-path symlink creation on non-Windows platforms.
- Fixed related unit tests for the file-link implementation.


## [v0.0.2] - 2021-12-07

### Changed
- adjust auth header format to enhance authentication and authorization


## [v0.0.1] - 2021-10-19

### Added
- Initial released version

[v0.1.0]: https://github.com/rainway-ai-gateway/conf-agent/compare/v0.0.8...v0.1.0
[v0.0.8]: https://github.com/rainway-ai-gateway/conf-agent/compare/v0.0.7...v0.0.8
[v0.0.7]: https://github.com/rainway-ai-gateway/conf-agent/compare/v0.0.6...v0.0.7
[v0.0.6]: https://github.com/bfenetworks/conf-agent/compare/v0.0.5...v0.0.6
[v0.0.5]: https://github.com/bfenetworks/conf-agent/compare/v0.0.2...v0.0.5
[v0.0.2]: https://github.com/bfenetworks/conf-agent/compare/v0.0.1...v0.0.2
[v0.0.1]: https://github.com/bfenetworks/conf-agent/releases/tag/v0.0.1
