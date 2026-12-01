# DN — The catalogue data model: every record, its attributes, stored or derived

**Date:** 2026-12-01
**Status:** Consolidation, for the owner's review (owner, 1 December 2026: "have we distilled all the attributes of the
basic catalogue data object which can be used to represent this hierarchy? There is of course the available components
and what is in use"). It gathers into one place the attributes decided across PRD-parti D46 to D85, PRD-domain §4.4 and
CR-PRT-005, and states for each whether it is **stored** on a record or **derived** from others, and the decision behind
it. It adds no new decision: where it finds a gap it names it (§9). CR-PRT-005 §S2 follows this note; the visual review is
the Lavish page `.lavish/catalogue-tree.html`, section 5.

## 1. The records and how they relate

| Record | Context | What it is | Schema |
|---|---|---|---|
| **Class** | Catalogue | a node of the classification: one tree of what things physically are (D32, D70) | `parti.catalogue.classification/1` |
| **Product** | Catalogue | something chosen, bought and placed (D69) | `parti.catalogue.product/1` |
| **Finish record** | Catalogue | one finish a maker sells: a tile, a stone, a laminate, a paint (D69, D82) | `parti.catalogue.finish/1` |
| **Building element** | Building | what the building is made of and modelled in CAD, never bought (D69) | `parti.building/1` |
| **Placement** | Design | one instance of a product in the property (D49, D58) | `parti.design.placement/1` |
| **Finish set** | Design | the designer's choice of one finish per slot role, applied across products (D83) | `parti.design.finish-set/1` |

The five relations (D62, D85) join them: **is a** (every product, finish record and building element to its one class),
**has layer** (a product to each trade's layer that selects it), **placed in** (a placement to its parent: property ›
building › storey › room or exterior area › space › building element › placement), **contains** (a product to the
products it is made of) and **connected to** (a placement to the placements it joins). Only *is a* passes attributes
down; resolution follows the attribute graph, deepest wins (D52).

### Registration and storage

**A catalogue entry is a domain entity** of the Catalogue context, with its own identity and versions, changed only by
commands and recorded as events (owner, 1 December 2026; D86; R1, R6). Each record's schema is **registered in the
backend's data store** (owner, 1 December 2026): with Nai, it is **deployed to Nai's schema registry and propagated to
EntityStore**, where the entities are kept. The schemas are generated
from Parti's one versioned schema package (`packages/schema`, CR-PRT-002; R5), as JSON Schema 2020-12, and registered in
Nai's schema registry under Parti's domain (`parti.catalogue.*`, `parti.design.*`, `parti.building.*`; each trade's layer
as `parti.layer.<trade>/1`; D35, D39); a target project's own schemas go in its subdomain. The records themselves are
stored in EntityStore from 0.2.0 (CR-PRT-038): the classes, products and finish records in the **one shared catalogue**,
each project's placements, finish sets and project-only products in its own space (D56). Every record is validated against
its registered schema before it is stored; a schema change is a new version (`/2`), never an edit, and records name the
version they follow. 0.1.0 keeps the records in local files with the same schemas, registry-ready (D9).

### Makers' vocabularies

The **canonical vocabulary** is the catalogue's own class attributes (D51), named in the ubiquitous language and mapped to
IFC 4.3's property sets (D32); an attribute whose values form a set carries them, with aliases, in its own definition. Each
source has a **versioned mapping** from its terms, attribute names and units to them, kept as data and reused for every import from
that source (D92). A term no mapping covers stays raw and flagged.

### Embeddings

Every embedding is an index entry of an entity, never free-floating (D91): its anchor is `{ entity, version, kind, source,
licence, span }`; content about something not yet held enters as a draft first. Nai's vector store keeps a few filter fields
copied from the record as a derived view; the record stays the authority, and a vector is never the source of an
attribute.

## 2. Class

| Attribute | Stored / derived | Meaning | Source |
|---|---|---|---|
| `id` | stored | the is-a path, lowercase words joined by hyphens, levels by dots (`fixtures.railings.guard-rail`) | D59, D70 |
| `parent` | stored | the class above; a branch has none | D32 |
| `name`, `aliases` | stored | Parti's words; search aliases (*Hardware* for Fittings, *Joinery* for Cabinetry) | D50, D70, D79 |
| `kind` | stored | `element`, `finish` or `product`; inherited by everything filed under it | D69 |
| `ifc` | stored | `entity`, `predefinedType` (or "by surface", "by piece", "by product"), `objectType` when `USERDEFINED` | D32 |
| `references` | stored, optional | Uniclass 2015 or OmniClass codes | D32 |
| `subTypes` | stored | the finer kinds a record may name (second level, proposed then decided) | D50 |
| `setting` | stored | the default: `interior`, `exterior` or both | D67 |
| `layers` | stored | the trades' layers that select the class by default | D71 |
| `countingUnit` | stored | how a bill of materials counts it (each, length, area), inherited, overridable | D58 |
| `animatable` | stored | the default for its products | D46 |
| `finishByMaterial` | stored | its products take their material's standard finish by default (PVC, galvanised steel) | D85 |
| `attributes` | stored | per layer, with defaults, inherited down the tree | D51, D52 |
| group, branch | derived | a class with classes under it is a group (Cabinetry); the top level is the branch | D70 |

