# CR-PRT-090 — SDK: the model integrity check, its shared body signature and its skills

**Status:** PENDING (spec drafted 2026-12-01; gap analysis not yet run)
**Type:** feature
**Priority:** High
**Depends on:** CR-PRT-024, CR-PRT-074, CR-PRT-081
**Labels:** sdk, python, cad, checks, skills
**Phase:** 0.2.0 · wave 8
**Design reference:** `docs/research/PRD-parti.md` D31, D43, D78, D95; `docs/research/PRD-domain.md` §2.1a; `docs/research/DN-cad-to-unreal-transfer.md`; JohnnyHouse DN-015 (#1829)

## Context

A parametric model is a recipe (its features) and a result (its bodies); a new version of the CAD tool can keep the
recipe and build another result. The model integrity check proves, against the last committed reference, that the recipe
is equal, the result is equal, and the tool raised no errors or guessed references (D95; the owner adopted the general
part of the pilot's DN-015, whose method proved a 3,440-feature house unchanged across a tool update and found the two
bodies that were not). The owner asked that it become reusable logic in Parti's SDK and skills for the agents. The body
signature it needs is the one the Unreal transfer needs (D78, `DN-cad-to-unreal-transfer.md` findings 1, 7, 8), so both
are built once here.

## Scope

### §S1 `parti.integrity` (the tool-agnostic core)

- **The reference manifest** (`parti.integrity.manifest/1`): for one model file at one commit, the **recipe** (each
  feature's id, kind and parameters, the references it names) and the **result** (each body's identity and signature),
  with the tool and its version.
- **Body identity** by component and creating feature, beside Parti's declared id (D31), never by name (PRD-domain §2.1a).
- **The body signature**: counts of faces, edges and vertices, the kinds of surface, and the vertices' middle and spread,
  compared **within a tolerance**, never a hash or a byte count; the same function the Unreal transfer's manifest uses
  (CR-PRT-039), moved here and imported there.
- **The comparison**: recipe against recipe, result against result, both **in full, never a sample**; the tool's report
  read for errors and guessed references; what only one side has accounted for.
- **The report** (`parti.integrity.report/1`): each difference with its cause where found (changed parameter, re-resolved
  reference, a kernel's different cut of a curved face within the tolerance), the guessed references as findings, and
  **what was not checked**, stated.

### §S2 The SolidCraft adapter

Reads a design file and its cache without opening the application (read only), and the open window's report through the
control protocol (CR-PRT-074); a second CAD tool adds an adapter, never a change to the core.

### §S3 Skills for the CAD checker (D43, CR-PRT-081)

- **run the integrity check**: against the last committed reference, after a CAD tool update, before a commit, before a
  hand-off to Unreal (D95);
- **explain a difference**: down to its cause, predicting the numbers before measuring, testing the measuring method on a
  known case first;
- **repair and re-check**: after a repair or a clean-up, run the whole check again, then commit.

Each skill states the pilot's fourteen rules as its method (D95), in the glossary's terms.

## Acceptance criteria

- [ ] (synthetic fixture: a small design of 12 bodies, one a filleted part) The manifest of a file compared with itself reports equal recipe and equal result, and lists nothing as not checked beyond what the fixture omits by design.
- [ ] With one feature's parameter changed, the report names that feature and the bodies whose signature changed, with the cause.
- [ ] With the recipe unchanged but one body's shape changed (a fillet re-resolved onto another edge), the result's comparison reports that body and the re-resolved reference; equal counts alone never pass it.
- [ ] A curved body whose faces are cut differently but lie within the tolerance compares equal; one moved by more than the tolerance does not.
- [ ] Two copies of a part named `name` and `name (2)` are matched by component and creating feature, not by name.
- [ ] A body present on one side only is reported, never ignored.
- [ ] The tool report's guessed reference appears as a finding.
- [ ] The Unreal transfer's manifest (CR-PRT-039) imports the signature from `parti.integrity`; no second implementation exists (reviewed at VERIFY).
- [ ] Caller-existence: the CAD checker's *run the integrity check* skill calls `parti.integrity` (scripted model), reviewed at VERIFY.

## Estimated size

8 points.

## Non-goals

Repairing a model automatically; adapters for other CAD tools; the Unreal side's own checks (CR-PRT-040).
