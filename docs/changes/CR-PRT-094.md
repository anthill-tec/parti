# CR-PRT-094 — Fabrication drawings through the SolidCraft plugin

**Status:** PENDING (spec drafted 2026-12-02; gap analysis not yet run)
**Type:** feature
**Priority:** Medium
**Depends on:** CR-PRT-074, CR-PRT-093
**Labels:** solidcraft, rust, drawings, quantities, trades
**Phase:** 0.5.0 · wave 31
**Design reference:** `docs/research/PRD-parti.md` D33 (0.5.0 trades), D34, D97, D98; `docs/research/DN-solidcraft-request-welds.md`

## Context

Steel and aluminium fabrication are trades of Parti (D98); a fabricator works from a **fabrication drawing** (owner, 2
December 2026: "a fabrication drawing is useful as Steel or Aluminium Fabrication is a trade"). This CR lays one out per
product, from the product's fabrication list (CR-PRT-093) and its part model, with SolidCraft's drawing tools driven by
Parti's SolidCraft plugin (CR-PRT-074). Generic for any metal product (R7): the sheet size, scale, title block and symbol
standard are the project's data.

## Scope

### §S1 The drawing's content

- views of the product (front, plan, a section through each kind of joint), at a scale chosen to fit the sheet;
- **member marks** on the views, each with its section, cut length and end preparation, and the **cutting list** they key
  into;
- **weld callouts** by the project's symbol standard (ISO 2553 or AWS A2.4), from the weld schedule: type, size, process,
  all-round and site welds;
- **fixing details**: what is let in and how deep, plates and their fixings, with the building's lines they set out from;
- aluminium only: the **glazing schedule** (each pane's size, make-up, weight) and the **hardware schedule**;
- a title block with the product, its version (the part model's stamp) and the project.

### §S2 How it is made

The plugin creates the drawing in SolidCraft from the part, places the views and the annotations, and exports it as PDF.
Where SolidCraft cannot yet place a weld symbol on a view (the request in `DN-solidcraft-request-welds.md`), the plugin
draws the symbol as annotation geometry from the weld schedule and records the workaround, so the drawing is complete
either way. A drawing older than its part's version is stale (`fabrication-drawing-stale`).

## Acceptance criteria

- [ ] (synthetic fixture: CR-PRT-093's window grille) The drawing shows the views, ten member marks matching the cutting list's ten rows (section, cut length, end preparation), eight weld callouts matching the weld schedule, and the four fixing points.
- [ ] (synthetic fixture: CR-PRT-093's aluminium sliding window) The drawing carries the glazing and hardware schedules matching the fabrication list.
- [ ] Weld callouts follow the project's symbol standard: the same weld reads by ISO 2553 in one fixture project and by AWS A2.4 in another.
- [ ] Without SolidCraft's weld symbols, the workaround draws them and the drawing records that it did; with them (scripted), the plugin uses SolidCraft's.
- [ ] Changing the part makes the drawing stale; re-making it shows the change.
- [ ] No source names a project, a product or a standard's sheet (reviewed at VERIFY: generic).

## Estimated size

8 points.

## Non-goals

Fabrication drawings for carpentry (the cut list serves it); CNC or welding-robot output; general-arrangement and
construction drawings of the building.
