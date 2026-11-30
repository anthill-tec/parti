# DN — CReq to Nai's team: the Parti harness provider plugin

**Date:** 2026-11-30
**Status:** Requirements spec, ready to send (owner, 30 November 2026: "the provider plugin crate can be written by the
Nai team when you send them the requirement specs"; PRD-parti D77). Sent with DN-nai-readiness §5 (item 21) as soon as
Nai is on Sandesh.
**From:** Parti (Mainline - Parti)
**For:** Nai's team
**Related:** PRD-parti D29, D35, D57, D72 to D77; `DN-nai-readiness.md` §5 items 12, 15, 21; `../changes/CR-PRT-089.md`;
`../Architecture.md` B2 R12. Nai's documents read: `PRD-Provider-Architecture.md` §4.7, §5; `PRD-Agent-Lifecycle-Scoping.md`
§2 to §4, §7; `DN-Agentic-Provider-As-Library-Plugin.md` §1 to §5.

---
## CReq 1: an agentic provider plugin that wraps Parti's harness

**CRef**: 1
**Subject**: `nai_provider_parti` — a library plugin of the Agent kind, a thin client to Parti's harness
**From**: Parti
**Affects**: the Nai release Parti installs for its 0.2.0 (CR-PRT-089); needed by **6 January 2027**
**ChangeType**: RELEASE

### Body

**Why.** Parti's agentic harness (Python, LangGraph, Parti's own agents) runs a workflow of phases and steps for a
building project. Its LangGraph graph alone owns the workflow's control flow (D74). Nai is the **single path into the
harness** for the events each step needs (D76): Nai keeps the run's ordered event history and delivers each step's
events by calling the harness through this provider. The plugin is a thin translation layer; all agent logic, sessions
and tools stay in the harness.

**1. Declaration and configuration** (Nai's unified provider model, §4.7):

```nai
provider harness: Agent { }        // no business block needed; the harness owns prompts, models and tools
```

```toml
[providers.harness]
plugin          = "Parti"                      # this crate
endpoint        = "ws://127.0.0.1:8765/harness" # the harness's endpoint (R12; local or remote)
max_concurrency = 8                            # runs served at once
call_timeout_ms = 30000                        # handle calls only; resume returns at once
```

**2. Manifest: the standard session call sites and two Parti call sites** (`FunctionSpec`s; inputs and outputs as
`NaiRecord`s):

| Call site | Input | Output | Behaviour |
|---|---|---|---|
| `create_session` | `{ project, run }` | `{ session_id }` | the harness opens (or reopens) the run's LangGraph thread; `session_id` is its thread id |
| `handle` | `{ session_id, run, step, events: Array<Event>, key, response_schema? }` | the step's result, typed by `response_schema` | **short** events (a pick, a quick check): answered inline within `call_timeout_ms` |
| `resume` | `{ session_id, run, step, events: Array<Event>, key }` | `{ accepted: Bool, key }` | **long** steps and **gates**: accepted at once (within one second); the harness reports later by events (§4) |
| `get_context` | `{ session_id }` | `{ run, step, state }` | introspection for debugging |
| `close_session` | `{ session_id }` | `{}` | the run ended |

`Event` is a Parti CloudEvent as registered in Nai's registry (`parti.<context>.<message>/1`, D35), unwrapped to its
typed payload. `response_schema` follows Nai's per-call structured output (DN §5 D3) and is taken from the step's
registered definition, so a project's adapted workflow never needs a rebuilt plugin.

**3. Transport.** The plugin talks to the harness's endpoint by message passing (R12): CloudEvents JSON over a WebSocket,
request and reply correlated by the CloudEvents extension **`nairequestid`** (readiness item 12), one connection per
provider instance, reconnecting with backoff. (If Nai's team prefers HTTP for request and reply, Parti's harness can
serve both; please say which.)

**4. Long steps report by events, not by the call.** A `resume` never waits for the step. The harness emits
`step-progress` and `step-completed` (with its report) to Nai through its own endpoint (Nai's generic WebSocket source,
item 1), into the run's stream. **No call is held open across a long run or a person's wait** (D76).

**5. Idempotency.** Every `handle` and `resume` carries `key` = (run, step, attempt). On Nai's replay after a restart the
same key is sent again; the harness answers a repeat with its first result and never runs the step twice. The plugin
passes `key` through unchanged and does not retry a `Permanent` error.

**6. Errors** (Nai's `PluginError`, DN §5 D6): the harness's `unavailable` or a lost connection → `Transient`; a refused
call (`unknown-step`, `skill-not-held`, `schema-invalid`) → `Permanent` with the harness's reason; overload → `RateLimit`
with the harness's `retry_after`. Timeouts apply to `handle` only.

**7. Sessions and checkpoints.** Sessionful only. The harness persists each session (its LangGraph checkpointer and its
store) and is the owner of the run's agent context; the plugin stores no conversation. Nai keeps `session_id` in the
keyed state of the stage keyed by the run (Lifecycle §3), so each run has its own provider instance and session, and a
restore threads the same `session_id` again.

**8. Tools.** None through Nai's ToolRegistry: the harness's agents use their own tools behind per-role allow-lists
(D43, D76). The plugin's tool channel stays empty.

**9. Observability.** Trace propagation from `ProviderContext` into the CloudEvent's trace headers; the harness returns
its token usage per call (`usage`) for Nai's cost attribution when it exists (Lifecycle §8).

**10. Routing, on Nai's side (for the pipeline Parti writes, not the plugin).** The run's stage routes each step's events
by the step's declared **duration class** (short → `handle`; long or gate → `resume`), each route with its own capacity,
backpressure and `on_error` dead-letter queue.

### Acceptance (with a mock harness serving the endpoint)

1. `nai check` accepts a pipeline declaring `provider harness: Agent` and calling `handle`, `resume`, `create_session` and
   `close_session`; a call to an undeclared site fails the check.
2. `handle` returns the mock's result typed by the given `response_schema`; a malformed result is a typed error.
3. `resume` returns `{ accepted: true }` within one second while the mock's step runs for a minute.
4. Two runs keyed apart get two sessions; a restart restores each run's `session_id`.
5. The same `key` sent twice reaches the mock twice and the mock's first result is returned both times.
6. The mock's `unavailable` is retried as `Transient`; `unknown-step` is not retried and reaches `on_error`.
7. `nairequestid` and the trace headers are present on every request the mock receives.

### What Parti provides

The harness's endpoint and its contract (CR-PRT-089), a mock harness for these tests, the event schemas in the registry,
and a reviewer for the crate. Parti asks for a CRes with the crate's version and the Nai release that carries it.

---
