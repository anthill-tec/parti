# DN — The catalogue hierarchy: the known tree, its aliases and the products defined

**Status:** reference, generated 2026-12-02 (owner, 30 November 2026). It records where the classification stands after the discussions with the pilot, JohnnyHouse (Sandesh #1735 to #1785), and the owner's review of the tree (PRD-parti D67 to D71), with the products the pilot has defined under it. Regenerated with `.lavish/build_catalogue_tree.py`; the visual tree is the Lavish page `.lavish/catalogue-tree.html`.

**Sources:** Parti's class table, `docs/changes/CR-PRT-005.md` (version 1 of the classification, pending the owner's approval at the spec review); PRD-parti D32, D47, D50, D58, D59, D61 to D71, D79; the pilot's copy of the tree and its records, read only (JohnnyHouse develop `5cdca15 2026-12-02`; how to read them: its DN-014), its class ids mapped onto Parti's.

## 1. Four relations, four structures (D62, D70)

| Relation | Structure it gives | Here |
|---|---|---|
| **is a** | the classification: what a thing physically is | the branches and classes of §3 |
| **has layer** | each layer a trade's view of the catalogue: a selection of classes and the attributes the trade expects (D71); layers overlap, so a water heater is seen by Electrical and Plumbing | each class's layers in §3 |
| **placed in** | the property as root (D80): property › building › storey › room or exterior area › building element › placement | the pilot's placements (in use) |
| **contains** | composites: a kitchen of cabinets, a worktop and their fittings; a point of a plate and modules | bills of materials walk it |

A **finish** is an attribute of a surface zone and of a product's material slot, its value a finish record from the finish catalogue (Finishes), and a facet that filters the whole tree (D69). The **setting** (interior, exterior) is a facet too (D67); exterior things are located by exterior areas: facade (north, south, east, west elevations); roof; terrace and balcony; entrance and porch; compound (garden, driveway, parking, boundary wall and gate); utility yard.

## 2. The branches

