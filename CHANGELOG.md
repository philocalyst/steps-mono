# Changelog

All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] – 2025-08-06

# Changelog

All notable changes to this project are documented in this file.  
This project follows [Semantic Versioning](http://semver.org).

## [Unreleased]

## [1.0.0] – 2025-08-06

### Added
- `info.toml` consolidating repository metadata (license, designers, summary,
  published date, fontform, etc.).
- New `font/` directory containing UFO sources for:
  - StepsMono (`font/StepsMono.ufo`)
  - StepsMono+Thin (`font/StepsMono+Thin.ufo`)
- README.md now defers metadata to `info.toml`.

### Changed
- Refactored layout: renamed `sources/Steps-Mono*` → `font/...`.
- Updated README.md: removed redundant sections (Designers, Contribute,
  Repository Layout).

### Removed
- Legacy metadata files: `COPYRIGHT.md`, `METADATA.yml`.
- Old font exports and sources:
  - `fonts/Steps-Mono.otf`
  - `fonts/Steps-Mono-Thin.otf`
  - `fonts/Steps-Mono.sfd`
  - Entire top-level `sources/` and `fonts/` directories.

---

[1.0.0]: https://github.com/REPO_OWNER/PROJECT_NAME/compare/...v1.0.0 (Comparing agaisnt the start of the project)
