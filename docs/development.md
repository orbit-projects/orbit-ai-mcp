# Development guide

This project is pre-alpha. Its README and architecture guide describe the intended MCP boundary;
they are not evidence that client, server, tool, resource, prompt, or transport support is already
implemented. Check the source, tests, and changelog before documenting or depending on behavior.

## Environment and checks

Use Python 3.11 through 3.14. From the Orbit workspace root, install the sibling AI contracts and
this package's development tools:

```bash
python -m pip install --upgrade pip
python -m pip install 'setuptools>=84.1,<85'
python -m pip install -e ./orbit-ai -e './orbit-ai-mcp[dev]'
```

Run the same checks as CI from `orbit-ai-mcp`:

```bash
python -m pytest -q
python -m ruff check src tests
python -m ruff format --check src tests
python -m mypy
python -m build
pip-audit --skip-editable --progress-spinner off
```

CI runs these checks on Python 3.11, 3.12, 3.13, and 3.14. Dependency auditing excludes editable
workspace packages and audits installed non-editable dependencies.

## MCP contract and security changes

- Read [the architecture guide](architecture.md) and identify whether a change belongs to shared AI
  contracts, this MCP integration boundary, or a provider/transport adapter.
- Document the MCP protocol versions and capabilities supported by any implementation. Preserve
  unknown-field and capability negotiation behavior only where the protocol requires it; add
  compatibility coverage for the behavior actually implemented.
- Make transport ownership, cancellation, timeouts, retries, and cleanup explicit. Keep transport
  details and vendor error translation in adapters.
- Treat tool results, resource content, prompts, server errors, and model output as untrusted. Do
  not log their raw contents or credentials by default.
- Require explicit, bounded authorization for tool invocation and data transmission. Keep
  deterministic tests on local clients and fake transports; live servers and credentials must be
  opt-in.
- Update the changelog, README status, and relevant compatibility guidance when behavior becomes
  available or public contracts change.

## Release readiness

The project has not been published to PyPI. Before any release, verify implemented behavior against
the docs, run the full Python matrix, build and inspect wheel and source archive contents, and check
dependency and protocol compatibility. Do not advertise installation from PyPI until a published
artifact is verified there.
