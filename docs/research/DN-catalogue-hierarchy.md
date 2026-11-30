# DN — The catalogue hierarchy: the known tree, its aliases and the products defined

**Status:** reference, generated 2026-11-30 (owner, 30 November 2026). It records where the product classification stands after the discussions with the pilot, JohnnyHouse (Sandesh #1735 to #1783), and which products the pilot has defined under it. Regenerated with `.lavish/build_catalogue_tree.py`; the visual tree is the Lavish page `.lavish/catalogue-tree.html`.

**Sources:** Parti's class table, `docs/changes/CR-PRT-005.md` (version 1 of the classification, pending the owner's approval at the spec review); PRD-parti D32, D47, D50, D58, D59, D61, D63, D66, D67; the pilot's copy of the tree and its records, read only (JohnnyHouse develop `84cff1b 2026-11-30`: `catalogue/classification.json`, `export/catalogue/catalogue.ndjson`, `export/catalogue/usage.json`; how to read them: its DN-014).

## 1. The levels

| Level | What it is | Stored or derived | Example |
|---|---|---|---|
| Group | Fixtures, Appliances, Furniture, Decor and accessories | derived from the class and fitted or loose | Fixtures |
| Room type | the uses a product suits; a room has a list of uses (D50) | on the record, a list | kitchen |
| Branch | a kind of product; owned by a subdomain (D60, D62) | the first part of the class id | Carpentry |
| Class | decides the attributes and the IFC type; inherited down the tree (D52) | on the record | Storage cabinet |
| Sub type | a finer kind inside a class (second level, proposed per D50) | on the record | tall cupboard |
| Product | one design by one maker, one record; in use or offered (D59) | the record | Emora tall cupboard |
| Version | one geometry; one version is one part model, with its geometry source (D63, D64) | on the record | 2100 high |
| Product variant | what is sold: a version in one finish at one price (D49) | on the record | oak veneer |
| Placement | one instance in the building, which may nest (D58) | in the model | `WALLCAB_GF_kit_south` |

Group rule (derived, never stored): the appliance classes (`utilities.power.appliance`, `utilities.gas.gas-appliance`) → Appliances; branch Decor and accessories → Decor and accessories; fitted → Fixtures; otherwise → Furniture. Class ids are lowercase words joined by hyphens, the branch and the class joined by a dot (`sanitary-ware.wc`). A maker's series (aliases product line, range; D66) groups matching products across classes: the studio's own designs are the series *Emora, by Anthill Design Studio*.

## 2. Interior and exterior (D67)

The catalogue's top level is the **setting**, interior or exterior. A class gives a default, a product records the settings it suits (and, when exterior, its weather rating), and a placement's follows from where it is placed: a room, or an **exterior area**: facade (north, south, east, west elevations); roof; terrace and balcony; entrance and porch; compound (garden, driveway, parking, boundary wall and gate); utility yard. Exterior surfaces are faces of the building envelope, declared from outside, zoned and finished like room faces.

| Setting | Branches by default |
|---|---|
| interior | Finishes (both), Structure (both), Openings (both), Carpentry, Sanitary ware, Utilities (both), Furniture, Decor and accessories, Hardware (both) |
| exterior | Finishes (both), Structure (both), Openings (both), Utilities (both), Landscape, Hardware (both) |

## 3. Branches and aliases