## 3. Product

### Identity and origin

| Attribute | Stored / derived | Meaning | Source |
|---|---|---|---|
| `id`, `name` | stored | the product's id and name | D49 |
| `class`, `subType` | stored | its one class (*is a*) and sub type | D70 |
| `origin` | stored | `maker-product` or `own-design`, with `sourceProject` when designed elsewhere | D59 |
| `maker` | stored | who makes or sells it (name, brand, site); the studio for its own designs | D59, D66 |
| `series` | stored, optional | the maker's series (product line, range); own designs may form one | D58, D66 |
| `makersCode`, `links` | stored | the maker's code and pages | D49 |
| `source`, `licence` | stored | where its data and images came from, under what terms | D41, Q15 |
| `state` | stored | `draft` (found by intake, never placed or counted) or `accepted` | D41 |

### Where it suits

| Attribute | Stored / derived | Meaning | Source |
|---|---|---|---|
| `roomTypes` | stored | the uses it suits, a list | D50 |
| `settings` | stored, default from class | interior, exterior or both | D67 |
| `weatherRating` | stored, required when exterior | IP rating, UV, frost, slip as apply (`exterior-unrated`) | D67 |
| `fitted` | stored | fitted (modelled or linked in CAD) or loose (an asset pack in the renderer) | D45, D48 |
| `assetClass`, `anchor` | stored | which products may be swapped for it, and where | D49 |

### What it is made of (the base layer)

