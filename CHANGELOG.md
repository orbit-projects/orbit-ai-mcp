# Changelog

All notable changes to `orbit-ai-mcp` are documented here.

## [0.1.0a1] - Unreleased

### Changed

- Remove workspace-specific development commands and current registry-status wording.
- Clarified that no MCP functionality is implemented and removed unused runtime dependencies and
  the matching CI checkout.

- Point package metadata source, issue, and documentation links to the Orbit Projects repository.

### Added

- Added development and release guidance for the pre-alpha MCP integration boundary.
- Clarified local workspace installation and current PyPI status.
- Established the initial repository boundary and development policy.

### Changed

- Use the upstream Orbit AI repository in CI and allow pip-audit to skip editable workspace
  dependencies. Upgrade setuptools before auditing the Python 3.11 environment.