| Branch | Setting | Aliases | Classes | Products defined | Note |
|---|---|---|---|---|---|
| Structure | interior and exterior | — | 10 | 0 | building elements: what the building is made of and modelled in CAD, never bought; attributes, no maker or price (D69) |
| Openings | interior and exterior | — | 6 | 11 | the opening and recess are building elements (holes); the door, gate, window and skylight that fill them are products |
| Finishes | interior and exterior | — | 12 | 0 | the finish catalogue: the records a finish attribute takes its value from (a surface zone's, a product's material slot's); finish is also a facet that filters the whole tree (D69) |
| Fixtures | interior and exterior | — | 37 | 33 | chosen for the room in their own right (D59, D63); each carries its utilities as layers |
| Fittings | interior and exterior | Hardware | 14 | 8 | there only because something else needs it: joins, mounts or operates a fixture or a run; and the runs (D59, D63) |
| Furniture | interior | — | 12 | 23 | fitted or loose, an attribute (D48); the group Cabinetry is what the cabinet maker builds to the room, carrying the Carpentry layer (D79) |
| Decor and accessories | interior | Props, Decor, Accessories | 5 | 6 | loose: placed in the renderer from asset packs, never linked into the CAD model (D47, D48) |
| Landscape | exterior | — | 4 | 0 | — |

**8 branches, 100 classes, 81 products** defined by the pilot (46 in use, 35 offered). Layers by default: Electrical (Power); Plumbing (Water); Gas; Data (Communications, Low voltage); Ventilation (Air); Carpentry (Joinery, Cabinetry); Tiling; Painting; Metalwork (Metal work, Metal fabrication).

## 3. The tree

Each class with its IFC entity and predefined type, its kind (building element, finish record or product), its default layers, aliases and sub types, and the pilot's products under it: name (`id`) · maker or series · origin · fitted or loose · in use (placements) or offered · versions (modelled) · geometry source.

### Structure

Building elements: what the building is made of and modelled in CAD, never bought; attributes, no maker or price (D69).

- **Wall** `structure.wall` → `IfcWall · STANDARD` (building element)
- **Partition** `structure.partition` → `IfcWall · PARTITIONING` (building element)
- **Slab** `structure.slab` → `IfcSlab · FLOOR` (building element)
- **Roof slab** `structure.roof-slab` → `IfcSlab · ROOF` (building element)
- **Roof** `structure.roof` → `IfcRoof · NOTDEFINED` (building element)
- **Column** `structure.column` → `IfcColumn · COLUMN` (building element)
- **Beam** `structure.beam` → `IfcBeam · BEAM` (building element)
- **Lintel** `structure.lintel` → `IfcBeam · LINTEL` (building element)
- **Stair** `structure.stair` → `IfcStair · NOTDEFINED` (building element)
- **Ramp** `structure.ramp` → `IfcRamp · NOTDEFINED` (building element)

### Openings

The opening and recess are building elements (holes); the door, gate, window and skylight that fill them are products.

- **Opening** `openings.opening` → `IfcOpeningElement · OPENING` (building element)
- **Recess** `openings.recess` → `IfcOpeningElement · RECESS` (building element)
- **Door** `openings.door` → `IfcDoor · DOOR` (product; the pilot's sub types, in Parti the attribute *operation* (D97): french window, garage door, hinged door, main door, sliding door)
  - french window: French window (`anthill_french_window`) · Anthill Design Studio · own-design · fitted · in use (4) · 3 versions (3 modelled) · own-design
  - garage door: Garage door (`anthill_door_garage`) · Anthill Design Studio · own-design · fitted · offered · 1 version (1 modelled) · own-design
  - hinged door: Hinged door (`anthill_door_hinged`) · Anthill Design Studio · own-design · fitted · in use (7) · 3 versions (3 modelled) · own-design
  - main door: Main door (`anthill_door_main`) · Anthill Design Studio · own-design · fitted · in use (1) · 1 version (1 modelled) · own-design
  - sliding door: Sliding door (`anthill_door_sliding`) · Anthill Design Studio · own-design · fitted · in use (4) · 2 versions (2 modelled) · own-design
- **Gate** `openings.gate` → `IfcDoor · GATE` (product; sub types: collapsible gate)
  - collapsible gate: Collapsible garage gate (`anthill_gate_garage_collapsible`) · Anthill Design Studio · own-design · fitted · offered · 1 version (1 modelled) · own-design
- **Window** `openings.window` → `IfcWindow · WINDOW` (product; the pilot's sub types, in Parti the attribute *operation* (D97): fixed window, fixed and opening lights, louvre window, sliding window)
  - fixed and opening lights: North window (`anthill_window_north`) · Anthill Design Studio · own-design · fitted · in use (2) · 1 version (1 modelled) · own-design
  - fixed window: Fixed window, aluminium frame (`anthill_window_fixed`) · Anthill Design Studio · own-design · fitted · in use (1) · 1 version (1 modelled) · own-design
  - louvre window: Louvre window (`anthill_window_louvre`) · Anthill Design Studio · own-design · fitted · in use (5) · 2 versions (2 modelled) · own-design
  - sliding window: Sliding window, aluminium, two tracks (`anthill_window_sliding`) · Anthill Design Studio · own-design · fitted · in use (2) · 2 versions (2 modelled) · own-design
- **Skylight** `openings.skylight` → `IfcWindow · SKYLIGHT` (product; sub types: vent)
  - vent: Skylight vent (`anthill_skylight_vent`) · Anthill Design Studio · own-design · fitted · in use (4) · 1 version (1 modelled) · own-design

### Finishes

The finish catalogue: the records a finish attribute takes its value from (a surface zone's, a product's material slot's); finish is also a facet that filters the whole tree (D69).

- **Tile** `finishes.tile` → `IfcCovering · by surface` (finish record; layers Tiling)
- **Stone** `finishes.stone` → `IfcCovering · by surface` (finish record; layers Tiling)
- **Wood veneer** `finishes.wood-veneer` → `IfcCovering · by surface` (finish record; layers Carpentry)
- **Laminate** `finishes.laminate` → `IfcCovering · by surface` (finish record; layers Carpentry)
- **Paint** `finishes.paint` → `IfcCovering · by surface` (finish record; layers Painting)
- **Metal** `finishes.metal` → `IfcCovering · by surface` (finish record)
- **Exposed** `finishes.exposed` → `IfcCovering · by surface` (finish record)
- **Glaze** `finishes.glaze` → `IfcCovering · by surface` (finish record)
- **Roof covering** `finishes.roof-covering` → `IfcCovering · ROOFING` (finish record)
- **Coping** `finishes.coping` → `IfcCovering · COPING` (finish record)
- **Panelling** `finishes.panelling` → `IfcCovering · CLADDING` (finish record; layers Carpentry)
- **Skirting** `finishes.skirting` → `IfcCovering · SKIRTINGBOARD` (finish record; layers Carpentry)

### Fixtures

Chosen for the room in their own right (D59, D63); each carries its utilities as layers.

- *Sanitary ware* (aliases: Sanitaryware):
  - **WC** `fixtures.sanitary-ware.wc` → `IfcSanitaryTerminal · TOILETPAN` (product; layers Plumbing; sub types: wall-hung)
    - wall-hung: Wall-hung WC (`kohler_wc_k32427in`) · Kohler · maker-product · fitted · in use (4) · 1 version (1 modelled) · own-from-drawings
  - **Wash basin** `fixtures.sanitary-ware.wash-basin` → `IfcSanitaryTerminal · WASHHANDBASIN` (product; layers Plumbing; sub types: vessel basin)
    - vessel basin: 550 mm rectangular vessel basin, no overflow (`kohler_basin_k34251in`) · Kohler · maker-product · fitted · in use (4) · 2 versions (2 modelled) · maker-3d, own-from-drawings
    - vessel basin: Oval vessel basin, slot drain (`kohler_basin_k28783in`) · Kohler · maker-product · fitted · in use (1) · 3 versions (3 modelled) · maker-3d, maker-mesh-rebuilt, own-from-drawings
  - **Shower** `fixtures.sanitary-ware.shower` → `IfcSanitaryTerminal · SHOWER` (product; layers Plumbing; sub types: shower screen)
    - shower screen: Shower screen (`anthill_shower_screen`) · Anthill Design Studio · own-design · fitted · in use (3) · 1 version (1 modelled) · own-design
  - **Bath** `fixtures.sanitary-ware.bath` → `IfcSanitaryTerminal · BATH` (product; layers Plumbing)
  - **Sink** `fixtures.sanitary-ware.sink` → `IfcSanitaryTerminal · SINK` (product; layers Plumbing; sub types: double bowl)
    - double bowl: 36 inch (915 mm) double-bowl kitchen sink (`kohler_sink_k38801in`) · Kohler · maker-product · fitted · in use (1) · 1 version (1 modelled) · maker-3d
  - **Bidet** `fixtures.sanitary-ware.bidet` → `IfcSanitaryTerminal · BIDET` (product; layers Plumbing)
  - **Tap** `fixtures.sanitary-ware.tap` → `IfcValve · FAUCET` (product; layers Plumbing; sub types: sink tap)
    - sink tap: Counter-mounted sink tap (`anthill_tap_sink`) · Anthill Design Studio · own-design · fitted · offered · 1 version (0 modelled) · stand-in
  - **Floor drain** `fixtures.sanitary-ware.floor-drain` → `IfcWasteTerminal · FLOORTRAP` (product; layers Plumbing)
  - **Bathroom accessory** `fixtures.sanitary-ware.bathroom-accessory` → `IfcDiscreteAccessory · USERDEFINED` (product; sub types: towel ring)
    - towel ring: Towel ring (`anthill_towel_ring`) · Anthill Design Studio · own-design · fitted · offered · 1 version (0 modelled) · stand-in
- *Lighting* (aliases: Light fitting):
  - **Downlight** `fixtures.lighting.downlight` → `IfcLightFixture · DIRECTIONSOURCE` (product; layers Electrical; sub types: recessed downlight)
    - recessed downlight: UltraGlow 3-in-1 LED downlight (`philips_downlight_ultraglow_3in1`) · Philips UltraGlow · maker-product · fitted · in use (4) · 2 versions (1 modelled) · not read, own-from-drawings
  - **Pendant** `fixtures.lighting.pendant` → `IfcLightFixture · POINTSOURCE` (product; layers Electrical)
  - **Wall light** `fixtures.lighting.wall-light` → `IfcLightFixture · POINTSOURCE` (product; layers Electrical)
  - **Lamp** `fixtures.lighting.lamp` → `IfcLightFixture · POINTSOURCE` (product; layers Electrical)
  - **Strip light** `fixtures.lighting.strip-light` → `IfcLightFixture · USERDEFINED` (product; layers Electrical; sub types: profile strip)
    - profile strip: SlimEdge LED profile strip light (`philips_strip_slimedge_profile`) · Philips SlimEdge · maker-product · fitted · offered · 1 version (1 modelled) · own-from-drawings
- *Switches and outlets*:
  - **Switch** `fixtures.switches-and-outlets.switch` → `IfcSwitchingDevice · TOGGLESWITCH` (product; layers Electrical; sub types: rocker switch module, cover plate, fan regulator module, two-way rocker)
    - cover plate: Arteor plate (`legrand_plate_arteor`) · Legrand, Arteor · maker-product · fitted · in use (5) · 4 versions (4 modelled) · own-from-drawings
    - cover plate: Roma ASA plate with frame (`panasonic_plate_roma_asa`) · Anchor by Panasonic, Roma ASA · maker-product · fitted · offered · 4 versions (4 modelled) · own-from-drawings
    - fan regulator module: Arteor fan controller (`legrand_fan_regulator_arteor`) · Legrand, Arteor · maker-product · fitted · in use (1) · 1 version (1 modelled) · own-from-drawings
    - fan regulator module: Roma ASA fan regulator (`panasonic_fan_regulator_roma_asa`) · Anchor by Panasonic, Roma ASA · maker-product · fitted · offered · 1 version (1 modelled) · own-from-drawings
    - rocker switch module: Arteor switch (`legrand_switch_arteor`) · Legrand, Arteor · maker-product · fitted · in use (10) · 1 version (1 modelled) · own-from-drawings
    - rocker switch module: Roma ASA switch (`panasonic_switch_roma_asa`) · Anchor by Panasonic, Roma ASA · maker-product · fitted · offered · 1 version (1 modelled) · own-from-drawings
    - two-way rocker: Roma ASA up/down rocker (`panasonic_switch_roma_asa_up_down`) · Anchor by Panasonic, Roma ASA · maker-product · fitted · offered · 1 version (1 modelled) · own-from-drawings
  - **Dimmer** `fixtures.switches-and-outlets.dimmer` → `IfcSwitchingDevice · DIMMERSWITCH` (product; layers Electrical)
  - **Power outlet** `fixtures.switches-and-outlets.power-outlet` → `IfcOutlet · POWEROUTLET` (product; layers Electrical; sub types: socket module, USB charging module, switched socket point)
    - USB charging module: Arteor USB charger (`legrand_usb_charger_arteor`) · Legrand, Arteor · maker-product · fitted · in use (1) · 1 version (1 modelled) · own-from-drawings
    - USB charging module: Roma USB charger (`panasonic_usb_charger_roma`) · Anchor by Panasonic, Roma ASA · maker-product · fitted · offered · 1 version (1 modelled) · own-from-drawings
    - socket module: Arteor 6/16 A socket (`legrand_socket_arteor_16a`) · Legrand, Arteor · maker-product · fitted · in use (5) · 3 versions (1 modelled) · not read, own-from-drawings
    - socket module: Roma 16 A socket (`panasonic_socket_roma_16a`) · Anchor by Panasonic, Roma ASA · maker-product · fitted · offered · 1 version (1 modelled) · own-from-drawings
    - switched socket point: Roma ASA twin 16 A socket point (`panasonic_power_outlet_roma_asa_twin_16a`) · Anchor by Panasonic, Roma ASA · maker-product · fitted · offered · 1 version (1 modelled) · own-from-drawings
  - **Data outlet** `fixtures.switches-and-outlets.data-outlet` → `IfcOutlet · DATAOUTLET` (product; layers Data)
- *Appliances*:
  - **Electric appliance** `fixtures.appliances.electric-appliance` → `IfcElectricAppliance · by product` (product; layers Electrical; sub types: storage lift, refrigerator, chimney)
    - chimney: Kitchen chimney (`anthill_chimney`) · Anthill Design Studio · own-design · fitted · offered · 1 version (0 modelled) · stand-in
    - refrigerator: Side-by-side refrigerator (`samsung_fridge_sbs`) · Samsung · maker-product · loose · in use (1) · 1 version (1 modelled) · own-from-drawings
    - storage lift: Corner storage lift (`anthill_storage_lift_corner`) · Anthill Design Studio · own-design · fitted · in use (1) · 1 version (1 modelled) · own-design
  - **Gas appliance** `fixtures.appliances.gas-appliance` → `IfcBurner · USERDEFINED` (product; layers Gas; sub types: hob)
    - hob: Inset gas hob (`anthill_hob`) · Anthill Design Studio · own-design · fitted · offered · 1 version (0 modelled) · stand-in
- *Equipment*:
  - **Distribution board** `fixtures.equipment.distribution-board` → `IfcElectricDistributionBoard · CONSUMERUNIT` (product; layers Electrical)
  - **Water tank** `fixtures.equipment.water-tank` → `IfcTank · STORAGE` (product; layers Plumbing)
  - **Pump** `fixtures.equipment.pump` → `IfcPump · SUBMERSIBLEPUMP` (product; layers Plumbing, Electrical)
  - **Water meter** `fixtures.equipment.water-meter` → `IfcFlowMeter · WATERMETER` (product; layers Plumbing)
  - **Gas meter** `fixtures.equipment.gas-meter` → `IfcFlowMeter · GASMETER` (product; layers Gas)
  - **Gas cylinder** `fixtures.equipment.gas-cylinder` → `IfcTank · VESSEL` (product; layers Gas; sub types: LPG cylinder)
    - LPG cylinder: LPG cylinder (`anthill_gas_cylinder`) · Anthill Design Studio · own-design · fitted · offered · 1 version (0 modelled) · stand-in
  - **Wi-Fi access point** `fixtures.equipment.wi-fi-access-point` → `IfcCommunicationsAppliance · NETWORKAPPLIANCE` (product; layers Data)
  - **Router** `fixtures.equipment.router` → `IfcCommunicationsAppliance · ROUTER` (product; layers Data)
  - **Mobile signal booster** `fixtures.equipment.mobile-signal-booster` → `IfcCommunicationsAppliance · REPEATER` (product; layers Data)
  - **Smart home hub** `fixtures.equipment.smart-home-hub` → `IfcCommunicationsAppliance · GATEWAY` (product; layers Data; aliases Zigbee, Z-Wave)
  - **Sensor** `fixtures.equipment.sensor` → `IfcSensor · by sub type` (product; layers Data; sub types: motion, smoke, gas, temperature)
  - **Fan** `fixtures.equipment.fan` → `IfcFan · NOTDEFINED` (product; layers Ventilation, Electrical; sub types: ceiling fan, exhaust fan)
    - ceiling fan: Energion Groove Regulator BLDC ceiling fan (`crompton_fan_energion_groove_regulator`) · Crompton Energion · maker-product · fitted · in use (1) · 1 version (1 modelled) · own-from-drawings
  - **Air terminal** `fixtures.equipment.air-terminal` → `IfcAirTerminal · NOTDEFINED` (product; layers Ventilation)
- *Mirrors*:
  - **Wall mirror** `fixtures.mirrors.wall-mirror` → `IfcFurniture · USERDEFINED` (product; sub types: framed mirror)
    - framed mirror: Wall mirror (`anthill_wall_mirror`) · Anthill Design Studio · own-design · fitted · in use (4) · 3 versions (3 modelled) · own-design
    - framed mirror: Wall mirror, stainless steel frame (`anthill_wall_mirror_steel`) · Anthill Design Studio · own-design · fitted · in use (1) · 1 version (1 modelled) · own-design
- *Railings*:
  - **Handrail** `fixtures.railings.handrail` → `IfcRailing · HANDRAIL` (product; sub types: post-and-rail, wall-mounted)
    - post-and-rail: Handrail (`anthill_handrail`) · Anthill Design Studio · own-design · fitted · in use (5) · 5 versions (5 modelled) · own-design
  - **Guard rail** `fixtures.railings.guard-rail` → `IfcRailing · GUARDRAIL` (product; sub types: bar railing, glass balustrade)
    - bar railing: Guard rail of bars (`anthill_guard_rail`) · Anthill Design Studio · own-design · fitted · in use (1) · 1 version (1 modelled) · own-design
    - glass balustrade: Glass balustrade (`anthill_guard_rail_glass`) · Anthill Design Studio · own-design · fitted · in use (2) · 2 versions (2 modelled) · own-design
- *Screens*:
  - **Grille** `fixtures.screens.grille` → `IfcBuildingElementProxy · USERDEFINED` (product; layers Metalwork; sub types: planter grille; the pilot's `fixtures.hardware.grille`)
    - planter grille: Stair well screen and planter trellis (`anthill_stair_screen`) · Anthill Design Studio · own-design · fitted · in use (1) · 1 version (1 modelled) · own-design

### Fittings (aliases: Hardware)

There only because something else needs it: joins, mounts or operates a fixture or a run; and the runs (D59, D63).

- **Cabinet fitting** `fittings.cabinet-fitting` → `IfcDiscreteAccessory · USERDEFINED` (product; layers Carpentry)
- **Door and window fitting** `fittings.door-window-fitting` → `IfcDiscreteAccessory · USERDEFINED` (product)
- **Mounting fitting** `fittings.mounting-fitting` → `IfcDiscreteAccessory · BRACKET` (product; sub types: fan mounting bracket, purpose-made fitting)
  - fan mounting bracket: Ceiling fan mounting bracket with ball joint (`fabloft_fan_mounting_bracket`) · FABLOFT · maker-product · fitted · in use (1) · 1 version (1 modelled) · own-from-drawings
  - purpose-made fitting: Fan fitting for a beam's side (`anthill_fan_fitting_beam_side`) · Anthill Design Studio · own-design · fitted · offered · 1 version (0 modelled) · stand-in
- **Fasteners** `fittings.fasteners` → `IfcMechanicalFastener · BOLT` (product; layers Carpentry)
- **Conduit fitting** `fittings.conduit-fitting` → `IfcCableCarrierFitting · BEND` (product; layers Electrical; aliases Ducting; sub types: bend)
  - bend: Finogard bend, 20 mm (`finolex_bend_finogard_20`) · Finolex Finogard · maker-product · fitted · in use (2) · 4 versions (2 modelled) · not read, own-from-drawings
- **Junction box** `fittings.junction-box` → `IfcJunctionBox · POWER` (product; layers Electrical; aliases Ducting; sub types: circular box, flush mounting box)
  - circular box: Finogard circular box, 20 mm (`finolex_circular_box_finogard_20`) · Finolex Finogard · maker-product · fitted · offered · 5 versions (2 modelled) · not read, own-from-drawings
  - flush mounting box: Arteor flush-mounting box (`legrand_flush_box_arteor`) · Legrand, Arteor · maker-product · fitted · in use (3) · 1 version (1 modelled) · own-from-drawings
- *Pipework*:
  - **Valve** `fittings.pipework.valve` → `IfcValve · by sub type` (product; layers Plumbing, Gas)
  - **Pipe fitting** `fittings.pipework.pipe-fitting` → `IfcPipeFitting · BEND` (product; layers Plumbing, Gas)
- **Regulator** `fittings.regulator` → `IfcValve · PRESSUREREDUCING` (product; layers Gas)
- **Conduit** `fittings.conduit` → `IfcCableCarrierSegment · CONDUITSEGMENT` (product; layers Electrical; aliases Runs, Ducting)
  - Finogard rigid PVC conduit, 20 mm (`finolex_conduit_finogard_20`) · Finolex Finogard · maker-product · fitted · in use (3) · 1 version (1 modelled) · own-from-drawings
- *Pipework*:
  - **Pipe** `fittings.pipework.pipe` → `IfcPipeSegment · RIGIDSEGMENT` (product; layers Plumbing, Gas; aliases Runs)
    - Gas pipe (`anthill_gas_pipe`) · Anthill Design Studio · own-design · fitted · offered · 1 version (0 modelled) · stand-in
  - **Drainage** `fittings.pipework.drainage` → `IfcPipeSegment · or IfcPipeFitting by piece` (product; layers Plumbing; sub types: waste set)
    - waste set: PVC waste set, wash basin (`anthill_basin_waste_pvc`) · Anthill Design Studio · own-design · fitted · in use (5) · 5 versions (5 modelled) · stand-in
- **Gutter** `fittings.gutter` → `IfcPipeSegment · GUTTER` (product; layers Plumbing; aliases Runs, Rainwater goods)
- **Downpipe** `fittings.downpipe` → `IfcPipeSegment · RIGIDSEGMENT` (product; layers Plumbing; aliases Runs, Rainwater goods)

### Furniture

Fitted or loose, an attribute (D48); the group Cabinetry is what the cabinet maker builds to the room, carrying the Carpentry layer (D79).

- *Cabinetry* (aliases: Carpentry, Joinery):
  - **Wardrobe** `furniture.cabinetry.wardrobe` → `IfcFurniture · USERDEFINED` (product; layers Carpentry; sub types: hinged wardrobe)
    - hinged wardrobe: Emora wardrobe (`anthill_wardrobe_emora`) · Emora, by Anthill Design Studio · own-design · fitted · in use (4) · 4 versions (4 modelled) · own-design
  - **Kitchen cabinet** `furniture.cabinetry.kitchen-cabinet` → `IfcFurniture · USERDEFINED` (product; layers Carpentry; sub types: wall unit, base unit, island, counter run)
    - counter run: Emora kitchen counter, L-shaped (`anthill_kitchen_counter_l`) · Emora, by Anthill Design Studio · own-design · fitted · in use (1) · 1 version (1 modelled) · own-design
    - island: Emora kitchen island (`anthill_kitchen_island`) · Emora, by Anthill Design Studio · own-design · fitted · in use (1) · 1 version (1 modelled) · own-design
    - wall unit: Emora kitchen wall cabinet (`anthill_kitchen_wall_cabinet`) · Emora, by Anthill Design Studio · own-design · fitted · in use (3) · 3 versions (3 modelled) · own-design
  - **Vanity unit** `furniture.cabinetry.vanity-unit` → `IfcFurniture · USERDEFINED` (product; layers Carpentry; sub types: basin unit, mirror cabinet)
    - basin unit: Emora vanity unit (`anthill_vanity_unit_emora`) · Emora, by Anthill Design Studio · own-design · fitted · in use (5) · 5 versions (5 modelled) · own-design
    - mirror cabinet: Emora mirror cabinet (`anthill_mirror_cabinet`) · Emora, by Anthill Design Studio · own-design · fitted · in use (4) · 1 version (1 modelled) · stand-in
  - **Storage cabinet** `furniture.cabinetry.storage-cabinet` → `IfcFurniture · USERDEFINED` (product; layers Carpentry; sub types: tall cupboard, base unit, dressing unit, desk unit, media cabinet)
    - base unit: Emora base unit (`anthill_storage_base_unit_emora`) · Emora, by Anthill Design Studio · own-design · fitted · in use (4) · 4 versions (4 modelled) · own-design
    - desk unit: Emora desk unit (`anthill_storage_desk_unit_emora`) · Emora, by Anthill Design Studio · own-design · fitted · in use (1) · 1 version (1 modelled) · own-design
    - dressing unit: Emora dressing unit (`anthill_storage_dressing_unit_emora`) · Emora, by Anthill Design Studio · own-design · fitted · in use (3) · 2 versions (2 modelled) · own-design
    - media cabinet: Emora hi-fi cabinet (`anthill_media_cabinet_emora`) · Emora, by Anthill Design Studio · own-design · fitted · in use (1) · 1 version (1 modelled) · own-design
    - tall cupboard: Emora tall cupboard (`anthill_storage_tall_cupboard_emora`) · Emora, by Anthill Design Studio · own-design · fitted · in use (1) · 1 version (1 modelled) · own-design
  - **Shelving** `furniture.cabinetry.shelving` → `IfcFurniture · SHELF` (product; layers Carpentry; sub types: wall shelving)
    - wall shelving: Emora wall shelving (`anthill_wall_shelving_emora`) · Emora, by Anthill Design Studio · own-design · fitted · in use (1) · 1 version (1 modelled) · own-design
  - **Worktop** `furniture.cabinetry.worktop` → `IfcSystemFurnitureElement · WORKSURFACE` (product; layers Carpentry)
- **Chest of drawers** `furniture.chest-of-drawers` → `IfcFurniture · USERDEFINED` (product)
- **Seat** `furniture.seat` → `IfcFurniture · CHAIR` (product; sub types: armchair, bar stool, dining chair)
  - armchair: Emora rocking armchair (`anthill_armchair_rocker_emora`) · Emora, by Anthill Design Studio · own-design · loose · offered · 1 version (1 modelled) · own-design
  - bar stool: Emora kitchen stool (`anthill_stool_kitchen_emora`) · Emora, by Anthill Design Studio · own-design · loose · offered · 1 version (1 modelled) · own-design
  - dining chair: Emora dining chair (`anthill_chair_dining_emora`) · Emora, by Anthill Design Studio · own-design · loose · offered · 1 version (1 modelled) · own-design
- **Sofa** `furniture.sofa` → `IfcFurniture · SOFA` (product)
  - Emora sofa (`anthill_sofa_emora`) · Emora, by Anthill Design Studio · own-design · loose · offered · 3 versions (3 modelled) · own-design
- **Table** `furniture.table` → `IfcFurniture · TABLE` (product; sub types: coffee table, dining table)
  - coffee table: Emora driftwood coffee table (`anthill_coffee_table_driftwood_emora`) · Emora, by Anthill Design Studio · own-design · loose · offered · 1 version (1 modelled) · own-design
  - dining table: Emora dining table (`anthill_table_dining_emora`) · Emora, by Anthill Design Studio · own-design · loose · offered · 1 version (1 modelled) · own-design
- **Desk** `furniture.desk` → `IfcFurniture · DESK` (product)
- **Bed** `furniture.bed` → `IfcFurniture · BED` (product)
  - Brixton (`woodenstreet_bed_brixton`) · Wooden Street · maker-product · loose · offered · 8 versions (2 modelled) · not read, own-from-drawings
  - Emerson (`damro_bed_emerson`) · Damro · maker-product · loose · offered · 2 versions (2 modelled) · own-from-drawings
  - Emora (`anthill_bed_emora`) · Emora, by Anthill Design Studio · own-design · loose · offered · 4 versions (4 modelled) · own-design
  - Kuba (`urbanladder_bed_kuba`) · Urban Ladder · maker-product · loose · offered · 4 versions (4 modelled) · own-from-drawings
  - Zoey (`damro_bed_zoey`) · Damro · maker-product · loose · offered · 1 version (1 modelled) · own-from-drawings

### Decor and accessories (aliases: Props, Decor, Accessories)

Loose: placed in the renderer from asset packs, never linked into the CAD model (D47, D48).

- **Tableware** `decor-and-accessories.tableware` → `IfcFurniture · USERDEFINED` (product; sub types: plate)
  - plate: Plates (`anthill_plates`) · Anthill Design Studio · own-design · loose · offered · 2 versions (2 modelled) · own-design
- **Kitchenware** `decor-and-accessories.kitchenware` → `IfcFurniture · USERDEFINED` (product; sub types: casserole)
  - casserole: Casserole (`anthill_casserole`) · Anthill Design Studio · own-design · loose · offered · 1 version (1 modelled) · own-design
- **Bottles and jars** `decor-and-accessories.bottles-and-jars` → `IfcFurniture · USERDEFINED` (product; sub types: bottle, jar)
  - bottle: Beer bottle (`anthill_bottle_beer`) · Anthill Design Studio · own-design · loose · offered · 2 versions (2 modelled) · own-design
  - jar: Jam jar (`anthill_jar_jam`) · Anthill Design Studio · own-design · loose · offered · 2 versions (2 modelled) · own-design
- **Books** `decor-and-accessories.books` → `IfcFurniture · USERDEFINED` (product)
  - Books (`anthill_books`) · Anthill Design Studio · own-design · loose · offered · 4 versions (4 modelled) · own-design
- **Ornaments** `decor-and-accessories.ornaments` → `IfcFurniture · USERDEFINED` (product; sub types: desk accessory)
  - desk accessory: Pen holder (`anthill_pen_holder`) · Anthill Design Studio · own-design · loose · offered · 1 version (1 modelled) · own-design

### Landscape

- **Planting** `landscape.planting` → `IfcGeographicElement · VEGETATION` (product)
- **Terrain** `landscape.terrain` → `IfcGeographicElement · TERRAIN` (product)
- **Paving** `landscape.paving` → `IfcSlab · PAVING` (product)
- **Fence** `landscape.fence` → `IfcRailing · FENCE` (product)

## 4. Read with care

- The tree is version 1 of Parti's classification, **pending the owner's approval of CR-PRT-005**; a new class is the owner's change (D32). Sub types are second-level classes the pilot has needed, proposed (D50).
- The products are the **pilot's**, in its stop-gap record format, which Parti reads rather than maps (DN-014); their class ids are the pilot's, mapped here onto Parti's (D61, D68, D70 renamed several).
- Status is derived from placements in the pilot's model definitions: products recorded without a part model read as offered although they are in use (DN-014).
- The pilot's finish and tile databases are in its catalogue (`catalogue/tiles`, `catalogue/finishes`, JohnnyHouse #1789) in their own formats, not yet product records under Finishes, so Finishes shows its classes only.
