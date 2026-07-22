# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Claude Code support: root and `test/` `CLAUDE.md`, shared `.claude/settings.json` permission allowlist, and repo skills `adopt-template` and `release`.

### Changed

### Deprecated

### Removed

### Fixed

- `make test` never ran pytest: `.PHONY` was assigned as a variable instead of declared as a target, so the `test/` directory shadowed the target.
- CI dependency resolution: `build>=1.5.1` became unsatisfiable after 1.5.1 was yanked from PyPI; relaxed to `build>=1.2.0`.

### Security

## [0.1.0] - YYYY-MM-DD

### Added

- Initial release.

[Unreleased]: https://github.com/fannijako/repo_template/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/fannijako/repo_template/releases/tag/v0.1.0
