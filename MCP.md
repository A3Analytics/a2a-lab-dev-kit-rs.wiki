# MCP

[Model Context Protocol (MCP)](https://modelcontextprotocol.io/) is an open standard for connecting AI applications to external systems.

MCP is an interface. `McpServer` registers the seven lab operations as tools on `A2aLabApi`.

## Role

The server name is `a2a-lab`.

The instructions are `Lab logs, metrics, and tasks`.

The tools are `list_log_sources`, `query_logs`, `list_metrics`, `query_metric`, `list_tasks`, `start_task`, and `get_task_status`. Those operations are on the [A2A-LAB primitives](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Primitives) page.

`McpLab::connect` implements `A2aLabApi` over Streamable HTTP. The [A2A](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/A2A) page uses that client in the combined example.

## Transports

`McpServer` uses `rmcp` and protocol version `2026-07-28`.

`serve_stdio` uses standard input and output.

Those frames are newline-delimited JSON-RPC.

`serve_http` mounts `/mcp`.

With no listener, `serve_http` binds `127.0.0.1:31001`.

Both transports reach the same tools:

```mermaid
flowchart LR
  accTitle: MCP transports and A2aLabService
  accDescr: Standard input and output reach the MCP tools. Streamable HTTP reaches the same tools. The tools call A2aLabService.
  stdio["Standard input and output"] --> tools["MCP tools"]
  http["Streamable HTTP"] --> tools
  tools --> service["A2aLabService"]
```

In the preceding diagram, standard input and output reach the MCP tools.

Streamable HTTP reaches those same tools.

The MCP tools call `A2aLabService`.

## Host allowlist

`serve_http` accepts these `Host` values:

- `localhost`
- `127.0.0.1`
- `::1`
- `host.docker.internal`

## Errors

`invalid`, `protocol`, and `not_found` become MCP invalid-params errors.

`unavailable` and `transport` become internal errors.

Each error includes the `A2aLabError` code.

## Wait

`start_task` waits until the run is terminal unless `wait` is false.

`timeout_seconds` defaults to 60.

## Related

- [Interfaces and providers](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Interfaces-and-providers)
- [A2A-LAB primitives](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Primitives)
- [A2A](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/A2A)
- [Serve A2A and MCP](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Serve-A2A-and-MCP)
- [a2a_and_mcp.rs](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/blob/main/examples/a2a_and_mcp.rs)
