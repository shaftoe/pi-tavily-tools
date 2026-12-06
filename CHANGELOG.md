# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.7.9] - 2026-12-06

### Changed

- **deps-ci**: update dependency @alexanderfortin/semantic-release-keep-a-changelog to ^0.6.5 (#114)
- **deps**: update npm dev dependencies, Pi to v1.8.0 (#108)

## [0.7.8] - 2026-12-02

### Fixed

- **deps**: update dependency temporal-polyfill to ^1.0.9 (#117)

## [0.7.7] - 2026-11-30

### Changed

- **deps-dev**: bump dependencies
- **deps**: bump Tavily SDK to v1.1.0
- **deps-dev**: update dependency eslint to ^10.16.0 (#116)
- **deps-ci**: update dependency semantic-release to v26 (#115)

## [0.7.6] - 2026-11-28

### Changed

- **deps**: bump deps, Pi to v1.7.0

## [0.7.5] - 2026-11-17

### Changed

- **deps**: bump all, Pi to v1.5.2
- **deps-ci**: update dependency @alexanderfortin/semantic-release-keep-a-changelog to ^0.6.1 (#105)

## [0.7.4] - 2026-10-30

### Changed

- **deps**: bump all deps, Pi to 1.4.0
- **deps-ci**: bump cycjimmy/semantic-release-action from 6 to 8 (#107)

## [0.7.3] - 2026-10-12

### Changed

- **deps**: stack dependency updates and upgrade pi to 1.1.0

### Fixed

- **tests**: use per-file temp dirs to avoid cross-worker cleanup race

## [0.7.2] - 2026-10-11

### Changed

- **deps-dev**: update typescript-eslint monorepo to ^8.71.1 (#96)

### Fixed

- **deps**: update dependency @tavily/core to ^0.7.14 (#91)

## [0.7.1] - 2026-10-08

### Changed

- **deps-dev**: update dependency @alexanderfortin/semantic-release-keep-a-changelog to ^0.5.0 (#92)
- **deps-dev**: update dependency eslint to ^10.12.0 (#93)
- **deps**: update vitest monorepo to ^3.2.7 (#90)

## [0.7.0] - 2026-09-25

### Added

- replace Bun with PNPM

## [0.6.9] - 2026-09-23

### Changed

- **deps**: update dependencies, Pi to v0.87.1 (#87)

## [0.6.8] - 2026-09-20

### Changed

- **deps**: update dependencies, Tavily to v0.7.13 (#86)

## [0.6.7] - 2026-09-15

### Changed

- **deps**: update dependencies, bump Tavily to v0.7.12 (#85)

## [0.6.6] - 2026-09-12

### Changed

- **deps-dev**: update dependencies (#82)

### Fixed

- **deps**: bump Tavily core to v0.7.10

## [0.6.5] - 2026-09-07

### Changed

- **deps**: update dependencies (#81)

## [0.6.4] - 2026-09-04

### Changed

- **deps-ci**: bump actions/setup-node from 6 to 7 (#79)
- **deps**: update dependencies (#78)

## [0.6.3] - 2026-07-17

### Fixed

- update auth storage API to latest Pi SDK

## [0.6.2] - 2026-07-17

### Changed

- **deps-dev**: update dependencies (#69)
- **deps-dev**: update dependencies (#70)
- **deps-dev**: update dependencies (#72)
- **deps-dev**: update dependencies (#73)
- **deps-dev**: update dependencies (#74)
- **deps-dev**: update dependencies (#75)
- **deps-dev**: update dependencies (#76)
- **deps**: update dependencies (#77)

## [0.6.1] - 2026-06-14

### Changed

- **deps-ci**: bump codecov/codecov-action from 6 to 7 (#64)
- **deps**: update dependencies (#65)

## [0.6.0] - 2026-06-10

### Added

- Support Pi AuthStorage for TAVILY_API_KEY (#67)

### Changed

- **deps-dev**: update dependencies (#63)

## [0.5.18] - 2026-06-03

### Changed

- **deps**: update dependencies (#62)

## [0.5.17] - 2026-05-27

### Changed

- **deps**: update dependencies (#60)

## [0.5.16] - 2026-05-25

### Fixed

- prevent status update from blocking pi startup (#50)

## [0.5.15] - 2026-05-22

### Changed

- **deps**: update dependencies (#58)

## [0.5.14] - 2026-05-12

### Changed

- **deps**: bump release
- **deps**: update dependencies (#48)

## [0.5.13] - 2026-05-08

### Fixed

- **ci**: add missing @semantic-release/npm plugin

## [0.5.12] - 2026-05-07

### Fixed

- **deps**: update to @earendil-works namespace (#40)

## [0.5.11] - 2026-05-06

### Fixed

- ignore 202 responses from https://api.tavily.com/usage

## [0.5.10] - 2026-05-04

### Changed

- **deps**: update dependencies (#39)

### Fixed

- **deps**: bump release

## [0.5.9] - 2026-04-26

### Fixed

- **deps**: update dependencies to latest stable versions (#30)
- **tests**: update test for latest release

## [0.5.8] - 2026-04-14

### Changed

- update all deps to latest

### Fixed

- bump release

## [0.5.7] - 2026-04-10

### Fixed

- update lastFetchTime on 429 error to respect cooldown

## [0.5.6] - 2026-04-09

### Changed

- trim agents

### Fixed

- handle 429 rate limit errors on Tavily usage endpoint

## [0.5.5] - 2026-04-09

### Changed

- extract temp dir helpers and rename TavilyUsageCache to UsageCache

### Fixed

- remove double counting in status when paygo is enabled

## [0.5.4] - 2026-04-08

### Fixed

- relax FETCH_COOLDOWN_MS to 2 minutes

## [0.5.3] - 2026-04-08

### Changed

- fix the changelog
- add barrel imports for usage

### Fixed

- ensure default max result is consistent

## [0.5.2] - 2026-04-08

### Changed

- add session-level result cache to avoid redundant extract calls

## [0.5.1] - 2026-04-08

### Fixed

- ensure release process create a clean changelog

## [0.5.0] - 2026-04-08

### Added

- increase default max_results from 5 to 8

### Fixed

- format changelog to make linter happy

## [0.4.1] - 2026-04-08

### Changed

- update Pi deps to v0.66.0

### Fixed

- sanitize provider errors to prevent credential leakage

## [0.4.0] - 2026-04-08

### Added

- add semantic release to automate releases

### Fixed

- forward abort signal, clean temp files, warn on missing API key

## [0.3.1] - 2026-04-06

### Changed

- bump Pi deps to latest

### Fixed

- include paygo into status percentage calculation

## [0.3.0] - 2026-04-05

### Added

- add Tavily quota usage to footer
- CI workflow for Pi
- add CHANGELOG.md

## [0.2.0] - 2026-04-05

### Added

- add `web_extract` tool for extracting raw content from URLs using Tavily

## [0.1.2] - 2026-04-05

### Changed

- split web search execute function

## [0.1.1] - 2026-04-05

### Changed

- bump version to v0.1.1 to test NPM publishing workflow

## [0.1.0] - 2026-04-05

### Added

- Initial release with `web_search` tool using Tavily

[unreleased]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.7.9...HEAD
[0.7.9]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.7.8...v0.7.9
[0.7.8]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.7.7...v0.7.8
[0.7.7]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.7.6...v0.7.7
[0.7.6]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.7.5...v0.7.6
[0.7.5]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.7.4...v0.7.5
[0.7.4]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.7.3...v0.7.4
[0.7.3]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.7.2...v0.7.3
[0.7.2]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.7.1...v0.7.2
[0.7.1]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.6.9...v0.7.0
[0.6.9]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.6.8...v0.6.9
[0.6.8]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.6.7...v0.6.8
[0.6.7]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.6.6...v0.6.7
[0.6.6]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.6.5...v0.6.6
[0.6.5]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.6.4...v0.6.5
[0.6.4]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.6.3...v0.6.4
[0.6.3]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.6.2...v0.6.3
[0.6.2]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.18...v0.6.0
[0.5.18]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.17...v0.5.18
[0.5.17]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.16...v0.5.17
[0.5.16]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.15...v0.5.16
[0.5.15]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.14...v0.5.15
[0.5.14]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.13...v0.5.14
[0.5.13]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.12...v0.5.13
[0.5.12]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.11...v0.5.12
[0.5.11]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.10...v0.5.11
[0.5.10]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.9...v0.5.10
[0.5.9]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.8...v0.5.9
[0.5.8]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.7...v0.5.8
[0.5.7]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.6...v0.5.7
[0.5.6]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.5...v0.5.6
[0.5.5]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.4...v0.5.5
[0.5.4]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.3...v0.5.4
[0.5.3]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.2...v0.5.3
[0.5.2]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.3.1...v0.4.0
[0.4.0]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/shaftoe/pi-tavily-tools/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/shaftoe/pi-tavily-tools/releases/tag/v0.1.0
