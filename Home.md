# Lab dev kit overview

`a2a-lab-dev-kit` routes agent calls to logs, metrics, and tasks.

Provider traits are the source of truth.

`LabService` runs seven operations.

Agent2Agent (A2A) and Model Context Protocol (MCP) call that service.

## Call path

The following diagram shows the default path from an agent to the provider traits:

```mermaid
flowchart TD
  accTitle: Default call path
  accDescr: The A2A server calls the MCP lab client. That client and a direct MCP client call the MCP server. The MCP server calls the lab service, which calls the log, metric, and task providers.
  a2aServer["A2A server"] --> mcpLab["MCP lab client"]
  mcpLab --> mcpServer["MCP server"]
  directMcp["Direct MCP client"] --> mcpServer
  mcpServer --> labService["Lab service"]
  labService --> logProvider["Log provider"]
  labService --> metricProvider["Metric provider"]
  labService --> taskProvider["Task provider"]
```

The preceding diagram has these connections:

- The A2A server (`A2aServer`) calls the MCP lab client (`McpLab`).
- The MCP lab client calls the MCP server (`McpServer`).
- A direct MCP client calls the MCP server.
- The MCP server calls the lab service (`LabService`).
- The lab service calls the log provider (`LogProvider`).
- The lab service calls the metric provider (`MetricProvider`).
- The lab service calls the task provider (`TaskProvider`).

## Operations

Each operation lists the A2A skill id, then the MCP tool name.

1. `list_log_sources` (`list-log-sources`, `list_log_sources`) lists log sources.
2. `query_logs` (`query-logs`, `query_logs`) reads log records for one source.
3. `list_metrics` (`list-metrics`, `list_metrics`) lists metrics.
4. `query_metric` (`query-metric`, `query_metric`) reads samples for one metric.
5. `list_tasks` (`list-tasks`, `list_tasks`) lists tasks.
6. `start_task` (`start-task`, `start_task`) waits until the run is terminal unless `wait` is false.
7. `get_task_status` (`get-task-status`, `get_task_status`) reads one run.

The default `start_task` timeout is 60 seconds.

## Time ranges

Time ranges are half-open Coordinated Universal Time (UTC) intervals, `[start, end)`.

A timestamp in the range is greater than or equal to `start` and less than `end`.

## Implementations

This table lists the implementations behind the provider traits:

| Implementation | Role |
| --- | --- |
| `MemoryLogs` | In-memory `LogProvider` |
| `MemoryMetrics` | In-memory `MetricProvider` |
| `MemoryTasks` | In-memory `TaskProvider` |
| `AasClient` | Asset Administration Shell (AAS) `AssetCatalogProvider` |
| `MemoryCatalog` | In-memory `AssetCatalogProvider` |
| `ScriptedLive` | In-crate `LiveSource` |
| `Ros2Tasks` | `TaskProvider` for Robot Operating System 2 (ROS 2) actions |
| `IndustrialLogs`, `IndustrialMetrics`, `IndustrialTasks` | Use `AssetCatalogProvider` and `LiveSource` |

## Related pages

Read these related pages, including Open Platform Communications Unified Architecture (OPC UA) and Standardization in Lab Automation (SiLA) 2:

- [Run the memory lab](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Run-the-memory-lab)
- [Serve A2A and MCP](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Serve-A2A-and-MCP)
- [Run a scripted industrial lab](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Run-a-scripted-industrial-lab)
- [Expose ROS 2 actions as tasks](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Expose-ROS-2-actions-as-tasks)
- [A2A](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/A2A)
- [MCP](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/MCP)
- [Asset Administration Shell](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/AAS)
- [OPC UA](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/OPC-UA)
- [SiLA 2](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/SiLA-2)
- [ROS 2](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/ROS-2)
- [README](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/blob/main/README.md)