| Branch | Setting | Aliases | Classes | Products defined | Note |
|---|---|---|---|---|---|
| Finishes | interior and exterior | — | 9 | 0 | the predefined type is set by the surface covered: floor FLOORING, wall and exterior wall CLADDING, ceiling CEILING, roof ROOFING (D67); Roof covering and Coping added (D67); finish records live in their own databases (tiles, veneers, laminates, paints), not yet in this catalogue |
| Structure | interior and exterior | — | 11 | 0 | — |
| Openings | interior and exterior | — | 7 | 9 | door and window fittings sit here (D59) |
| Carpentry | interior | Joinery, Cabinetry | 9 | 8 | renamed from Joinery (D61); cabinet fittings sit here (D59); Storage cabinet added (D66) |
| Sanitary ware | interior | Sanitaryware | 9 | 8 | Bathroom accessory added, shower screen a sub type of Shower (D63) |
| Utilities | interior and exterior | — | 32 | 23 | replaces Services and Lighting (D68); its second level is the utility, each owned by its subdomain: Power (with its lighting), Data, Water, Gas, Air; an appliance sits under the utility it is chosen for, its other connections being its layers (D62); ids utilities.<utility>.<class> |
| Furniture | interior | — | 6 | 11 | — |
| Landscape | exterior | — | 4 | 0 | — |
| Decor and accessories | interior | Props, Props and decoratives, Decor, Accessories | 5 | 6 | loose: placed in the renderer from asset packs, never linked into the CAD model (D47, D48) |
| Hardware | interior and exterior | Fittings | 2 | 2 | what belongs to no single subdomain: mounting fittings and fasteners; a fastener is never a product, only a line of a fixing set (D59) |

**10 branches, 94 classes, 67 products** defined by the pilot (27 in use, 40 offered). Room types the pilot uses: bedroom, bathroom, kitchen, dining room, living room, study, office, utility, balcony, terrace, stair, porch, garage; aliases dining room: dining, dining wash; living room: living, hall; bathroom: toilet, washroom.

## 4. The tree

Each class with its IFC entity and predefined type, its aliases, its sub types, and the products the pilot has recorded under it. A product line reads: name (`id`) · maker or series · origin · fitted or loose · in use (placements) or offered · versions (modelled) · geometry source.

### Finishes

The predefined type is set by the surface covered: floor FLOORING, wall and exterior wall CLADDING, ceiling CEILING, roof ROOFING (D67); Roof covering and Coping added (D67); finish records live in their own databases (tiles, veneers, laminates, paints), not yet in this catalogue.

- **Tile** `finishes.tile` → `IfcCovering · by surface`
- **Wood veneer** `finishes.wood-veneer` → `IfcCovering · by surface`
- **Laminate** `finishes.laminate` → `IfcCovering · by surface`
- **Paint** `finishes.paint` → `IfcCovering · by surface`
- **Metal** `finishes.metal` → `IfcCovering · by surface`
- **Exposed** `finishes.exposed` → `IfcCovering · by surface`
- **Glaze** `finishes.glaze` → `IfcCovering · by surface`
- **Roof covering** `finishes.roof-covering` → `IfcCovering · ROOFING`
- **Coping** `finishes.coping` → `IfcCovering · COPING`

### Structure

- **Wall** `structure.wall` → `IfcWall · STANDARD`
- **Partition** `structure.partition` → `IfcWall · PARTITIONING`
- **Slab** `structure.slab` → `IfcSlab · FLOOR`
- **Roof slab** `structure.roof-slab` → `IfcSlab · ROOF`
- **Roof** `structure.roof` → `IfcRoof · NOTDEFINED`
- **Column** `structure.column` → `IfcColumn · COLUMN`
- **Beam** `structure.beam` → `IfcBeam · BEAM`
- **Lintel** `structure.lintel` → `IfcBeam · LINTEL`
- **Stair** `structure.stair` → `IfcStair · NOTDEFINED`
- **Ramp** `structure.ramp` → `IfcRamp · NOTDEFINED`
- **Railing** `structure.railing` → `IfcRailing · BALUSTRADE`

### Openings

Door and window fittings sit here (D59).

- **Door** `openings.door` → `IfcDoor · DOOR` (sub types: french window, garage door, hinged door, main door, sliding door)
  - french window: French window (`anthill_french_window`) · Anthill Design Studio · own-design · fitted · in use (4) · 3 versions (3 modelled) · own-design
  - garage door: Garage door (`anthill_door_garage`) · Anthill Design Studio · own-design · fitted · offered · 1 version (1 modelled) · own-design
  - hinged door: Hinged door (`anthill_door_hinged`) · Anthill Design Studio · own-design · fitted · in use (7) · 3 versions (3 modelled) · own-design
  - main door: Main door (`anthill_door_main`) · Anthill Design Studio · own-design · fitted · in use (1) · 1 version (1 modelled) · own-design
  - sliding door: Sliding door (`anthill_door_sliding`) · Anthill Design Studio · own-design · fitted · in use (4) · 2 versions (2 modelled) · own-design
