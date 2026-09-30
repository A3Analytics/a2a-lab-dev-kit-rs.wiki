# MCP

## Role in this SDK

MCP is the other agent-facing protocol. `McpServer` registers the seven lab operations as tools on the same `LabApi` that `A2aServer` uses.

Both transports hit the same seven tools. Each tool calls `LabService.execute` and returns the unwrapped page or `TaskRun`.

![MCP](https://mermaid.ink/svg/Zmxvd2NoYXJ0IExSCiAgY2xpZW50WyJNQ1AgY2xpZW50Il0gLS0%2BIHN0ZGlvWyJzZXJ2ZV9zdGRpbyBKU09OLVJQQyJdCiAgY2xpZW50IC0tPiBodHRwWyJzZXJ2ZV9odHRwIGF0IG1jcCJdCiAgc3RkaW8gLS0%2BIHRvb2xzWyJTZXZlbiBNY3BTZXJ2ZXIgdG9vbHMiXQogIGh0dHAgLS0%2BIHRvb2xzCiAgdG9vbHMgLS0%2BIGxhYlsiTGFiU2VydmljZS5leGVjdXRlIl0KICBsYWIgLS0%2BIGJvZHlbIlBhZ2Ugb3IgVGFza1J1biJdCg%3D%3D)

## What this crate implements

`src/mcp` builds the server with `rmcp` 3.5. `get_info` advertises protocol version `2026-07-28` (`ProtocolVersion::V_2026_07_28`), server name `a2a-lab`, instructions `Lab logs, metrics, and tasks`, and the tools capability.

The tools are `list_log_sources`, `query_logs`, `list_metrics`, `query_metric`, `list_tasks`, `start_task`, and `get_task_status`. Each tool takes the same request type `LabService` accepts and returns the matching page or `TaskRun`.

`serve_stdio` speaks newline-delimited JSON-RPC on standard input and output. `serve_http` mounts Streamable HTTP at `/mcp`. With no listener it binds `127.0.0.1:31001`. Accepted `Host` values are `localhost`, `127.0.0.1`, `::1`, and `host.docker.internal`.

`invalid`, `protocol`, and `not_found` become MCP invalid-params errors. `unavailable` and `transport` become internal errors. `start_task` waits until the run is terminal unless `wait` is false. `timeout_seconds` defaults to 60. `get_task_status` is a separate call.

## Entry points

`McpServer` is re-exported from the crate root. Construct it with `McpServer::new` and serve with `serve_stdio` or `serve_http`.

## Related

- [Lab SDK overview](https://github.com/A3Analytics/a2a-lab-sdk-rs/wiki/Home)
- [A2A](https://github.com/A3Analytics/a2a-lab-sdk-rs/wiki/A2A)
- [Lab SDK architecture](https://github.com/A3Analytics/a2a-lab-sdk-rs/blob/main/backlog/docs/technical/architecture/doc-1%20-%20Lab-SDK-architecture.md)
- [A2A and MCP protocols](https://github.com/A3Analytics/a2a-lab-sdk-rs/blob/main/backlog/docs/technical/protocol/doc-2%20-%20A2A-and-MCP-protocols.md)
