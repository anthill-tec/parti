# DN — From the CAD to Unreal: the transfer and the patch (inputs to CR-PRT-039 and CR-PRT-040)

**Date:** 2026-11-30
**Status:** Design inputs from the pilot, for the 0.3.0 specs (CR-PRT-039, the Unreal translator and the transfer with
Parti's ids; CR-PRT-040, restore after transfer by patch). Written ahead of the specs; each finding below becomes a
requirement or an acceptance criterion there.
**Sources:** PRD-parti D78; JohnnyHouse #1790 (LOG row UE-64, Runbook T12.16), UE-2, UE-4, UE-32, UE-54, UE-63; its
prototypes `cad/gen/export_unreal.py` and `unreal/scripts/cad_export.py` (read only, for their behaviour).

## 1. The route (D78)

SolidCraft exports each part model, or the whole design, as glTF (`export/parts/<model>.glb`); Unreal imports it through
Interchange; a change is **patched in by name**, never by a whole re-import (which removed the level's actors, UE-2), and
never through STEP (Datasmith's CAD kernel crashed the editor, UE-4).

## 2. The pilot's prototype, in three steps

| Step | What it does | Output |
|---|---|---|
| **manifest** | every body of a glb with its box in level centimetres (through each node's own place), its vertex and triangle counts and a signature of its mesh | one manifest per export |
| **diff** | two manifests compared | `added`, `box_changed`, `same_box_other_mesh`, `removed`, and the expected boxes |
| **pack** | the wanted bodies into one flat glb, the storey lift baked in, with a row in a registry | the file the patch imports |

Checked on the pilot's files: the diff of two earlier exports reproduces the patch of 27 November body for body (184
added, 56 box changed, 88 other mesh, 35 removed); pack equals the earlier hand-made file body by body. Not yet run with
SolidCraft or Unreal open.

## 3. Findings, and what Parti's design takes from them

| # | Finding (#1790) | Requirement for Parti |
|---|---|---|
| 1 | Two exporters cut the same body into different triangles, so "same box, other mesh" can be told only between files of **one** exporter. | A **manifest is kept for every export**, from the first, with the exporter that wrote it. A mesh comparison is made only between manifests of one exporter; across exporters the diff is by box, and a shape changed inside its box is **named** by the step that changed it (the CAD step's record, D26). |
| 2 | A part file holding a component exports its bodies one level down, under a node with a place of its own. | The translator **walks the node tree and applies every node's place**; a body's box is always in level coordinates. |
| 3 | A body that moves from the house into a linked part looks "removed" to a diff of the house's own bodies. | A move into a linked part is **its own kind of change** (`moved-to-part`), listed apart, and the house's body is **not hidden until the part stands in its place** (the placement exists in the level). |
| 4 | A pivot puts a hung body back to the origin, so every patched body's actor must stand at the level's origin with the storey lift in its mesh. | **The lift goes into the file, never onto the actor**: patched actors stand at the origin, their geometry carrying its storey's height; the translator checks this after every patch. |
| 5 | Not known until the first whole-house export from SolidCraft: whether hidden bodies are written, and the file's size without the thinning Blender did. | An **acceptance check on the first whole-house export**: hidden bodies excluded (or listed), and the file's size and triangle count recorded; Nanite carries the detail (UE-55), so no thinning step is planned unless this check says otherwise. |

## 4. How it maps onto the CRs

- **CR-PRT-039** (the Unreal translator, transfer with Parti's ids): manifest (findings 1, 2), the ids carried on every body
  (Parti's element ids, D31), pack with the lift (finding 4), the first-export check (finding 5).
- **CR-PRT-040** (restore after transfer by patch): diff, including `moved-to-part` (finding 3), the patch by name keeping
  actors, materials and Blueprints, and the after-patch check of origins and lifts (finding 4).
- The pilot's prototypes are evidence and a reference for the specs; Parti's translator is its own code in the `parti`
  library (D27), tested on synthetic fixtures (DN-test-strategy).
