# DN — The drawing review: lessons from the pilot, made generic

**Date:** 2026-12-01
**Status:** Design input for CR-PRT-091 (the drawing review, D96) and CR-PRT-090 (the integrity check's drawings reference,
D95), from what the pilot's agent did on its source drawings (owner, 1 December 2026: "take what the agent in JohnnyHouse
did for design checks and insights … as guidance"; "the tools and the skill definitions should be generic enough to be
applicable to a wide set of architectural projects"). Every rule here is stated for any project; the pilot's case is only
the evidence. Nothing of the pilot's building enters Parti's code (R7).
**Evidence read (JohnnyHouse, read only):** `DN-001` (sources, calibration, coordinate frame, known inconsistencies),
`DN-002` §5 (level audit against the sections), `DN-003` §9, §10, §13 (doorway audit, join audit, conformance with an
elevation), `DN-007` (a schedule read from the elevations), `DN-011` (structural plausibility audit), and its scripts
`plan_grid.py` (a calibrated crop with a grid in model coordinates) and `check_joins.py` (join topology).

## 1. Reading the sources

1. **Prefer the drawing's own text to measurement.** A vector PDF carries every dimension as text with its position on the
   page; read it before measuring pixels. Text may be split into runs (a fraction's numerator and denominator as separate
   glyphs), so a reader joins runs by position before parsing.
2. **Units differ within one set.** Dimensions may be in feet and inches while levels are in centimetres, and a room label may
   carry both. Each sheet's units are declared per kind of figure (dimensions, levels, labels), never assumed project-wide.
3. **Sheets are not at one scale.** A plotted set drifts (about 1 % in the pilot), so each sheet is calibrated on its own, from
   features that are robust on that sheet (a dimension chain; solid structural members; a known grid), and the calibration is
   checked: the two axes agree, and the same grid lands on the same model coordinates across sheets within a tolerance.
4. **Not every dimension is the building's.** Site-boundary dimensions, setbacks and overall plot sizes sit beside the
   building's; a dimension is attached to what it measures before it is used.
5. **A project coordinate frame is declared once**, from the structural grid and a datum level, and every sheet is mapped into
   it; every finding speaks in it.

## 2. Which source governs what

The pilot resolved most conflicts by a stated order of authority. Parti makes that order **project data**, with defaults the
owner may change:

| Quantity | Governs by default | Because |
|---|---|---|
| a length along a dimension chain | the chain's written values | written dimensions beat measured distances; a measured position is used only where no chain exists, and is flagged with its tolerance |
| a level, a floor-to-floor height | the sections | sections dimension levels; a level tag on a plan that disagrees with two sections is the outlier |
| a position on plan | the plans | |
| an element's presence and look on a facade | the elevation the owner names as reference, with the renders | where the plans and a render agree against an elevation, the conflict stays open for the owner |
| a room's label size | the dimensions, never the label | a label's size is approximate |

A finding that the order of authority resolves is still recorded, with the source that won; one it cannot resolve goes to the
owner (D96).

## 3. The checks the review runs

Each check is an **audit table**: one row per element or quantity, with the evidence from each source, the model's value where
a model exists, and a verdict (`ok`, `fixed`, `simplified`, `open`). The pilot's checks, generalised:

| Check | What it compares | Typical findings |
|---|---|---|
| **Dimension chains** | each chain's parts against its overall, and against the measured span | a chain that does not sum; a plot distortion |
| **Levels** | every level on plans, sections and elevations against each other | a plan tag disagreeing with the sections; an unexplained figure on an elevation |
| **Openings per level** | each door and window on the plan (leaf, swing, jambs, width) against the elevations (sill, head, width) and any schedule | an opening on the plan missing from the elevation; sills that differ between views |
| **Conformance with a reference elevation** | each feature on the owner's reference elevation against the plans and renders, with the elevation's own scale measured first | a window on the plan absent on the elevation and the render; a ramp or step drawn differently |
| **Labels against geometry** | room labels' sizes against the dimensioned outline | a label that does not match the grid |
| **Structural plausibility** | members and their supports read from the drawings (beams without columns below, long spans, cantilevers) | findings for the **structural engineer**, never fixed by the review (D72's professions) |

After the model exists, two more run in the integrity check (D95, CR-PRT-090): **join topology** (every wall end backed by a
wall or column in the same height band; a gap under about 400 mm is almost always a tracing error; a slab runs over every wall
that carries it; a column stops at the highest slab it meets) and **conformance of the built model** with the reviewed
drawings.

## 4. How a finding is made

- **Look at a calibrated crop**, never the whole sheet: the region at the sheet's scale, with a grid in project coordinates
  drawn over it, so positions can be read as numbers (the pilot's `plan_grid.py`).
- **Predict, then measure**, and keep the numbers in the finding.
- **Keep unexplained figures as open questions**, never forced into a reading.
- **A departure the owner decides** (a column stopped, a window removed) is recorded as departing from the drawings, with the
  owner's decision as its source (D42); it is not re-reported.

## 5. What this adds to CR-PRT-091's SDK API (`parti.drawings`)

- `read_text(sheet)`: a vector sheet's text runs with positions, joined into figures (fractions and split runs);
- `parse_dimension(text, units)`: feet-and-inches, metric and mixed figures into millimetres, by the sheet's declared units;
- `calibrate(sheet, features)` and `calibration_report(sheets)`: a sheet's calibration from robust features, its two axes'
  agreement, and the grid's placement across sheets;
- `authority(project)`: the project's order of authority (§2), as data with its defaults;
- `audit(check, rows)`: the audit table's form (§3), shared by every check and by the integrity check;
- with `dimension_chains`, `scale_check`, `correspond`, `fits`, `crop` (with a project-coordinate grid overlay), `mark` and
  `render_frame` (D96). All pure, project-independent, returning numbers, regions and rows, never verdicts.

## 6. Skills, generic

The drawing review's skill and the drawing checker's are written for any building: they name the checks of §3, the authority
order of §2 and the finding rules of §4, in the glossary's terms, and read the project's own declarations (units, frame,
authority) as data. A project adapts them by data, never by editing the skill (D44 for project-specific tools).
