# Orbit AI MCP

Model Context Protocol client and server integrations for Orbit AI.

## Scope

Provide MCP client and server boundaries, tool/resource/prompt interactions, transport adapters, authentication hooks, and compatibility policy.

## Architecture

See [the architecture guide](docs/architecture.md) for ownership, contracts, security boundaries, and planned integration points. This package follows Orbit's plugin-first design: contracts stay provider-neutral, optional implementations remain replaceable, and provider credentials are never embedded in source or examples.

## Status

This repository is in pre-alpha development. The README and architecture guide define the intended boundary; they do not claim that every listed capability is implemented. Release notes and tests identify the behavior that is available in each version.

## Installation

The package is not currently published to PyPI and targets Python 3.11 through 3.14. From the Orbit
workspace root, install the local projects in editable mode:

```bash
python -m pip install -e ./orbit-ai -e ./orbit-ai-mcp
```

## Development

Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [development guide](docs/development.md) before
making changes. Use deterministic local tests by default. Provider calls, model downloads, paid
APIs, and external services must remain opt-in.

## Security and license

Report vulnerabilities using [SECURITY.md](SECURITY.md). This project is licensed under Apache-2.0; see [LICENSE](LICENSE).
