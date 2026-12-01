# CR-PRT-091 — The drawing review: a skill, a checker and source findings

**Status:** PENDING (spec drafted 2026-12-01; gap analysis not yet run)
**Type:** feature
**Priority:** High
**Depends on:** CR-PRT-028, CR-PRT-081, CR-PRT-092
**Labels:** harness, skills, sources, checks, python
**Phase:** 0.2.0 · wave 9
**Design reference:** `docs/research/PRD-parti.md` D25, D42, D43, D95, D96; `docs/research/DN-drawing-review-guidance.md`; `docs/research/DN-workflow-shape.md` (Plan onboarding)

## Context

Before a model is built, and again whenever a source is revised, an agent reviews the drawings and renders it was given,
the floor plans, elevations, sections, sketches and visualisation renders, against one another, and reports their
discrepancies (owner, 1 December 2026; D96). This finds problems in the sources themselves, before they are built into
the model; the model integrity check then proves the model faithful to the reviewed drawings (D95, CR-PRT-090).

## Scope

### §S1 Source findings (data)

A **source finding** (`parti.workflow.source-finding/1`) is attached to the sources it concerns: its kind, the sheets and
the regions on them (as marks on the page, so the owner sees them), its evidence, and a proposed reading. Kinds:

- **design incongruity**: what cannot be built as drawn (a stair that does not fit its well, a door swinging into a wall, a
  window on the plan missing from the elevation);
- **measurement ambiguity**: a dimension chain that does not sum, a missing dimension, scales that disagree;
- **misplaced feature**: the same thing drawn at different places in two views;
- **render departs**: a render shows what the drawings do not, or the other way round.

The owner resolves each finding by a decision (the workflow's decision, D26), which becomes the size source of the data
tables it affects (sheet, rule or assumption; D42). An unresolved finding **holds the Model phase's build step** for the
elements it touches.

### §S2 The skill and the roles (D43, D72)

- **review the drawings**: reads the sources together, cross-checks each view against the others, and records the
  findings with their evidence; run at plan onboarding before building, and again when a source is revised;
- the **sheet reader** reads the sheets; a separate **drawing checker** reviews them without seeing the reader's reasoning,
  briefed with references to the sources only.

### §S3 The skill uses the SDK's drawing API (CR-PRT-092)

The skill reasons with its own eyes and states every number from the SDK's drawing API (`parti.drawings`, CR-PRT-092): the
dimension chains, the scale and calibration checks, the correspondence of an element between views, fit, calibrated crops
with a project-coordinate grid, marks, and the audit table. It applies the project's order of authority (which source governs
which quantity) as data. The skill is generic: it names the checks and rules of `docs/research/DN-drawing-review-guidance.md`
and reads each project's units, coordinate frame and authority order as data, never edited per project (owner, 1 December
2026).

## Acceptance criteria

- [ ] (synthetic fixture: a plan, one elevation and one render of a two-room storey, with four planted faults) The drawing checker reports all four: a dimension chain short by 50 mm (*measurement ambiguity*), a window on the plan and not on the elevation (*design incongruity*), a door 300 mm apart in plan and elevation (*misplaced feature*), a canopy in the render and on no sheet (*render departs*), each with its sheets, its marked region and its evidence.
- [ ] A clean fixture yields no finding.
- [ ] Each finding validates against `source-finding.schema.json`.
- [ ] An unresolved finding holds *Build from data* for its elements and not for the others; resolving it by a decision records that decision as the size source of the affected table rows.
- [ ] The drawing checker's brief holds no text of the sheet reader's report (scripted model).
- [ ] The skill calls CR-PRT-092's functions for every number its findings state (reviewed at VERIFY; caller-existence).
- [ ] With the fixture's authority order changed (an elevation named as reference over the plans), the same conflict is resolved the other way and recorded with the source that won.
- [ ] The skill's file names no project, sheet or element of any project (reviewed at VERIFY: generic).
- [ ] Revising a source re-runs the review for that source and marks its earlier findings as superseded.

## Estimated size

8 points.

## Non-goals

Reading the drawings' values (CR-PRT-028, the sheet reader); checking the built model against the drawings (CR-PRT-090);
correcting a drawing (the architect's).
