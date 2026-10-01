# OPC UA

## Role in this dev kit

OPC UA is an outbound history client, not an agent-facing protocol. Catalog bindings may point a lab token at an `Endpoint::OpcUa` node. `IndustrialLogs`, `IndustrialMetrics`, and `IndustrialTasks` read history only through `LiveSource`. `OpcUaClient` is not a `LiveSource`.

Catalog bindings feed `LiveSource`. `ScriptedLive` is the implementation in this crate. `OpcUaClient::read_history` is a separate helper and is not wired into that path.

![OPC UA](https://mermaid.ink/svg/Zmxvd2NoYXJ0IFRECiAgYmluZGluZ1siQmluZGluZyByb2xlIG1ldHJpYyBvciBsb2dfc291cmNlIl0gLS0%2BIGluZHVzdHJpYWxbIkluZHVzdHJpYWxNZXRyaWNzIG9yIEluZHVzdHJpYWxMb2dzIl0KICBpbmR1c3RyaWFsIC0tPiBsaXZlWyJMaXZlU291cmNlLnF1ZXJ5X21ldHJpY3Mgb3IgcXVlcnlfbG9ncyJdCiAgbGl2ZSAtLT4gc2NyaXB0ZWRbIlNjcmlwdGVkTGl2ZSJdCiAgZW5kcG9pbnRbIkVuZHBvaW50IE9wY1VhIl0gLS0%2BIHJlYWRlclsiT3BjVWFDbGllbnQucmVhZF9oaXN0b3J5Il0KICByZWFkZXIgLS0%2BIHBvaW50c1siTWV0cmljUG9pbnRzIGluc2lkZSB0aGUgaGFsZi1vcGVuIHJhbmdlIl0K)

## What this crate implements

The `opcua` feature is on by default and compiles `a2a_lab_dev_kit::opcua` against `async-opcua-client` 0.19. The public surface is `OpcUaClient`, `OpcUaClient::read_history`, `namespace_index`, and `filter_half_open`.

`OpcUaClient::new` stores a PKI directory, username, and password. `read_history` requires an OPC UA endpoint. It rejects a `security_policy` that contains `None`. The session disables automatic server trust (`trust_server_certs(false)`), enables certificate verification (`verify_server_certs(true)`), does not create a sample key pair, and authenticates with a username token. The namespace index comes from the server namespace array for `namespace_uri`. The node id is `ns={index};{node_id}`.

The history read is raw data (`is_read_modified` false), with source timestamps, no bounds, and no value cap. Missing history support (`BadHistoryOperationUnsupported`) is `unavailable`. Each value must be a double with a source timestamp. `filter_half_open` drops samples that are not inside the lab range `[start, end)`. `namespace_index` returns the index of a URI in a namespace list, or `not_found`.

## Entry points

With the `opcua` feature, use `opcua::OpcUaClient::read_history`, `opcua::namespace_index`, and `opcua::filter_half_open`. These items are not re-exported at the crate root. `Endpoint::OpcUa` is re-exported and carries `url`, `security_policy`, `security_mode`, `identity`, `node_id`, `namespace_uri`, and `browse_path`.

## Related

- [Lab dev kit overview](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/Home)
- [Asset Administration Shell](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/AAS)
- [SiLA 2](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/wiki/SiLA-2)
- [Industrial equipment connectors](https://github.com/A3Analytics/a2a-lab-dev-kit-rs/blob/main/backlog/docs/technical/industrial/doc-3%20-%20Industrial-equipment-connectors.md)