- **Gate** `openings.gate` → `IfcDoor · GATE` (sub types: collapsible gate)
  - collapsible gate: Collapsible garage gate (`anthill_gate_garage_collapsible`) · Anthill Design Studio · own-design · fitted · offered · 1 version (1 modelled) · own-design
- **Window** `openings.window` → `IfcWindow · WINDOW` (sub types: fixed and opening lights, louvre window)
  - fixed and opening lights: North window (`anthill_window_north`) · Anthill Design Studio · own-design · fitted · in use (2) · 1 version (1 modelled) · own-design
  - louvre window: Louvre window (`anthill_window_louvre`) · Anthill Design Studio · own-design · fitted · in use (5) · 2 versions (2 modelled) · own-design
- **Skylight** `openings.skylight` → `IfcWindow · SKYLIGHT` (sub types: vent)
  - vent: Skylight vent (`anthill_skylight_vent`) · Anthill Design Studio · own-design · fitted · in use (4) · 1 version (1 modelled) · own-design
- **Door and window fitting** `openings.door-window-fitting` → `IfcDiscreteAccessory · USERDEFINED`
- **Opening** `openings.opening` → `IfcOpeningElement · OPENING`
- **Recess** `openings.recess` → `IfcOpeningElement · RECESS`

### Carpentry (aliases: Joinery, Cabinetry)

Renamed from Joinery (D61); cabinet fittings sit here (D59); Storage cabinet added (D66).

- **Kitchen cabinet** `carpentry.kitchen-cabinet` → `IfcFurniture · USERDEFINED` (sub types: wall unit, base unit, island, counter run)
  - counter run: Emora kitchen counter, L-shaped (`anthill_kitchen_counter_l`) · Emora, by Anthill Design Studio · own-design · fitted · in use (1) · 1 version (1 modelled) · own-design
  - island: Emora kitchen island (`anthill_kitchen_island`) · Emora, by Anthill Design Studio · own-design · fitted · in use (1) · 1 version (1 modelled) · own-design
  - wall unit: Emora kitchen wall cabinet (`anthill_kitchen_wall_cabinet`) · Emora, by Anthill Design Studio · own-design · fitted · in use (3) · 3 versions (3 modelled) · own-design
- **Wardrobe** `carpentry.wardrobe` → `IfcFurniture · USERDEFINED` (sub types: hinged wardrobe)
  - hinged wardrobe: Emora wardrobe (`anthill_wardrobe_emora`) · Emora, by Anthill Design Studio · own-design · fitted · offered · 4 versions (0 modelled) · own-design
- **Vanity unit** `carpentry.vanity-unit` → `IfcFurniture · USERDEFINED`
- **Storage cabinet** `carpentry.storage-cabinet` → `IfcFurniture · USERDEFINED` (sub types: tall cupboard, base unit, dressing unit, desk unit)
  - base unit: Emora base unit (`anthill_storage_base_unit_emora`) · Emora, by Anthill Design Studio · own-design · fitted · offered · 5 versions (0 modelled) · own-design
  - desk unit: Emora desk unit (`anthill_storage_desk_unit_emora`) · Emora, by Anthill Design Studio · own-design · fitted · offered · 1 version (0 modelled) · own-design
  - dressing unit: Emora dressing unit (`anthill_storage_dressing_unit_emora`) · Emora, by Anthill Design Studio · own-design · fitted · offered · 1 version (0 modelled) · own-design
  - tall cupboard: Emora tall cupboard (`anthill_storage_tall_cupboard_emora`) · Emora, by Anthill Design Studio · own-design · fitted · offered · 2 versions (0 modelled) · own-design
