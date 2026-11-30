# CR-PRT-005 — Catalogue context: the product model and the classification

**Status:** PENDING (spec drafted 2026-11-23; rewritten 2026-11-24 for the roadmap and DM-10; gap analysis not yet run)
**Type:** feature
**Re-targeted:** 2026-11-24, to the roadmap the owner approved (PRD-parti D33), as on the Crucible board: rewritten for the narrowed scope, the product model (DM-10) and the classification (the first level of every branch and the Finishes branch, each mapped to IFC; PRD-domain §4.4), with the test products moved here from CR-PRT-003; the queries and *goes with* moved to CR-PRT-011 (0.2.0).
**Priority:** High
**Depends on:** CR-PRT-002, CR-PRT-003
**Labels:** domain, catalogue, schema
**Phase:** 0.1.0 · wave 1
**Design reference:** `docs/research/PRD-domain.md` §4.2a, §4.4 (DM-10), §2.6 (DM-12); `docs/research/PRD-parti.md` D31, D32, D33, D40, D46, D47, D50, D51, D52, D53, D58, D59, D60, D61, D63, D64, D66, D67, D68; FR-CAT-1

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
One versioned tree (`version: 1`) of **product classes**, each with: `id` (dotted, `<branch>.<class>`), `name` (Parti's
words), `parent`, `ifc` (`entity`, `predefinedType`, and `objectType` when the type is `USERDEFINED`), optional
`references` (Uniclass 2015 or OmniClass codes), and `attributes` per layer (§S2, D51), inherited down the tree.

