# Embedded Personal Agent service

`cmd/personal-agent` is the headless entry point for embedding an Agent in an
existing application. The host application supplies its user interface,
authenticated user identity, business data and tools. SopAgent owns planning,
dynamic Agent definitions, independent Agent invocations, task state, user
confirmation and reusable SOP snapshots.

The service uses the existing MySQL repository. It does not start Studio,
coding CLIs, Docker sandboxes or the software delivery integrations.

See the [current sequence diagrams](sequence-diagrams.md) for the task and
gateway call flow, the [demo recordings](demo/README.md) for the complete
scenario, and the [discussion diagram archive](discussion-diagrams.md) for
earlier designs and the superseded polling flow.

## Responsibilities

| Component | Owns |
| --- | --- |
| SopAgent | Planner, generated role definitions, dependency graph, Agent execution, task and event records, confirmation, SOP definitions and snapshots |
| Host backend | User authentication, project membership, model gateway, attachments, business tables, business validation and execution tools |
| Host frontend | Request entry, file upload, task progress, role results, confirmation and SOP selection |

Keep deployment credentials, real business tables and organization-specific
adapters in the host backend. No business roles are seeded by this service:
the Planner generates them from the current request and the available tools.

## Configure and start

Use the Go version declared in `go.mod` and an accessible MySQL database.
Create `local.env` in the repository root for this machine's configuration.
`/local.env` and `/local.env.*` are ignored by Git. The command loads
`local.env` from its working directory automatically; exported environment
variables take precedence, including explicitly exported empty values.

```dotenv
AGENTFLOW_MYSQL_DSN='user:password@tcp(127.0.0.1:3306)/agentflow'
SOP_AGENT_ADDR='127.0.0.1:8091'
SOP_AGENT_SERVICE_TOKEN='<server-to-server token>'
SOP_AGENT_GATEWAY_URL='http://127.0.0.1:3009/internal/sop'
SOP_AGENT_GATEWAY_TOKEN='<different gateway token>'
```

Start the service from the repository root:

```bash
go run ./cmd/personal-agent
```

Use `-env-file /absolute/path/to/local.env` for a different configuration file,
or `-env-file ''` to use only the process environment. A missing default
`local.env` is allowed; an explicitly requested missing file fails startup.
The loader supports `export KEY=value`, single- and double-quoted values,
comments, and common double-quoted escapes. It treats shell expressions and
variable references as literal data: no command execution or interpolation.
Configuration errors identify the line without printing its contents.

The Go service reads only its database, listener and gateway settings from
this file. **Model configuration and model calls belong to the host backend's
gateway.** Configure the host separately in `data-agent-chat/backend/.env`:

```dotenv
SOP_AGENT_SERVICE_URL='http://127.0.0.1:8091'
SOP_AGENT_SERVICE_TOKEN='<same service token as SopAgent local.env>'
SOP_AGENT_GATEWAY_TOKEN='<same gateway token as SopAgent local.env>'
SOP_AGENT_PROJECT_ID='listing-demo'
SOP_AGENT_ACTOR_ID='local-demo-user'

# Model settings are used only by the host backend.
OPENAI_BASE_URL='https://your-authorized-model-gateway.example/v1'
OPENAI_API_KEY='<model API key>'
MODEL_NAME='<model identifier>'
```

Keep the two configuration files independent. Match the service token and
gateway token between the two sides; the host backend does not load SopAgent's
`local.env`. To change the model, update the host's `backend/.env` and restart
the host backend. Launch that backend using its own environment file:

```bash
# Run from the data-agent-chat/backend directory.
uv run --env-file .env python -m uvicorn app.main:app --host 127.0.0.1 --port 3009
```

Keep both actual configuration files local. Do not include their contents in
logs or commits.

The default listener is `127.0.0.1:8091`. Set `SOP_AGENT_ADDR` or `-addr` to
change it. Health is available at `GET /health`; it reports no configuration or
business data. A remote deployment should use TLS between services.

Run exactly one headless service instance against a database. Before accepting
requests, the command reconciles interrupted tasks left by a previous process:
active tasks become failed, and in-flight write calls become unknown. It does
not replay their operations. This runtime recovery is independent of schema
migrations and seed data. Starting another instance on a different address or
host against the same database is unsupported in this MVP.

`repo.Open` performs only incremental schema DDL for missing tables, columns
and indexes. Production uses MySQL. Baseline schema, data migrations and seed
data follow the repository's manual SQL migration policy.
The two new table baselines are in `migrations/034_personal_agent.sql` for
operators who prepare schema manually; the service never executes that script.

## Host backend API

