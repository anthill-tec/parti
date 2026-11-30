# CR-PRT-089 — Workflow on Nai: the definition in the registry, the run's ordering in the DSL, the harness as Nai's agentic provider

**Status:** PENDING (spec drafted 2026-11-30; gap analysis not yet run; needs Nai's answer to DN-nai-readiness item 21)
**Type:** feature
**Priority:** High
**Depends on:** CR-PRT-022, CR-PRT-029, CR-PRT-038; Nai's `nai_provider_parti` (D77, readiness item 21)
**Labels:** workflow, nai, schema, events
**Phase:** 0.2.0 · wave 9
**Design reference:** `docs/research/PRD-parti.md` D26, D29, D41, D72, D73, D74, D76; `docs/research/DN-nai-readiness.md` §5 items 15, 21; `docs/Architecture.md` A4 R1, B2 R12, B6

## Context

Nai orders events in time and holds domain schema definitions, so it helps define the workflow (owner, 30 November
2026; D73). In 0.1.0 the workflow runs locally (CR-PRT-022, CR-PRT-029) with its schemas registry-ready (D9). This CR
moves it onto Nai with EntityStore (CR-PRT-038): the **workflow definition** (phases, steps, the agent definitions and
skills each step names, D72, checks and gates) is registered in Nai's schema registry, and a **workflow run** becomes an
event stream that Nai orders in time, its ordering rules written in Nai's DSL. Parti's domain keeps the rules as plain
functions (R1) and checks Nai's ordering against them.

## Scope

### §S1 The definition in the registry

The workflow definition's schemas (`parti.workflow.definition/1`, and the step, check, gate, agent-definition and skill
references it holds) and a target project's adapted definition are registered in Nai's registry under Parti's subdomain
(D39), versioned like every other Parti schema; the harness and the gateway read the active definition through Nai. A
definition that fails its schema, or names a role or skill the harness does not have, is refused at registration
(`unknown-role`, `unknown-skill`).

### §S2 The run's temporal ordering

A run's events (`step-started`, `step-completed`, `gate-decided`, `correction-made`, `step-stale`, …) are one stream per
target project, ordered by Nai. **The control flow is the harness's** (D74): its LangGraph graph alone holds the steps'
order and preconditions, the gates, the correction loop and the variants. Nai's pipeline enforces only the events' **order
and causality** (a `step-completed` only after its `step-started`; an event applied once, by its id), rejecting a causally
invalid event with the reason, and derives **staleness** as a view: a `correction-made` on data a later step read emits
`step-stale` for that step.

### §S3 The harness as Nai's agentic provider; triggering and recovery

Nai's agentic provider capability wraps the harness (owner, 30 November 2026), as Nai's documents describe it (Nai
`docs/research/PRD-Provider-Architecture.md` §4.1, §4.7, §5; `PRD-Agent-Lifecycle-Scoping.md` §2 to §4;
`DN-Agentic-Provider-As-Library-Plugin.md`):

- **The provider:** the harness is declared in the workflow's pipeline as `provider harness: Agent` (business parameters
  only in the DSL block), its backing plugin and the harness's address in `nai.toml` (`[providers.harness] plugin =
  "<the Parti harness plugin>"`). The plugin is a `NaiPlugin` of the Agent kind, a thin client to the harness's API
  (R12), whose **manifest** declares Nai's standard session call sites and **two call shapes** (D76): `handle({ session_id,
  run, events, key })` for short events, answered inline, its result typed per call by Nai's `response_schema` from the
  step's registered definition; and `resume({ session_id, run, step, events, key })` for long steps and gates, accepted
  at once, the harness reporting back by `step-progress` and `step-completed` events. A project's adapted definition
  therefore never needs a rebuilt plugin, and `nai check` still types every call. The plugin crate is written by Nai's team from Parti's requirements spec
  (D77, `docs/research/DN-nai-creq-harness-provider.md`); this CR serves the harness's endpoint and its contract, a mock
  harness for the plugin's tests, and the pipeline that calls it.
- **Event data per step, routed short and long** (D76): a pipeline stage keyed by the run receives the run's ordered
  events and routes each by the **duration class** its step declares (short, long, gate; CR-PRT-022), each route with
  its own capacity and backpressure; it calls `handle` or `resume` with **the step's event data**. The call delivers
  events to the run, whose LangGraph graph decides what they mean (D74); the harness briefs the step's agents from them,
  their skills loaded (D72, CR-PRT-081). **No call is held open across a long run or a person's wait**, and every call
  carries an **idempotency key** (run, step, attempt), answered on a repeat with its first result (R6).
- **Sessions:** Nai's provider instances are scoped to the stage worker, and keyed stages get per-key instances, so each
  run (the key) has its own provider instance and session holding its context; the harness's orchestrator and role
  agents run inside the call (Nai's providers are peers and do not call one another, so the orchestration stays in the
  harness). `max_concurrency` in `nai.toml` bounds the runs served at once.
- **Recovery:** Nai's checkpointing, rewind and restart (readiness item 15) resume a run from its last checkpointed event
  without repeating a completed step.

## Acceptance criteria

- [ ] (integration, Nai's test harness, `nai test`) The 0.1.0 definition registers under Parti's subdomain and is read back unchanged; an edited copy naming an unknown skill is refused with `unknown-skill`.
- [ ] A `step-completed` with no `step-started` before it, and a second event with an id already applied, are rejected by the pipeline with their reasons; the run's state is unchanged.
- [ ] (D74) The step order, preconditions and gates live only in the harness's graph: the pipeline's source holds no rule naming a step of the definition (reviewed at VERIFY), and *Build from data* is refused by the graph, not by Nai, before *Calibrate the sheets* completes.
- [ ] A `correction-made` on a table behind *Build from data* emits `step-stale` for each later step that read it.
- [ ] Replaying the run's stream through Parti's `evolveWorkflow` (R1) gives the same state as the run, and Parti's `decideWorkflow` agrees with every decision Nai's ordering made on a synthetic run of 50 events.
- [ ] The harness's provider manifest declares `handle` and `resume`; `nai check` types a pipeline calling them, a `handle` result typed by the step's `response_schema`.
- [ ] A short step's events are answered inline by `handle`; a long step's `resume` returns its acceptance within a second, and its `step-completed` arrives later as an event; a gate's `resume` holds no call while the gate is open.
- [ ] A call repeated with the same idempotency key (as after a restart's replay) returns the first result, and the step is not run again.
- [ ] Two runs keyed apart hold separate provider sessions: run A's context never appears in run B's brief.
- [ ] Events routed by duration class reach the harness, which briefs the step's named agents with their skills loaded and the event data in the brief (scripted model).
- [ ] After a restart mid-run, the run resumes from its last checkpoint and no completed step is briefed again.

## Estimated size

8 points.

## Non-goals

The later phases' definitions; the DSL's other uses (routing, derived views, intake: D41); running agents inside Nai
(D55's maintenance agents are CR-PRT-087); a user interface for editing the definition.
