---
Summary: How Temporal — the durable workflow runtime under [[Orchestrator-Service]] — actually works, in AtlasForge terms. A Worker polls a task queue and executes Workflows (deterministic, replayed orchestration) and Activities (non-deterministic side-effects, auto-retried); a Client starts and signals workflows. Activities are **registered by passing an object to `Worker.create({ activities })`** and **invoked by name** — a workflow's `proxyActivities<T>()` is matched to the registered object's keys at RUNTIME, not typechecked. Identity is `workflowId`; durability comes from a replayed event history. The determinism rules and our conventions on top of this live in [[Temporal-Workflow-Activity-Boundary]].
Tags: #temporal #runtime #workflow #activity #worker #atlasforge
---

# Temporal

The durable-execution runtime under [[Orchestrator-Service]]. This atom is the *mechanics*; the rules we hold on top of it are [[Temporal-Workflow-Activity-Boundary]].

## The four moving parts
- **Workflow** — deterministic orchestration code (the skeleton: fan-out, signals, retry loops). Temporal **replays** it to reconstruct state, so it must be deterministic (no I/O, no `Date`, no randomness). Lives in `src/workflows/`.
- **Activity** — a plain async function doing the non-deterministic work (LLM/ADK call, DB, Pub/Sub, HTTP). Auto-retried on failure. Lives in `src/activities/`.
- **Worker** — a long-running process that **polls a task queue** and executes the workflow + activity tasks it receives. No inbound HTTP — it polls outbound. Constructed in `worker.ts`, which runs **two** Workers: the main one on task queue `orchestrator` (workflows + most activities) and an activity-only, env-throttled one on `gemini-image-gen` (`taskQueues.ts`).
- **Client** — starts workflows and sends them signals. In the orchestrator the [[PubSub-Topology]] ingress adapter is the client: a `create` request → `client.workflow.start(...)`, a `message` / `approve` → `handle.signal(...)`.

## Registration & proxying (how an activity actually gets called)
This is the part that trips people up. There are three distinct roles:

| Piece | Role |
|---|---|
| `createActivities(deps)` (`src/activities/createActivities.ts`) | **Builds** the full activity object (`greet`, `publishEvent`, the ADK agents, credits, audit, compile/commit, …), injecting deps via the closure ([[Temporal-Workflow-Activity-Boundary]] §3) |
| `Worker.create({ taskQueue, activities })` (`worker.ts`) | **Registers** them — Temporal reads the object's **keys** as the activity names. The factory output is split: `generateAndProcess`/`genHeroImage`/`genLevelReference` register **only** on the `gemini-image-gen` Worker, the rest on the `orchestrator` Worker |
| `export { createActivities }` (`activities/index.ts`) | Just **re-exports** the factory for import; registers nothing |

A workflow never imports an activity's implementation. It declares the ones it needs with `proxyActivities`:

```ts
const { greet } = proxyActivities<Activities>({ startToCloseTimeout: '1 minute' });
```

`Activities` is a **type only** (`ReturnType<typeof createActivities>`), imported `import type` — erased at compile, present purely for type-checking/autocomplete. At runtime, calling `greet(name)` enqueues an activity task named `"greet"`; the Worker looks `"greet"` up in its registered `activities` object and runs it.

**Matching is by name, at runtime — NOT typechecked.** Temporal does not verify that the Worker registered every activity a workflow proxies. Consequences:
- A test Worker can register a **subset** (`{ greet: mock }`) and still drive a workflow that only calls `greet` — this is why `hello.test.ts` works.
- Proxying a name the Worker never registered fails at **runtime** ("activity not registered"), not at compile time. Keep the factory the single source so the registered set and the proxied `Activities` type can't drift.

## Durability, identity, replay
- **`workflowId`** is the workflow's identity + dedup key. The orchestrator uses `workflowId = generationId`, so a duplicate `create` for the same generation is a no-op: the start uses `REJECT_DUPLICATE` and the ingress gateway swallows `WorkflowExecutionAlreadyStartedError` as a logged dedupe.
- Temporal persists an **event history** per workflow; on worker restart it **replays** the history to rebuild in-memory state, then resumes. This is the durable-execution guarantee — a crash or deploy mid-run doesn't lose work.
- **Mid-job upgrade**: in-flight workflows finish on the code version they started on; new code affects only new tasks. A **replay test** (re-running new workflow code against recorded histories) is the CI guard that this still holds — see [[Temporal-Workflow-Activity-Boundary]] §1.

## Signals & child workflows
- **Signals** deliver external input to a *running* workflow (the workflow awaits `workflow.condition(...)`). The map-forge parent uses a signal for the clarify→approve wizard instead of the worker's resume-via-DB-state.
- **Child workflows** (`executeChild`) are how the orchestrator fans out — parent → per-level → per-room; the per-asset children are started by the **parent** after the map-scoped dedup barrier (plus flag-gated per-room eval children) — each independently durable, replacing the worker's manual `withConcurrency`.

## Where it runs
- **Local dev** — the Temporal server + Web UI run in Docker Compose (`docker compose up temporal temporal-ui`; gRPC `localhost:7233`, UI `localhost:8233`).
- **Prod** — **not live yet**: **Temporal Cloud**, namespace `atlasforge-prod.bbewr` in GCP `us-west1` (new `us-central1` namespaces are restricted), endpoint `atlasforge-prod.bbewr.tmprl.cloud:7233`, **API-key auth over TLS** (Forge Credits PR-16), with the orchestrator as an always-on Worker polling it. `config/temporalConnection.ts` reads `TEMPORAL_ADDRESS`, `TEMPORAL_NAMESPACE` and `TEMPORAL_API_KEY`; a key turns on TLS and requires the other two, and with none set it connects plaintext to `localhost:7233` in `default` (local stack). The orchestrator deploy is PR-17. Runbook: `infra/temporal/README.md`.