| Attribute | Stored / derived | Meaning | Source |
|---|---|---|---|
| `form` | stored | shape and dimensions | DM-10 |
| `buildUp` | stored | materials, coatings and finishes from the core outwards, each naming its material | DM-10, D51 |
| `versions[]` | stored | one geometry each: `id`, `partModel` (one version, one part model), `geometrySource` (`maker-3d`, `maker-mesh-rebuilt`, `own-from-drawings`, `stand-in`, `own-design`), handedness | D49, D63, D64 |
| `variants[]` | stored | what is sold: a version in one finish at one price, with its page | D49 |
| `finishOptions[]` | stored | a material slot and the finish it switches to | D49 |
| `contains[]` | stored | `{ product, version, count }`: products only | D62, D80 |
| `quantities` | stored | counting unit (overriding the class's), pieces per box, coverage | D51, D58 |
| `fixingSet[]` | stored | `{ class, size, count }`: its fasteners | D59 |
| `animatable`, `motion` | stored, default from class | the flag, and the motion definition's reference in the Render layer | D46 |

### Its layers

| Attribute | Stored / derived | Meaning | Source |
|---|---|---|---|
| `layers.material` | stored | each material slot: `slotRole` (exterior, interior, counter top, …), per body or per face or front, its material, its `finish` (`{ id, catalogue, alternatives }`, a finish record) or the material's standard finish; physical properties (density, friction, mass) | D51, D69, D83, D85 |
| `layers.render` | stored | meshes and asset references, motion definitions and motion groups, physics and collision, realisation hints | D46, D51, D65 |
| `layers.<trade>` | stored | one block per trade's layer that selects it, or that it joins of its own accord (electrical: load, circuit; plumbing: connection size, pressure; carpentry: board, edging, grain, ladder chassis) | D71, D72, D79 |

### Derived, never edited

| Attribute | How it is derived | Source |
|---|---|---|
| **status** | **per project**: **in use** when the project has at least one placement of it, as found from the references in its CAD model and the World builder's and Quantities' updates; **offered** when it has none (available, complete in every respect, never removed for being unplaced); a draft is neither; never stored on the shared entry | D59, D86 |
| placements, count, rooms | from the placements that name it | D59 |
| resolved attributes | through the attribute graph, each value with its source | D52 |
| cut-ready, cut list | from an own design's part model (panels, board, grain, edging) | D64 |
| configurations, asset packs | a variant with its finish options set, or a finish set applied; packed before the world is built | D65, D83 |
| bills of materials | the layer's selection, walked through *contains* | D61, D62 |

## 4. Finish record

| Attribute | Stored / derived | Meaning | Source |
|---|---|---|---|
| `id`, `class` | stored | `finishes.<kind>`: tile, stone, wood veneer, laminate, paint, metal, exposed, glaze, … | D69, D82 |
| `maker`, `range`, `makersCode`, `name` | stored | who sells it, in which range | D69 |
| `stone`, `form`, `sizes`, `thicknesses`, `surfaceFinish` | stored | for stone: the stone, slab or cut piece or tile, sizes and finishes offered | D82 |
| `scan`, `stain`, colour, sheen | stored | the look: a scan and its stain; its main colour after the stain | DM-8 |
| `swatch`, `swatchScale` | stored | the picture and the real millimetres it covers, or `unknown` | D83 |
| `price`, `piecesPerBox` | stored | what it costs and how it is bought | D25 |
| `catalogueIndex` | stored | the maker's index entry it was checked against at intake | #1820 |
| status | derived | in use when a surface zone or a material slot names it | D59, D69 |

## 5. Building element

| Attribute | Stored / derived | Meaning | Source |
|---|---|---|---|
| `id`, `label` | stored | its declared id and label (name, kind, tags) | D31 |
| `class` | stored | a class of kind `element` (Structure, or Openings' opening and recess) | D69 |
| `buildUp` | stored | its materials from the core outwards | DM-10 |
| surfaces, zones, their **finish** | stored | a finish is an attribute of a surface zone, its value a finish record | D69 |
| layer blocks | stored | where a subdomain plans on it (a room's circuits, a wall's runs) | D50 |
| setting | derived | from where it stands | D67 |
| maker, price | never | an element carrying either is invalid (`element-priced`) | D69 |

## 6. Placement

| Attribute | Stored / derived | Meaning | Source |
|---|---|---|---|
| `id` | stored | its id (the linked occurrence's name) | D45 |
| `product`, `version`, `variant` | stored | what is placed | D49 |
| `placedIn` | stored | its parent: a space, room, exterior area, building element or placement | D58, D80, D81 |
| `transform` | stored | position and turn | D58 |
| `connectedTo[]` | stored | the placements it joins, or a declared end (`unknown-connection`) | D85 |
| `overrides` | stored | attributes set on this instance, deepest wins | D52 |
| `finishSet` | stored, optional | the finish set applied | D83 |
| (in Unreal) actor tags | stored on the actor, never a copy | the placement id and the **build stamp**: product, version, variant, configuration or finish set, and the revision of each catalogue entry resolved; a revision of one marks the instance stale | D36, D94 |
| setting | derived | from where it is placed | D67 |
| in use | derived | its product is in use because of it | D59 |

## 7. Finish set

| Attribute | Stored / derived | Meaning | Source |
|---|---|---|---|
| `id`, `name` | stored | the designer's name for it | D83 |
| `slots` | stored | slot role → finish record id; an alternating role names two in turn | D83 |
| `roomTypes`, `classes` | stored | what it suits | D83 |
| `rules` | stored | the designer's checks (a counter top differs in lightness from the laminate under it) | D83 |
| configuration, texture pack | derived | when applied: a configuration the end user chooses, packed by the world builder | D65, D83 |

## 8. Available and in use

Everything in the catalogue is **available**: a product or finish record that is accepted and complete. Whether it is
**in use** is **the project's to determine** (D86): from the references in its CAD model (the linked occurrences) and the
updates of the World builder and Quantities engines. It is never stored by hand, nor on the shared entry. It follows from the placements (for a product) or from the zones and slots that name
it (for a finish record): one or more makes it in use, none makes it **offered**. An offered record is kept complete
(record, part model, mesh, definitions, asset pack) so it can be swapped in at any time (D59); a **draft** from intake is
neither until accepted (D41). The **default set** is what is placed when the building is first furnished (D63).

## 9. Gaps found while consolidating

1. **CR-PRT-005 §S2** listed the product's types as they stood on 24 November. It is rewritten to follow this note
   (origin, versions with geometry source, contains, fixing set, settings and weather rating, slot roles, the derived
   status).
2. **`status` in CR-PRT-005's acceptance** reads as a stored field; by D59 and this note it is derived. Its test should
   compute it from placements.
3. **The finish record's schema** (`parti.catalogue.finish/1`) and the **finish set's** (`parti.design.finish-set/1`) are
   named here for the first time; they are specified with the finishes catalogue (CR-PRT-011, 0.2.0) and the Design
   context (CR-PRT-006, CR-PRT-007).