- **Shelving** `carpentry.shelving` → `IfcFurniture · SHELF`
- **Worktop** `carpentry.worktop` → `IfcSystemFurnitureElement · WORKSURFACE`
- **Cabinet fitting** `carpentry.cabinet-fitting` → `IfcDiscreteAccessory · USERDEFINED`
- **Panelling** `carpentry.panelling` → `IfcCovering · CLADDING`
- **Skirting** `carpentry.skirting` → `IfcCovering · SKIRTINGBOARD`

### Sanitary ware (aliases: Sanitaryware)

Bathroom accessory added, shower screen a sub type of Shower (D63).

- **WC** `sanitary-ware.wc` → `IfcSanitaryTerminal · TOILETPAN` (sub types: wall-hung)
  - wall-hung: Wall-hung WC (`kohler_wc_k32427in`) · Kohler · maker-product · fitted · in use (4) · 1 version (1 modelled) · own-from-drawings
- **Wash basin** `sanitary-ware.wash-basin` → `IfcSanitaryTerminal · WASHHANDBASIN` (sub types: vessel basin)
  - vessel basin: 550 mm rectangular vessel basin, no overflow (`kohler_basin_k34251in`) · Kohler · maker-product · fitted · in use (4) · 2 versions (2 modelled) · maker-3d, own-from-drawings
  - vessel basin: Oval vessel basin, slot drain (`kohler_basin_k28783in`) · Kohler · maker-product · fitted · in use (1) · 3 versions (3 modelled) · maker-3d, maker-mesh-rebuilt, own-from-drawings
- **Shower** `sanitary-ware.shower` → `IfcSanitaryTerminal · SHOWER` (sub types: shower screen)
  - shower screen: Shower screen (`anthill_shower_screen`) · Anthill Design Studio · own-design · fitted · offered · 2 versions (2 modelled) · own-design
- **Bath** `sanitary-ware.bath` → `IfcSanitaryTerminal · BATH`
- **Sink** `sanitary-ware.sink` → `IfcSanitaryTerminal · SINK` (sub types: double bowl)
  - double bowl: 36 inch (915 mm) double-bowl kitchen sink (`kohler_sink_k38801in`) · Kohler · maker-product · fitted · in use (1) · 1 version (1 modelled) · maker-3d
- **Bidet** `sanitary-ware.bidet` → `IfcSanitaryTerminal · BIDET`
- **Tap** `sanitary-ware.tap` → `IfcValve · FAUCET` (sub types: sink tap)
  - sink tap: Counter-mounted sink tap (`anthill_tap_sink`) · Anthill Design Studio · own-design · fitted · offered · 1 version (0 modelled) · stand-in
- **Floor drain** `sanitary-ware.floor-drain` → `IfcWasteTerminal · FLOORTRAP`
- **Bathroom accessory** `sanitary-ware.bathroom-accessory` → `IfcDiscreteAccessory · USERDEFINED` (sub types: mirror cabinet, towel ring)
  - mirror cabinet: Mirror cabinet (`anthill_mirror_cabinet`) · Anthill Design Studio · own-design · fitted · offered · 1 version (0 modelled) · stand-in
  - towel ring: Towel ring (`anthill_towel_ring`) · Anthill Design Studio · own-design · fitted · offered · 1 version (0 modelled) · stand-in

### Utilities

Replaces Services and Lighting (D68); its second level is the utility, each owned by its subdomain: Power (with its lighting), Data, Water, Gas, Air; an appliance sits under the utility it is chosen for, its other connections being its layers (D62); ids utilities.<utility>.<class>.

