# Custom

A custom provider supplies lab logs, metrics, or tasks for equipment that uses its own interface.

## Role in A2A-LAB devkit

Custom is a provider. Implement `LogProvider`, `MetricProvider`, `TaskProvider`, or a combination of those traits. Pass the implementations to `A2aLabService`. A service can mix built-in providers and a custom provider.

The following diagram shows that contract:

```mermaid
flowchart LR
  accTitle: A custom provider fulfills primitives
  accDescr: A2aLabService uses a custom provider. The custom provider implements LogProvider, MetricProvider, or TaskProvider.
  lab["A2aLabService"] --> custom["Custom provider"]
  custom --> logs["LogProvider"]
  custom --> metrics["MetricProvider"]
  custom --> tasks["TaskProvider"]
```

In the preceding diagram, `A2aLabService` uses a custom provider. The custom provider implements `LogProvider`, `MetricProvider`, or `TaskProvider`.

The [A2A-LAB primitives](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Primitives) define that contract. [Implement a custom provider](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Implement-a-custom-provider) shows how to write one. [Implementations](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Implementations) lists the built-in providers.

## Related

- [Implement a custom provider](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Implement-a-custom-provider)
- [Interfaces and providers](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Interfaces-and-providers)
- [A2A-LAB devkit overview](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Home)
- [A2A-LAB primitives](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Primitives)
- [Implementations](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Implementations)