All `/v1/personal-agent/*` requests require these headers:

```http
Authorization: Bearer <SOP_AGENT_SERVICE_TOKEN>
X-Project-ID: <project resolved by the host backend>
X-Actor-ID: <user resolved by the host backend>
Content-Type: application/json
```

The host backend must resolve identity from its authenticated session and
verify project membership before forwarding a request. It must not forward
arbitrary browser-supplied identity headers. Tokens stay on the server. The
bundled `data-agent-chat` integration is intended for a local, trusted MVP;
applications with accounts must supply their own identity binding.

| Method | Path suffix under `/v1/personal-agent` | Result |
| --- | --- | --- |
| GET | `/capabilities` | `{ "tools": [...] }` |
| GET | `/tasks` | `{ "tasks": [...] }` scoped to the current actor and project |
| POST | `/tasks` | Create a task and stream its progress with `Accept: text/event-stream`; otherwise `202` JSON |
| GET | `/tasks/{id}/events` | Latest complete snapshot, then new progress until a stop state |
| GET | `/tasks/{id}` | One-time JSON snapshot for inspection or backend queries |
| POST | `/tasks/{id}/feedback` | Revise the task and stream this round's progress; otherwise `202` JSON |
| POST | `/tasks/{id}/confirm` | Confirm and stream execution progress; otherwise `202` JSON |
| GET | `/sops` | `{ "sops": [...] }` within the caller's authorized scope |

Create a task with `POST /tasks`, `Content-Type: application/json` and
`Accept: text/event-stream`:

```json
{
  "request": "Describe the requested work here",
  "context": { "attachmentId": "host-owned-file-id" }
}
```

Use `sopId` to request reuse of an existing SOP. The saved roles and plan are
loaded for a new execution; current input, business facts and confirmation
belong to the new task. The service does not reuse the previous task's live
Agent conversation as the new request's state.

Submit a correction while the task is waiting for confirmation:

```json
{ "revision": 7, "message": "Clarify or correct the proposed scope" }
```

Confirm the exact proposal currently displayed:

```json
{ "revision": 12, "planHash": "<hash from the latest task>" }
```

`revision` and `planHash` must come from the latest task response. A stale
confirmation or correction returns `409`; reopen the progress stream and review
the changed proposal. Confirmation also saves or reuses the SOP and starts
execution; no separate save-SOP or start-execution call is required.

Errors are JSON objects with an `error` string. Missing or invalid credentials
return `401`; missing scope or invalid JSON returns `400`; resources outside
the caller's scope return `404`. Request bodies are limited to 2 MiB.

### Progress streams and recovery

The three POST endpoints opt into HTTP `200` SSE with
`Accept: text/event-stream`. Use `fetch` to read the POST response directly;
do not immediately open another GET subscription. Without that Accept media
type they retain the existing HTTP `202` JSON behavior. The GET events endpoint
always returns SSE. Authentication, validation and conflict errors are returned
as ordinary JSON before SSE headers are sent.

Every SSE `data` value is the complete task object, with no wrapper. Its `id`
is the task's numeric `revision`. The first frame is always `task.snapshot`,
which may already reflect work completed since the POST was accepted.

| Event | Meaning |
| --- | --- |
| `task.snapshot` | Replace local state with the latest complete task |
| `task.updated` | Replace local state with the new complete task |
| `task.waiting_confirmation` | Update state, show the confirmation UI and end this round |
| `task.succeeded` | Update state with the successful result and end this round |
| `task.failed` | Update state with the failure and end this round |

The server closes the stream after a waiting, succeeded or failed event. If the
initial snapshot is already in one of those states, it sends the snapshot and
the matching stop event, then closes. Ignore SSE comment heartbeats, sent every
15 seconds. Proxies should forward chunks immediately and disable buffering;
the demo BFF relays the stream without accumulating it.

On refresh, history selection or reconnection, call only
`GET /tasks/{id}/events`. Its first snapshot restores the page and subsequent
events keep it current; a preceding `GET /tasks/{id}` is unnecessary. The
one-time JSON GET remains available for inspection, not normal UI polling.

Each subscriber retains only the newest pending full snapshot, so a slow
reader can see revision gaps. The endpoint does not replay earlier SSE frames
or honor `Last-Event-ID` as a replay cursor; it always starts from the latest
snapshot. Persisted business history remains available in the task's `events`
field. Ignore older revisions and callbacks from a replaced subscription.

Disconnecting unsubscribes the browser, while background work continues. EOF
before a stop event should reconnect through the GET events endpoint with
backoff when the task ID is known. Never automatically replay a creation,
feedback or confirmation POST after a network failure. If a creation response
is lost before its task ID arrives, report the uncertain result and inspect the
task list before creating another task.

