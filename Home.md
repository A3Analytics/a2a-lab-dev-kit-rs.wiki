# Lab dev kit overview

## Role in this dev kit

`a2a-lab-dev-kit` is a Rust library for lab logs, metrics, and tasks. Provider traits are the source of truth. `LabService` checks pages and time ranges, calls `LogProvider`, `MetricProvider`, and `TaskProvider`, and stores an A2A task snapshot. MCP tools call that service. The default A2A agent calls those MCP tools through `McpLab`.

An agent call enters through A2A or MCP. `LabService` fans out to the three provider traits. Each trait is backed by one implementation chosen when the service is built.

![Lab dev kit overview](https://mermaid.ink/svg/Zmxvd2NoYXJ0IFRECiAgYWdlbnRbIkFnZW50Il0gLS0%2BIGEyYVsiQTJhU2VydmVyIl0KICBhZ2VudCAtLT4gbWNwWyJNY3BTZXJ2ZXIiXQogIGEyYSAtLT4gbWNwTGFiWyJNY3BMYWIiXQogIG1jcExhYiAtLT4gbWNwCiAgbWNwIC0tPiBsYWJbIkxhYlNlcnZpY2UiXQogIGxhYiAtLT4gbG9nc1siTG9nUHJvdmlkZXIiXQogIGxhYiAtLT4gbWV0cmljc1siTWV0cmljUHJvdmlkZXIiXQogIGxhYiAtLT4gdGFza3NbIlRhc2tQcm92aWRlciJdCiAgbG9ncyAtLT4gbWVtTG9nc1siTWVtb3J5TG9ncyJdCiAgbG9ncyAtLT4gaW5kTG9nc1siSW5kdXN0cmlhbExvZ3MiXQogIG1ldHJpY3MgLS0%2BIG1lbU1ldHJpY3NbIk1lbW9yeU1ldHJpY3MiXQogIG1ldHJpY3MgLS0%2BIGluZE1ldHJpY3NbIkluZHVzdHJpYWxNZXRyaWNzIl0KICB0YXNrcyAtLT4gbWVtV2ZbIk1lbW9yeVRhc2tzIl0KICB0YXNrcyAtLT4gaW5kV2ZbIkluZHVzdHJpYWxUYXNrcyJdCiAgdGFza3MgLS0%2BIHJvc1siUm9zMlRhc2tzIl0KICBpbmRMb2dzIC0tPiBjYXRhbG9nWyJBc3NldENhdGFsb2dQcm92aWRlciJdCiAgaW5kTWV0cmljcyAtLT4gY2F0YWxvZwogIGluZFdmIC0tPiBjYXRhbG9nCiAgaW5kTG9ncyAtLT4gbGl2ZVsiTGl2ZVNvdXJjZSJdCiAgaW5kTWV0cmljcyAtLT4gbGl2ZQogIGluZFdmIC0tPiBsaXZlCiAgY2F0YWxvZyAtLT4gYWFzQ2xpZW50WyJBYXNDbGllbnQiXQogIGNhdGFsb2cgLS0%2BIG1lbUNhdFsiTWVtb3J5Q2F0YWxvZyJdCiAgbGl2ZSAtLT4gc2NyaXB0ZWRbIlNjcmlwdGVkTGl2ZSJdCiAgcm9zIC0tPiByb3NHcmFwaFsiUm9zMkdyYXBoIl0K)

## What this crate implements

`LabCommand` has seven operations. A2A skill ids and MCP tool names are in parentheses:

1. `list_log_sources` (`list-log-sources`, `list_log_sources`) lists log sources.
2. `query_logs` (`query-logs`, `query_logs`) reads structured records for one source.
3. `list_metrics` (`list-metrics`, `list_metrics`) lists metric descriptors.
4. `query_metric` (`query-metric`, `query_metric`) reads samples for one metric.
5. `list_tasks` (`list-tasks`, `list_tasks`) lists task definitions.
6. `start_task` (`start-task`, `start_task`) starts a task with a JSON object and waits until the run is completed, failed, or canceled (`timeout_seconds` default 60). Set `wait` to false to return as soon as the run is accepted.
7. `get_task_status` (`get-task-status`, `get_task_status`) reads one run.

Query requests carry a `TimeRange`. The range is half-open UTC: `TimeRange` documents `[start, end)`, `start` must be strictly before `end`, and `contains` is true when the timestamp is greater than or equal to `start` and strictly less than `end`. `UtcTimestamp` accepts RFC 3339 text whose offset is `Z`, `+00:00`, or `-00:00`.

List and query requests also carry a `PageRequest`. The limit must be from 1 to `MAX_PAGE_LIMIT` (1000). The default limit is 100. A cursor is an optional string of ASCII digits. Identifiers such as `SourceId`, `MetricId`, `TaskId`, and `RunId` are 1 to 128 characters of ASCII letters, digits, or `.` `_` `:` `-`. `A2aLabError::code` is `invalid`, `not_found`, `unavailable`, `transport`, or `protocol`.

In-memory providers are `MemoryLogs`, `MemoryMetrics`, `MemoryTasks`, and `MemoryCatalog`. `IndustrialLabBuilder` can share one catalog and one `LiveSource` across `IndustrialLogs`, `IndustrialMetrics`, and `IndustrialTasks`. `ScriptedLive` is the `LiveSource` implemented in this crate.

## Entry points

`LabService::new` takes the three providers. `LabService::share` returns `Arc<dyn LabApi>` for `McpServer`. `McpLab::connect_default` returns `Arc<dyn LabApi>` for `A2aServer`. `version` returns the package version.

Protocol and equipment pages:

- [A2A](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/A2A)
- [MCP](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/MCP)
- [Asset Administration Shell](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/AAS)
- [OPC UA](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/OPC-UA)
- [SiLA 2](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/SiLA-2)
- [ROS 2](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/ROS-2)

The repository [README](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/blob/main/README.md) shows `LabService` with the memory providers, `A2aServer::listen`, and `McpServer::serve_http`.

## Related

- [README](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/blob/main/README.md)
- [A2A](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/A2A)
- [MCP](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/MCP)
- [Asset Administration Shell](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/AAS)
- [OPC UA](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/OPC-UA)
- [SiLA 2](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/SiLA-2)
- [ROS 2](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/ROS-2)
- [Lab dev kit architecture](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/blob/main/backlog/docs/technical/architecture/doc-1%20-%20Lab-dev-kit-architecture.md)
- [A2A and MCP protocols](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/blob/main/backlog/docs/technical/protocol/doc-2%20-%20A2A-and-MCP-protocols.md)
- [Industrial equipment connectors](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/blob/main/backlog/docs/technical/industrial/doc-3%20-%20Industrial-equipment-connectors.md)
