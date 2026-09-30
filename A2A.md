# A2A

## Role in this SDK

A2A is one of the two agent-facing protocols. `A2aServer` and `A2aClient` speak HTTP+JSON to `LabApi`. `LabService` runs the same seven operations it exposes over MCP.

A message data part is a `LabCommand`. A started task keeps the run id as the task id. The other six commands finish as `task-n`. Subscribe emits SSE events named `task`, `statusUpdate`, and `artifactUpdate`.

![A2A](https://mermaid.ink/svg/Zmxvd2NoYXJ0IFRECiAgY2FyZFsiR0VUIGFnZW50LWNhcmQuanNvbiJdIC0tPiBzZW5kWyJQT1NUIG1lc3NhZ2Ugc2VuZCJdCiAgc2VuZCAtLT4gY29tbWFuZFsiTGFiQ29tbWFuZCBkYXRhIHBhcnQiXQogIGNvbW1hbmQgLS0%2BIGV4ZWNbIkxhYlNlcnZpY2UuZXhlY3V0ZSJdCiAgZXhlYyAtLT4ga2luZFsiTGFiQ29tbWFuZCJdCiAga2luZCAtLT58c3RhcnRfdGFza3wgcnVuVGFza1siVGFzayBpZCBpcyB0aGUgcnVuIGlkIl0KICBraW5kIC0tPnxvdGhlciBzaXh8IGRvbmVUYXNrWyJUYXNrIGlkIGlzIHRhc2stbiJdCiAgcnVuVGFzayAtLT4gcmVsb2FkWyJHRVQgdGFza3MgaWQgcmVsb2FkcyB0aGUgcnVuIl0KICByZWxvYWQgLS0%2BIG1hcHBlZFsiVGFza1N0YXRlIGlzIHRoZSBBMkEgdGFzayBzdGF0ZSJdCiAgcnVuVGFzayAtLT4gc3NlWyJHRVQgdGFza3MgaWQgc3Vic2NyaWJlIl0KICBkb25lVGFzayAtLT4gc3NlCiAgc3NlIC0tPiBldmVudHNbIlNTRSB0YXNrLCBzdGF0dXNVcGRhdGUsIGFydGlmYWN0VXBkYXRlIl0K)

## What this crate implements

The adapter lives in `src/a2a` and uses Axum and reqwest. `A2A_PROTOCOL_VERSION` is `"1.0"`. Cargo.toml does not depend on a separate A2A crate.

`GET /.well-known/agent-card.json` returns a card named `a2a-lab`. The card sets `protocolVersion` and the `HTTP+JSON` interface to `1.0`, `streaming` to true, and `pushNotifications` to false. Its skills are `list-log-sources`, `query-logs`, `list-metrics`, `query-metric`, `list-tasks`, `start-task`, and `get-task-status`. Input and output modes are `application/vnd.a2a-lab.v1+json` (`LAB_MEDIA_TYPE`).

`POST /message:send` and `POST /message/send` accept a message whose data part deserializes as `LabCommand`. A present `mediaType` must equal `LAB_MEDIA_TYPE`. A success body is a task: `id`, `contextId`, `status.state`, and one artifact data part of type `LabResult`. Protocol state names are `TASK_STATE_SUBMITTED`, `TASK_STATE_WORKING`, `TASK_STATE_COMPLETED`, `TASK_STATE_FAILED`, and `TASK_STATE_CANCELED`.

A started task stores the run id as the A2A task id. `GET /tasks/{id}` reloads that task from `TaskProvider` and uses `TaskState`. Other commands allocate `task-{n}` and finish in `TASK_STATE_COMPLETED`. `start_task` waits until the run is terminal unless `wait` is false.

`GET /tasks/{id}/subscribe` emits SSE events named `task`, `statusUpdate`, and `artifactUpdate`. Query-log and query-metric pages become one artifact chunk per item. Later chunks set `append`; the last chunk sets `lastChunk`. Other results are a single chunk. `statusUpdate` sets `final` when the task state is terminal.

Failures return `{ "code", "message" }`. `invalid` and `protocol` are HTTP 400, `not_found` is 404, `unavailable` is 503, and `transport` is 502.

With no listener, `A2aServer::listen` binds `127.0.0.1:31000`.

## Entry points

Re-exported from the crate root:

- `A2aServer::new` and `A2aServer::listen`
- `A2aClient::new`, `list_log_sources`, `query_logs`, `list_metrics`, `query_metric`, `list_tasks`, `start_task`, `task_status`, `task`, and `subscribe`
- `bind_local`, `A2A_PROTOCOL_VERSION`, `LAB_MEDIA_TYPE`, and `StreamEvent`

`A2aClient` posts to `message:send` with role `ROLE_USER`. `subscribe` reads the SSE body after the HTTP response completes.

## Related

- [Lab SDK overview](https://github.com/A3Analytics/a2a-lab-sdk-rs/wiki/Home)
- [MCP](https://github.com/A3Analytics/a2a-lab-sdk-rs/wiki/MCP)
- [Lab SDK architecture](https://github.com/A3Analytics/a2a-lab-sdk-rs/blob/main/backlog/docs/technical/architecture/doc-1%20-%20Lab-SDK-architecture.md)
- [A2A and MCP protocols](https://github.com/A3Analytics/a2a-lab-sdk-rs/blob/main/backlog/docs/technical/protocol/doc-2%20-%20A2A-and-MCP-protocols.md)