## Generic gateway contract

The service calls only the gateway base URL configured by the operator. A task
cannot provide an arbitrary tool URL or model endpoint. Gateway calls use
`Authorization: Bearer <SOP_AGENT_GATEWAY_TOKEN>` and trusted project and actor
scope headers. The host backend validates this token before reading data or
invoking its model.

### List tools

`GET {gateway}/capabilities`:

```json
{
  "tools": [
    {
      "name": "lookup_record",
      "description": "Look up an authorized record by its stable identifier",
      "effect": "read",
      "inputSchema": {
        "type": "object",
        "properties": { "id": { "type": "string" } },
        "required": ["id"],
        "additionalProperties": false
      }
    }
  ]
}
```

Tool names, descriptions and schemas describe project capabilities. The
Planner can create new roles and task instructions, but can only assign
registered tools. Tools marked `write` are not available before confirmation.

The host may also declare `requiredPhase: "analysis"` or
`requiredPhase: "execution"` on a tool. The Planner must assign that capability
to the named phase. Before a phase completes, the runtime requires a successful
tool-call receipt; an Agent's generated completion message is insufficient.
Unresolved analysis questions may pause for user input without those receipts,
but they block confirmation. The listing demo requires a preview before
confirmation and execution plus read-back receipts afterwards. Omit the field
for optional tools. Business tools must return an error for failed acceptance,
such as a read-back mismatch, instead of treating a model summary as evidence.

### Invoke the model

`POST {gateway}/model` receives:

```json
{
  "purpose": "planner",
  "system": "Runtime-generated instructions and the required JSON contract",
  "messages": [ { "role": "user", "content": "Task input" } ]
}
```

Return ordinary JSON `{ "content": "<model response text>" }`; model token
streaming is not required for task progress streams. The service supplies the
required structured response contract in the system prompt. Each generated
Agent receives its own model invocation and bounded context. The gateway
holds model credentials; they are never sent to the browser or saved in role
definitions. Use the model provider and deployment region approved for the
host application.

### Execute a tool

`POST {gateway}/tools/{name}` receives:

```json
{
  "taskId": "task-id",
  "callId": "stable-call-id",
  "arguments": { "id": "record-id" },
  "approval": {
    "taskId": "task-id",
    "revision": 12,
    "planHash": "approved-proposal-hash"
  }
}
```

Return `{ "result": <structured result> }`. The `approval` field is used for
confirmed execution. The backend is responsible for domain authorization,
input validation, idempotency, concurrency checks and reading back results.
A workflow confirmation does not by itself authorize arbitrary business
writes. Production adapters must bind approval to the concrete immutable
business change plan and validate it at their write boundary.

## MVP boundaries

- Roles are generated at runtime, not selected from seeded business personas.
- Execution is bounded by the configured tool registry and runtime limits.
- SOPs preserve generated definitions and a task graph, rather than replaying
  a previous chat transcript.
- First use and SOP reuse both pause before confirmed execution.
- The business adapter in `data-agent-chat` demonstrates local business data
  and simulated operations. Real production writes require the host system's
  authorization and conditional update semantics.
- This headless path shares repository infrastructure with LoopForge. It does
  not yet import arbitrary Studio workflows or replace the existing CLI
  workflow Engine.
- Task status is durable. A single instance performs background execution;
  restart recovery records interrupted work as failed and uncertain writes as
  unknown. Inspect actual business results before retrying or creating another
  task. Durable multi-worker scheduling and automatic write retries are not
  implemented.

## Focused checks

```bash
go test ./internal/application/personalagent ./internal/httpapi/personalagentapi
go test ./cmd/personal-agent
go build ./cmd/personal-agent
```

These checks require the declared Go toolchain. Unit tests use test doubles
and the test-only repository helper, not production credentials or business
data.

## Core technology notes and iteration guidance

This section separates the current implementation from recommended next steps. It is intended as a technical design record for future iterations and as a guide to explaining the system's core decisions.

### Agent incubation lifecycle

The current service generates role definitions and a dependency graph for each request. It runs each Agent with bounded context and registered tools, pauses for user confirmation before writes, and can save the resulting definitions and graph as a reusable SOP. Reuse starts a fresh task with current input and business facts; it does not continue the old task's conversation.

A useful way to explain this design is as a controlled lifecycle:

