# DN — The event model: how Parti's participants talk

**Date:** 2026-12-01
**Status:** **Approved by the owner, 1 December 2026, section by section (PRD-parti D93).** Consolidation (owner, 1 December 2026: "another gap in design is the event model we are
designing for interconnecting the various software participants with the main Parti code"). It gathers what R5, R6, R12,
D29, D35, D57, D73 to D76, D86, D88 and D89 to D92 decided into one model, adds the conventions they left open, and lists
the messages up to D92. Reviewed on the Lavish page `.lavish/event-model.html`.

## 1. The participants

| Participant | Runs as | Publishes | Consumes |
|---|---|---|---|
| **Gateway** | Bun process; hosts the domain's contexts (R1), the page, the CLI and the agent API; the local bus before Nai (D89) | its contexts' integration events; replies, refusals, snapshots | commands and queries from the page, the CLI, the harness and the plugins |
| **Page** | the browser (VanJS) | commands, queries, interaction events | events, snapshots, workspace commands (`show`) |
| **Harness** | Python process; owns the workflow's control flow (R14) and its agents (R15) | commands to the gateway (as the agent), queries, `step-progress`, `step-completed` with the report | `handle` and `resume` calls with each step's events (D76); the events its steps subscribe to |
| **SolidCraft plugin** | native Rust server beside SolidCraft + Wasm component (D34) | `model.design-changed`, the selection read, export results | commands: run a step, build, export by named bodies (D78) |
| **Unreal plugin** | C++ plugin in process (D36) | interaction events (picks, actors moved), **world-state changes** worth recovering (D88), liveness, revision applied (Q17) | world commands (load the level, patch, apply a finish set, place, set conditions); `world.state` queries |
| **Catalogue engine** | a module of the gateway first; possibly on Nai (D54) | catalogue entity events (D86), mapping approved (D92) | entity commands; queries: find (filters), resolve (declared layers), semantic search (Nai only, D89, D90), direct queries (D87) |
| **Quantities** | a module (computational) | `bill-changed` notifications | queries (quantities, bills of materials, cut lists) |
| **World builder** | a module over SolidCraft and Unreal (D86); its state lives in Unreal (D88) | world commands to the plugins | the agent's instructions (D87), catalogue answers |
| **Nai** | the platform in the middle (D29, D41, D73, D74) | derived-view updates, `step-stale`, re-embedding, replayed history | everything on the bus: it routes, orders, stores, derives; it never decides (R1) |

Each participant's exact surface is its **AsyncAPI 3.0 definition** (D35): the messages it sends and receives, and which
are request and reply pairs. Those definitions are the participant map's source of truth; this table is their summary.

## 2. The kinds of message

| Kind | What it is | Crosses participants? | Replayed? |
|---|---|---|---|
| **Domain event** | a fact recorded by an aggregate (R6), the event-sourced state | only when it is also listed as an integration event | yes, it is the state |
| **Integration event** | the published language (R5): past-tense facts other participants act on, carrying ids and the facts they need, never a whole state | yes | yes |
| **Command** | a request to change one owner's state; one target; answered by its events or a refusal | yes, as a request | no; its events are |
| **Query** | a request for an answer; changes nothing | yes, as a request | no |
| **Notification** | transient news: liveness, progress, `world-unavailable`, `bill-changed` | yes | no |
| **Interaction event** | what a person points at or selects (D29), kept for the agents' context | yes | kept for a shorter retention |
| **Snapshot** | a state at a revision, sent to a late joiner | yes | no; rebuilt from events |

A participant's **domain events are its own**: what leaves it is the integration event it publishes, so a context's inside
can change without breaking another (R4, R11).

## 3. The envelope: CloudEvents conventions

Every message is a CloudEvent 1.0 in structured JSON (D35). Parti fixes its attributes as follows:

| Attribute | Value |
|---|---|
| `id` | the message's UUID: the event id, command id or query id |
| `source` | the participant: `urn:parti:<participant>` (`gateway`, `harness`, `page`, `solidcraft`, `unreal`, `catalogue`, …), with `:<instance>` where several run |
| `type` | the message's stable name, `parti.<context>.<message>` (`parti.design.product-placed`) |
| `dataschema` | the registered schema and its version, `parti.<context>.<message>/1` (D86) |
| `subject` | the entity it concerns: an aggregate id, a placement id, a run id |
| `time` | when it happened |
| `project` | the target project (extension) |
| `sequence` | the per-aggregate sequence number (the CloudEvents sequence extension; R6) |
| `partitionkey` | the **ordering key** (the CloudEvents partitioning extension): the aggregate id for domain and integration events, the run id for the workflow, the project for project-wide messages |
| `causationid` | the id of the command or event that caused this one |
| `correlationid` | the id of the user action or workflow run it belongs to, carried through every message it causes |
| `nairequestid` | request and reply correlation on the wire (D35, readiness item 12) |
| `idempotencykey` | for commands and harness calls: the command id, or (run, step, attempt) (D76) |
| `expectedrevision` | for commands: the revision the sender saw (R6) |

## 4. Delivery

- **At least once, idempotent consumers.** A message may arrive twice; every consumer recognises a repeat by `id` or
  `idempotencykey` and answers with its first result (R6, D76).
- **Ordered per key only.** Messages with one `partitionkey` arrive in order; there is no global order. A consumer that
  needs two streams joins them by their keys (Nai's ordering, D74).
- **Refusals are replies.** A command refused by the domain gets a refusal with its faults, never an event.
- **Dead letters.** A message failing its schema, or a permanent error, goes to a dead-letter queue with its reason and
  reaches no one (V4).
- **Replay.** Events are kept in order (Nai's history, or the gateway's log before Nai, D89); a participant that rejoins
  asks for a snapshot, then replays from its last sequence. The world rebuilds from its sources and the derived view (D88).
- **Acknowledgements.** A renderer acknowledges the revision it has applied (`revision-applied`, Q17), so others know what
  the world shows.

## 5. Versioning

- **Within `/1`, additive only:** a new optional field, a new message. Consumers ignore what they do not know.
- **A breaking change is `/2`:** a removed or renamed field, a changed meaning. `/2` runs beside `/1`; the producer
  publishes both until every consumer has moved, and the registry refuses an incompatible change under the same version
  (D86).
- A participant's AsyncAPI definition names the versions it sends and accepts.

## 6. The messages, by context (up to D92)

| Context | Commands | Integration events | Queries | Release |
|---|---|---|---|---|
| **Plan onboarding** | register source, calibrate sheet, record data table | source registered, source revised, sheet calibrated, data table recorded | sources | 0.1.0 |
| **Model** | read model, classify object | model read, model revised, model read failed, object classified | model | 0.1.0 |
| **Building** | import building, derive declaration, confirm declaration | building revised, declaration derived, declaration confirmed | building, surface, history | 0.1.0 |
| **Session** | select, join, leave | selection changed, participant joined, participant left | — | 0.1.0 |
| **Interaction** (`parti.interaction.*`) | — | pointed, selected, clipped | — | 0.1.0 |
| **Workflow** | start step, complete step, tick to-do, set focus, decide gate, raise correction, resolve correction, branch variant, choose variant | step started, step completed, step stale, to-do added, to-do ticked, focus set, gate decided, correction raised, correction resolved, variant chosen | workflow, run | 0.1.0; on Nai 0.2.0 (D73, D74) |
| **Harness** (calls from Nai, D76) | `handle` (short), `resume` (long, gates) | step progress, step completed (with the report) | — | 0.1.0 local, 0.2.0 on Nai |
| **Catalogue** (entities, D86) | create entry, revise entry, accept draft, retire entry, approve source mapping (D92) | entry created, entry revised, draft accepted, entry retired, source mapping approved | find, resolve, search (semantic, Nai only), goes with, direct query | 0.1.0 (classes), 0.2.0 (products, finishes) |
| **Design** | define, resize, remove, label zone; place, move, clear product; connect placements (D85); save, apply scheme; apply finish set (D83); shortlist | zone defined, resized, removed, labelled; product placed, moved, cleared; placements connected; scheme saved, applied; finish set applied; shortlisted | design, shortlist, placements | 0.2.0 |
| **Quantities** | — | bill changed (notification) | quantities, bill of materials, cut list | 0.2.0 |
| **Trade agents** (D72) | estimate trade | estimate produced (with its report) | — | 0.2.0 |
| **World builder** (state in Unreal, D88) | load level, patch level, apply finish set, place in world (after Design's `place product` minted the placement id, D94), rebuild instance, set conditions, switch scenario | instance built (with its build stamp), instance stale, world state changed (an instance's state worth recovering), scenario switched, conditions changed, world ready, revision applied; notification world unavailable | world.state | 0.3.0 |
| **Offers** (D22) | make offer, record client selection | offer made, client selection recorded | offers | 0.5.0 |

## 7. Open, for Nai's confirmation

The extension names (`partitionkey`, `sequence`, `causationid`, `correlationid`, `idempotencykey`, `project`) and how Nai
orders, retains and replays by them are Parti's choice from the CloudEvents specification; Nai's team confirms or corrects
them with readiness items 12, 15, 21 and 22.
