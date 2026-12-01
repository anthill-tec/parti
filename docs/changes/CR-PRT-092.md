# CR-PRT-092 — SDK: the drawing API (`parti.drawings`)

**Status:** PENDING (spec drafted 2026-12-01; gap analysis not yet run)
**Type:** feature
**Priority:** High
**Depends on:** CR-PRT-024, CR-PRT-028
**Labels:** sdk, python, sources, drawings
**Phase:** 0.2.0 · wave 8
**Design reference:** `docs/research/PRD-parti.md` D25, D27, D42, D95, D96; `docs/research/DN-drawing-review-guidance.md`

## Context

The drawing review (D96, CR-PRT-091) and the integrity check's drawings reference (D95, CR-PRT-090) need exact
measurements from the sources, so their findings rest on numbers, never on an agent's guess (owner, 1 December 2026: "if
there are SDK APIs that can be used to help in this check, we need to add that too"; "the tools … should be generic enough
to be applicable to a wide set of architectural projects"). This CR gives the SDK those functions, generalised from what the
pilot's agent did (`DN-drawing-review-guidance.md`). Each is pure over the sources' data (the sheets, their calibrations, the
read dimensions, the data tables, the project's declarations) and returns numbers, regions and audit rows, never a verdict.
Nothing in it names a project, a sheet or an element (R7).

## Scope

### §S1 Reading

- `read_text(sheet)`: a vector sheet's text runs with their page positions, joined into figures (split fractions, runs
  broken across glyphs).
- `parse_dimension(text, units)`: feet-and-inches, metric and mixed figures into millimetres, by the units the sheet declares
  for each kind of figure (dimensions, levels, labels).
- `attach(dimension, sheet)`: what a dimension measures (a building element, a site boundary, a setback), so site dimensions
  are never taken for the building's.

### §S2 Calibration and the coordinate frame

- `calibrate(sheet, features)`: a sheet's calibration from robust features (a dimension chain, structural members, a known
  grid), extending CR-PRT-028's two-point calibration.
- `calibration_report(sheets)`: each sheet's two axes' agreement, and the structural grid's placement across sheets in the
  project's coordinate frame, within a tolerance.
- `scale_check(sheets)`: each sheet's calibration against its stated scale and against the others'.
- The project's **coordinate frame** (grid origin, datum level) and **units per kind of figure** are project data read by
  every function.

### §S3 Measuring and comparing

- `dimension_chains(sheet)`: the read dimensions grouped into chains with their overall; each chain's sum against its overall
  and against the measured span.
- `correspond(sheet_a, sheet_b, element)`: from the calibrated plan, the grid and the levels, where an element must appear on
  an elevation or a section (horizontal extent, sill, head), and what the other sheet shows there.
- `levels(sheets)`: every level figure on plans, sections and elevations, grouped by the level it claims.
- `fits(element, space)`: simple geometric fit on the plan (a stair's going and width in its well, a door's swing clear of
  walls and fittings), with the shortfall.
- `render_frame(render, sheets)`: a render's camera relative to the plan, when it can be recovered from known points.

### §S4 Looking and marking

- `crop(sheet, region, grid=True)`: a region at the sheet's calibrated scale, with a grid in project coordinates drawn over it,
  for an agent to read positions as numbers.
- `mark(sheet, region, label)`: the marks a finding draws on the page.

### §S5 Authority and audit tables

- `authority(project)`: the project's order of authority (which source governs which quantity), as data with defaults: a
  dimension chain's written values over measured distances; the sections for levels; the plans for plan positions; the
  owner's reference elevation and the renders for a facade's features; dimensions over room labels.
- `audit(check, rows)`: the audit table's form (one row per element or quantity, the evidence from each source, the model's
  value where one exists, a verdict field left to the skill: `ok`, `fixed`, `simplified`, `open`), shared by every check of
  the drawing review and the integrity check.

## Acceptance criteria

- [ ] (synthetic fixtures: a vector plan in feet and inches with levels in centimetres, one elevation, one section, one render) `read_text` returns the split fraction `1'-7¾"` as one figure; `parse_dimension` gives 501.65 mm; a level `+310` parses as 3100 mm by the sheet's declared units.
- [ ] `attach` tells a plot-boundary dimension from a building dimension on the fixture.
- [ ] `calibrate` from a dimension chain and from structural members agree within 0.5 %; `calibration_report` flags a sheet whose two axes differ by more than the tolerance and one whose grid lands off the others'.
- [ ] `dimension_chains` returns a chain short by 50 mm with its difference.
- [ ] `correspond` places the plan's window on the elevation within the tolerance on the clean fixture, and reports nothing drawn there on the faulty one.
- [ ] `levels` groups the fixture's level figures and returns the plan tag that disagrees with two sections.
- [ ] `fits` reports a stair short of its well by its shortfall in millimetres, and a door whose swing meets a wall.
- [ ] `crop` returns the region at the calibrated scale with a grid whose labels are project coordinates; `mark` writes regions that show on the page.
- [ ] `authority` returns the defaults and a project's override; `audit` validates its rows against `audit.schema.json`.
- [ ] No function's source names a project, a sheet or an element (reviewed at VERIFY: generic); every function is pure (no input or output beyond its arguments).
- [ ] Caller-existence: CR-PRT-091's skill and CR-PRT-090's drawings reference call these functions (reviewed at VERIFY).

## Estimated size

8 points.

## Non-goals

Raster tracing of hand-drawn sketches beyond crops and marks; reading the model (CR-PRT-024); judging a finding (the
skill's).
