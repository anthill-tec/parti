# DN — Working with SolidCraft through its MCP: practice for Parti's agents and translator

**Date:** 2026-12-02
**Status:** Design input (PRD-parti D99): the source of the harness skill *work with SolidCraft* (CR-PRT-081), of the
translator's parametric and incremental building (CR-PRT-024 §S2) and of the running-application adapter's rules
(CR-PRT-024 §S3). From the pilot's practice with SolidCraft 0.53.0 (#1837, owner's word in the pilot's session: "distil the
key points and also inform Parti regarding generation of agentic info or skills"; evidence in its LOG rows CP-310 to
CP-339 and its DN-015). Stated for any project: nothing of the pilot's building is in it (R7). The timings were measured on
one machine. Where this note and SolidCraft's own modelling reference differ, that reference and a fresh test decide, and
the gap analysis pins the SolidCraft version every rule is checked against.

## 1. Building a part so it is cheap to change

1. **Parameters first.** Declare named parameters, then make every feature's sizes **and places** expressions of them; a
   box placed by its centre stays centred when its size changes. A size or level change is then one parameter change
   (consecutive changes coalesced), recomputing only what depends on it.
2. **Repeats as patterns.** A rectangular pattern copies features or bodies, with counts and spacings as expressions, and
   takes a **list of uneven spacings**. One feature and one pattern replace tens of features (19 ties: 8 features instead
   of 25; a change in 2 s). Copies are identical, so where they differ by zone, use one pattern per zone.
3. **The cost is the round trip, not the kernel.** About 0.5 s per batch step whatever it does (216 boxes: five minutes
   in all, 38 s of kernel time). Fewer features and fewer steps; one batch from a file; ask for timings to see where the
   time went.
4. **Change structure without a rebuild.** Compare what is wanted with what the part has, **by feature name**, and send
   only edits for what differs, creations for what is new and deletions for what is gone; an edit recomputes only its
   dependents. Deleting a body's first (new-body) feature breaks the joins after it: delete and remake that body's features
   together.
5. **The generating script or table is the source** and is versioned; the built file can be remade. The generator also
   **predicts** each body's volume and that no two bodies overlap, and the build is compared with the prediction: a failed
   prediction is the cheapest test there is (CR-PRT-024 §S4).

## 2. Working in the user's open window

1. A command acts on the **active tab**, which the user can change mid-run: every batch first activates its document and
   runs a step only the right design can pass (inspect a feature only it has) before anything is changed.
2. Closing a document needs it active; an unsaved test document is saved first. A batch with rollback refuses commands that
   switch tabs: switch outside rollback, and keep rollback for risky edits inside one design.
3. **"Still running" means still running:** never send the call again; wait for its end and send nothing else meanwhile.
4. **Replies can be large** (all the edges of a body of 1300 faces: 2 MB): ask for terse replies, let a large reply land
   in a file read by code, or hand the run to a helper that returns a summary.
5. The agent cannot see the screen: it sets a view, cuts a section, and receives the **user's selection** with every
   reply; a picture from the user is tied to bodies only through a selection.

## 3. Linked parts and names

1. A host design takes a changed part file by itself (an update then reports *unchanged*); a part under a new file name
   is relinked by removing the link and inserting the design again, then setting its metadata.
2. **A combine keeps the target's name**: rename the body afterwards, then **force a replay** (edit an early feature and
   set it back) and look for errors, as features may hold the old name.
3. **A change reaches bodies it does not name** (a combine cuts a body by whatever passes through it): after every change
   compare **every** body with the last commit, not only those meant to change (D95).

## 4. Welds

A weld is a record on picked edges (body, edge index, a point on the edge) with its type, size, process, and optional
position, quality, procedure, filler, testing and density; numbered; no feature, no body. Edges are found by where the
members are (mid point and length) in the built body's edge list. A weld holds its edges **by index**, so welds are drawn
**last** and redrawn after a body changes; a linked design does not carry its part's welds; a joint flush within a fused
body has no edge and cannot carry a weld: say which, do not pretend. What SolidCraft lacks is in
`DN-solidcraft-request-welds.md` (D98).

## 5. What makes a claim about a model true

Predict the numbers before measuring; test the measuring method on a known answer first; compare the saved file with the
last commit's (recipe, result, no errors; D95); say what was not determined, and record a wrong first reading or an
unpredicted side effect as such.
