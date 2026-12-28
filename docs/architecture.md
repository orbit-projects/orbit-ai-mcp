# Architecture

## Current implementation

The package currently exports only its version string. It has no MCP protocol implementation,
transport, client, server, or integration with the `orbit-ai` contracts. The dependency is therefore
not declared at runtime.

## Intended boundary

If implemented, this repository will adapt Orbit AI contracts to MCP client or server behavior.
Protocol negotiation, transport ownership, cancellation, timeouts, and error mapping will need to be
defined against the MCP specification and the chosen transport implementation. Tool authorization
must remain an application security decision; receiving an MCP tool call must not itself authorize
execution.

No compatibility, transport, or security behavior is currently provided by this package.
