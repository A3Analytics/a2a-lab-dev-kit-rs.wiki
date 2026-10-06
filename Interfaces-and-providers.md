# Interfaces and providers

An interface exposes the A2A-LAB primitives to a client. A provider fulfills one or more of those primitives. `A2aLabService` connects the interfaces to the providers.

## How they connect

The following diagram shows that connection:

```mermaid
flowchart LR
  accTitle: Interfaces and providers
  accDescr: Interfaces call A2aLabService. A2aLabService uses built-in providers and custom providers.
  interfaces["Interfaces"] --> lab["A2aLabService"]
  lab --> builtin["Built-in providers"]
  lab --> custom["Custom providers"]
```

In the preceding diagram, interfaces call `A2aLabService`. `A2aLabService` uses built-in providers and custom providers.

## Interfaces

These interfaces are supported:

- [A2A](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/A2A)
- [MCP](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/MCP)
- [SiLA 2](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/SiLA-2)

## Providers

These providers are supported:

- [Asset Administration Shell](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/AAS)
- [OPC UA](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/OPC-UA)
- [ROS 2](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/ROS-2)

## Custom providers

A machine without a supported standard uses a custom provider. Implement `LogProvider`, `MetricProvider`, `TaskProvider`, or a combination of those traits. Pass the implementations to `A2aLabService`. A service can mix built-in providers and custom providers.

The [A2A-LAB primitives](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Primitives) define that contract. [Implementations](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Implementations) lists the built-in providers.

## Related

- [A2A-LAB devkit overview](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Home)
- [A2A-LAB primitives](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Primitives)
- [Implementations](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Implementations)
