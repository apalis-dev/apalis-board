# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.7.0](https://github.com/apalis-dev/apalis-board/releases/tag/v1.7.0)

- *deps(deps)*: bump thiserror from 2.0.21 to 2.0.24 ([#202](https://github.com/apalis-dev/apalis-board/pull/202))
## [1.6.0](https://github.com/apalis-dev/apalis-board/releases/tag/v1.6.0)

- *deps(deps)*: bump tracing from 0.1.44 to 0.1.45 ([#199](https://github.com/apalis-dev/apalis-board/pull/199))
- *ci(deps)*: bump cargo-bins/cargo-binstall from 1.29.0 to 1.30.0 ([#198](https://github.com/apalis-dev/apalis-board/pull/198))
- *deps(deps)*: bump leptos-struct-table from 0.19.1 to 0.20.0 ([#189](https://github.com/apalis-dev/apalis-board/pull/189))

## [1.5.0](https://github.com/apalis-dev/apalis-board/releases/tag/v1.5.0)

- *ci(deps)*: bump cargo-bins/cargo-binstall from 1.28.0 to 1.29.0 ([#193](https://github.com/apalis-dev/apalis-board/pull/193))

## [1.4.0](https://github.com/apalis-dev/apalis-board/releases/tag/v1.4.0)

- *ci(deps)*: bump cargo-bins/cargo-binstall from 1.27.0 to 1.28.0 ([#188](https://github.com/apalis-dev/apalis-board/pull/188))

## [1.3.0](https://github.com/apalis-dev/apalis-board/releases/tag/v1.3.0)
- fix(web): broken links when changing the PUBLIC_URL

- *deps(deps)*: bump salvo from 1.1.2 to 1.2.1 ([#178](https://github.com/apalis-dev/apalis-board/pull/178))

## [1.2.0](https://github.com/apalis-dev/apalis-board/releases/tag/v1.2.0)

- *ci(deps)*: bump cargo-bins/cargo-binstall from 1.26.2 to 1.27.0 ([#176](https://github.com/apalis-dev/apalis-board/pull/176))

## [1.1.0](https://github.com/apalis-dev/apalis-board/releases/tag/v1.1.0)

- *deps(deps-dev)*: bump @tailwindcss/typography from 0.5.19 to 0.5.20 ([#174](https://github.com/apalis-dev/apalis-board/pull/174))
- *deps(deps-dev)*: bump tailwindcss and tailwind-scrollbar ([#172](https://github.com/apalis-dev/apalis-board/pull/172))
- *deps(deps-dev)*: bump tailwind-scrollbar-hide from 1.3.1 to 4.0.0 ([#173](https://github.com/apalis-dev/apalis-board/pull/173))
- *ci(deps)*: bump cargo-bins/cargo-binstall from 1.19.1 to 1.26.2 ([#166](https://github.com/apalis-dev/apalis-board/pull/166))
- chore: add auto-release and auto-changelog scripts ([#171](https://github.com/apalis-dev/apalis-board/pull/171))

### Changed

- Document the Salvo integration example in the README ([#157](https://github.com/apalis-dev/apalis-board/pull/157))

## [1.0.0] - 2026-10-12

- Release `v1.0.0`

## [1.0.0-rc.9] - 2026-10-10

## Changed

- Added support for the Salvo web framework, allowing apalis-board to expose its API using Salvo ([#130](https://github.com/apalis-dev/apalis-board/pull/130)).

## [1.0.0-rc.8] - 2026-05-08

### Changed

- Allow static queue handling ([#110](https://github.com/apalis-dev/apalis-board/pull/110))
- chore: update API path handling and improve HTML base tag ([#108](https://github.com/apalis-dev/apalis-board/pull/108))

---

## [1.0.0] - 2026-04-11

### Changed

- Make `ui` feature opt-in and reduce default compile footprint ([#95](https://github.com/apalis-dev/apalis-board/pull/95))
- Centralize shared dependencies in `[workspace.dependencies]` ([#96](https://github.com/apalis-dev/apalis-board/pull/96))
- Release `v1.0.0` ([#97](https://github.com/apalis-dev/apalis-board/pull/97))

---

## [1.0.0-rc.6]

### Fixed

- Humanize home stats timestamps ([#67](https://github.com/apalis-dev/apalis-board/pull/67))
- Correct task pagination row count for status-filtered views ([#76](https://github.com/apalis-dev/apalis-board/pull/76))

### Changed

- Release `v1.0.0-rc.6` ([#77](https://github.com/apalis-dev/apalis-board/pull/77))

---

## [1.0.0-rc.5]

### Changed

- Refactor to remove path normalization ([#55](https://github.com/apalis-dev/apalis-board/pull/55))

### Dependencies

- Bump `leptos-struct-table` from `0.16.0` to `0.17.0` ([#48](https://github.com/apalis-dev/apalis-board/pull/48))

---

## [1.0.0-rc.4]

### Added

- Include distribution assets in crate for bundling ([#22](https://github.com/apalis-dev/apalis-board/pull/22))
- Include locales in crate ([#23](https://github.com/apalis-dev/apalis-board/pull/23))

### Changed

- Rewrite the board in Rust
- Upgrade to the latest `apalis` version
- Release `v1.0.0-rc.4` ([#66](https://github.com/apalis-dev/apalis-board/pull/66))

---

## [1.0.0-rc.3]

### Dependencies

- Update dependencies for `v1.0.0-rc.1`

### Changed

- Release `v1.0.0-rc.3` ([#56](https://github.com/apalis-dev/apalis-board/pull/56))

---

## [1.0.0-rc.2]

### Changed

- Release `v1.0.0-rc.2` ([#45](https://github.com/apalis-dev/apalis-board/pull/45))

---

## [1.0.0-rc.1]

### Changed

- Initial release candidate
- Rewrite the board in Rust
- Upgrade to the latest `apalis` version

---

## [1.0.0-beta.1]

### Changed

- Release `v1.0.0-beta.1` ([#26](https://github.com/apalis-dev/apalis-board/pull/26))
- Follow-up beta release adjustments ([#27](https://github.com/apalis-dev/apalis-board/pull/27))

---

## [1.0.0-alpha.2]

### Changed

- Release `v1.0.0-alpha.2` ([#25](https://github.com/apalis-dev/apalis-board/pull/25))

### CI/CD

- Streamline workflows
- Include lockfiles
- Add `yarn.lock`
- Minor workflow fixes
- Fix dependencies for CI and changelog generation
- Improve relative path handling
- Add checkout sources
- Add toolchain, targets, and caching
- Add Yarn and `setup-node`
- Remove nightly toolchain usage
- Fix working directory for Yarn
- Cache and add sources
- Reuse caches
- Add additional caching improvements

### Internal

- Remove most unrelated code
- Checkpoint commits

---

## [1.0.0-alpha.1]

### Added

- Initial alpha release of Apalis Board
- Web dashboard support for Apalis task management
- Queue monitoring and task inspection UI

### Changed

- Early architecture and workflow setup

### Internal

- Initial repository setup
- CI pipeline scaffolding
