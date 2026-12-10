# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.2.2] - 2026-12-10

### Changed

- Updated dependencies.

## [2.2.1] - 2026-10-11

### Changed

- Updated dependencies.

## [2.2.0] - 2026-07-25

### Added

- Added `archaudit` criterion.

### Changed

- Improved default update provider guessing by parsing `ID` and `ID_LIKE` from `/etc/os-release` with fallback to `/etc/system-release`. Previously it always tried to pick `pacman` regardless of distro.
- Improved Flatpak update parsing to join installed and available updates by ref and report better version details.
- `siun` now fails configuration validation when no update providers can be guessed or configured, with an explicit `[[update_providers]]` hint.
- Updated dependencies.

### Fixed

- Fixed parsing issue for `flatpak` update provider.

## [2.1.0] - 2026-06-11

### Added

- Added `--list-criteria` flag to `check` command for easier setup/debugging.

### Changed

- Updated dependencies

## [2.0.1] - 2026-04-19

### Changed

- Updated dependencies.

## [2.0.0] - 2026-03-17

### Added

- Added `v2_thresholds` setting for more flexible threshold configuration.
- Added `v2_critera` setting for more flexible and robust criteria configuration.
- Added update providers for easier (and slightly more secure) setup.
- Added `news` subcommand.
- Added permission check for config file
- Added Python 3.14 to supported versions

### Changed

- Reduced amount of data stored in the state file (Yay for smaller file size).
- Criteria and threshold settings will now be considered on every run, even when the cache can be used.
- Some internals have been refactored. The result is more flexible, but also more readable code.
- Updated dependencies.
- Simplified configuration loading:
    * No more nested dicts 󱁖
    * More idiomatic use of pydantic models
- Renamed `critical` criterion to `pattern`
- Improved loading of custom criteria:
    * Check for `is_fulfilled` method on load
    * Fail if custom criteria directory is world-writable 󰒃
- Changed `state_file` setting to `state_dir` - Instead of the exact filepath, only the state directory is configurable now
- Refactored entry points for better consistency and separation of concerns

### Removed

- Removed the `i3status` output format - similar results can be achieved with the `custom` output format.
- `thresholds` field from configuration - use `v2_thresholds` instead.
- `criteria` field from configuration - use `v2_criteria` instead.
- `cmd_available` field from configuration - use `update_providers` instead.
- `state_file` field from configuration - use `state_dir` instead.

## [1.5.1] - 2025-09-20

### Changed

- Updated dependencies
- Updated README & example config
- Changed default `cmd_available` setting to documented value

## [1.5.0] - 2025-05-30

### Added

- Automatically migrate config from legacy location
- Added `--config-path` option which allows providing a custom config file location

### Changed

- Updated dependencies
- Changed default config location to `$XDG_CONFIG_HOME/siun/config.toml`
- Changed all paths to follow XDG base directory specification

## [1.4.1] - 2025-05-12

### Changed

- Fix uv.lock
- Fix system dependencies for GH workflow
- Run app GH workflow on release branches

## [1.4.0] - 2025-05-09

### Changed

- Simplified state cache file format. No more custom JSON encoder/decoder required. ⚙️

### Removed

- Custom JSON encoder/decoder.

## [1.3.0] - 2025-04-16

### Added

- Python 3.13 as supported version
- `state_file` README config example
- More systemd unit & timer examples
- A logo for the project 🎉

### Changed

- Default `state_file` location
- Extended configuration section in README to cover more complete setup
- Switched to `uv`

### Fixed

- Missing GitHub version links in CHANGELOG

## [1.2.0] - 2025-01-12

### Added

- support for choosing state file path via config
- unit tests for custom output format

### Changed

- ruff linting settings to ignore some less helpful rules

### Fixed

- default value for thresholds setting
- various unit tests

## [1.1.0] - 2024-12-05

### Added

- support for custom output format
- classifiers and ruff configuration to `pyproject.toml`

### Changed

- handling of default config values to utilize `pydantic`
- changelog wording to be more consistent
- additional linting

## [1.0.0] - 2024-10-19

### Added

- more consistent error handling and reporting
- `--no-cache` option for `check` command
- `--no-update` option for `check` command
- `--quiet` option for `check` command
- criterion for time of last update
- additional unit tests
- initial support for custom user criteria
- config validation
- `unkown` state when there is no persisted state on disk
- initial PoC
- support for config file

### Changed

- example config to be up to date
- score to update on the fly
- update query to be separate from persisting state
- `get-state` and `write-state` subcommands into one `check` subcommand
- project/package management from `hatch` to `rye`
- project name

### Fixed

- typo in default config
- state file to always contains valid JSON
- minimum python version

### Removed

- badges pointing to existing tool

[unreleased]: https://github.com/t4k1t/siun/compare/v2.2.2...HEAD
[2.2.2]: https://github.com/t4k1t/siun/compare/2.2.1...2.2.2
[2.2.1]: https://github.com/t4k1t/siun/compare/2.2.0...2.2.1
[2.2.0]: https://github.com/t4k1t/siun/compare/2.1.0...2.2.0
[2.1.0]: https://github.com/t4k1t/siun/compare/2.0.1...2.1.0
[2.0.1]: https://github.com/t4k1t/siun/compare/2.0.0...2.0.1
[2.0.0]: https://github.com/t4k1t/siun/compare/1.5.1...2.0.0
[1.5.1]: https://github.com/t4k1t/siun/compare/1.5.0...1.5.1
[1.5.0]: https://github.com/t4k1t/siun/compare/1.4.1...1.5.0
[1.4.1]: https://github.com/t4k1t/siun/compare/1.4.0...1.4.1
[1.4.0]: https://github.com/t4k1t/siun/compare/1.3.0...1.4.0
[1.3.0]: https://github.com/t4k1t/siun/compare/1.2.0...1.3.0
[1.2.0]: https://github.com/t4k1t/siun/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/t4k1t/siun/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/t4k1t/siun/releases/tag/v1.0.0
