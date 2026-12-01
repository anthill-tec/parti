# Parti — Architecture

**Date:** 2026-11-22
**Status:** Reviewed by the owner on 22 November 2026: every section agreed, and the review's decisions applied (D16 to D19 in `research/PRD-parti.md` §3). Restructured 24 November 2026 into the logical (Part A) and system (Part B) architecture, and updated for D26 (the workflow's shape), D27 (the `parti` library), D28 (the ecosystem), D29 (the message bus) and D30 (project types and templates); updated from the storyboard review for D22's interaction model, D29's event stream, D31 (products classified in the model) and D32 (the product classification). The architecture and features for 1.0.0 are covered (owner, 24 November 2026). Updated 26 to 29 November 2026 for the roadmap's re-plan (D33: four Tracks, 1.0.0 by 31 March 2027), the three uses of Nai's DSL (D41), the AXI standard for `parti-axi` and Parti's scripts (D16), the complete scripts and adoption (D27, FR-AXI-2), the human-use checks (D42), agent roles and skills (D43), authoring skills and project tools (D44), products as linked part files (D45), animatable products with their motion definitions (D46), decor and accessories (D47), fitted against loose (D48), product placement with versions and product variants (D49), and the domain, its subdomains, layers and engines (A8; D50 to D56). Structure is settled where a decision number (D…) is cited; the rest is proposed.
**Author:** antonyj (owner)
**Co-author:** JohnnyHouse session agent (first consumer of Parti)

This document has an overview and two parts, kept apart on purpose (owner, 24 November 2026):

- **Part A, the domain-driven logical architecture:** the business model in the glossary's language: the bounded
  contexts, how they relate (the context map), the logical rules, versioning, the workflow and project types. It names
  no technology, no process and no store.
- **Part B, the system architecture:** how Parti is built and run: the components and their stacks, ports and adapters,
  how a change travels, the message bus, where things run, the backends, installation, and the system-design terms.

The reasons and the detailed analysis are in the PRDs and design notes under `research/`; this document does not
repeat them.

## 1. What Parti is (overview)

Parti is an **ecosystem in which architects and interior designers create their projects with agentic help** (D28).
Parti provides the coding and logical framework; the **project agent** (the orchestrator agent in each target project)
concentrates on the project's own logic (translating its data into Parti's formats, its rules, its own steps); and the
architects and designers, domain experts rather than programmers, work in their own terms and are never asked to write
code, data or commands. The project agent hides the programming and scripting from them, which is one of the reasons Parti
ships a harness of its own (D21).

| Who | Provides |
|---|---|
| Parti | the domain model and its formats; the workflow (D26); the `parti` library, its tools and translators (D27); the harness (D21); `parti-axi`; the skills and agent definitions; the asset browser (its first layer the finish tool), the world builder, the client viewer |
| The project agent | the project's translation into Parti's formats; its rules and data tables; the steps particular to the project, as extensions of the step kinds |
| The architect or interior designer | intent, in their own terms: pointing at things, choosing among options, stating rules, approving at the gates |
| The consumer (home buyer, business buyer, the commissioning client) | nothing to build: they experience the deliverables, the walkthrough with or without VR, the stills and films, and choose among the options offered, in the client viewer (D22) |

At its centre Parti is a guided workflow, installed into a *target project* (a project that owns a building model), that
takes a building from the architect's drawings to a CAD model, stills and films rendered in Unreal, and an
Unreal walkthrough (D78). A user and an agent work through its steps together, and each step has tested tools (owner,
22 November 2026). It has three parts:

1. **Guided workflow and toolbase** (the goal). A guided sequence of steps, each with tested tools, from drawings to CAD model, Unreal stills and films, and the Unreal walkthrough (D78).
2. **Asset browser** (its central feature, D40). Find and choose every kind of product by the product classification (D32): finishes, structure, openings, fixtures (sanitary ware, lighting, switches and outlets, appliances, equipment), fittings, furniture, landscape, decor and accessories; place what is chosen on the model's elements and surfaces, by zone and scheme; count it into bills of materials by trade; see it in an Unreal walkthrough under the chosen time of day and weather; one state shared by the interface and the scene. The **finish tool** is its first layer.
3. **Installer and agent interface** (`parti-axi`). Installs Parti, scaffolds it into a target project, and gives agents everything a person can do, including joining a live session alongside the user (D16).

Parti's Python side is one library, `parti` (D27, LGPL-3.0-only): the architectural SDK every target project imports,
holding the workflow, the harness, the catalogue tools and the pipeline tools generalised from the prototype's scripts;
the scaffold gives each project Parti's skills and agent definitions, `parti-axi`, the library and its complete scripts
(AXI tools, D16, D27). Parti ships its own agent harness (D21): a workflow graph built from the domain's Workflow
definition, run by an **orchestrator** (the project agent in the guided chat) that calls up **role agents** at their
steps, a maker and a checker per phase, each with its own context, tools and rights (D43); roles write the code a
project needs through **authoring skills**, checked and registered as project tools (D44); the agents drive the CAD
system and Unreal through their Python APIs and MCP servers. It is
released in two editions from one domain (D22, B5): the **designer edition**, the full workflow for architects and
interior designers, which 1.0.0 delivers through 0.x releases (D23); and the **client viewer**, a self-contained
walkthrough viewer for the consumer, packaged with a client bundle.

## Part A — Domain-driven logical architecture

The business model in the glossary's language. Nothing in Part A names a technology, a process or a store.

## A1. The ubiquitous language

Every name in Part A is the glossary's (`research/DN-ubiquitous-language.md`): one meaning each, shared with the
architects, designers and users. The system's own technical vocabulary is Part B's (B8).

**The language is the schema** (owner, 24 November 2026). Every glossary term that is data names a type or a field of
the schema, so plain words are translated into glossary terms and the terms into schema records, validated before
they are stored: "light UV-filtered pane glass" becomes a product of a class, with a form, a build-up and attributes by
layer. Search is then fast and structured (by class, by attribute), and by meaning later, with embeddings in the
knowledge base. The agent breaks words into records with its skills and the library's decomposers (D21, D27), not by
reasoning it all out, to stay context- and token-efficient. The **product classification** (D32), one versioned tree of
classes in Parti's words, each mapped to an IFC entity type, is the backbone the catalogue, the tagging of the
model, the asset browser and the bills of materials hang on.

## A2. Bounded contexts

Names follow the glossary, `research/DN-ubiquitous-language.md` (revised in the architecture review, D17, D18).