- *Power* (aliases: Electrical):
  - **Switch** `utilities.power.switch` → `IfcSwitchingDevice · TOGGLESWITCH` (sub types: rocker switch module, cover plate, fan regulator module, two-way rocker; was `services.switch`)
    - cover plate: Arteor plate (`legrand_plate_arteor`) · Legrand, Arteor · maker-product · fitted · in use (5) · 4 versions (4 modelled) · own-from-drawings
    - cover plate: Roma ASA plate with frame (`panasonic_plate_roma_asa`) · Anchor by Panasonic, Roma ASA · maker-product · fitted · offered · 4 versions (4 modelled) · own-from-drawings
    - fan regulator module: Arteor fan controller (`legrand_fan_regulator_arteor`) · Legrand, Arteor · maker-product · fitted · in use (1) · 1 version (1 modelled) · own-from-drawings
    - fan regulator module: Roma ASA fan regulator (`panasonic_fan_regulator_roma_asa`) · Anchor by Panasonic, Roma ASA · maker-product · fitted · offered · 1 version (1 modelled) · own-from-drawings
    - rocker switch module: Arteor switch (`legrand_switch_arteor`) · Legrand, Arteor · maker-product · fitted · in use (10) · 1 version (1 modelled) · own-from-drawings
    - rocker switch module: Roma ASA switch (`panasonic_switch_roma_asa`) · Anchor by Panasonic, Roma ASA · maker-product · fitted · offered · 1 version (1 modelled) · own-from-drawings
    - two-way rocker: Roma ASA up/down rocker (`panasonic_switch_roma_asa_up_down`) · Anchor by Panasonic, Roma ASA · maker-product · fitted · offered · 1 version (1 modelled) · own-from-drawings
  - **Dimmer** `utilities.power.dimmer` → `IfcSwitchingDevice · DIMMERSWITCH` (was `services.dimmer`)
  - **Power outlet** `utilities.power.power-outlet` → `IfcOutlet · POWEROUTLET` (sub types: socket module, USB charging module, switched socket point; was `services.power-outlet`)
    - USB charging module: Arteor USB charger (`legrand_usb_charger_arteor`) · Legrand, Arteor · maker-product · fitted · in use (1) · 1 version (1 modelled) · own-from-drawings
    - USB charging module: Roma USB charger (`panasonic_usb_charger_roma`) · Anchor by Panasonic, Roma ASA · maker-product · fitted · offered · 1 version (1 modelled) · own-from-drawings
    - socket module: Arteor 6/16 A socket (`legrand_socket_arteor_16a`) · Legrand, Arteor · maker-product · fitted · in use (5) · 3 versions (1 modelled) · not read, own-from-drawings
    - socket module: Roma 16 A socket (`panasonic_socket_roma_16a`) · Anchor by Panasonic, Roma ASA · maker-product · fitted · offered · 1 version (1 modelled) · own-from-drawings
    - switched socket point: Roma ASA twin 16 A socket point (`panasonic_power_outlet_roma_asa_twin_16a`) · Anchor by Panasonic, Roma ASA · maker-product · fitted · offered · 1 version (1 modelled) · own-from-drawings
  - **Downlight** `utilities.power.downlight` → `IfcLightFixture · DIRECTIONSOURCE` (aliases Lighting; sub types: recessed downlight; was `lighting.downlight`)
    - recessed downlight: UltraGlow 3-in-1 LED downlight (`philips_downlight_ultraglow_3in1`) · Philips UltraGlow · maker-product · fitted · in use (4) · 2 versions (1 modelled) · not read, own-from-drawings
  - **Pendant** `utilities.power.pendant` → `IfcLightFixture · POINTSOURCE` (aliases Lighting; was `lighting.pendant`)
  - **Wall light** `utilities.power.wall-light` → `IfcLightFixture · POINTSOURCE` (aliases Lighting; was `lighting.wall-light`)
  - **Lamp** `utilities.power.lamp` → `IfcLightFixture · POINTSOURCE` (aliases Lighting; was `lighting.lamp`)
  - **Strip light** `utilities.power.strip-light` → `IfcLightFixture · USERDEFINED` (aliases Lighting; sub types: profile strip; was `lighting.strip-light`)
    - profile strip: SlimEdge LED profile strip light (`philips_strip_slimedge_profile`) · Philips SlimEdge · maker-product · fitted · offered · 1 version (1 modelled) · own-from-drawings
  - **Appliance** `utilities.power.appliance` → `IfcElectricAppliance · by product` (sub types: storage lift, chimney, hob, refrigerator; was `services.appliance`)
    - chimney: Kitchen chimney (`anthill_chimney`) · Anthill Design Studio · own-design · fitted · offered · 1 version (0 modelled) · stand-in
    - hob: Inset gas hob (`anthill_hob`) · Anthill Design Studio · own-design · fitted · offered · 1 version (0 modelled) · stand-in
    - refrigerator: Side-by-side refrigerator (`samsung_fridge_sbs`) · Samsung · maker-product · loose · in use (1) · 1 version (1 modelled) · own-from-drawings
    - storage lift: Corner storage lift (`anthill_storage_lift_corner`) · Anthill Design Studio · own-design · fitted · in use (1) · 1 version (1 modelled) · own-design
  - **Distribution board** `utilities.power.distribution-board` → `IfcElectricDistributionBoard · CONSUMERUNIT` (new (D68), not yet in the pilot's copy)
  - **Conduit** `utilities.power.conduit` → `IfcCableCarrierSegment · CONDUITSEGMENT` (aliases Ducting; was `services.conduit`)
    - Finogard rigid PVC conduit, 20 mm (`finolex_conduit_finogard_20`) · Finolex Finogard · maker-product · fitted · in use (3) · 1 version (1 modelled) · own-from-drawings
  - **Conduit fitting** `utilities.power.conduit-fitting` → `IfcCableCarrierFitting · BEND` (aliases Ducting; sub types: bend; was `services.conduit-fitting`)
    - bend: Finogard bend, 20 mm (`finolex_bend_finogard_20`) · Finolex Finogard · maker-product · fitted · in use (2) · 4 versions (2 modelled) · not read, own-from-drawings
  - **Junction box** `utilities.power.junction-box` → `IfcJunctionBox · POWER` (aliases Ducting; sub types: circular box, flush mounting box; was `services.junction-box`)
    - circular box: Finogard circular box, 20 mm (`finolex_circular_box_finogard_20`) · Finolex Finogard · maker-product · fitted · offered · 5 versions (2 modelled) · not read, own-from-drawings
    - flush mounting box: Arteor flush-mounting box (`legrand_flush_box_arteor`) · Legrand, Arteor · maker-product · fitted · in use (3) · 1 version (1 modelled) · own-from-drawings
- *Data* (aliases: Communications, Low voltage):
  - **Data outlet** `utilities.data.data-outlet` → `IfcOutlet · DATAOUTLET` (was `services.data-outlet`)
  - **Wi-Fi access point** `utilities.data.wi-fi-access-point` → `IfcCommunicationsAppliance · NETWORKAPPLIANCE` (new (D68), not yet in the pilot's copy)
  - **Router** `utilities.data.router` → `IfcCommunicationsAppliance · ROUTER` (new (D68), not yet in the pilot's copy)
  - **Mobile signal booster** `utilities.data.mobile-signal-booster` → `IfcCommunicationsAppliance · REPEATER` (new (D68), not yet in the pilot's copy)
  - **Smart home hub** `utilities.data.smart-home-hub` → `IfcCommunicationsAppliance · GATEWAY` (aliases Zigbee, Z-Wave; new (D68), not yet in the pilot's copy)
  - **Sensor** `utilities.data.sensor` → `IfcSensor · by sub type` (sub types: motion, smoke, gas, temperature; new (D68), not yet in the pilot's copy)
- *Water* (aliases: Plumbing):
  - **Water tank** `utilities.water.water-tank` → `IfcTank · STORAGE` (new (D68), not yet in the pilot's copy)
  - **Pump** `utilities.water.pump` → `IfcPump · SUBMERSIBLEPUMP` (new (D68), not yet in the pilot's copy)
  - **Water meter** `utilities.water.water-meter` → `IfcFlowMeter · WATERMETER` (new (D68), not yet in the pilot's copy)
  - **Gutter** `utilities.water.gutter` → `IfcPipeSegment · GUTTER` (aliases Rainwater goods; was `services.gutter`)
  - **Downpipe** `utilities.water.downpipe` → `IfcPipeSegment · RIGIDSEGMENT` (aliases Rainwater goods; was `services.downpipe`)
- *Gas*:
  - **Gas meter** `utilities.gas.gas-meter` → `IfcFlowMeter · GASMETER` (new (D68), not yet in the pilot's copy)
  - **Regulator** `utilities.gas.regulator` → `IfcValve · PRESSUREREDUCING` (new (D68), not yet in the pilot's copy)
  - **Gas valve** `utilities.gas.gas-valve` → `IfcValve · GASCOCK` (new (D68), not yet in the pilot's copy)
  - **Gas cylinder** `utilities.gas.gas-cylinder` → `IfcTank · VESSEL` (new (D68), not yet in the pilot's copy)
  - **Gas pipe** `utilities.gas.gas-pipe` → `IfcPipeSegment · RIGIDSEGMENT` (new (D68), not yet in the pilot's copy)
  - **Gas appliance** `utilities.gas.gas-appliance` → `IfcBurner · USERDEFINED` (new (D68), not yet in the pilot's copy)
- *Air* (aliases: Ventilation):
  - **Air terminal** `utilities.air.air-terminal` → `IfcAirTerminal · NOTDEFINED` (was `services.air-terminal`)
  - **Fan** `utilities.air.fan` → `IfcFan · NOTDEFINED` (sub types: ceiling fan, exhaust fan; was `services.fan`)
    - ceiling fan: Energion Groove Regulator BLDC ceiling fan (`crompton_fan_energion_groove_regulator`) · Crompton Energion · maker-product · fitted · in use (1) · 1 version (1 modelled) · own-from-drawings

### Furniture

- **Seat** `furniture.seat` → `IfcFurniture · CHAIR` (sub types: armchair, bar stool, dining chair)
  - armchair: Emora rocking armchair (`anthill_armchair_rocker_emora`) · Emora, by Anthill Design Studio · own-design · loose · offered · 1 version (1 modelled) · own-design
  - bar stool: Emora kitchen stool (`anthill_stool_kitchen_emora`) · Emora, by Anthill Design Studio · own-design · loose · offered · 1 version (1 modelled) · own-design
  - dining chair: Emora dining chair (`anthill_chair_dining_emora`) · Emora, by Anthill Design Studio · own-design · loose · offered · 1 version (1 modelled) · own-design
- **Sofa** `furniture.sofa` → `IfcFurniture · SOFA`
  - Emora sofa (`anthill_sofa_emora`) · Emora, by Anthill Design Studio · own-design · loose · offered · 3 versions (3 modelled) · own-design
- **Table** `furniture.table` → `IfcFurniture · TABLE` (sub types: coffee table, dining table)
  - coffee table: Emora driftwood coffee table (`anthill_coffee_table_driftwood_emora`) · Emora, by Anthill Design Studio · own-design · loose · offered · 1 version (1 modelled) · own-design
  - dining table: Emora dining table (`anthill_table_dining_emora`) · Emora, by Anthill Design Studio · own-design · loose · offered · 1 version (1 modelled) · own-design
- **Desk** `furniture.desk` → `IfcFurniture · DESK`
- **Bed** `furniture.bed` → `IfcFurniture · BED`
  - Brixton (`woodenstreet_bed_brixton`) · Wooden Street · maker-product · loose · offered · 8 versions (2 modelled) · not read, own-from-drawings
  - Emerson (`damro_bed_emerson`) · Damro · maker-product · loose · offered · 2 versions (2 modelled) · own-from-drawings
  - Emora (`anthill_bed_emora`) · Emora, by Anthill Design Studio · own-design · loose · offered · 4 versions (4 modelled) · own-design
  - Kuba (`urbanladder_bed_kuba`) · Urban Ladder · maker-product · loose · offered · 4 versions (4 modelled) · own-from-drawings
  - Zoey (`damro_bed_zoey`) · Damro · maker-product · loose · offered · 1 version (1 modelled) · own-from-drawings
- **Storage** `furniture.storage` → `IfcFurniture · USERDEFINED`

### Landscape

- **Planting** `landscape.planting` → `IfcGeographicElement · VEGETATION`
- **Terrain** `landscape.terrain` → `IfcGeographicElement · TERRAIN`
- **Paving** `landscape.paving` → `IfcSlab · PAVING`
- **Fence** `landscape.fence` → `IfcRailing · FENCE`

### Decor and accessories (aliases: Props, Props and decoratives, Decor, Accessories)

Loose: placed in the renderer from asset packs, never linked into the CAD model (D47, D48).

- **Tableware** `decor-and-accessories.tableware` → `IfcFurniture · USERDEFINED` (sub types: plate)
  - plate: Plates (`anthill_plates`) · Anthill Design Studio · own-design · loose · offered · 2 versions (2 modelled) · own-design
- **Kitchenware** `decor-and-accessories.kitchenware` → `IfcFurniture · USERDEFINED` (sub types: casserole)
  - casserole: Casserole (`anthill_casserole`) · Anthill Design Studio · own-design · loose · offered · 1 version (1 modelled) · own-design
- **Bottles and jars** `decor-and-accessories.bottles-and-jars` → `IfcFurniture · USERDEFINED` (sub types: bottle, jar)
  - bottle: Beer bottle (`anthill_bottle_beer`) · Anthill Design Studio · own-design · loose · offered · 2 versions (2 modelled) · own-design
  - jar: Jam jar (`anthill_jar_jam`) · Anthill Design Studio · own-design · loose · offered · 2 versions (2 modelled) · own-design
- **Books** `decor-and-accessories.books` → `IfcFurniture · USERDEFINED`
  - Books (`anthill_books`) · Anthill Design Studio · own-design · loose · offered · 4 versions (4 modelled) · own-design
- **Ornaments** `decor-and-accessories.ornaments` → `IfcFurniture · USERDEFINED` (sub types: desk accessory)
  - desk accessory: Pen holder (`anthill_pen_holder`) · Anthill Design Studio · own-design · loose · offered · 1 version (1 modelled) · own-design

### Hardware (aliases: Fittings)

What belongs to no single subdomain: mounting fittings and fasteners; a fastener is never a product, only a line of a fixing set (D59).

- **Mounting fitting** `hardware.mounting-fitting` → `IfcDiscreteAccessory · BRACKET` (sub types: fan mounting bracket, purpose-made fitting)
  - fan mounting bracket: Ceiling fan mounting bracket with ball joint (`fabloft_fan_mounting_bracket`) · FABLOFT · maker-product · fitted · in use (1) · 1 version (1 modelled) · own-from-drawings
  - purpose-made fitting: Fan fitting for a beam's side (`anthill_fan_fitting_beam_side`) · Anthill Design Studio · own-design · fitted · offered · 1 version (0 modelled) · stand-in
- **Fasteners** `hardware.fasteners` → `IfcMechanicalFastener · BOLT`

## 5. Read with care

- The tree is version 1 of Parti's classification, **pending the owner's approval of CR-PRT-005**; a new class is the owner's change (D32). Sub types are second-level classes the pilot has needed, proposed, not yet decided (D50).
- The products are the **pilot's**, in its stop-gap record format (`johnnyhouse.product/6`), which Parti reads rather than maps (DN-014): Parti's final catalogue format is its own design.
- Status is derived from placements in the pilot's model definitions: products recorded without a part model read as offered although they are in use (DN-014, its weak places).
- Finish records (tiles, veneers, laminates, paints) are not in the pilot's catalogue yet, so Finishes shows its classes only.

