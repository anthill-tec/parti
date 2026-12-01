# CR-PRT-005 — Catalogue context: the product model and the classification

**Status:** PENDING (spec drafted 2026-11-23; rewritten 2026-11-24 for the roadmap and DM-10; gap analysis not yet run)
**Type:** feature
**Re-targeted:** 2026-11-24, to the roadmap the owner approved (PRD-parti D33), as on the Crucible board: rewritten for the narrowed scope, the product model (DM-10) and the classification (the first level of every branch and the Finishes branch, each mapped to IFC; PRD-domain §4.4), with the test products moved here from CR-PRT-003; the queries and *goes with* moved to CR-PRT-011 (0.2.0).
**Priority:** High
**Depends on:** CR-PRT-002, CR-PRT-003
**Labels:** domain, catalogue, schema
**Phase:** 0.1.0 · wave 1
**Design reference:** `docs/research/PRD-domain.md` §4.2a, §4.4 (DM-10), §2.6 (DM-12); `docs/research/PRD-parti.md` D31, D32, D33, D40, D46, D47, D50, D51, D52, D53, D58, D59, D60, D61, D63, D64, D66, D67, D68, D69, D70, D71, D79, D80, D82, D84, D85; FR-CAT-1

## Context

Release 0.1.0 builds the building from CAD (PRD-parti D33). The model's objects are **products of their class** (D31,
D32): to tag them, the **classification** must exist, and to hold what they are made of, the **product model** must.
The asset browser (D40) later browses the same tree, layer by layer; the finishes catalogue, its queries and *goes with*
come with it in 0.2.0 (CR-PRT-011, CR-PRT-014).

This CR gives the classification as **data in the schema** and the product model as **types and pure functions** in the
domain (R1: no input or output, no imports beyond `@parti/schema`).

## Scope

### §S1 The classification (data)

