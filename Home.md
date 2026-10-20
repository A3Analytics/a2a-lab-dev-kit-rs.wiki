# A2A-LAB devkit overview

A2A-LAB devkit routes client calls to lab logs, metrics, tasks, and images. Those values are the [A2A-LAB primitives](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Primitives). Agent2Agent (A2A) and Model Context Protocol (MCP) expose all twelve operations. Standardization in Lab Automation (SiLA) 2 serves logs, metrics, tasks, and named-source images. The crate name is `a2a-lab-dev-kit`.

An optional browser uses the same A2A HTTP+JSON routes when an application enables the `web-ui` feature and calls `A2aServer::with_web_ui`. [Open the optional web interface](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Open-the-optional-web-interface) covers that opt-in. The default build leaves the browser off.

The standalone [A2A-LAB TCK](https://github.com/A3Analytics/a2a-lab-tck/tree/1fd47d5c73e6fa3f7bd6505d75e43ee68cae33fd) checks deterministic lab behavior over A2A and MCP. It is separate from the upstream A2A protocol TCK and does not establish certification.

## Interfaces and providers

The following diagram shows the interfaces and providers around `A2aLabService`. [Interfaces and providers](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Interfaces-and-providers) defines those terms.

```mermaid
flowchart LR
  accTitle: A2A-LAB devkit
  accDescr: A2A, MCP, and SiLA 2 call A2aLabService. A2aLabService uses AAS, OPC UA, ROS 2, SiLA 2, and Custom.
  subgraph interfaces [Interfaces]
    a2a["A2A"]
    mcp["MCP"]
    sila["SiLA 2"]
  end
  lab["A2aLabService"]
  subgraph providers [Providers]
    aas["AAS"]
    opc["OPC UA"]
    ros["ROS 2"]
    silaProvider["SiLA 2"]
    custom["Custom"]
  end
  interfaces --> lab
  lab --> providers
```

In the preceding diagram, Agent2Agent (A2A), Model Context Protocol (MCP), and Standardization in Lab Automation (SiLA) 2 call `A2aLabService`. AAS, Open Platform Communications Unified Architecture (OPC UA), Robot Operating System 2 (ROS 2), SiLA 2, and Custom fulfill logs, metrics, and tasks. A custom provider can also fulfill images. `A2aLabService` uses those providers. SiLA 2 is both the inbound interface and a remote provider. The inbound server exposes named-source images. The remote provider does not.

## Related pages

Read these pages:

- [Interfaces and providers](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Interfaces-and-providers)
- [A2A-LAB primitives](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Primitives)
- [Implementations](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Implementations)
- [Run the memory lab](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Run-the-memory-lab)
- [Serve A2A and MCP](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Serve-A2A-and-MCP)
- [Open the optional web interface](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Open-the-optional-web-interface)
- [Expose ROS 2 actions as tasks](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Expose-ROS-2-actions-as-tasks)
- [Implement a custom provider](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Implement-a-custom-provider)
- [A2A-LAB TCK](https://github.com/A3Analytics/a2a-lab-tck/tree/1fd47d5c73e6fa3f7bd6505d75e43ee68cae33fd)
- [README](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/blob/main/README.md)