**Proposed classes of version 1** (for the owner's approval at the spec review: a new class is his change, D32). Every
IFC name below is from the IFC 4.3 schema's published enumerations (buildingSMART, `IFC4.x-development`); the gap
analysis re-checks them.

| Branch | First-level classes → IFC entity · predefined type |
|---|---|
| **Structure** | Wall → `IfcWall` · `STANDARD`; Partition → `IfcWall` · `PARTITIONING`; Slab → `IfcSlab` · `FLOOR`; Roof slab → `IfcSlab` · `ROOF`; Roof → `IfcRoof` · `NOTDEFINED`; Column → `IfcColumn` · `COLUMN`; Beam → `IfcBeam` · `BEAM`; Lintel → `IfcBeam` · `LINTEL`; Stair → `IfcStair` · `NOTDEFINED`; Ramp → `IfcRamp` · `NOTDEFINED`; Railing → `IfcRailing` · `BALUSTRADE` |
| **Openings** | Door → `IfcDoor` · `DOOR`; Gate → `IfcDoor` · `GATE`; Window → `IfcWindow` · `WINDOW`; Skylight → `IfcWindow` · `SKYLIGHT`; Opening → `IfcOpeningElement` · `OPENING`; Recess → `IfcOpeningElement` · `RECESS`; Door and window fitting → `IfcDiscreteAccessory` · `USERDEFINED` (`LOCK` for locks; D59) |
| **Carpentry** (renamed from Joinery, owner, 30 November 2026; D61; aliases *Joinery*, *Cabinetry*) | Kitchen cabinet, Wardrobe, Vanity unit, Storage cabinet (D66; sub types tall cupboard, base unit, dressing unit, desk unit) → `IfcFurniture` · `USERDEFINED` (their names as object type); Shelving → `IfcFurniture` · `SHELF`; Worktop → `IfcSystemFurnitureElement` · `WORKSURFACE`; Panelling → `IfcCovering` · `CLADDING`; Skirting → `IfcCovering` · `SKIRTINGBOARD`; Cabinet fitting → `IfcDiscreteAccessory` · `USERDEFINED` (D59) |
| **Sanitary ware** | WC → `IfcSanitaryTerminal` · `TOILETPAN`; Wash basin → `WASHHANDBASIN`; Shower → `SHOWER`; Bath → `BATH`; Sink → `SINK`; Bidet → `BIDET`; Tap → `IfcValve` · `FAUCET`; Floor drain → `IfcWasteTerminal` · `FLOORTRAP`; Bathroom accessory (towel ring and rail, paper holder, soap dish, robe hook, mirror cabinet) → `IfcDiscreteAccessory` · `USERDEFINED` (D63); a shower screen is a sub type of Shower |
| **Furniture** | Seat → `IfcFurniture` · `CHAIR`; Sofa → `SOFA`; Table → `TABLE`; Desk → `DESK`; Bed → `BED`; Storage → `USERDEFINED` |
| **Utilities** (D68, replacing Services and Lighting; aliases *Services*, *MEP*, *Lighting*; ids `utilities.<utility>.<class>`) | **Power** (alias *Electrical*): Switch → `IfcSwitchingDevice` · `TOGGLESWITCH`; Dimmer → `IfcSwitchingDevice` · `DIMMERSWITCH`; Power outlet → `IfcOutlet` · `POWEROUTLET`; Downlight → `IfcLightFixture` · `DIRECTIONSOURCE`; Pendant, Wall light, Lamp → `IfcLightFixture` · `POINTSOURCE`; Strip light → `IfcLightFixture` · `USERDEFINED`; Appliance → `IfcElectricAppliance` · `NOTDEFINED` (its predefined type from the product: `FRIDGE_FREEZER`, `WASHINGMACHINE`, `FREESTANDINGWATERHEATER`, …); Distribution board → `IfcElectricDistributionBoard` · `CONSUMERUNIT`; Conduit → `IfcCableCarrierSegment` · `CONDUITSEGMENT`; Conduit fitting → `IfcCableCarrierFitting` · `BEND` (`TEE`, `JUNCTION` by sub type); Junction box → `IfcJunctionBox` · `POWER` (D58). **Data** (aliases *Communications*, *Low voltage*): Data outlet → `IfcOutlet` · `DATAOUTLET`; Wi-Fi access point → `IfcCommunicationsAppliance` · `NETWORKAPPLIANCE`; Router → `IfcCommunicationsAppliance` · `ROUTER`; Mobile signal booster → `IfcCommunicationsAppliance` · `REPEATER`; Smart home hub → `IfcCommunicationsAppliance` · `GATEWAY`; Sensor → `IfcSensor` · `NOTDEFINED` (by sub type: `MOVEMENTSENSOR`, `SMOKESENSOR`, `GASSENSOR`, `TEMPERATURESENSOR`). **Water** (alias *Plumbing*): Water tank → `IfcTank` · `STORAGE`; Pump → `IfcPump` · `SUBMERSIBLEPUMP`; Water meter → `IfcFlowMeter` · `WATERMETER`; Gutter → `IfcPipeSegment` · `GUTTER`; Downpipe → `IfcPipeSegment` · `RIGIDSEGMENT` (both aliased *Rainwater goods*; D67). **Gas**: Gas meter → `IfcFlowMeter` · `GASMETER`; Regulator → `IfcValve` · `PRESSUREREDUCING`; Gas valve → `IfcValve` · `GASCOCK`; Gas cylinder → `IfcTank` · `VESSEL`; Gas pipe → `IfcPipeSegment` · `RIGIDSEGMENT`; Gas appliance → `IfcBurner` · `USERDEFINED`. **Air** (alias *Ventilation*): Air terminal → `IfcAirTerminal` · `NOTDEFINED`; Fan → `IfcFan` · `NOTDEFINED` (sub types ceiling fan, exhaust fan) |
| **Decor and accessories** (owner, 28 and 30 November 2026; D47; aliases *Props*, *Decor*, *Accessories*) | Tableware, Kitchenware, Bottles and jars, Books, Ornaments → `IfcFurniture` · `USERDEFINED` (their names as object type) |
| **Hardware** (owner, 30 November 2026; D59; alias *Fittings*) | Mounting fitting → `IfcDiscreteAccessory` · `BRACKET` (`ANCHORPLATE`, `SHOE` by sub type); Fasteners → `IfcMechanicalFastener` · `BOLT` (`SCREW`, `ANCHORBOLT`, … by sub type) |
| **Landscape** | Planting → `IfcGeographicElement` · `VEGETATION`; Terrain → `IfcGeographicElement` · `TERRAIN`; Paving → `IfcSlab` · `PAVING`; Fence → `IfcRailing` · `FENCE` |
| **Finishes** | Tile, Wood veneer, Laminate, Paint, Metal, Exposed, Glaze → `IfcCovering`, the predefined type **by the surface covered**: floor `FLOORING`, wall and exterior wall `CLADDING`, ceiling `CEILING`, roof `ROOFING` (D67); Roof covering → `IfcCovering` · `ROOFING`; Coping → `IfcCovering` · `COPING` (D67) |

Each class gives a default **setting** (D67): *exterior* for Landscape; *interior* for Carpentry, Sanitary ware, Furniture, Decor and accessories; *both* for Finishes, Structure, Openings, Utilities and Hardware. A product records the settings it suits (`settings`, a list; the class default when absent).

Each class may carry **aliases** the asset browser and the agent search by (D50: *Sanitaryware* for Sanitary ware,
*Joinery* and *Cabinetry* for Carpentry; *Services*, *MEP* and *Lighting* for Utilities, *Electrical* for Power, *Plumbing* for Water, *Ventilation* for Air, D68; *Ducting* for conduit, conduit fittings and junction boxes, D58; *Fittings* for Hardware, *Props* for Decor and accessories, D59, D47). Class ids are lowercase words joined by hyphens, the branch and the class joined by a dot, and under Utilities the branch, the utility and the class (D68): `sanitary-ware.wc`, `utilities.power.conduit-fitting`, `utilities.gas.gas-cylinder`, `carpentry.cabinet-fitting`, `hardware.mounting-fitting`, `decor-and-accessories.tableware`. The branch roots carry no IFC mapping of their own. An object the project's rules cannot place is **unclassified**
(PRD-domain §2.6, M-2), never put in a class by guess.

### §S2 The product model (types)

`packages/domain/src/catalogue/`, per PRD-domain §4.4 and §4.2a:

- **`Product`**: identity (`id`, `class`, `name`, maker or source and `licence`, `series`, `set`, maker's code, suitable
  use and surfaces), **`animatable`** (a core attribute, defaulted by the class: true for appliances, cabinetry and
  furniture, doors and gates; D46) with its **`motion`** slot in the Render layer (a motion definition's reference, empty in 0.1.0), **`form`** (shape and dimensions; for tiles `sizeIncludesJoint`, `piecesPerBox`), **`buildUp`**
  (materials, coatings and finishes from the core outwards, each naming its `Material`), and `quantities` (counting
  unit, pieces per box, coverage): together the **base layer** (D51).
- The **Material layer** (`layers.material`, `parti.layer.material/1`; D51): the look (colour, sheen, finish class,
  `scan` and `stain`, `effect`, `metallic`, `roughness`, images and asset references, never data) in 0.1.0; material
  slots and the physical properties (density, friction, mass) optional and empty in 0.1.0.
- The **Render layer** (`layers.render`, `parti.layer.render/1`; D51): meshes, motion definitions, physics and
  collision, realisation hints, all optional and empty in 0.1.0 (they come with the renderers and the world builder).
- **`layers`**: a map from a layer (a subdomain: `electrical`, `plumbing`, …) to its **layer block**, the instance of
  that subdomain's own schema (`parti.layer.<subdomain>/1`; D50): an appliance with the electrical layer carries its
  operating voltage and power draw. 0.1.0 defines the map and validates a block against its layer's schema when one is
  registered; the layers' schemas come with their releases.
- **`Material`** (teak, MDF, brick, concrete, granite, ceramic, glass, steel, …) with its own appearance properties;
  **`Texture`** (maps and the real size they cover; a source scan is one kind).
- **Finishes** keep their kinds' fields (PRD-domain §4.1), now grouped: `kind` (`tile` | `wood-veneer` | `laminate` |
  `paint` | `metal` | `exposed` | `glaze`) agrees with the class (`finishes.<kind>`). A finish is a scan plus its stain
  (DM-8): its main colour is the colour after the stain; a veneer or laminate without a scan is valid and `provisional`.

### §S3 Functions (pure)

- `classes()`, `classById(id)`, `ancestors(id)`, `isA(id, ancestorId)`.
- `ifcOf(id, context?)`: the class's entity, predefined type and object type; for a finish, `context.surface` gives the
  predefined type (§S1).
- `resolve(node, layers)` (D52, D53): the requested layers' attributes resolved through the attribute graph (the first
  slice of the catalogue engine: a calling engine names the layers it is interested in, and only those are resolved and
  returned), from the product classes
  through the product, its version and its product variant (and, from 0.2.0, the placement), the deepest definition
  winning attribute by attribute, each value with the node it came from; two parents at one depth setting the same
  attribute without the node settling it give `attribute-conflict` naming both.
