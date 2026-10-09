# Custom

A custom provider supplies lab logs, metrics, tasks, or images for equipment that uses its own interface.

## Role in A2A-LAB devkit

Custom is a provider. Implement `LogProvider`, `MetricProvider`, `TaskProvider`, `ImageProvider`, or a combination of those traits. Pass the log, metric, and task implementations to `A2aLabService::new`. Pass an image implementation to `with_images`. A service can mix built-in providers and a custom provider.

The following diagram shows that contract:

```mermaid
flowchart LR
  accTitle: A custom provider fulfills primitives
  accDescr: A2aLabService uses a custom provider. The custom provider implements LogProvider, MetricProvider, TaskProvider, or ImageProvider. with_images accepts ImageProvider.
  lab["A2aLabService"] --> custom["Custom provider"]
  custom --> logs["LogProvider"]
  custom --> metrics["MetricProvider"]
  custom --> tasks["TaskProvider"]
  custom --> images["ImageProvider"]
  images --> attached["A2aLabService::with_images"]
```

In the preceding diagram, `A2aLabService` uses a custom provider. The custom provider implements `LogProvider`, `MetricProvider`, `TaskProvider`, or `ImageProvider`. `A2aLabService::with_images` accepts `ImageProvider`.

The [A2A-LAB primitives](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Primitives) define that contract. [Implement a custom provider](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Implement-a-custom-provider) shows how to write one, including `ImageProvider`. [Implementations](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Implementations) lists the built-in providers.

## Example

`A2aLabService` uses `OvenLogs` for logs, `MemoryMetrics` for metrics, and `MemoryTasks` for tasks.

```mermaid
flowchart LR
  accTitle: A2aLabService uses OvenLogs and memory providers
  accDescr: A2aLabService uses OvenLogs for logs, MemoryMetrics for metrics, and MemoryTasks for tasks.
  service["A2aLabService"] -->|logs| oven["OvenLogs"]
  service -->|metrics| metrics["MemoryMetrics"]
  service -->|tasks| taskProvider["MemoryTasks"]
```

In the preceding diagram, `A2aLabService` uses `OvenLogs` for logs, `MemoryMetrics` for metrics, and `MemoryTasks` for tasks.

```rust
let service = A2aLabService::new(OvenLogs::new()?, MemoryMetrics::new(), MemoryTasks::new());
let outcome = service
    .execute(A2aLabCommand::ListLogSources(ListLogSourcesRequest {
        page: PageRequest::new(None, 100)?,
    }))
    .await?;
```

Run this command from the repository root:

```bash
mise exec -- cargo run --example custom_provider
```

The example prints:

```text
log source: oven
```

The full source is [custom_provider.rs](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/blob/main/examples/custom_provider.rs). [Implement a custom provider](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Implement-a-custom-provider) walks through the same program.

## Related

- [Implement a custom provider](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Implement-a-custom-provider)
- [Interfaces and providers](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Interfaces-and-providers)
- [A2A-LAB devkit overview](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Home)
- [A2A-LAB primitives](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Primitives)
- [Implementations](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Implementations)
