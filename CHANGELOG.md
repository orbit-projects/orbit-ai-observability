# Changelog

All notable changes to `orbit-ai-observability` are documented here.

## [0.1.0a1] - Unreleased

### Changed

- Remove workspace-specific development commands and current registry-status wording.
- Clarified that no observability behavior is implemented and removed unused runtime dependencies
  and the matching CI checkout.

- Point package metadata source, issue, and documentation links to the Orbit Projects repository.

### Added

- Added pre-alpha observability development guidance for CI, telemetry privacy, cardinality, and
  release readiness.
- Clarified workspace installation and current PyPI status.
- Established the initial repository boundary and development policy.

### Changed

- Use the upstream Orbit AI repository in CI and allow pip-audit to skip editable workspace
  dependencies. Upgrade setuptools before auditing the Python 3.11 environment.
