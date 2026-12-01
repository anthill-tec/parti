# DN — A request to the SolidCraft team: a weld list and weld symbols on drawings

**Date:** 2026-12-02
**Status:** Drafted, to be sent to the SolidCraft team (owner, 2 December 2026: "Yes, file a SolidCraft request"); no
SolidCraft address on Sandesh yet, so held, as the Nai readiness items are.
**From:** Parti (Mainline), for the steel and aluminium fabrication trades (PRD-parti D97, D98)

## What Parti needs and why

Parti supports steel and aluminium fabrication as trades (D98). For each metal product it derives a **fabrication list**
(CR-PRT-093) and lays out a **fabrication drawing** (CR-PRT-094, 0.5.0) through Parti's SolidCraft plugin (CR-PRT-074).
SolidCraft's weld records (SolidCraft 0.53.0, as the pilot found it: a weld records a joint's type, size, ISO 4063 process,
optional position, quality level, procedure, filler, testing, and a symbol standard, ISO 2553 or AWS A2.4; numbered W1 on;
no feature, no body) already hold what a drawing's weld callouts say. Two things are missing:

1. **A weld list.** No command lists or totals a design's welds (only create and delete). Wanted: a command (and its
   API call) returning every weld with its number, the bodies and edges it joins, and its attributes; and totals by type,
   size and process, with each weld's length. Parti reads it for the weld schedule; until then its plugin reads the weld
   records itself.
2. **Weld symbols on drawing views** (marked *planned*): each weld's symbol placed on the views where its joint shows, by
   the weld's symbol standard. Until then Parti's plugin draws the symbol as annotation geometry.

## Two further points, for the team's judgement

- A weld holds its edges by **index**, so a change to a body's edges can leave it pointing at nothing or at another edge.
  Parti's integrity check reports such welds (`weld-orphaned`, CR-PRT-090); a weld that held its edges by a persistent
  reference, or that reported itself orphaned, would make that check exact.
- A **linked design does not carry its part's welds** into the assembly that links it, so an assembly's weld list misses
  them. Wanted: the linked part's welds visible, read-only, in the assembly's list.

## What Parti does not ask

CAM or welding-robot output; any change to how welds are created.
