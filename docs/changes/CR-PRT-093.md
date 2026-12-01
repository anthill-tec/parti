# CR-PRT-093 — Agentic harness: steel and aluminium fabrication, and the fabrication list

**Status:** PENDING (spec drafted 2026-12-02; gap analysis not yet run)
**Type:** feature
**Priority:** Medium
**Depends on:** CR-PRT-005, CR-PRT-074, CR-PRT-088
**Labels:** harness, python, agent, skills, quantities, catalogue
**Phase:** 0.2.0 · wave 9
**Design reference:** `docs/research/PRD-parti.md` D61, D64, D71, D72, D84, D97, D98; `docs/research/DN-ubiquitous-language.md` (Fabrication list, Weld schedule, Grille, Trade)

## Context

Metal products made to the place are subcontracted to fabricators, who price them by the stock, the joints and the
fixing: a steel fabricator for grilles, railings and gates, and an aluminium fabricator for windows, doors and partitions.
D97 and D98 (owner, 2 December 2026: "Steel or Aluminium Fabrication is a trade … just like Carpentry, Electrical,
Plumbing") add **two trades**, each with its layer, sharing one block, the **fabrication list**, the metal counterpart of
the cut list (D61, D64), derived from the part model so it follows every change of the part. This CR builds the list and
the two trades' agents on CR-PRT-088's pattern. Nothing in it names a project (R7): the sections, extrusion series,
processes, densities and rates are data.

## Scope

### §S1 The two layers

- `parti.layer.steel-fabrication/1` (alias *Metalwork*): Grille at the class; Railings and Gate by the product.
- `parti.layer.aluminium-fabrication/1`: Door, Window and Partition by their material.

### §S2 The fabrication list (both layers' block)

- `members`: each member with its section (shape and size in millimetres), cut length and end preparation (square, mitre,
  cope); and the totals by section (members, length, mass);
- `material`: the mass, the volume, the density used, and how it was counted (the bodies' own volume, joints not counted
  twice);
- `joints`: welds (count, length, type, throat, process by ISO 4063, by body and by kind of joint, and the joints the model
  cannot show a weld on, and why) and bolted joints (count, size);
- `fixing`: how the product is fixed to the building (members let in and how deep, those bearing on structure, plates on
  masonry);
- aluminium only: the **extrusion series** of its sections, its **hardware** (rollers, latches, seals, handles; each with
  its count) and its **glazing** (each pane's size, make-up and weight).

### §S3 Deriving the list

An SDK function `fabrication_list(part)` reads the part model's bodies (CR-PRT-024) for the members, lengths, ends and
masses, and the design's **weld schedule** from Parti's SolidCraft plugin (CR-PRT-074) for the joints; the catalogue's
writer stores the result as the product's block, stamped with the part model's version. A part changed since the stamp
makes the block stale (`fabrication-list-stale`).

### §S4 The trades' agents and skills (D72)

For each trade, an estimator (bill of materials, estimate) and a checker (check), as CR-PRT-088's trades. The estimate
prices the stock by mass (steel) or by length of each series (aluminium), the joints, the hardware and glazing, and the
fixing, each from a rate with its source, an assumption where a rate is missing.

## Acceptance criteria

- [ ] Both layers validate as `parti.layer.<trade>/1` and select only classes of CR-PRT-005's classification; an aluminium window joins aluminium fabrication by its material and a timber window does not.
- [ ] (synthetic fixture: a window grille of a frame of 25 mm square bar and six 12 mm square bars, eight fillet welds, four lugs let into the wall) `fabrication_list` returns ten members with their cut lengths and end preparations, two sections with their lengths and masses at the declared density, eight welds with their total length, and four fixing points.
- [ ] (synthetic fixture: a two-track aluminium sliding window of one series) `fabrication_list` returns its members by the series' sections with mitred ends, its rollers, latches and seals counted, and two panes with their sizes and weights.
- [ ] Changing a part (one bar removed) makes the stored block stale, and a re-derivation counts one member and two welds fewer.
- [ ] Each estimate prices from rates with their sources; a missing rate carries an assumption and is marked so.
- [ ] Each checker reports a product in its layer without a fabrication list (`layer-attribute-missing`); its brief carries no text of the estimator's report.
- [ ] No source names a project, a section table, a series or a rate (reviewed at VERIFY: generic).
- [ ] Caller-existence: *Estimate the trades* names both trades' estimators and checkers (CR-PRT-088's step), reviewed at VERIFY.

## Estimated size

8 points.

## Non-goals

Fabrication drawings (CR-PRT-094, 0.5.0); nesting stock lengths and offcuts; galvanising, powder coating and painting,
which are the finish slots' (D83).
