# Lab SDK overview

## Role in this SDK

`a2a-lab-sdk` is a Rust library for lab logs, metrics, and workflows. Provider traits are the source of truth. `LabService` checks pages and time ranges, calls `LogProvider`, `MetricProvider`, and `WorkflowProvider`, and stores an A2A task snapshot. A2A and MCP both call that service.

An agent call enters through A2A or MCP. `LabService` fans out to the three provider traits. Each trait is backed by one implementation chosen when the service is built.

```mermaid
flowchart TD
  agent["Agent"] --> a2a["A2aServer"]
  agent --> mcp["McpServer"]
  a2a --> lab["LabService"]
  mcp --> lab
  lab --> logs["LogProvider"]
  lab --> metrics["MetricProvider"]
  lab --> workflows["WorkflowProvider"]
  logs --> memLogs["MemoryLogs"]
  logs --> indLogs["IndustrialLogs"]
  metrics --> memMetrics["MemoryMetrics"]
  metrics --> indMetrics["IndustrialMetrics"]
  workflows --> memWf["MemoryWorkflows"]
  workflows --> indWf["IndustrialWorkflows"]
  workflows --> ros["Ros2Workflows"]
  indLogs --> catalog["AssetCatalogProvider"]
  indMetrics --> catalog
  indWf --> catalog
  indLogs --> live["LiveSource"]
  indMetrics --> live
  indWf --> live
  catalog --> aasClient["AasClient"]
  catalog --> memCat["MemoryCatalog"]
  live --> scripted["ScriptedLive"]
  ros --> graph["Ros2Graph"]
```

## What this crate implements

`LabCommand` has seven operations. A2A skill ids and MCP tool names are in parentheses:

1. `list_log_sources` (`list-log-sources`, `list_log_sources`) lists log sources.
2. `query_logs` (`query-logs`, `query_logs`) reads structured records for one source.
3. `list_metrics` (`list-metrics`, `list_metrics`) lists metric descriptors.
4. `query_metric` (`query-metric`, `query_metric`) reads samples for one metric.
5. `list_workflows` (`list-workflows`, `list_workflows`) lists workflow definitions.
6. `start_workflow` (`start-workflow`, `start_workflow`) starts a workflow with a JSON object and returns the run.
7. `get_workflow_status` (`get-workflow-status`, `get_workflow_status`) reads one run.

Query requests carry a `TimeRange`. The range is half-open UTC: `TimeRange` documents `[start, end)`, `start` must be strictly before `end`, and `contains` is true when the timestamp is greater than or equal to `start` and strictly less than `end`. `UtcTimestamp` accepts RFC 3339 text whose offset is `Z`, `+00:00`, or `-00:00`.

List and query requests also carry a `PageRequest`. The limit must be from 1 to `MAX_PAGE_LIMIT` (1000). The default limit is 100. A cursor is an optional string of ASCII digits. Identifiers such as `SourceId`, `MetricId`, `WorkflowId`, and `RunId` are 1 to 128 characters of ASCII letters, digits, or `.` `_` `:` `-`. `SdkError::code` is `invalid`, `not_found`, `unavailable`, `transport`, or `protocol`.

In-memory providers are `MemoryLogs`, `MemoryMetrics`, `MemoryWorkflows`, and `MemoryCatalog`. `IndustrialLabBuilder` can share one catalog and one `LiveSource` across `IndustrialLogs`, `IndustrialMetrics`, and `IndustrialWorkflows`. `ScriptedLive` is the `LiveSource` implemented in this crate.

## Entry points

`LabService::new` takes the three providers. `LabService::share` returns `Arc<dyn LabApi>` for `A2aServer` and `McpServer`. `version` returns the package version.

Protocol and equipment pages:

- [[A2A]]
- [[MCP]]
- [[AAS|Asset Administration Shell]]
- [[OPC-UA|OPC UA]]
- [[SiLA-2|SiLA 2]]
- [[ROS-2|ROS 2]]

The repository [README](https://github.com/A3Analytics/a2a-lab-sdk-rs/blob/main/README.md) shows `LabService` with the memory providers, `A2aServer::listen`, and `McpServer::serve_http`.

## Related

- [README](https://github.com/A3Analytics/a2a-lab-sdk-rs/blob/main/README.md)
- [[A2A]]
- [[MCP]]
- [[AAS|Asset Administration Shell]]
- [[OPC-UA|OPC UA]]
- [[SiLA-2|SiLA 2]]
- [[ROS-2|ROS 2]]
- [Lab SDK architecture](https://github.com/A3Analytics/a2a-lab-sdk-rs/blob/main/backlog/docs/technical/architecture/doc-1%20-%20Lab-SDK-architecture.md)
- [A2A and MCP protocols](https://github.com/A3Analytics/a2a-lab-sdk-rs/blob/main/backlog/docs/technical/protocol/doc-2%20-%20A2A-and-MCP-protocols.md)
- [Industrial equipment connectors](https://github.com/A3Analytics/a2a-lab-sdk-rs/blob/main/backlog/docs/technical/industrial/doc-3%20-%20Industrial-equipment-connectors.md)