`packages/schema/v1/classification.json` (`$id` `parti.catalogue.classification/1`, CR-PRT-002's pattern), validated by
`classification.schema.json`, read by `@parti/schema` and by `parti.schema` from the same file (CR-PRT-002's route).
One versioned tree (`version: 1`) of **classes**, each with: `id` (dotted, the is-a path, D70), `layers` (the layers that select it, D70, D71), `name` (Parti's
words), `parent`, `ifc` (`entity`, `predefinedType`, and `objectType` when the type is `USERDEFINED`), optional
`references` (Uniclass 2015 or OmniClass codes), and `attributes` per layer (§S2, D51), inherited down the tree.

**Proposed classes of version 1** (for the owner's approval at the spec review: a new class is his change, D32). Every
IFC name below is from the IFC 4.3 schema's published enumerations (buildingSMART, `IFC4.x-development`); the gap
analysis re-checks them.

**The classification follows the four relations of D62** (owner, 30 November 2026; D70): *is a* alone decides it, by what a
thing physically is; the utilities and the trades' subdomains are layers a class carries (*has layer*), never branches; the
building is the root of *placed in*, not of the classification; composites follow *contains*.

| Branch | Classes (second-level groups in bold) → IFC entity · predefined type |
|---|---|
| **Structure** (building elements, D69: modelled, never bought; no maker or price) | Wall → `IfcWall` · `STANDARD`; Partition → `IfcWall` · `PARTITIONING`; Slab → `IfcSlab` · `FLOOR`; Roof slab → `IfcSlab` · `ROOF`; Roof → `IfcRoof` · `NOTDEFINED`; Column → `IfcColumn` · `COLUMN`; Beam → `IfcBeam` · `BEAM`; Lintel → `IfcBeam` · `LINTEL`; Stair → `IfcStair` · `NOTDEFINED`; Ramp → `IfcRamp` · `NOTDEFINED` |
| **Openings** (the opening and recess are building elements, holes; what fills them is a product) | Opening → `IfcOpeningElement` · `OPENING`; Recess → `IfcOpeningElement` · `RECESS`; Door → `IfcDoor` · `DOOR`; Gate → `IfcDoor` · `GATE`; Window → `IfcWindow` · `WINDOW`; Skylight → `IfcWindow` · `SKYLIGHT` |
| **Finishes** (the finish catalogue, D69: the records a finish attribute takes its value from) | Tile, Wood veneer, Laminate, Paint, Metal, Exposed, Glaze → `IfcCovering`, the predefined type **by the surface covered**: floor `FLOORING`, wall and exterior wall `CLADDING`, ceiling `CEILING`, roof `ROOFING` (D67); Stone (D82; sub types granite, marble, limestone, slate) → `IfcCovering` by surface; Roof covering → `IfcCovering` · `ROOFING`; Coping → `IfcCovering` · `COPING` (D67); Panelling → `IfcCovering` · `CLADDING`; Skirting → `IfcCovering` · `SKIRTINGBOARD` |
| **Fixtures** (chosen for the room in their own right, D59, D63) | **Sanitary ware** (alias *Sanitaryware*): WC → `IfcSanitaryTerminal` · `TOILETPAN`; Wash basin → `IfcSanitaryTerminal` · `WASHHANDBASIN`; Shower → `IfcSanitaryTerminal` · `SHOWER` (a shower screen is a sub type, D63); Bath → `IfcSanitaryTerminal` · `BATH`; Sink → `IfcSanitaryTerminal` · `SINK`; Bidet → `IfcSanitaryTerminal` · `BIDET`; Tap → `IfcValve` · `FAUCET`; Floor drain → `IfcWasteTerminal` · `FLOORTRAP`; Bathroom accessory (small fitted items with no carcass, D79) → `IfcDiscreteAccessory` · `USERDEFINED` (D63). **Mirrors** (D80): Wall mirror → `IfcFurniture` · `USERDEFINED` (object type Wall mirror). **Railings** (D84): Handrail → `IfcRailing` · `HANDRAIL` (sub types post-and-rail, wall-mounted); Guard rail → `IfcRailing` · `GUARDRAIL` (sub types bar railing, glass balustrade). **Screens** (D97): Grille → `IfcBuildingElementProxy` · `USERDEFINED` (sub types window grille, planter grille). **Lighting** (alias *Light fitting*): Downlight → `IfcLightFixture` · `DIRECTIONSOURCE`; Pendant, Wall light, Lamp → `IfcLightFixture` · `POINTSOURCE`; Strip light → `IfcLightFixture` · `USERDEFINED`. **Switches and outlets**: Switch → `IfcSwitchingDevice` · `TOGGLESWITCH`; Dimmer → `IfcSwitchingDevice` · `DIMMERSWITCH`; Power outlet → `IfcOutlet` · `POWEROUTLET`; Data outlet → `IfcOutlet` · `DATAOUTLET`. **Appliances**: Electric appliance → `IfcElectricAppliance` · `NOTDEFINED` (its predefined type from the product: `FRIDGE_FREEZER`, `WASHINGMACHINE`, `FREESTANDINGWATERHEATER`, …); Gas appliance → `IfcBurner` · `USERDEFINED`. **Equipment**: Distribution board → `IfcElectricDistributionBoard` · `CONSUMERUNIT`; Water tank → `IfcTank` · `STORAGE`; Pump → `IfcPump` · `SUBMERSIBLEPUMP`; Water meter → `IfcFlowMeter` · `WATERMETER`; Gas meter → `IfcFlowMeter` · `GASMETER`; Gas cylinder → `IfcTank` · `VESSEL`; Wi-Fi access point → `IfcCommunicationsAppliance` · `NETWORKAPPLIANCE`; Router → `IfcCommunicationsAppliance` · `ROUTER`; Mobile signal booster → `IfcCommunicationsAppliance` · `REPEATER`; Smart home hub → `IfcCommunicationsAppliance` · `GATEWAY`; Sensor → `IfcSensor` · `NOTDEFINED` (by sub type: `MOVEMENTSENSOR`, `SMOKESENSOR`, `GASSENSOR`, `TEMPERATURESENSOR`); Fan → `IfcFan` · `NOTDEFINED` (sub types ceiling fan, exhaust fan); Air terminal → `IfcAirTerminal` · `NOTDEFINED` |
| **Fittings** (there only because something else needs it, D59, D63; alias *Hardware*) | Cabinet fitting → `IfcDiscreteAccessory` · `USERDEFINED`; Door and window fitting → `IfcDiscreteAccessory` · `USERDEFINED` (`LOCK` for locks); Mounting fitting → `IfcDiscreteAccessory` · `BRACKET` (`ANCHORPLATE`, `SHOE` by sub type); Fasteners → `IfcMechanicalFastener` · `BOLT` (`SCREW`, `ANCHORBOLT`, … by sub type; only as lines of a fixing set); Conduit fitting → `IfcCableCarrierFitting` · `BEND` (`TEE`, `JUNCTION` by sub type); Junction box → `IfcJunctionBox` · `POWER`; Regulator → `IfcValve` · `PRESSUREREDUCING`; Conduit → `IfcCableCarrierSegment` · `CONDUITSEGMENT`; **Pipework** (D85): Pipe → `IfcPipeSegment` · `RIGIDSEGMENT` (sub types water supply, drain, gas, D71); Pipe fitting → `IfcPipeFitting` · `BEND` (`JUNCTION`, `CONNECTOR`, `TRANSITION` by sub type, D71); Valve → `IfcValve` · `NOTDEFINED` (`STOPCOCK`, `ISOLATING`, `GASCOCK` by sub type, D71); Drainage → `IfcPipeSegment` or `IfcPipeFitting` by the piece (sub types waste set, waste pipe, coupling; D85). Gutter → `IfcPipeSegment` · `GUTTER`; Downpipe → `IfcPipeSegment` · `RIGIDSEGMENT` (conduit, pipe, gutter and downpipe are runs, alias *Runs*; gutter and downpipe alias *Rainwater goods*; conduit, its fittings and junction boxes alias *Ducting*, D58) |
| **Furniture** (fitted or loose, an attribute, D48) | **Cabinetry** (D79: built to the room and fixed in place; aliases *Carpentry*, *Joinery*): Wardrobe, Kitchen cabinet, Vanity unit, Storage cabinet → `IfcFurniture` · `USERDEFINED` (their names as object type; Vanity unit's sub types basin unit and mirror cabinet, D79; Storage cabinet's tall cupboard, base unit, dressing unit, desk unit, D66, and media cabinet, D79); Shelving → `IfcFurniture` · `SHELF` (sub type wall shelving, D79); Worktop → `IfcSystemFurnitureElement` · `WORKSURFACE`. Chest of drawers → `IfcFurniture` · `USERDEFINED`; Seat → `IfcFurniture` · `CHAIR`; Sofa → `IfcFurniture` · `SOFA`; Table → `IfcFurniture` · `TABLE`; Desk → `IfcFurniture` · `DESK`; Bed → `IfcFurniture` · `BED` |
| **Decor and accessories** (loose, from asset packs, D47, D48; aliases *Props*, *Decor*, *Accessories*) | Tableware, Kitchenware, Bottles and jars, Books, Ornaments → `IfcFurniture` · `USERDEFINED` (their names as object type) |
| **Landscape** | Planting → `IfcGeographicElement` · `VEGETATION`; Terrain → `IfcGeographicElement` · `TERRAIN`; Paving → `IfcSlab` · `PAVING`; Fence → `IfcRailing` · `FENCE` |

**Layers: each a trade's view of the catalogue** (D70, D71), never branches. A layer has a **selection** across the
*is a* tree (the classes, and sub types, relevant to its trade) and the **attributes** that trade expects on every
class it selects (its schema, `parti.layer.<trade>/1`). A product has a block for each layer that selects it, and may
join a layer of its own accord (a washing machine joins Plumbing); so each product sits in one class while the
layers overlap: a water heater is an electric appliance seen by both Electrical and Plumbing. The layers of version 1:
**Electrical** (the electrician; the Power utility): Lighting, Switches and outlets but the data outlet, Electric appliance, Distribution board, Pump, Fan, Conduit, Conduit fitting, Junction box. **Plumbing** (the plumber; the Water utility): Sanitary ware, Water tank, Pump, Water meter, Pipe, Pipe fitting and Valve in their water sub types, Gutter, Downpipe. **Gas** (the gas fitter): Gas appliance, Gas meter, Gas cylinder, Regulator, and Pipe, Pipe fitting and Valve in their gas sub types. **Data** (the network installer): Data outlet, Wi-Fi access point, Router, Mobile signal booster, Smart home hub, Sensor. **Ventilation** (the Air utility): Fan, Air terminal. **Carpentry** (the carpenter): Furniture › Cabinetry (D79), Cabinet fitting, Panelling, Skirting, Wood veneer, Laminate, Fasteners. **Steel fabrication** (the steel fabricator, alias *Metalwork*; D97, D98): Grille, and Railings and Gate by the product. **Aluminium fabrication** (the aluminium fabricator, D98): Door, Window and Partition, by their material. The finishing trades' layers select their finishes (tiling: Tile; painting: Paint), and **Material** and **Render** are the World builder's and the renderer's. The asset browser shows each layer as a filter of the tree
(`layer("plumbing").classes`).

**The building is the root of *placed in*** (D69, D70): building › storey › room or exterior area › building element ›
placement (D58). Building elements (Structure, and the opening and recess) carry attributes but no maker or price; a
**finish** is an attribute of a surface zone and of a product's material slot, whose value is a finish record, and a facet
that filters the whole tree.

Each class gives a default **setting** (D67): *exterior* for Landscape; *interior* for Furniture and Decor and accessories;
*both* for Structure, Openings, Finishes, Fixtures and Fittings. A product records the settings it suits (`settings`, a
list; the class default when absent).

Each class may carry **aliases** the asset browser and the agent search by (D50, D70): those in the table above, and the
retired branch names *Carpentry* and *Joinery* on Furniture's group Cabinetry (D79), *Hardware* on Fittings, *Services*, *MEP* and
*Utilities* answered by the utility facet. Class ids are lowercase words joined by hyphens, the is-a path joined by dots:
`structure.wall`, `fixtures.sanitary-ware.wc`, `fixtures.equipment.gas-cylinder`, `fittings.cabinet-fitting`,
`furniture.cabinetry.wardrobe`, `furniture.bed`, `decor-and-accessories.tableware`. The branches and the second-level groups carry no IFC mapping of
their own. An object the project's rules cannot place is **unclassified** (PRD-domain §2.6, M-2), never put in a class by
guess.

### §S2 The product model (types)

`packages/domain/src/catalogue/`, per PRD-domain §4.4 and **`docs/research/DN-catalogue-data-model.md`** (the consolidated
model, owner, 1 December 2026), which lists every attribute, whether it is stored or derived, and its decision:

- **`Class`** (§S1): `id`, `parent`, `name`, `aliases`, `kind` (`element` | `finish` | `product`, D69), `ifc`,
  `references`, `subTypes`, `setting` (D67), `layers` (D71), `countingUnit` (D58), `animatable` (D46),
  `finishByMaterial` (D85), and `attributes` per layer, inherited down the tree.
- **`Product`**, its **base layer** (D51): identity (`id`, `name`, `class`, `subType`, `origin` with `sourceProject`,
  `maker`, `series`, `makersCode`, `links`, `source` and `licence`, `state` draft or accepted; D41, D59, D66), where it
  suits (`roomTypes`, `settings`, `weatherRating` when exterior, `fitted`, `assetClass`, `anchor`; D48 to D50, D67), and
  what it is made of (`form`, `buildUp`, `versions[]` each one part model with its `geometrySource`, `variants[]`,
  `finishOptions[]`, `contains[]` of products only, `quantities`, `fixingSet[]`, `animatable` and its `motion` slot; D46,
  D49, D58, D59, D63, D64, D80).
- **The Material layer** (`layers.material`, `parti.layer.material/1`; D51): each material slot with its `slotRole` (D83),
  per body or per face or front, its material and its `finish` (`{ id, catalogue, alternatives }`, a finish record, D69),
  or the material's standard finish (D85); the look's colour and roughness derived from the finish record; physical
  properties optional and empty in 0.1.0.
- **The Render layer** (`layers.render`, `parti.layer.render/1`; D51): meshes, motion definitions and motion groups,
  physics and collision, realisation hints, all optional and empty in 0.1.0.
- **Trade layers** (`layers.<trade>`, `parti.layer.<trade>/1`; D71): one block per layer that selects the product or that
  it joins; 0.1.0 defines the map and validates a block against its layer's schema when one is registered.
- **Derived, never stored by hand:** a product's **status** (in use with at least one placement, offered with none; D59),
  its placements and their count, and its resolved attributes (D52).
- **`Material`** and **`Texture`** as before; **finishes** keep their kinds' fields (PRD-domain §4.1), their `kind` agreeing
  with the class (`finishes.<kind>`), and a finish record states its `swatchScale` (D83). A finish is a scan plus its stain
  (DM-8); a veneer or laminate without a scan is valid and `provisional`.

### §S3 Functions (pure)

- `classes()`, `classById(id)`, `ancestors(id)`, `isA(id, ancestorId)`.
- `ifcOf(id, context?)`: the class's entity, predefined type and object type; for a finish, `context.surface` gives the
  predefined type (§S1).
- `resolve(node, layers)` (D52, D53): the requested layers' attributes resolved through the attribute graph (the first
  slice of the catalogue engine: a calling engine names the layers it is interested in, and only those are resolved and
  returned), from the classes
  through the product, its version and its product variant (and, from 0.2.0, the placement), the deepest definition
  winning attribute by attribute, each value with the node it came from; two parents at one depth setting the same
  attribute without the node settling it give `attribute-conflict` naming both.
- `attributesFor(id, layer)`: the layer's attributes with their defaults (`base`, `material`, `render`, or a subdomain), inherited down the tree, the nearest class's
  definition winning.
- `effective(material, overrides)`: a property of an element takes the material's value **by default, unless updated**
  on that element (DM-10); removing an override restores the default.
- `statusOf(product, placements)` → `in-use` | `offered` (D59): derived, never read from the record.
- `validateProduct(value)` → `{ ok: true, product } | { ok: false, faults }` with the fault codes `missing-field`,
  `invalid-value`, `unknown-class`, `class-mismatch`.

### §S4 Test products (moved here from CR-PRT-003; owner, 24 November 2026)

`makeProducts(n, seed)` in `packages/schema/src/test-support/products.ts` (CR-PRT-001's location), with the product
record it builds, so the two never drift. Deterministic by seed. Every open or continuous field gets an enumerated set
or buckets (licence, maker, size, lightness, main colour, colour strength, role in a set, class), so "every
value appears" is testable; the classes drawn cover every first-level class of every branch.

## Acceptance criteria

- [ ] `classification.json` validates against `classification.schema.json`; ids are unique; every `parent` exists; the tree has no cycle.
- [ ] `classById("furniture.cabinetry").aliases` includes `Carpentry` and `Joinery`, and `classById("fixtures.sanitary-ware").aliases` includes `Sanitaryware`; a search by an alias finds its class.
- [ ] (D58) `resolve` gives a conduit product its class's counting unit overridden to length (3 m lengths), while a junction box keeps `each` from its class; `fittings.conduit` maps to `IfcCableCarrierSegment` · `CONDUITSEGMENT`.
- [ ] The eight branches exist (Structure, Openings, Finishes, Fixtures with its groups, Fittings, Furniture, Decor and accessories, Landscape; D70), and each has the first-level classes the owner approved at the spec review.
- [ ] Every class below a branch root names an IFC entity and a predefined type found in the test's list of IFC 4.3 names (names only, taken from the published enumerations); every `USERDEFINED` type carries an `objectType`.
- [ ] `ifcOf("finishes.tile", { surface: "floor" })` gives `IfcCovering` · `FLOORING`; on a wall `CLADDING`; on a ceiling `CEILING`.
- [ ] `isA("fixtures.sanitary-ware.wc", "fixtures")` is true; `isA("fixtures.sanitary-ware.wc", "furniture")` is false; `ancestors` returns the chain to the root.
- [ ] An attribute with a default on a branch applies to its classes; a class redefining it wins for itself and its descendants only.
- [ ] Version 1's class ids are pinned in a test: adding, removing or renaming a class fails it until the version and the pinned set change together (a new class is the owner's change, D32).
- [ ] A Python test loads the same file through `parti.schema` and gets the same class ids and IFC mappings as the TypeScript test (a shared expected list).
- [ ] `effective(teak, { sheen: "gloss" })` gives teak's colour and a gloss sheen; with the override removed, teak's sheen.
- [ ] A product of an animatable class (`openings.door`, an appliance, furniture) is `animatable` by default and one of `finishes.tile` is not; a product may override its class's default; a `motion` reference on a product that is not animatable is invalid (`not-animatable`).
- [ ] A paint's look (colour, sheen) is in its `layers.material` block and validates against `parti.layer.material/1`; its quantities are in its base layer; `attributesFor("finishes.paint", "material")` gives the material attributes with their defaults; an empty `layers.render` is valid.
- [ ] A material slot named in a product's build-up, finish options or versions but absent from its `layers.material` makes the product invalid (`unknown-slot`), naming the slot and where it was named.
- [ ] (D52) A synthetic piece of furniture declaring solid wood (density 700 kg/m³) with one version and two product variants, each with its own finish and texture: `resolve` gives both variants the same geometry and density (from the product and the version) and each its own finish, every value naming its source node; a variant overriding the density wins for itself only; two finish options setting the same slot on one variant without the variant settling it give `attribute-conflict`.
- [ ] (D52) A list of texture samples keyed by id: a variant adding one sample and overriding another by id resolves to the product's samples plus the added one with the override, each naming its node; a whole (unkeyed) list set on the variant replaces the product's; a variant naming a finish option for one of two slots gets the default option on the other.
- [ ] (D53) `resolve(variant, ["base", "material"])` returns the base and Material layers only, with no `render` or `electrical` keys; `resolve(variant, ["electrical"])` on a product without that layer returns an empty block, not an error.
- [ ] A product with a `layers.electrical` block validates it against a registered test schema for the electrical layer (a voltage and a power draw); a block for an unregistered layer is invalid (`unknown-layer`); a product without layers is valid.
- [ ] (D59) A product records `origin` (`maker-product` or `own-design`, with `sourceProject` when designed elsewhere) apart from `maker`, and its status, derived by `statusOf` from placements (`in-use` with one or more, `offered` with none); a purpose-made fixture's `fixingSet` (lines of class, size and count, such as four `fittings.fasteners` anchor bolts M10 × 100) validates and its lines are in the base layer's quantities.
- [ ] (D63) A version records its `geometrySource` (`maker-3d`, `maker-mesh-rebuilt`, `own-from-drawings`, `stand-in`, and `own-design`, D64, allowed only when the origin is own-design, whose versions are `own-design` or `stand-in`: else `geometry-source-origin-mismatch`); a stand-in version is shown and never priced (a price on it is invalid, `stand-in-priced`); a part model named by two products is invalid (`model-in-two-products`).
- [ ] (D69) `kindOf("structure.wall")` is `element`, `kindOf("finishes.tile")` is `finish`, `kindOf("furniture.cabinetry.wardrobe")` is `product`, and `kindOf("openings.opening")` is `element` while `kindOf("openings.door")` is `product`; an element class or record carrying a maker or a price is invalid (`element-priced`); no class id begins `carpentry.`, `utilities.` or `hardware.` (D70).
- [ ] (D70, D71) `isA("fixtures.lighting.downlight", "fixtures.lighting")` and `isA("fixtures.lighting.downlight", "fixtures")` are true; `layer("electrical").classes` includes `fixtures.switches-and-outlets.power-outlet` and not the data outlet; `layer("gas").classes` includes the gas cylinder, the gas appliance and the regulator, and `fittings.pipework.pipe` only in its gas sub type; a water heater (`fixtures.appliances.electric-appliance`) appears in both `layer("electrical")` and `layer("plumbing")` and its record validates only with both blocks' expected attributes; a washing machine joining Plumbing is returned by the plumbing layer's query; a search for `Carpentry` finds the group Cabinetry and one for `Hardware` finds Fittings; `fittings.gas-pipe` and `fittings.gas-valve` do not exist.
- [ ] (D79) `furniture.cabinetry` holds Wardrobe, Kitchen cabinet, Vanity unit, Storage cabinet, Shelving and Worktop, and `furniture.chest-of-drawers` sits directly under Furniture; Vanity unit's sub types are basin unit and mirror cabinet, and Bathroom accessory's no longer include the mirror cabinet; a floor-standing product of Cabinetry whose part model has no ladder chassis body is reported (`no-ladder-chassis`), and a wall-hung one is not; floor-standing is found geometrically, the cabinet's underside resting on the top of any slab within a tolerance, so a synthetic house with cabinets on three floor levels, one of them a half level, has all three checked.
- [ ] (D80) `fixtures.mirrors.wall-mirror` exists; a product's `contains` names only products (a line naming a body or a class is invalid, `contains-not-product`), and a bill of materials walks it to the contained products' counts.
- [ ] (D84) `fixtures.railings.handrail` and `fixtures.railings.guard-rail` exist as products and `structure.railing` does not.
- [ ] (D97) `fixtures.screens.grille` exists as a product in the Steel fabrication layer's selection, an aluminium window product is in the Aluminium fabrication layer's (by its material) and a timber one is not, and no class sits under a group named Hardware; a door or window product carries `operation` (one of IFC's panel or door operations), and a sub type named after an operation is refused (`operation-not-subtype`).
- [ ] (D85) `fittings.pipework` holds Pipe, Pipe fitting, Valve and Drainage; `fittings.pipe` does not exist; a placement's `connectedTo` names placements (or a declared end) and a dangling id is invalid (`unknown-connection`); a product of a class whose finish follows its material resolves the material's standard finish with no finish option set.
- [ ] (D67) A product's `settings` default to its class's; a product whose settings include `exterior` without a weather rating (`layers.base.weatherRating`: IP rating, UV, frost, slip as apply) is reported (`exterior-unrated`); the classes Roof covering, Coping, Gutter and Downpipe exist with their IFC types; `classesBySetting("exterior")` lists Landscape's classes and not Carpentry's.
- [ ] A product naming an unknown class is invalid (`unknown-class`); a paint whose class is `finishes.tile` is invalid (`class-mismatch`).
- [ ] A paint without `sheen` is invalid (`missing-field`); a metal with `metallic` 1.5 is invalid (`invalid-value`); a paint `effect` of one colour is invalid (`invalid-value`).
- [ ] Two veneers sharing a scan with different stains are two products whose main colours are their stains' colours, naming the same `scan.id`; a laminate with a colour and no scan is valid and `provisional`, and with a scan is not.
- [ ] `makeProducts(200, 1)` is equal on two calls; every product it makes is valid; every enumerated value and every first-level class appears in it.
- [ ] Caller-existence: `isA` and `ifcOf` are called from `packages/domain/src/building` (CR-PRT-026), and the classification is read through `parti.schema` by the library's model inventory (CR-PRT-025); reviewed at their VERIFY.

## Estimated size

8 points.

## Non-goals

The finishes catalogue, its build, queries, palette and *goes with* (CR-PRT-011, 0.2.0); the asset browser (CR-PRT-014,
0.2.0); levels below the first and the physical and interaction attributes (with their layers and the world builder); the
motion definitions themselves (CR-PRT-050, 0.4.0, D46); versions, product variants, prices, finish options, asset classes and
composition (D49, with the catalogue, CR-PRT-011, 0.2.0);
classifying a model's objects (CR-PRT-026); the IFC translator (CR-PRT-058, through Nai).