| Context | Aggregates and main data | Commands (examples) | Publishes |
|---|---|---|---|
| **Workflow** (frames the others) | Workflow definition (versioned data): phases, step definitions of twelve step kinds with their checks, caveats and invalidated-by edges, gates of four kinds. Workflow run (per target project): step runs with their to-dos, check results, corrections, decisions, variants, step records (D26, FR-WF-15) | start step; record check; pass gate; record decision; add, tick to-do; raise, resolve correction; branch, choose variant; checkpoint; set focus; show (a workspace command: a view or an editor, its subject and title) | step started / checked / completed / stale; correction raised / resolved; decision recorded; focus set; shown |
| **Building** | Building: levels, rooms, elements, surfaces; each element's label (name, kind, id, tags), its 3D object and 2D drawing elements; the lesser primitives (a product's parts and faces, a surface's pieces) addressable under their parent (D31) | declare, revise, retire element or surface; label, tag element | element declared / revised / retired / labelled |
| **Design** (core: layer planning) | Design: per layer a plan; per surface its zones (area, panel, band, border, …, defined from a selection and labelled); per zone its placement; schemes; shortlist; offers of options for the client, and the client's selections (D22) | define, resize, remove zone; place, clear product; save, apply scheme | zone defined / resized / removed; product placed / cleared; scheme saved / applied |
| **Catalogue** | Product (per layer): its class, its base layer (form, build-up, the catalogue's core) and its layers (Material: materials, looks, textures, physical properties; Render: meshes, motion, physics; the other subdomains' layers; D51); material; texture; maker; set; matching facts (colour, suitable use); the product classification (D32) | (queries, through the **catalogue engine**, D53) search by room type, class, layer, attribute, palette and words; resolve an object for a declared set of layers (D52); "goes with"; classify | product added / changed / withdrawn; class added |
| **Quantities** (computational module) | The engine behind every product layer's bills of materials (construction, finishes, lighting, furnishing, plumbing, appliances, D30): quantities per plan; bill of materials per trade; estimates later | (queries) quantities, bill of materials | — (derived from plans) |
| **World builder** (module; spans the CAD model in SolidCraft and the Unreal world, D86) | Commands and rules over the world; **the world state itself lives in Unreal** (D88: actors' transforms and motion positions, lights, the level, Level Sequences for routes and fly-throughs, sky and time), found by placement id as an actor tag and read by query through the Unreal plugin; every instance is a Design placement first, its actor carrying a build stamp of the catalogue revisions it was built from, marked stale when one is revised (D94); the scenario: conditions (time, date, weather, light, site), moving parts, experience mode, routes, viewpoints, held as Unreal data assets. **Recovery** (D88): from **Nai's event history** (event sourcing, R6): the plugin emits every state change worth recovering as a semantic event, Nai keeps a derived view of the latest state per placement id and per world; while Unreal is down the World builder answers `world-unavailable`, world steps wait and commands stay queued in Nai; on start the plugin rebuilds the level from its sources, applies the derived view, then announces ready; no SaveGame copy | choose scenario; set time; set weather; animate moving part; choose experience mode | conditions changed; scenario changed |
| **Session** | Session: participants (users and agents), selection, viewpoint, the shared context of interaction events (D29) | join, leave; select element / surface / zone / group; clear selection; point; clip | participant joined / left; selection changed; pointed, selected, clipped (interaction events) |
| **Asset delivery** | Mapping from a product to what a scene can draw; the client bundle, per client project and revision (D22) | prepare product for a scene | product ready / failed |
| **Identity** (service stage) | Users, access | — | — |

Design refers to products and to building elements by id; it asks Catalogue and Building whether a placement
is allowed through their published facts, never by reading their storage.

**Layers as subdomains** (owner, 29 November 2026; PRD D50): each layer (electrical, plumbing, joinery, lighting, …) is a
subdomain with its own schema of attributes, added to a product's schema when the product has that layer (an
appliance's operating voltage and power draw for electrical). Subdomain functionality (electrical loads and circuits,
plumbing flows, a lighting plan) is added later as modules, each reading only its own layer's attributes, without
changing the product model or the other layers. As Parti evolves, modules such as electrical planning and design and
plumbing layout and planning each add their layer to the **base model** too: layer blocks on the building's elements
and placements, so a new subdomain is an addition to the building and the catalogue, never a change to them. Every product has the **base layer** (the catalogue's core), and
the **Material layer** and the **Render layer** hold what the renderers and the animation need (D51). The **catalogue engine** (D53) searches and resolves
products for the engines that call it (Quantities, the World builder, the renderers, Design, the agents), each declaring
the layers it is interested in, so no engine reads a layer it does not own. It also searches by meaning, through an
**embeddings pipeline in Nai** that embeds each record as it changes, and agents query it directly as a tool through the
agent API and `parti-axi catalogue search` and `resolve` (D53). It is the
layer over Parti's data **acquisition** (web search, scraping, makers' feeds, the intake agents), **mining** (pipelines,
embeddings) and **storage** (records, vectors, pictures), with a rich API for the domain engines and the agents; it may
be built entirely in Nai's ecosystem, decided at the review after 0.1.0 (D54). Its sources and what they bring are **shared by every
target project** (one shared catalogue; each project keeps its placements and may pin or override a product), and its
**maker integrations** (a maker's API, configurator or PIM) are built by Parti on Nai's generic connectors (D56). Attributes
resolve through a graph, like a scene graph: classes, product, version, product variant, placement, the deepest
definition winning (D52): one geometry and one physical set, many finishes.

## A3. Context map

How the contexts relate. Design is the core; the others serve it or are derived from it.

| Upstream | Downstream | Relationship |
|---|---|---|
| Building | Design, Quantities, World builder, Asset delivery | published facts (surfaces, openings, regions) by id; a building revision flows forward (D19) |
| Catalogue | Design, Quantities, Asset delivery | published facts (suitable surfaces and use, sizes, kinds); Design never reads the catalogue's storage |
| Design (core) | Quantities, World builder, Asset delivery | placements and schemes by id; quantities are derived, never entered |
| Session | Design, World builder | the selection and the participants |
| Workflow | every context | frames them: a step's outputs (a building, a design, a world) are the inputs of later steps; corrections revise them |
| A target project's records, the applications (CAD, Unreal), the page, the scene | the contexts | through translators only (R3), speaking the published language (R5) |

## A4. Logical rules

| | Rule | Source |
|---|---|---|
| R1 | The domain is pure: its rules are plain functions over plain data, `decide(state, command) → events` and `evolve(state, event) → state`, keyed by aggregate id. No input or output, no outside terms. | D8, D10, NFR-1 |
| R2 | Everything outside the domain is reached through a **port** named in domain terms (the design store, the catalogue store, the session channel, asset delivery). How a port is implemented is Part B's. | NFR-5 |
| R3 | Every outside system has its own **translator** (anti-corruption layer): the scene, the page, each project's records, local files, each driven application, later Nai and EntityStore. No outside term crosses into the domain. | D8, NFR-4 |
| R4 | Contexts know one another by identifier and published events only. | NFR-3 |
| R5 | One **published language**: one versioned message schema (commands, events, queries, snapshots) is the only contract between the domain and everything outside it. | NFR-6 |
| R6 | Commands are safe to repeat; every change is an event with an id and a per-aggregate sequence number; state is rebuilt from events; a stale change is refused. | NFR-2 |
| R11 | **Subdomain boundaries are anti-corruption boundaries** (owner, 29 November 2026). Each subdomain keeps its own vocabulary, rules and schema in its layer; an engine reads only the layers it declares, and no subdomain's terms or rules leak into the base model or another subdomain. A term means one thing within its subdomain, and where two subdomains need the same word, each keeps its own meaning behind its layer and the glossary names them apart (as *variant* and *product variant*). What one subdomain needs from another crosses as resolved values through the catalogue engine, never as a shared field. | D50, D53, A8 |
| R13 | **The world reads products, not parts** (owner, 30 November 2026). A product goes to the renderer as one asset, split only into the motion groups its motion definition moves; bodies, panels, fittings, fasteners and fixing sets belong to design, the bills of materials and the cut lists, and are never shown, picked or swapped in the world. The end user picks a product and chooses between its prepared **configurations**, each packed into an asset pack before the world is built. | D46, D48, D65 |

## A5. Versioning and the forward chain

Everything is versioned and changes flow forward (D19): the building, each plan and each scenario has revisions;
elements keep stable ids across revisions; a change upstream is allowed, and what it affects downstream is marked
stale and listed as follow-up actions; nothing downstream changes, or stays wrong, silently. The detail is in
`research/PRD-domain.md` §2.2 and §6.

## A6. The workflow

Workflow frames the other contexts: a step's outputs (a building, a design) are what the later steps, the
finish tool and the world builder work on. Its shape (D26, `research/DN-workflow-shape.md`): phases of steps, each step
running one step cycle (sources → data → generate → apply → check → checkpoint → record), gates, and the correction and
audit loops across every phase. A correction may land in an earlier phase's step; its revision then flows forward
(D19). Each step names the **agent role** that runs it (D43): a maker builds, a checker that never shares the maker's
reasoning checks, and the orchestrator brings what needs judgment to the user at the gates. The checks include the
**human-use checks** on the built model (D42), which tell a tight design from a model that departs from its drawing, so
every size the model is built from records its source. Products fitted into the building (cabinetry, sanitary ware, doors, windows) are separate
linked parts, placed apart from their geometry (D45); loose products (furniture, appliances, decor and accessories) come
from asset packs and are placed in the renderer (D47, D48), each product with its versions and product variants, priced, for
product placement in the walkthrough (D49). An **animatable** product (an appliance, a cabinet, a door) carries its
**motion definition**, measured from the CAD once and kept with the product, so every placement reuses it; only Unreal
translates it, through Blueprint templates per motion primitive, and later pre-built C++ motion components (D46). How the harness runs it is Part B's (B3, the `parti` library).

## A7. Project types and templates

A project is residential or commercial, each with sub-types; its type's template is data that sets the layers present
(and so the bills of materials), the workflow's phases and steps, catalogues, default rules and gates, chosen at
scaffolding and adaptable after (D30).

## A8. Domain, subdomains, layers and engines (how Parti grows)

These words belong to Parti's ubiquitous language (`research/DN-ubiquitous-language.md`; owner, 29 November 2026): they
are used with architects, designers and the team alike, not only in the system's design. They are how Parti stays one model while it grows from the building from CAD (0.1.0) to electrical
planning, plumbing layout and whatever comes after (owner, 24 to 29 November 2026; PRD D17, D30, D50 to D56).

| Term | What it is | Example | Decided |
|---|---|---|---|
| **Domain** | Parti's one model of a building project: the bounded contexts of A2 and the rules of A4, its single source of truth. | Building, Design, Catalogue, Workflow, Session | D8, R1 |
| **Base model** | What every project has and every subdomain builds on: the building (its elements and placements) and, for each product, its **base layer** (identity, class, form, build-up, versions and product variants, prices, quantities). | a room, a wall, a product's class and form | D17, D51 |
| **Subdomain** | An area of knowledge within the domain, with its own vocabulary, rules and layer, served by a trade; added as Parti evolves. | electrical, plumbing, gas, data, ventilation, carpentry, finishes; Material, Render | D50, D60, D71 |
| **Layer** | A trade's view of the catalogue (D71): a selection across the classification of the classes relevant to the trade, and the attributes the trade expects on them, in its own schema (`parti.layer.<trade>/1`), added to the base model where it applies: on a product, on a placement where the instance differs, on a building element where the subdomain plans. A layer block is one such instance; layers overlap, so a product may have several. | a water heater's electrical layer (load) and plumbing layer (connection size, pressure) | D50, D51, D71 |
| **Engine** | The logic that serves one part of the domain or one subdomain, reading only the layers it declares. The **catalogue engine** serves the others: it searches, resolves through the attribute graph, acquires, mines and stores. | the catalogue engine; Quantities; the World builder; later electrical planning | D53, D54 |

**How they compose.** The base model never changes to make room for a subdomain. A new subdomain arrives as an
addition: its schema registered (its own subdomain of Parti's namespace in Nai's registry), its layer blocks added where
they apply, and its engine added as a client of the catalogue engine, declaring the layers it reads. So electrical
planning and design reads base and electrical; the World builder reads base, Material and Render; Quantities reads base
and the trades it counts. Attributes resolve through one graph, deepest wins (class, product, project, version, product
variant, placement; D52, D56), whichever engine asks. Agents work the same way: a role agent calls the engines with the
layers its role needs (D43, D53), and maintenance agents keep the sources and pipelines behind the catalogue engine
current (D55).

**Five relations** (owner, 30 November 2026 and 1 December 2026; PRD D62, D85), each with one meaning:

| Relation | Between | Example | Used for |
|---|---|---|---|
| **is a** | a thing and its one class | the WC is a Fixtures › Sanitary ware › WC | the classification; attributes inherited down it (D52, D70) |
| **contains** | a product and the products it is made of | a kitchen unit contains its carcass, doors and cabinet fittings; a point its plate and modules | bills of materials walk down it (D49) |
| **placed in** | an instance and its parent instance | the fan on its bracket on the beam | position and movement (D58) |
| **has layer** | a product and a trade's layer (its view of the catalogue) | a water heater's electrical and plumbing layers | each trade's attributes; each engine reads the layers it declares (D50, D51, D71) |
| **connected to** | a placement and the placements it joins | a waste set joining a basin and a drain | routing, the trades' runs, bills of materials, staleness (D85) |

**The classification follows these relations** (owner, 30 November 2026; PRD D70): *is a* alone decides it, by what a thing
physically is (branches Structure, Openings, Finishes, Fixtures, Fittings, Furniture, Decor and accessories, Landscape); the
utilities (Power, Data, Water, Gas, Air) and the trades' subdomains (carpentry, …) are layers, each a trade's view of the
catalogue: a selection of classes and the attributes the trade expects on them (D71), never branches; layers overlap, so a
water heater is seen by Electrical and Plumbing; the property is the root of *placed in* (D80); composites follow *contains*, between products only.

**How the terms relate** (owner, 30 November 2026; PRD D60, D70, D71). The language of the Catalogue is built from these
relations, and the software is named after them:

| Term | Relates to | How |
|---|---|---|
| **Classification** | class, branch | *is a*: one tree of classes in eight branches; every product, finish record and building element is in exactly one class |
| **Subdomain** | trade, layer | an area of knowledge (electrical, plumbing, carpentry, structure) served by a **trade** or profession (the electrician, the plumber, the carpenter, the structural engineer) |
| **Layer** | subdomain, classification, product | the trade's view of the catalogue: a selection of classes and the attributes the trade expects on them; a product has a block for every layer that selects it, so layers overlap |
| **Utility** | subdomain, layer | a supply (Power, Data, Water, Gas, Air) whose trade's layer selects what provisions it |
| **Engine** | layer | reads only the layers it declares; the catalogue engine resolves them for the others |
| **Property** | building, placement | the root of *placed in*: building › storey › room or exterior area › building element › placement (D80) |
| **Composite** | product | *contains*: a product made of products; bills of materials and cut lists walk it |
| **Trade's bill of materials** | layer, composite | what the trade's layer selects, walked through *contains* |
| **World state** | World builder, Unreal, placement | held in Unreal, its single store, never copied by Parti: each placed thing's live state and the world's scenario, found by placement id (an actor tag), read by query through the Unreal plugin; changes worth keeping return to Design as commands (D88) |
| **Catalogue workflow** | workflow, catalogue engine | a second workflow, run in parallel with the building's: intake, model the product in CAD, record its metadata, check, pack, accept; its output reaches the building only through the catalogue engine (D87) |
| **Trade agent** | trade, layer, skill, step | one of a trade's agent definitions, working only through its trade's layer; a step names the agents and skills that fulfil it, and the skills are loaded when it runs (D72) |
| **Finish** | surface zone, material slot, finish record | an attribute whose value is a finish record; a facet across the tree |

So the classification, the subdomains and the trades are **linked, not nested**; inheritance follows *is a* only, and a
trade or a utility is never a branch.

**Why it is architecture, not data modelling.** Each future capability then costs one schema, one engine and its
agents' skills, tested on its own, while the base model, the catalogue and the other subdomains stay untouched; the
releases after 1.0.0 add subdomains rather than rework the model.

**It is also Parti's anti-corruption mechanism** (owner, 29 November 2026; R11). The same boundaries that let Parti grow
keep its design from leaking and its words from blurring: a subdomain's terms, rules and attributes stay in its layer,
an engine sees only the layers it declares, and one subdomain reaches another only through resolved values from the
catalogue engine. So the electrical module cannot reshape a product's base, the World builder cannot redefine a
material, and a word such as *load* or *run* keeps one meaning in each subdomain, with the glossary naming any two
apart. Outside systems are kept out the same way by their translators (R3).

## Part B — System architecture

How Parti is built and run: the technical components are defined here, not in Part A (owner, 24 November 2026).

## B1. The whole in one picture

```
 TARGET PROJECT (e.g. JohnnyHouse)                PARTI (installed tool)
 ───────────────────────────────                  ──────────────────────────────────────────────
 parti configuration  ───────────────────────────▶ parti-axi  (Python CLI: install, init, run,
 finish records + images ─────┐                                 catalogue, doctor, state, command,
 surface declarations ────────┤                                 workflow)
 saved designs  ◀─────────────┤                         │ starts / talks to
 pipeline data tables ────────┤                         ▼        ◀── agent (AXI session, Pi plugin, D16)
 step log, checkpoints ◀──────┘                  ┌──────────────── GATEWAY (Bun) ────────────────┐
                                                 │  adapters in: page · scene · CLI · agent API  │
   PAGE (TypeScript, VanJS)  ◀── WebSocket ────▶ │  ───────────────────────────────────────────  │
   overlay · VR panel · browser                  │  DOMAIN (pure TypeScript)                     │
                                                 │   Building · Design · Catalogue · Quantities  │
   SCENE ADAPTER             ◀── WebSocket ────▶ │   · World builder · Session · Workflow        │
   mock scene (now)                              │  ───────────────────────────────────────────  │
   Unreal C++ plugin (later)                     │  ports: catalogue store · design store ·      │
                                                 │         session channel · asset delivery      │
                                                 │  adapters out (v1): local files               │
                                                 │  adapters out (later): EntityStore · Nai      │
                                                 └───────────────────────────────────────────────┘
                                                         ▲ commands · ▼ events (R12)
   NAI (operations and data, D74)                ┌──────────── AGENT HARNESS (Python) ───────────┐
   ordered event history · registry ── handle ─▶ │  LangGraph graph: owns the control flow (D74) │
   routes by duration class         ── resume ─▶ │  Parti's own role and trade agents (D76)      │
   checkpoint · replay · views  ◀─ step events ─ │  model port: Anthropic · OpenAI-compat. (D75) │
                                                 └───────────────────────────────────────────────┘

   CAD · Unreal editor  ◀── their own agent interfaces ── PIPELINE TOOLS (Python)
```

The **harness** owns the workflow's control flow; **Nai** keeps the events and is the single path by which they reach
the harness (D74, D76; R14, R15).

## B2. System rules

| | Rule | Source |
|---|---|---|
| R7 | Nothing of one target project lives in Parti's code; a project's own translation is its project agent's work (D27). | NFR-10 |
| R8 | Servers bind to 127.0.0.1 in version one; every incoming message is validated against the schema. | NFR-8 |
| R9 | The domain is implemented as pure TypeScript with no imports beyond the schema's generated types; types for every stack are generated from the one schema (R5). | D8, NFR-1, NFR-6 |
| R10 | Between stages only adapters change; the domain, the schema and the page do not. | D9 |
| R12 | **Components talk by message passing** (owner, 29 November 2026; D57). Wherever the domain's definitions apply, components and their subcomponents (the gateway, the harness and its role agents, the catalogue engine, the engines, the plugins) exchange the domain's messages (commands, events, queries and their replies, R5) as request-and-reply RPC, inside their own APIs as well as between processes; only the transport differs (an in-process dispatcher, a WebSocket, Nai's bus), so a component can move behind the bus, or onto the server, without its API changing; this is what lets Parti host some components remotely and others on the user's machine. | D29, D35, R5, D57 |
| R14 | **One owner of the workflow's control flow; the events through Nai** (owner, 30 November 2026; D74, D76). The harness's LangGraph graph alone holds the order of steps and their preconditions, the gates, the correction loop and the variants; Nai keeps the run's events (their order and causality, staleness as a view, checkpoint and replay) and is the single path by which events reach the harness: `handle` for short events, answered inline, and `resume` for long steps and gates, reported back by events, routed by each step's declared duration class. No call is held open across a long run or a person's wait, and every call carries an idempotency key. | D74, D76, D77 |
| R15 | **The harness runs its own agents** (owner, 30 November 2026; D75, D76). Every role and trade agent is Parti's own code on plain LangGraph, with LangChain v1 middleware for the context economy, calling a model API (the Anthropic API or an OpenAI-compatible endpoint) through the model port; no agent's task is handed to an outside agent product. | D43, D72, D75, D76 |
| R16 | **Before Nai, local adapters behind the same ports** (owner, 1 December 2026). Each duty Nai will carry (the bus, the ordered event history, order and staleness, derived views, queued commands, `handle` and `resume`, the schema registry, search) is performed meanwhile by a local adapter behind the same port and contract: the gateway's fan-out, its append-only event log per project, the same projection code in the gateway, its outbox, a local call to the harness, the schema package's files, local filtering. **Semantic search has no local stand-in**: its index is fed by Nai's embeddings import, so it is available only with Nai active, and is reported unavailable otherwise. A Nai CR swaps one adapter, proven by the same tests against both. | D9, D89, R10 |

## B3. Components

| Component | Stack | Depends on | Notes |
|---|---|---|---|
| `schema` | schema files → generated TypeScript (later C++, Rust, Avro) | nothing | Commands, events, queries, state snapshots; versioned. |
| `domain` | TypeScript | `schema` types only | One module per context. No imports from anything else in the repository. |
| `gateway` | Bun | `domain`, `schema`, ports | Serves the page; holds the WebSocket links; runs commands through the domain; stores events through the design store; fans events out. |
| `adapters-local` | TypeScript | ports | Catalogue from the target project's records; designs as an event log and a snapshot in a file. |
| `page` | TypeScript, VanJS | `schema` | One page, two presentations (D22): in the designer edition, the **Parti Project Environment**: the **guided chat** with the project agent (through the harness, D21; it follows the embedded workflow and guides the design workflow) beside the workflow view, the **asset browser** (0.1.0: the catalogue browser, detail and shortlist), the zone editor and the conditions controls; in the client viewer, the offered options as an in-world panel with smart menus. Its state is a projection of the shared state. Works as overlay, VR panel and plain browser tab. |
| `mock-scene` | TypeScript | `schema` | Stands in for Unreal: draws surfaces and zones, reports picks. The test partner. |
| `parti` (library, D27) | Python, LGPL-3.0-only | `schema` (the generated Python types and validation) | The architectural SDK every target project imports. Modules: `parti.workflow` (the workflow-definition model, step kinds, step cycle, checks and check results, gates, the correction loop, D26); `parti.harness` (D21, D43, D44, D72, D74 to D77: the LangGraph builder that compiles a workflow definition, its graph the sole owner of the control flow (one thread per run; gates as interrupts; the correction loop and variants as jumps and forks); the orchestrator, which briefs the role agents at their steps and keeps their reports; the role catalogue (sheet reader, CAD builder, model checker in 0.1.0; a maker and a checker per later phase; catalogue intake; the auditor; the Nai agents, D29), each role's skills, tools and write rights; the trades, each with its layer and its team of trade agents (D72); Parti's own agents on plain LangGraph with LangChain v1 middleware (D76); the authoring skills; the model runner port with two adapters, the Anthropic API and an OpenAI-compatible endpoint (D75); the endpoint Nai's provider calls, `handle` and `resume` (D76, D77); MCP client connections to SolidCraft and Unreal; checkpoints and memory behind ports); `parti.project_tools` (D44: a project's own checks, generators and readers, written by the roles, reviewed by a checker and registered); `parti.axi` (D16: the AXI output shared by `parti-axi` and the scripts); `parti.scripts` (D27: the complete scripts installed into a project); `parti.catalogue` (catalogue tools: validate and build from records in Parti's format, which the project's own agent translates its records into; colour tags, thumbnails, picture orientation); `parti.tools` (generalised from the prototype's scripts: declared transforms (D25), selectors, rule tables with counts, checks with the worst value, the human-use checks (D42), declarations); `parti.translators` (one per application: SolidCraft, Unreal, the PDF reader); `parti.converters` (plan onboarding: incoming designs into Parti's metadata, D26); `parti.templates` (project types and templates, D30); `parti.units` (D25). A project customises by data and by extending step kinds, never by forking. |
| `parti-axi` | Python (installed with `uv`) | `parti` library; gateway (over its local interface and agent API) | Installer, scaffold (and adoption of an existing project in place, FR-AXI-2), agent commands, workflow guide; session verbs (state, watch, command) and a Pi plugin that wakes the agent (D16, FR-AXI-8, FR-AXI-9). Follows the AXI standard (<https://axi.md/>, D16): TOON output, next steps after every output, structured errors and exit codes, no prompts, live state with no arguments, a dry run and a flag for every question. |
| `plugins/solidcraft` (D34; 0.2.0) | Rust: a WebAssembly component and a native server | `schema`, the endpoint definition | Parti's SolidCraft plugin: the component inside SolidCraft (ids and classes as plugin data, checks, table import, one-step builds) and the native WebSocket server beside it, SolidCraft's endpoint on the bus, driving the running application through its control protocol. |
| `plugins/unreal` (D36; 0.3.0, D78) | C++, an Unreal plugin (Runtime and Editor modules); licence per Q12 | `schema`, the endpoint definition | Unreal's endpoint, served in process; picks, actors moved and the selection out; placements, conditions and scene loading in; animatable products' motion definitions realised as Blueprint templates, one per motion primitive (D46), and, from 1.1.0, as pre-built C++ motion components attached when a product is placed. |
| `nai/` (the router, D38) and `nai.toml` | Nai's DSL, GPL-3.0-only | `schema` (the registered schemas), the endpoint definitions (D35) | Part of Parti's main source: the pipelines and logic that route and transform Parti's events between the systems on the bus, on the payloads the connectors unwrap; built, tested and released with Parti, deployed to Nai; kept up to date by the harness's Nai agents (D29). `nai.toml` makes the repository a Nai project. Target projects add their own pipelines in their own Nai projects of Parti's kind, which `parti-axi init` creates with Nai's project-creation tool from a Parti template added to Nai (`nai new --template`, `nai check`); the template registers the project's schemas in a subdomain of Parti's domain and generates its connector instances, which run separately; the main Nai process is shared (D39). Nai owns the language, the runtime and the connectors. |
| `client-viewer` | Unreal (packaged app) | its client bundle only | Deferred until after 1.0.0 (D22, D23). Self-contained walkthrough viewer (monitor or VR) with the offered options, stills and films; Windows and Linux; built and downloaded from the designer edition. Licence first (PRD Q12). |
| `unreal-plugin` | C++ | `schema` (generated C++ types) | **Deferred** until Model B supports a C++ stack (D5). Scene adapter, pick, zone master material, finish assets, overlay; the Unreal side of the world builder (D18). |

The repository layout that realises this (workspace packages, test folders) is the orchestrator's to propose.

**Roles and skills** (owner, 25 and 26 November 2026; PRD D43, D44): the harness runs **role agents** (sub-agents), each with its own
context, tools and write rights, under the **orchestrator**, the project agent in the guided chat; the orchestrator gives a role a
**brief** at its step and keeps only its **report**, so no agent carries the whole project in its context. A maker and a checker per
phase (the CAD builder and the model checker, the scene builder and checker, the world builder and checker), readers for outside
material (the sheet reader, catalogue intake), a packager and an auditor; a checker's brief never carries the maker's reasoning. A
**skill** wraps one or more tools into one useful step that changes the state of one thing the project holds. Where using a tool
needs the project's context and custom code, a role's **authoring skill** writes that code against the library's extension points,
with tests; another agent of the checking role reviews it, and it is registered as a **project tool** (`parti/project/`), so later
runs call it instead of writing it again; a generic part is offered back to Parti.

**The tag team on the catalogue** (owner, 1 December 2026; PRD D87): an agent uses semantic search to retrieve catalogue
objects for needs too interconnected to code statically, and instructs the World builder to consume them; the World builder
makes direct queries to the catalogue engine's API for each object on the agent's behalf. The **catalogue workflow** runs in
parallel with the building's, with its own roles (catalogue intake, a product modeller and a product checker) and gates.

**Trade agents** (owner, 30 November 2026; PRD D72): every **trade** (or profession: the tiler, the carpenter, the electrician,
the plumber, the architect, the interior designer, the structural engineer) is represented by **its layer** (its view of the
catalogue, D71) and **a team of one or more agent definitions** with the trade's **skills** (cost estimation, bill of materials
generation, takeoff, checks against its rules). A trade agent reads and writes only through its own layer and the engines
(R11, R12). **The workflow definition names, for each step, the agent definitions and the skills that fulfil it**; when the
step runs, the harness loads those skills into each agent with its brief, so an agent carries only what its step needs.
Carpentry and Electrical come first (CR-PRT-088, 0.2.0).

| Phase | Maker | Checker | Release |
|---|---|---|---|
| Plan onboarding | sheet reader (read only) | — (the orchestrator brings its readings to the user) | 0.1.0 |
| Plan onboarding (from 0.2.0) | sheet reader | drawing checker: the drawing review of plans, elevations, sketches and renders against one another; source findings for the owner (D96) | 0.2.0 |
| Model | CAD builder (SolidCraft) | model checker (incl. the human-use checks, D42) | 0.1.0 |
| Declare | the orchestrator's skills | the user, at the gate | 0.1.0 |
| Design | catalogue intake (product drafts only, D41) | design checker | 0.2.0 |
| Present | scene builder (Unreal: stills and films, D78) | scene checker | 0.3.0 |
| World | world builder (Unreal) | world checker | 0.4.0 |
| Deliver | packager | the scene and world checkers | 0.6.0 |
| Every phase | — | auditor (the audit loop) | 0.6.0 |
| In the background, on the server beside Nai | catalogue maintainer, bus engineer (repair pipelines and connector configurations when a source changes, D55) | `nai test`; the project's owner for a change to what the catalogue holds | 0.5.0 |

The harness compiles the workflow definition (A6) into its LangGraph graph; the graph's state is a projection of the
workflow run, and LangGraph's own checkpointer holds the agent's state only, never the project's. **The graph alone owns
the control flow** (R14): one LangGraph thread per run, a gate an interrupt that waits on the person's decision, the
correction loop a jump back to the step that owns the data, a variant a fork from a checkpoint. **The agents are Parti's
own** (R15): each built per step with exactly that step's skills and tools, on plain LangGraph, LangChain v1 middleware
giving summarisation, prompt caching and human approval of chosen tool calls; LangChain's Deep Agents SDK is kept behind
the agent port and re-assessed at the review of 0.2.0 (D76). The choice rests on an assessment of Nai and LangChain
against the workflow's demands (30 November 2026): LangGraph fits the control flow and the agents, Nai the events, their
order, the schemas and the integration, so each owns its half (D74). Ports (R2) are
implemented by adapters: local files in version one, EntityStore and Nai later (B6).

## B4. How a change travels, and the message bus

Assigning a finish, version one:

1. The user picks a zone in the scene. The scene adapter sends *selection requested*; Session produces *selection changed*; page and scene both show it.
2. The user chooses a finish in the page. The page sends *place finish* with the design's expected version and a command id.
3. The gateway validates the message, loads the design's state, calls Design's `decide`. It refuses (unknown zone, finish not valid for this surface, stale version) or returns *finish assigned*.
4. The event is appended through the design store, then sent to every link.
5. The scene adapter asks asset delivery for the finish in drawable form and updates the zone. The page updates through its projection.
6. A link that joins late receives a snapshot, then events from that sequence number.

The same path serves the CLI: `parti-axi` sends the command and prints the events or the refusal.

**The event model** (owner, 1 December 2026; PRD D93; `research/DN-event-model.md`): one model across the participants
(the gateway, the page, the harness, the SolidCraft and Unreal plugins, the catalogue engine, Quantities, the World builder,
Nai). Domain events stay inside their context; **integration events** are the published language between participants;
commands and queries are request and reply; notifications and interaction events are their own kinds. Every message is a
CloudEvent whose `type` is `parti.<context>.<message>`, `dataschema` its registered version, `subject` its entity, and whose
extensions carry the project, the per-aggregate `sequence`, the ordering `partitionkey`, `causationid`, `correlationid`,
`nairequestid` and the `idempotencykey`. Delivery is at least once to idempotent consumers, ordered per key only, with
refusals as replies, dead letters, replay and `revision-applied` acknowledgements; a breaking change is a new schema
version beside the old. Each participant's AsyncAPI definition is its exact surface.

**Into the harness (R14; D74, D76, D77).** Events reach the harness only through Nai, which wraps it as an **agentic
provider** (a library plugin of Nai's Agent kind, written by Nai's team from Parti's requirements spec,
`research/DN-nai-creq-harness-provider.md`). A stage keyed by the run routes each step's events by its **duration class**:
**short** events by `handle`, answered inline and typed per call; **long** steps and **gates** by `resume`, accepted at once,
the harness reporting `step-progress` and `step-completed` back through its endpoint. A call delivers events to a run; the
run's graph decides what they mean. Each run has its own provider session (its LangGraph thread id); every call carries an
idempotency key (run, step, attempt), so Nai's replay after a restart never repeats a step. In 0.1.0 the harness runs
locally, the gateway delivering the same events through the in-process dispatcher (R12); Nai takes over in 0.2.0
(CR-PRT-089).

**The message bus and the applications (D29).** The fan-out of step 4 is the bus. Each system (SolidCraft,
Unreal Engine, and Parti's own gateway and harness) serves a WebSocket endpoint, and Nai's one generic
WebSocket **source** (the system's events into the bus) and **sink** (the bus's events into the system), configured
towards each endpoint by its definition, carry CloudEvents both ways (D35); the **Nai project writes every connector**
(D34). Inside the application, its own piece (Parti's SolidCraft plugin, the
Unreal plugin) applies what it can apply deterministically, with no agent and no tokens: a placement
changed sets the material on the faces tagged with that surface's id. Each application's
objects carry Parti's ids (a CAD attribute, an Unreal actor tag), so references resolve both
ways. Events from the applications (a pick, a CAD revision) come back through the source connector as commands. Work that
needs judgment goes through the harness's agent loop and the applications' MCP servers (D21) instead. Nai is the bus from 0.1.0 (D33):
the systems serve endpoints and Nai's generic source and sink connect to them (D35), with Parti's router in Nai's DSL
(D38); the gateway's own WebSocket fan-out stays as the local adapter behind the same ports, for offline work and
tests (B6).

**Events both ways** (owner, 24 November 2026; D29). The backend's event stream is the agent's context, and the agent's
actions return the same way, as commands whose events every panel shows. Every click is an event, routed to the agents
and to telemetry; the user's actions on the context shared with the agent and with the 2D tools (pointing, selecting,
clipping) are **interaction events** carrying their elements (ids, names, kinds, tags), the area, the world bounds, the
CAD references, the view and the step (`parti.interaction.*/1`). **Design events** change the design and go into its
history and versions; interaction events change nothing in the design and feed only the context and telemetry, so undo
and versions stay clean. The workspace is driven the same way: the workflow step (0.1.0), later the agent, issues
**workspace commands** (what to show, its subject, its title), which the page obeys.

## B5. Where things run, by stage, and the editions

| Stage | Page | Gateway and domain | Stores | Scene |
|---|---|---|---|---|
| A. Local, 0.1.0 to 1.0.0 (D33) | browser tab | local Bun process | files in the target project; EntityStore from 0.2.0 | the CAD (SolidCraft) from 0.1.0; Unreal 0.3.0 (Present, D78); the mock scene, then the interactive Unreal world, 0.4.0 |
| B. Unreal | overlay inside the Unreal app | local Bun process | as A | Unreal plugin |
| C. VR | panel in the 3D scene | same | same | same |
| D. Data service | same | local, or served | EntityStore (records), Nai (pipelines, sessions, embeddings) | same |
| E. Streamed | browser, around a streamed picture | served | same as D | Unreal on servers |

Only adapters change between stages. The domain, the schema and the page do not.

**Local and remote, component by component** (owner, 29 November 2026; D57, R12): since every component speaks the
same messages, each is hosted where it suits. Typically the page, the gateway, the application plugins and the
orchestrator in the guided chat run on the user's machine, while the catalogue engine and the shared catalogue, the
maintenance agents and Nai run on a server; moving a component between the two changes its transport and configuration,
not its code. Later the **applications** themselves may run in remote containers, with only their interface rendered
in the browser: SolidCraft can run as a WebAssembly application in a web browser (a reason it was chosen, D34);
Unreal has no browser client; its path is Pixel Streaming (stage E). An open question, looked into
as Parti goes (PRD Q19).

### Editions (D22)

Parti is released in editions built from one domain. An edition narrows the contexts, commands and adapters it ships;
the rules are never copied.

| | Designer edition | Client viewer |
|---|---|---|
| Who | Architects, interior designers | The consumer: home buyer, business buyer, the commissioning client (D28) |
| Platform | Linux first (D2) | Windows and Linux, natively; macOS possibly later. Built and downloaded from the designer edition, per platform (PRD Q14) |
| Workflow, agent harness, CAD, Unreal editor | Yes | No; only a UI helper agent that searches and applies offered sets (tile sets, interior sets) through the viewer's own commands |
| Building | Authoring | Read only, from the bundle |
| Design | Everything, including curating offers | Apply and compare the offered options |
| Catalogue | Every product, search | Only the offered products, in the bundle |
| World builder | Authoring scenarios, conditions, site | The walkthrough: navigation, scenarios, VR |
| Renders | Made in Unreal (Level Sequences, the Movie Render Queue; D78) | Pre-rendered stills and films, in the bundle |
| Page (one page, D1) | Every data library; overlay or browser tab | Only the offered options, as a 2D panel rendered in the 3D world; VR interaction first; loaded from the bundle (PRD T1). Smart menus at the zone pointed at apply its bundled options in place |
| Data | Target project files; later Nai and EntityStore | Its client bundle: a filesystem package (offline), or served by Nai as a client server (online, Stage D) |

The designer publishes a **client bundle** per client project and revision: a filesystem package (asset files, with their
metadata in one SQLite database) holding everything the viewer executable needs to run (the building, the offer, the scenarios, the stills and films, and every asset they use),
with no server or network. Alternatively Nai serves the same bundle remotely, as a client server, and receives the
client's selections and telemetry live; the viewer reads its bundle through one port, so only its adapter differs. The viewer is packaged with its project's bundle; the client's choices return to the designer's
project as a client selection. Proposed: options are validated before publishing and realised as Unreal variant sets,
so the viewer needs no rules engine (PRD Q4). The viewer's licence comes first (PRD Q12).

In a served Parti (D, E) there are several users and sessions, and agents join a session the same way users
do (D16). The backend may move to Nai (D9).

## B6. Backends

- **EntityStore** (the owner's Quarkus service on Redis and MongoDB, with change streams): system of record for Catalogue, Design, Building and review records, behind the catalogue-store and design-store ports. Its change data capture turns every stored state change into a message for the bus (D29). Parti reaches it through
its **REST API**: the store adapters behind the design-store and catalogue-store ports (R2) are REST clients, so
integrating it as Parti's backend store is a matter of adapters; its CDC then streams the changes to the Nai-driven
bus, which propagates them to the other applications in the cluster (owner, 24 November 2026).
- **Nai** (the owner's Rust streaming runtime with its own DSL, connectors and provider plugins): the domain's `decide` and `evolve` functions map onto keyed pipeline stages or a custom provider; session traffic through the endpoints and Nai's generic WebSocket source and sink (D35); embeddings for search by likeness. Also (D9, owner 2026-11-23): retrieval (RAG) for the agent harness and the knowledge base, which move to Nai as soon as the harness exists; session context and agent memory; a file catalogue, so file operations do not depend on the operating system; geospatial and map data, so the world builder builds the site around the building from map providers. Each role sits behind its own port: knowledge store, session store, file catalogue, geo data.

What Nai lacks today for the interactive loop, and the requests this makes to its team, are listed in
`research/DN-founding-design-record.md`. The owner's assessment (22 November 2026): a WebSocket connector is not a
major issue, since Nai already has HTTP in and out connectors. Nai supports custom connectors that talk to Parti over
WebSockets where needed, usually built with the LangChain agentic SDK, the same toolkit as the agent harness (D21;
owner, 23 November 2026). **Nai comes early** (D33): in 0.1.0 it carries the messages between the gateway and the harness
(CR-PRT-031), after the validation spike confirms Nai's generic WebSocket source and sink and the schema registry
(DN-nai-readiness §4); Parti's local bus stays behind the same ports for offline work and tests, and is 0.1.0's bus
if Nai's connectors are late. EntityStore comes with 0.2.0 for the design and the catalogue (CR-PRT-038), with the
derived views (D41, CR-PRT-076); each application joins the bus with its endpoint (SolidCraft 0.2.0,
Unreal 0.3.0, D78); retrieval (RAG) and the knowledge base move as soon as the agent harness exists. The event schemas are
registry-ready from 0.1.0, so each move changes adapters only.

**What runs where** (owner, 23 November 2026), in three layers:

| Layer | What runs there | How |
|---|---|---|
| Interaction (near real time) | The validation rules (the domain, R1), the agentic workflows and skills (D21) with the workflow's control flow (R14, D74), Parti's own agents (R15), and the work with the CAD system and Unreal Engine | LangGraph and LangChain v1 middleware in the harness; the applications' Python APIs, alongside their MCP servers |
| Operations | Queued operations kept consistent in time: the forward chain's follow-up actions (D19), the message bus between Parti and the applications (D29), the workflow run's event history and the single path of events into the harness (R14, D74, D76), background RAG and data-preprocessing pipelines | Nai: its queues and ordering per key, pipelines in its DSL, the harness's agentic provider (D77) |
| Data | The system of record, retrieval, the knowledge base, session context, the file catalogue, geospatial data, telemetry events (usage, timings such as NFR-11's responsiveness, agent runs), and later their distillation for data mining (a secondary need, D9) | Nai and EntityStore |

**Nai, the platform in the middle (D29).** Between Parti's own processes (gateway, harness), the applications, the
stores and the data services, every message that crosses a process boundary can pass through Nai, which transforms,
routes, stores and observes it; within one process, components exchange the same messages over an in-process dispatcher (R12, D57). **Nai as the message bus.** Each application serves a WebSocket endpoint through its plugin (SolidCraft through
the Rust server shipped with Parti's plugin), and Nai's generic WebSocket source connects to it (D35); the events'
schemas sit in Nai's schema registry; Nai's DSL transforms incoming messages into Parti events and
pushes them to the Parti runtime in near real time through its sink WebSocket connector. Parti changes state and
updates the domain objects in the shared EntityStore; Nai's source connectors listening to EntityStore's CDC streams
fire on each change and propagate Parti's state change to every listening party (the applications, the harness's
agent). The same mechanism can carry Parti's backend itself, written in Nai's DSL (PRD Q13). These mechanisms are used only
where required (owner, 24 November 2026): one such place is the messaging between the Bun gateway and the Python
harness, two separate processes, which can be directed through Nai once both exist; until then the harness uses the
gateway's agent API over WebSocket directly. Parti's components reach Nai the same way: the gateway and the harness each serve a WebSocket
endpoint, and Nai's generic WebSocket **source and sink**, built on its Rust connector SDK (Nai's gRPC bridge is for
connectors), connect to every endpoint as clients, configured by its **AsyncAPI** definition in JSON, with every
message a **CloudEvent** whose `dataschema` names a JSON Schema in Nai's registry (D34, D35). They live in Nai's ecosystem and are **written
entirely by the Nai project** from Parti's requests (`research/DN-nai-readiness.md`); Parti writes no connector, and
specifies only the messages. The inverse runs the same way: Parti's events enter Nai, are transformed into
each application's message and reach the applications through the WebSocket sink. EntityStore, a change data
capture database, makes this automatic: each state change Parti stores becomes a message, and the sink connectors call
the applications by RPC to apply it. MCP connects the harness to the same systems for what needs judgment; the CDC path
saves the agent's tokens. The harness also subscribes to these messages, so events trigger the agent (a building
revised, a check failed, a pick from the walkthrough, a consumer's selection): it works only when there is something
to judge, starting with the event as its context. A state change in any application (an object moved in the Unreal
editor, a body revised in SolidCraft) reaches it the same way, and it can act in any
application through MCP: the loop closes across all of them. One loop then carries change
traversal, workflow state, the agent's context and the UI's updates. **Nai agents:** Nai's REST interfaces show the
events on the wire and help debug its DSL; specialised agents in the harness, part of a Parti project where required,
use them to configure the connectors and update the DSL in a closed loop, so Parti adapts to a project's external data
and to new modular functionality.

**The workflow on Nai** (owner, 30 November 2026; PRD D73), a fourth use beside the three below: the workflow definition
(phases, steps, the agents and skills each step names, checks, gates) is registered in Nai's schema registry, and a run is
an event stream Nai keeps in order. **One owner of the control flow** (D74): the harness's LangGraph graph alone holds the
order of steps, their preconditions, the gates, the correction loop and the variants; Nai enforces only the events' order
and causality, delivers each step's event data and derives staleness, so the step logic is never built twice; an event completing a
step triggers the next step's agents. **Nai's agentic provider wraps the harness**: the harness is exposed to Nai as an
agentic provider (a library plugin of Nai's Agent kind, with a manifest whose call sites are the workflow's steps), and
Nai's pipeline calls each step with its event data, a provider session holding each run's context. **Two call shapes** (D76): `handle` for short events, answered inline;
`resume` for long steps and gates, accepted at once and reported back by events; routed in the DSL by each step's
declared duration class, every call idempotent; no call is held open across a long run or a person's wait. The harness's
agents are Parti's own on plain LangGraph, with LangChain v1 middleware (D76). The provider plugin is written by Nai's
team from Parti's requirements spec (D77, `research/DN-nai-creq-harness-provider.md`). Nai's checkpointing gives the run's
recovery. The domain keeps the rules as plain
functions (R1) and checks Nai's ordering against them. Local in 0.1.0; on Nai from 0.2.0 (CR-PRT-089).

**Three uses of Nai's DSL** (owner, 24 November 2026; PRD D41). **Routing** the events between the systems (the router,
D38). **Derived views:** pipelines combine the incoming event streams (SolidCraft's, Parti's, the harness's) into
stateful information kept in a database and read by the page, the harness and the reports (a model's history,
quantities, the agent's context, telemetry); they are projections only, and whatever changes the building, the model
or the design returns to Parti as a command, decided by the domain (R1). **Intake from outside sources:** makers' APIs,
feeds and other systems through Nai's connectors, open web pages through the agent's own tools, normalised by Nai
pipelines; the harness's **intake agents**, called up by the project agent, write each asset's definition with its
source and terms, sent to Parti as a command and held as a product draft until a person accepts it in the asset
browser.

```text
Unreal plugin ─┐ endpoints (CloudEvents)
               ├─◄ WebSocket ─ Nai WebSocket source ─► schema registry ─► DSL ─► Nai WebSocket sink ─► Parti runtime
SolidCraft ────┘ (Rust server)                                                                                          │ updates
                                                                                                           ▼
         listeners (applications, harness) ◄─ sink / events ◄─ Nai source connectors on CDC ◄─ EntityStore (shared)
                     harness (agent loop) ──MCP──► the applications
                     Nai / EntityStore messages ──► harness: an event triggers an agent run

Inverse:  Parti runtime ─► EntityStore (CDC) ─► Nai ─► DSL transform ─► sink WebSockets (RPC) ─► Unreal plugin, SolidCraft
```

**IFC through Nai** (owner, 24 November 2026; D32). Parti's objects transform to and from IFC-based objects (IFC 4.3,
ISO 16739-1:2024) through an **IFC translator** Nai provides, built by Nai's team from Parti's request
(`research/DN-nai-readiness.md` §5): each class maps to an IFC entity type and Parti's attributes to IFC property
sets by a declared mapping, so external systems (BIM tools, structural and services models, cost estimating, facility
management) connect without Parti's model taking IFC's shape.

Nai treats all its data as schema-based events. Parti's own changes are already events defined by one versioned schema
(R5, R6), so they map onto Nai's events directly, with no translation of meaning.

How much of the static tooling otherwise written in Python can move to Nai is an open question (`research/PRD-parti.md`
Q13).

## B7. Installing into a target project

Once scaffolded, the architect or designer opens the Project Environment in the browser (served by the gateway); it is
their workspace until the Unreal walkthrough is generated, which then joins it (D22). The first thing the project agent
guides there is **plan onboarding** (D26): the drawing PDFs, and renders when there are any (texture and style cues);
imports from other sketch and drawing tools come later. Format converters and data pipelines (`parti.converters`; Nai
pipelines later) turn the incoming design into Parti's own metadata.

`parti-axi init --target <dir>` writes into the target project its configuration, Parti's skills and agent definitions
(which teach the agent to use the `parti` library and `parti-axi`), the agent notes, the complete scripts
(`parti/scripts/`, Parti-managed AXI tools refreshed on upgrade, D27), and the project's dependencies on `parti` and
`parti-axi`, and nothing else. A project made by hand is **adopted in place** (FR-AXI-2): `init` surveys what is there,
maps it into the configuration, moves and overwrites none of the project's files, and reports what is left to migrate.
The project's own code lives in `parti/project/`: the **project tools** its role agents write, check and register (D44),
apart from Parti's managed files. The target keeps its data where it is; Parti reads it in place and writes only where the
configuration says (saved designs, the step log, checkpoints). When the Unreal plugin exists, the scaffold
also connects it to the target's Unreal project.

## B8. System-design terms

The software's technical vocabulary. These words describe how Parti is built; they are not part of the
business language (`research/DN-ubiquitous-language.md`) and are never needed to discuss the product with
architects, designers or users.

| Term | Meaning |
|---|---|
| Agentic provider | Nai's way of calling an agent from a pipeline: a library plugin of its Agent kind with a manifest of call sites; the harness is one (D73, D77). |
| `handle`, `resume` | The harness provider's two call shapes: `handle` answers a short event inline; `resume` accepts a long step's or a gate's events at once, the result following as events (D76). |
| Idempotency key | The (run, step, attempt) a call carries, so a repeat (after a replay) is answered with the first result and never run twice (R6, D76). |
| Thread, interrupt, checkpointer | LangGraph's run of a graph with its saved state; a pause that waits for an outside answer (a gate); the store of a thread's checkpoints, holding the agent's state only (D74). |
| Middleware | LangChain v1's hooks around an agent's model and tool calls: summarisation, prompt caching, human approval (D76). |
| Model port | The harness's port to a model API, with the Anthropic API and an OpenAI-compatible endpoint as adapters and a scripted fake for tests (D75). |
| Page | The browser interface (TypeScript, VanJS): overlay, VR panel or browser tab. |
| Gateway | The local Bun process the page, the scene adapter, `parti-axi` and agents connect to. |
| Scene adapter | Whatever connects a 3D scene to the gateway: the mock scene, or the Unreal plugin. |
| Agent API | The gateway's local interface through which an agent takes part in a session (D16). |
| Brief, report | What the orchestrator gives a role agent at a step (the step, its goal, what it may read by reference, the checklist), and what the role returns (what it changed as commands, its findings, what needs the user), the only part of its work the orchestrator keeps (D43). |
| Extension point | A place in the `parti` library a project's own code may extend (a check, a feature group's generator, a sheet reader); the only places an authoring skill writes to (D44). |
| AXI | Agent eXperience Interface (<https://axi.md/>): the standard Parti's command-line tools follow for agents (TOON output, next steps, structured errors, no prompts; D16). |
| Adapter | Code that connects the domain to one outside system; in (a link) or out (a store). |
| Port | The domain-named interface an adapter sits behind. |
| Translator | An adapter that maps an outside system's words and shapes into the domain's (anti-corruption layer). |
| Schema | The versioned definition of every message: commands, events, queries, snapshots. |
| Command, event, query | A request to change state; a recorded change; a request to read. |
| Aggregate | A unit of state with its own id, changed only through `decide` and `evolve`. |
| `decide`, `evolve` | `decide(state, command) → events`; `evolve(state, event) → state`. |
| Parti library (SDK) | The `parti` Python package (D27) that target projects import: the workflow, the harness and the tools. |
| Message bus | The channel the domain's events travel on, to the page, the scene and the applications' connectors (D29). The gateway in version one; Nai later. |
| Nai agent | A specialised agent in the harness that configures Nai's connectors and updates its DSL in a closed loop, using Nai's REST interfaces to inspect events (D29). |
| Connector | Nai's link between the bus and the systems: a source carries a system's events into the bus, a sink carries the bus's events to it. One generic WebSocket source and sink, configured towards each system's endpoint by its definition; written entirely by the Nai project (D29, D34, D35). |
| Router | Parti's event-processing pipelines and logic in Nai's DSL, part of Parti's main source (`nai/`), routing and transforming events between the systems on the bus (D38). |
| Project pipeline | A Nai pipeline a target project adds in its own Nai project of Parti's kind, for its data-processing extensions and dynamic logic, deployed beside Parti's router without changing it (D39). |
| Endpoint | The WebSocket server a system on the bus offers (the gateway, the harness, each application's plugin), exchanging CloudEvents (D35). |
| Endpoint definition | The AsyncAPI 3.0 document, in JSON, that describes an endpoint: its address, the CloudEvent types it sends and receives, its request and reply pairs, and their schemas (D35). |
| Projection, snapshot | A view of state built from events; a saved copy of state at a sequence number. |

## B9. The user interface: the Project Environment

The designer edition's main interface (D22), opened in the browser once a project is scaffolded (`parti-axi open`)
and the architect's or designer's workspace until the Unreal walkthrough joins it. Its layout and interactions were
reviewed as storyboards with the owner (24 November 2026; D22):

- **Panels.** The **workflow panel** on the left (phases, steps, to-dos; actionable), the **workspace** in the middle,
  the **guided chat** on the right (following the embedded workflow, A6, with **suggestions** at every point), and the
  **asset browser** docked at the bottom. Every panel resizes, minimises, maximises, undocks and attaches again at any
  edge; the layout is kept per user; the asset browser can be detached to its own window.
- **The workspace has no tabs.** It is a viewport commanded by the workflow step in 0.1.0 and by the project agent later
  (B4, workspace commands): it shows a **view** (the project, the BOM, the walkthrough, offers) or an **editor** of what
  Parti owns (labels and tags, zones and placements on a surface, Settings), titled by what it shows (*Design · Bath 1 ›
  East wall*). The project opens first.
- **The asset browser:** a tree of the classification (D32) scoped to the agent's context, with "show all classes"; a
  filter bar (search, palette, a drop-down per filter); results with their path, count and sorts; a detail with
  "goes with" and the shortlist; the agent's signals (filters, palette, marked assets, a note).
- **The 2D tools** on every 2D display: pointer, select, rectangle select, rectangle clip, tag. The pointer and selection
  are the real-life analogue of pointing at a drawing, a 2D bridge to the 3D model: each point or selection names its
  elements in its interaction event (B4). A selection takes a placement, defines and labels a zone, or is clipped into
  the chat.
- **Settings** (⚙): the project, units and display, world defaults, design defaults, backend connections, the agent and
  skills, layout, telemetry; kept in `parti.toml`, secrets only in the environment.
- **The guiding rule:** Parti augments the CAD and Unreal with easier, assisted interactions and never
  duplicates their editing; the geometry stays in them.

0.1.0 builds the shell and its workspace driven by the workflow (CR-PRT-021, CR-PRT-022), the asset browser
(CR-PRT-014), the surface editor and the BOM (CR-PRT-015), the mock walkthrough (CR-PRT-016) and Settings (CR-PRT-023).
The client viewer's in-world panel is B5's.

## Documents

| Document | Holds |
|---|---|
| `Architecture.md` (this) | The overview. |
| `research/PRD-parti.md` | Parti's design contract: decisions, requirements, stages, open questions. |
| `research/DN-ubiquitous-language.md` | The living glossary: the business language shared with architects, designers and users. |
| `research/DN-test-strategy.md` | How Parti is tested: tiers, fakes only at ports, contract and live tests for the applications, synthetic fixtures. |
| `research/PRD-domain.md` | Per-area PRD 1, the domain: building, design and catalogue. Draft, written for the 0.1.0 slice. |
| `research/PRD-<topic>.md` (to be written) | Detailed analysis per area: (1) the domain (above): building, layers, catalogue, quantities and bills of materials, drafted first by the orchestrator with the owner; (2) the message schema and state model; (3) the page; (4) the installer and agent interface, with the agent harness (D21); (5) the pipeline workflow and toolbase; (6) the world builder, the Unreal plugin and finish assets; (7) the client viewer and the client bundle (D22). `PRD-parti.md` then keeps the decisions and the map, and its detailed sections move out. |
| `research/DN-catalogue-hierarchy.md` | The known catalogue hierarchy (owner, 30 November 2026): the setting (interior, exterior), branches, classes with their IFC types, aliases and sub types, and the products the pilot has defined; generated, with its visual tree on the Lavish page. |
| `research/DN-nai-creq-harness-provider.md` | The CReq to Nai's team for the provider plugin that wraps the harness (D77): its manifest, transport, idempotency, errors, sessions and acceptance tests. |
| `research/DN-cad-to-unreal-transfer.md` | From the CAD to Unreal without Blender (D78): the manifest, diff and pack, and the pilot's findings as requirements for CR-PRT-039 and CR-PRT-040. |
| `research/DN-catalogue-data-model.md` | The catalogue data model: every record (class, product, finish record, building element, placement, finish set), its attributes stored or derived with their decisions, available and in use, and its schemas registered in the backend's store. |
| `research/DN-event-model.md` | The event model: the participants and their surfaces, the kinds of message, the CloudEvents conventions, delivery, versioning, and the messages by context up to D92. |
| `research/DN-drawing-review-guidance.md` | The drawing review made generic from the pilot's checks: reading the sources, the order of authority, the checks as audit tables, how a finding is made, and the SDK's drawing API (D96). |
| `research/DN-solidcraft-agent-practice.md` | Working with SolidCraft through its MCP: building parametrically and incrementally, the running window, linked parts and names, welds, and what makes a claim about a model true; the source of the *work with SolidCraft* skill and the translator's rules (D99). |
| `research/DN-solidcraft-request-welds.md` | A request to the SolidCraft team: a weld list and totals, and weld symbols on drawing views, for the fabrication trades (D98); held until SolidCraft is on Sandesh. |
| `research/DN-founding-design-record.md` | The original design discussion, including the Nai and EntityStore reviews and the stack findings. |
| `research/DN-first-consumer-johnnyhouse.md` | The first consumer's data, Unreal project and needs. |
| `research/DN-pipeline-prototype-johnnyhouse.md` | The pipeline as JohnnyHouse ran it by hand: steps, tools, scripts, faults. |
| `research/DN-workflow-shape.md` | The workflow generalised into one repeatable graph (D26): step cycle, step kinds, gate kinds, phases, loops. Provisional while the prototype runs. |
| `research/DN-nai-readiness.md` | Nai's and EntityStore's readiness for the message bus: findings, validation spike, the request to Nai's team. |
| `research/DN-runbook-domain-impact.md` | The prototype's Runbook mapped onto the domain model, context by context (D26). |
| `changes/CR-PRT-NNN-*.md` | Implementation specs, filed on the Crucible board. |
| `.lavish/<document>.html` | **Review pages.** An interactive copy of one specification, built by the orchestrator for the owner's review: annotations, questions and decisions are made there. Every decision is applied to the markdown and committed; the page is a working record on the orchestrator's machine, not versioned and not the source of truth. |

**Order of the design work.** 1. This architecture, reviewed. 2. The glossary (`research/DN-ubiquitous-language.md`).
3. The domain PRD, then the other per-area PRDs, each with its review page. Each is written for the slice the next
release needs (the domain PRD first for 0.1.0), and grows with the releases. 4. CRs, filed on the Crucible board,
last: each implements settled requirements.
