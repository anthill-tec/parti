# CR-PRT-091 — The drawing review: a skill, a checker, source findings and the SDK's drawing API

**Status:** PENDING (spec drafted 2026-12-01; gap analysis not yet run)
**Type:** feature
**Priority:** High
**Depends on:** CR-PRT-024, CR-PRT-028, CR-PRT-081, CR-PRT-090
**Labels:** harness, skills, sources, checks, sdk, python
**Phase:** 0.2.0 · wave 9
**Design reference:** `docs/research/PRD-parti.md` D25, D42, D43, D95, D96; `docs/research/DN-workflow-shape.md` (Plan onboarding)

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

### §S3 The SDK's drawing API (`parti.drawings`; owner, 1 December 2026)

The skill reasons with its own eyes; the SDK gives it the measurements a model can do exactly, so a finding rests on
numbers, never on a guess (D27, D96):

- `dimension_chains(sheet)`: the read dimension lines grouped into chains with their overall dimensions; each chain's sum
  against its overall, the difference returned (a measurement ambiguity when beyond the sheet's tolerance);
- `scale_check(sheets)`: each sheet's calibration (D25) against its stated scale and against the others' for the same
  element, returning the sheets that disagree;
- `correspond(plan, elevation | section, element)`: from the calibrated plan, the grid and the levels, where an element
  must appear on an elevation or a section (its horizontal extent, its sill and head), and what the sheet shows there:
  the basis of *misplaced feature* and of an element missing from a view;
- `fits(element, space)`: simple geometric fit on the plan (a stair's going and width in its well, a door's swing clear of
  walls and fittings), the basis of a *design incongruity* the skill then explains;
- `crop(sheet, region)` and `mark(sheet, region, label)`: a sheet's region as an image for the agent to look at, and the
  marks a finding draws on the page (§S1);
- `render_frame(render, sheets)`: where a render's camera stands relative to the plan when it can be recovered from known
  points, so a render's feature is placed on the plan before it is called *render departs*.

Each function is pure over the sources' data (the calibrations, the read dimensions, the data tables) and returns numbers
and regions, never a verdict; the skill words the finding.

## Acceptance criteria

- [ ] (synthetic fixture: a plan, one elevation and one render of a two-room storey, with four planted faults) The drawing checker reports all four: a dimension chain short by 50 mm (*measurement ambiguity*), a window on the plan and not on the elevation (*design incongruity*), a door 300 mm apart in plan and elevation (*misplaced feature*), a canopy in the render and on no sheet (*render departs*), each with its sheets, its marked region and its evidence.
- [ ] A clean fixture yields no finding.
- [ ] Each finding validates against `source-finding.schema.json`.
- [ ] An unresolved finding holds *Build from data* for its elements and not for the others; resolving it by a decision records that decision as the size source of the affected table rows.
- [ ] The drawing checker's brief holds no text of the sheet reader's report (scripted model).
- [ ] (§S3) `dimension_chains` on the fixture's plan returns the 50 mm short chain with its difference; `scale_check` returns no disagreement on a consistent pair and names the sheet whose calibration departs on an altered one.
- [ ] `correspond` places the plan's window on the elevation within the tolerance on the clean fixture, and reports nothing drawn there on the faulty one.
- [ ] `fits` reports the stair that does not fit its well with the shortfall in millimetres, and the door whose swing meets a wall.
- [ ] `mark` writes the finding's regions so they show on the page; `crop` returns the region at the sheet's calibrated scale.
- [ ] The skill calls the SDK's functions for every number its findings state (reviewed at VERIFY; caller-existence).
- [ ] Revising a source re-runs the review for that source and marks its earlier findings as superseded.

## Estimated size

13 points (8 for the review, its roles and findings; 5 for the SDK's drawing API).

## Non-goals

Reading the drawings' values (CR-PRT-028, the sheet reader); checking the built model against the drawings (CR-PRT-090);
correcting a drawing (the architect's).
