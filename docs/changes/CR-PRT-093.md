# CR-PRT-093 — Agentic harness: the metalwork trade and its fabrication list

**Status:** PENDING (spec drafted 2026-12-02; gap analysis not yet run)
**Type:** feature
**Priority:** Medium
**Depends on:** CR-PRT-005, CR-PRT-074, CR-PRT-088
**Labels:** harness, python, agent, skills, quantities, catalogue
**Phase:** 0.2.0 · wave 9
**Design reference:** `docs/research/PRD-parti.md` D61, D64, D71, D72, D84, D97; `docs/research/DN-ubiquitous-language.md` (Fabrication list, Weld schedule, Grille, Trade)

## Context

Metal products made to the place (a grille, a railing, a gate) are subcontracted to a metal fabricator, who prices them
by the stock, the welding and the fixing. D97 (owner, 2 December 2026) adds the **metalwork** trade with its layer and
its block, the **fabrication list**, the metal counterpart of the cut list (D61, D64), derived from the part model so it
follows every change of the part. This CR builds that list and the trade's agents on CR-PRT-088's pattern. Nothing in it
names a project (R7): the stock sections, the processes and the density are data.

## Scope

### §S1 The metalwork layer (`parti.layer.metalwork/1`)

Selects Grille at the class, and Railings and Gate by the product (D97). Its block is the fabrication list:

- `sections`: per section (shape and size in millimetres), the members, their total length and mass;
- `material`: the mass, the volume, the density used, and how it was counted (the bodies' own volume, joints not
  counted twice);
- `joints`: welds (count, length, type, throat, process by ISO 4063, by body and by kind of joint, the joints the model
  cannot show a weld on and why) and bolted joints (count, size);
- `fixing`: how the product is fixed to the building (members let in and their depth, those bearing on structure, plates
  on masonry).

### §S2 Deriving the list

An SDK function `fabrication_list(part)` reads the part model's bodies (CR-PRT-024) for the sections, lengths and
masses, and the design's **weld schedule** from Parti's SolidCraft plugin (CR-PRT-074) for the joints; the catalogue's
writer stores the result as the product's metalwork block, stamped with the part model's version. A part changed since
the stamp makes the block stale (`fabrication-list-stale`).

### §S3 The trade's agents and skills (D72)

A metalwork estimator (bill of materials, estimate) and a metalwork checker (check), as CR-PRT-088's trades; the
estimate prices the stock by mass, the welding by length and the fixing per point, each from a rate with its source,
an assumption where a rate is missing.

## Acceptance criteria

- [ ] The metalwork layer validates as `parti.layer.metalwork/1` and selects only classes of CR-PRT-005's classification.
- [ ] (synthetic fixture: a window grille of a frame of 25 mm square bar and six 12 mm square bars, eight fillet welds, four lugs let into the wall) `fabrication_list` returns two sections with their members, lengths and masses at the declared density, eight welds with their total length, and four fixing points.
- [ ] Changing the part (one bar removed) makes the stored block stale and a re-derivation counts one bar and two welds fewer.
- [ ] The estimate prices stock, welding and fixing each from a rate with its source; a missing rate carries an assumption and is marked so.
- [ ] The checker reports a grille product without a fabrication list (`layer-attribute-missing`); its brief carries no text of the estimator's report.
- [ ] No source names a project, a section table or a rate (reviewed at VERIFY: generic).
- [ ] Caller-existence: *Estimate the trades* names the metalwork estimator and checker (CR-PRT-088's step), reviewed at VERIFY.

## Estimated size

5 points.

## Non-goals

Weld symbols on drawings; cutting lists for the fabricator's saw (stock lengths and offcuts); galvanising and painting,
which are the finish slots' (D83).