1. **Discover:** read the request, authorized capabilities and relevant context.
2. **Plan:** generate a structured proposal containing roles, dependencies, expected outputs and any unresolved questions.
3. **Validate:** check role/tool assignments, graph shape, required tool receipts, scope and resource limits.
4. **Review:** present a versioned proposal and require confirmation tied to its revision and hash.
5. **Execute:** run ready graph nodes with isolated Agent context; gate writes on confirmed approval and host-side authorization.
6. **Learn:** save a reviewed SOP snapshot, then measure its reuse quality before promoting changes to a shared catalog.

For future “incubation” work, treat generated role definitions as candidates, not trusted executable code. Add explicit provenance (originating request/SOP version), schema and policy validation, bounded tool permissions, evaluation results, and a human review/promotion step before shared reuse. Keep task-specific facts out of reusable role instructions unless they are deliberately generalized and reviewed. Version the role set and graph together so a run can be reproduced against the exact proposal it confirmed.

### RAG design recommendation

RAG is not currently a built-in service capability. If knowledge retrieval is added, keep the host backend as the owner of source access, ACLs, ingestion and business truth; expose retrieval through a registered read-only gateway tool. This preserves the existing trust boundary and lets the host filter results for the authenticated actor and project before they reach the model.

A practical first version can use MySQL for document metadata, source identity, tenant/project scope, ACL attributes, content hashes, chunk versions and ingestion status, with full-text search and/or a separately operated vector index for candidate retrieval. Store chunk text only where the host's retention policy permits it. Use hybrid retrieval (keyword plus vector), apply authorization filters before returning candidates, then rerank a small authorized set. Return source IDs, titles, stable locations and quoted evidence spans alongside text so the Agent can cite evidence and the UI can show provenance. Do not rely on prompt instructions to enforce access control.

Keep ingestion idempotent: identify a source by a stable host key and content/version hash, replace or retire stale chunks atomically, and make deletion propagate to every index. Track embedding model/version and chunking configuration so re-embedding can be scheduled and compared. Evaluate retrieval separately from answer quality using a representative, permission-aware query set; measure recall@k, citation correctness, freshness and unauthorized-result rate. Start with a small corpus and read-only use cases before enabling retrieved knowledge to influence writes.

### Database and persistence guidance

MySQL is the production system of record for tasks, events and SOP definitions. Keep durable workflow state, revisions, approvals, tool-call receipts and execution outcomes relational and queryable. Use transactions for state transitions that must agree (for example, revision/hash validation and transition to confirmed), unique constraints for idempotency keys, and explicit indexes for the actor/project/status/time access patterns. Keep external business writes in the host system and use its conditional updates/read-back semantics; a local task transaction cannot make a remote side effect atomic.

If RAG is introduced, choose the retrieval store based on measured corpus size, latency, filtering and operations needs rather than adding a vector database by default. A MySQL-backed first stage may be enough for metadata and keyword search; a vector extension or dedicated vector service can be added behind a retrieval adapter when recall or latency measurements justify it. Treat the vector index as derived data, rebuildable from authorized source records, never as the authority for ACLs or business facts. Record schema changes as manual ordered SQL migrations under `migrations/`; production startup remains limited to incremental missing-schema DDL and must not seed or rewrite business data.

For scale beyond the current single-instance MVP, move background execution to a durable queue/lease model with bounded retries, explicit deduplication and recovery of uncertain side effects. Before doing so, define state-transition ownership and idempotency at both the task layer and each host tool boundary. Never infer that a timed-out write failed; reconcile by reading the host system before retrying.

### Interview discussion path

A concise technical walkthrough can follow this sequence:

- **Why a headless service:** separate orchestration from the host's UI, identity, business data and model gateway, so deployments can reuse the agent lifecycle without importing one business application's assumptions.
- **How agents are created safely:** generate structured roles and a dependency graph dynamically, validate against a fixed tool registry, isolate invocation context, and require version-bound confirmation for writes.
- **How execution remains observable:** persist task revisions and events, expose complete snapshots over SSE, and distinguish accepted progress from authoritative tool receipts and read-back results.
- **How SOP reuse differs from replay:** reuse reviewed role/graph definitions while supplying fresh task input and facts, avoiding stale conversation state.
- **How knowledge retrieval could fit:** keep source authorization and retrieval in the host, expose evidence through a read-only capability, cite provenance, and evaluate retrieval before allowing it to affect actions.
- **What remains an MVP trade-off:** one service instance, restart recovery that marks interrupted work failed, no automatic replay of uncertain writes, and no built-in RAG or durable multi-worker scheduler.

When describing future work, label it as a proposal and explain the measured trigger for adopting it (for example, corpus size, retrieval quality, task throughput or recovery requirements), rather than implying it is already implemented.