- `attributesFor(id, layer)`: the layer's attributes with their defaults (`base`, `material`, `render`, or a subdomain), inherited down the tree, the nearest class's
  definition winning.
- `effective(material, overrides)`: a property of an element takes the material's value **by default, unless updated**
  on that element (DM-10); removing an override restores the default.
- `validateProduct(value)` → `{ ok: true, product } | { ok: false, faults }` with the fault codes `missing-field`,
  `invalid-value`, `unknown-class`, `class-mismatch`.

### §S4 Test products (moved here from CR-PRT-003; owner, 24 November 2026)

`makeProducts(n, seed)` in `packages/schema/src/test-support/products.ts` (CR-PRT-001's location), with the product
record it builds, so the two never drift. Deterministic by seed. Every open or continuous field gets an enumerated set
or buckets (licence, maker, size, lightness, main colour, colour strength, role in a set, product class), so "every
value appears" is testable; the classes drawn cover every first-level class of every branch.

## Acceptance criteria

- [ ] `classification.json` validates against `classification.schema.json`; ids are unique; every `parent` exists; the tree has no cycle.
- [ ] `classById("carpentry").aliases` includes `Joinery` and `Cabinetry` and `classById("sanitary-ware").aliases` includes `Sanitaryware`; a search by an alias finds its class.
- [ ] (D58) `resolve` gives a conduit product its class's counting unit overridden to length (3 m lengths), while a junction box keeps `each` from its class; `utilities.power.conduit` maps to `IfcCableCarrierSegment` · `CONDUITSEGMENT`.
- [ ] The ten branches exist (Structure, Openings, Carpentry, Sanitary ware, Utilities, Furniture, Hardware, Landscape, Decor and accessories, Finishes), Utilities with its five utilities (Power, Data, Water, Gas, Air; D68) as its second level, and each has the first-level classes the owner approved at the spec review.
- [ ] Every class below a branch root names an IFC entity and a predefined type found in the test's list of IFC 4.3 names (names only, taken from the published enumerations); every `USERDEFINED` type carries an `objectType`.
- [ ] `ifcOf("finishes.tile", { surface: "floor" })` gives `IfcCovering` · `FLOORING`; on a wall `CLADDING`; on a ceiling `CEILING`.
- [ ] `isA("sanitary-ware.wc", "sanitary-ware")` is true; `isA("sanitary-ware.wc", "furniture")` is false; `ancestors` returns the chain to the root.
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
- [ ] (D59) A product records `origin` (`maker-product` or `own-design`, with `sourceProject` when designed elsewhere) apart from `maker`, and a `status` of `in-use` or `offered`; a purpose-made fixture's `fixingSet` (lines of class, size and count, such as four `hardware.fasteners` anchor bolts M10 × 100) validates and its lines are in the base layer's quantities.
- [ ] (D63) A version records its `geometrySource` (`maker-3d`, `maker-mesh-rebuilt`, `own-from-drawings`, `stand-in`, and `own-design`, D64, allowed only when the origin is own-design, whose versions are `own-design` or `stand-in`: else `geometry-source-origin-mismatch`); a stand-in version is shown and never priced (a price on it is invalid, `stand-in-priced`); a part model named by two products is invalid (`model-in-two-products`).
- [ ] (D68) `isA("utilities.power.downlight", "utilities.power")` and `isA("utilities.power.downlight", "utilities")` are true; a search for `Lighting` or `Services` finds Utilities' classes; an appliance product in Power that also connects to water carries a plumbing layer and is counted by the water engine's query (`layers: ["plumbing"]`).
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
