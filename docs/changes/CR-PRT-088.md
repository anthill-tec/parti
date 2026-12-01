# CR-PRT-088 — Agentic harness: trade agents, their skills and their layers (Carpentry, Electrical)

**Status:** PENDING (spec drafted 2026-11-30; gap analysis not yet run)
**Type:** feature
**Priority:** High
**Depends on:** CR-PRT-005, CR-PRT-020, CR-PRT-029, CR-PRT-081
**Labels:** harness, python, agent, skills, quantities, catalogue
**Phase:** 0.2.0 · wave 9
**Design reference:** `docs/research/PRD-parti.md` D43, D44, D60, D61, D64, D71, D72; `docs/research/PRD-domain.md` §4.4.3; `docs/Architecture.md` A8, B3

## Context

Every **trade** (or profession: the two words are one term, D72), from the tiler, carpenter, electrician and plumber to
the architect, interior designer and structural engineer, is represented in the agentic pipeline by **its layer** (its
view of the catalogue: a selection of the classes relevant to it and the attributes it expects on them, D71) and by **a
team of one or more agent definitions** with the trade's **skills**: cost estimation, bill of materials generation,
takeoff, checks against its rules, later procurement and offers (owner, 30 November 2026). The workflow definition names,
for each step of a phase, the agent or agents and the skills that fulfil it (D72; CR-PRT-022's step definitions). This
CR gives the harness the trade as data, binds a trade's agents to its layer, and ships the first two trades: Carpentry,
the studio's own contracts (D61), and Electrical.

## Scope

### §S1 Trade definitions

`parti.harness.trades`: a trade is data (`packages/schema/v1/trade.schema.json`, `parti.trade/1`): its name and aliases
(*profession*, the trade's own words), its **layer** (`parti.layer.<trade>/1`: the selection, as class ids and sub types
of the classification, CR-PRT-005, and the attribute schema it expects on them), its **agent definitions** (one or more
CR-PRT-081 roles, `parti.role/1`, each marked maker, estimator or checker), and its **skills**. A trade agent reads the
catalogue only through the catalogue engine for its own layer (`resolve(node, [<its layer>])`, D53) and writes only its
own layer's blocks: a write to another layer's block is refused (`layer-not-owned`, R11) before it is made. A maker
never checks its own work: a trade's checker is another agent definition, briefed without the maker's reasoning (D43).

### §S2 Trade skills

Skills (D43), each in the trade's words and the display units:

- **bill of materials:** the trade's bill of materials: the placements of the products its layer selects, walked through
  *contains* (D62), counted by Quantities' counting rules (CR-PRT-020), grouped by class and product variant;
- **estimate:** a **cost estimate** of that bill of materials from the product variants' prices, each line naming its
  price source, and an assumption where a price is missing (a line is never priced silently);
- **cut list** (Carpentry): from a cut-ready own design, per panel the finished size, board, grain, edging per edge and
  count, then the totals (D64); a design that is not cut-ready is reported (`not-cut-ready`) with what is missing;
- **check:** the trade's rules on its layer's attributes (a product its layer selects missing an expected attribute is
  reported, `layer-attribute-missing`).

### §S3 The first two trades

| Trade | Layer's selection (D71) | Expected attributes (in 0.2.0) | Agents | Skills |
|---|---|---|---|---|
| **Carpentry** | Furniture › Cabinetry (D79), Cabinet fitting, Panelling, Skirting, Wood veneer, Laminate, Fasteners | board (type, thickness), edging, grain, build-up, the ladder chassis of floor-standing cabinets (D79) | carpentry estimator (maker), carpentry checker | bill of materials, cut list, estimate, check |
| **Electrical** | Lighting, Switches and outlets but the data outlet, Electric appliance, Distribution board, Pump, Fan, Conduit, Conduit fitting, Junction box | load (W), voltage, circuit, phase | electrical estimator (maker), electrical checker | bill of materials, estimate, check |

### §S4 The workflow's binding

A step definition (CR-PRT-022) names the agent definitions and the skills that fulfil it (D72); this CR adds the Design
phase's step *Estimate the trades*, naming each trade's estimator with its bill of materials and estimate skills and
its checker with its check skill. When the step runs, the harness loads those skills into each agent with its brief
(CR-PRT-081); the orchestrator briefs them at that step (CR-PRT-029) and keeps their reports.

## Acceptance criteria

- [ ] Each trade of §S3 validates against `trade.schema.json`; its layer's selection names only classes of CR-PRT-005's classification; every agent definition validates as a `parti.role/1`.
- [ ] (synthetic fixture: a one-room flat with a wardrobe, a kitchen cabinet with four hinges, a water heater and six sockets) The carpentry estimator's bill of materials lists the wardrobe, the cabinet and its four hinges (reached through *contains*) and not the sockets; the electrical estimator's lists the sockets and the water heater and not the hinges.
- [ ] The water heater (`fixtures.appliances.electric-appliance`, with Electrical and Plumbing blocks) is in the electrical bill of materials with its load, and a plumbing layer read returns its connection size: one product, two layers (D71).
- [ ] The estimate prices each line from its product variant with the price's source; a line with no price carries an assumption and is marked so.
- [ ] The cut list of a cut-ready synthetic own design (a two-door cabinet of six panels) lists six panels with their finished sizes, boards, grains and edgings, and the board total; a design with one panel lacking a grain is reported `not-cut-ready` naming that panel.
- [ ] The electrical estimator's attempt to write the wardrobe's carpentry block is refused with `layer-not-owned`, and nothing changes.
- [ ] A socket missing its expected load is reported by the electrical checker (`layer-attribute-missing`), whose brief carries no text of the estimator's report.
- [ ] The Design phase's step *Estimate the trades* names both trades' estimators and checkers and their skills; a step naming an agent definition or a skill the harness does not have is refused when the definition is loaded.
- [ ] Caller-existence: the orchestrator calls `run_role` for the trade agents at *Estimate the trades* (CR-PRT-029), reviewed at VERIFY.

## Estimated size

13 points.

## Non-goals

The other trades and the professions' agents (steel and aluminium fabrication in CR-PRT-093; plumbing, gas, data, ventilation, tiling, painting; the architect, the
interior designer, the structural engineer): each comes with its layer and its phase, the trades' bills of materials in
0.5.0 (CR-PRT-055); procurement and offers; a trade's attributes beyond those of §S3; what a project may change or add to
a trade (decided with D43's project roles).
