# Orbit AI MCP

Orbit AI MCP is an unimplemented pre-alpha package scaffold.

## Scope

The intended responsibility is integration between Orbit AI and Model Context Protocol (MCP) peers.
The current package does not implement an MCP client, server, transport, protocol model, or tool,
resource, and prompt interaction. Applications must use another MCP implementation until this
repository adds and documents a supported adapter.

## Architecture

See [the architecture guide](docs/architecture.md) for the current boundary and deferred work.

## Status

This repository is in pre-alpha development. Its only runtime export is `__version__`; it has no
MCP behavior to integrate. The package should not be selected as an MCP client or server.

## Installation

The development environment supports Python 3.11 through 3.14. This repository has no MCP runtime
to install. To work on the scaffold, install its development extra from this repository:

```bash
python -m pip install -e '.[dev]'
```

## Development

Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [development guide](docs/development.md) before
making changes. Use deterministic local tests by default. Provider calls, model downloads, paid
APIs, and external services must remain opt-in.

## Security and license

Report vulnerabilities using [SECURITY.md](SECURITY.md). This project is licensed under Apache-2.0; see [LICENSE](LICENSE).
