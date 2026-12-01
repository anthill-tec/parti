# DN — Parti's Ubiquitous Language (living glossary)

**Date:** 2026-11-22
**Status:** Living document. First version approved by the owner in the architecture review (22 November 2026).
**Author:** antonyj (owner)
**Co-author:** Parti orchestrator (vidushi-parti)
**Related:** `PRD-parti.md` (D17, D18), `../Architecture.md` A2 (contexts) and B8 (system-design terms)

## What this is

The business language of Parti: the words used to discuss the project with the people it serves, namely
architects, designers and the project's beneficiaries (its users), and the words the domain model is named
with. It also holds the words of Parti's growth (domain, base model, subdomain, layer, engine; `Architecture.md`
A8), which are used with the people Parti serves as much as in its design (owner, 29 November 2026). It holds no other
software terms: the system-design words (page, gateway, adapter, port, event, aggregate, …) are listed in
`Architecture.md` B8 and are never needed to discuss the product.

## Rules

1. Each term has **one meaning**, written in plain words.
2. Each term has **one owning context**.
3. A context is named only with a word from this glossary.
4. A term found to carry two meanings is split or renamed, and every document is updated in the same change.
5. A source system's word with another meaning never enters the domain: its translator maps it (FR-CAT-4).
6. Names marked *proposed* are not yet confirmed by the owner.
7. **The language is the schema** (owner, 24 November 2026): every term that is data names a type or a field of a
   backend schema (`parti.<context>.<message>/1`), so plain words are translated into these terms and the terms into
   schema records, validated before they are stored. A column naming each such term's schema type arrives with the
   schemas themselves (CR-PRT-002), kept in step by a guard test: every schema type has its term here.
8. Within a subdomain a term has one meaning; where two subdomains use one word, each keeps its meaning behind its
   layer and the glossary names them apart (Architecture R11).

## Terms

| Term | Meaning | Context |
|---|---|---|
| Target project | A building project Parti is installed into. It owns the building, its drawings, its Unreal project and its data. | — |
| Project type | The kind of building project: residential (single-family home, apartment block, …) or commercial (its sub-types); it decides which layers and bills of materials a project has (D30). | — |
| Project template | The configuration a project type brings at scaffolding: its workflow's phases and steps, its layers, catalogues, default rules and gates; adaptable afterwards (D30). | — |
| Project agent | The agent working in one target project with Parti's framework: it turns the architect's or designer's intent into data, rules and tool calls, and writes the project's own logic (D28). It is the **orchestrator** the user talks to in the guided chat: it follows the workflow and calls up the role agents at their steps (D43). | — |
| Agent role | A kind of agent the project agent calls up for a set of tasks, with its own context, tools and rights: the sheet reader, the CAD builder, the model checker, and so on through the phases. A checker never shares a maker's reasoning (D43). | — |
| Trade agent | One of a trade's agent definitions (an estimator, a designer, a checker), with the trade's skills (cost estimation, bill of materials, takeoff, its checks); it works only through its trade's layer, and a trade may have several (D72). | — |
| Maintenance agent | An agent role that works in the background, on the server beside Nai, keeping a project's data pipelines and sources current: it watches the scheduled pipelines and, when a real-world source changes, updates the pipeline or the connector's configuration and tests it (D55). | — |
| Authoring skill | A skill by which an agent writes code the project needs, within its role, against the library's extension points, tested and reviewed by a checker before use (D44). | — |
| Project tool | Code written for one project by an authoring skill, checked and registered in the project, so later steps call it instead of writing it again (D44). | — |
| Fitted, loose | Said of a product: fitted into the building (fixtures, fittings, doors and windows, fitted furniture such as wardrobes and kitchen cabinets), so modelled or linked in the CAD model; or loose (loose furniture, free-standing appliances, decor and accessories), so loaded from an asset pack and placed in the renderer (D45, D48). | Catalogue |
| Shared catalogue | The catalogue the catalogue engine serves to every target project: each source and what it brings set up once; a project keeps its own placements and choices and may pin or override a shared product for itself (D56). | Catalogue |
| Maker integration | Parti's integration with a manufacturer's or another real-world entity's software (a product API, a configurator, a PIM, a supplier's prices and stock), built in the catalogue engine on Nai's generic connectors (D56). | Catalogue |
| Asset pack | The packed assets of one configuration of a product, fitted or loose: its meshes merged to the product and its motion groups, its materials and looks, its motion definition; built earlier in the pipeline and loaded by the world builder (D48, D65). *Asset bundle* is a search alias. | Catalogue |
| Configuration | One complete, finalised make-up of a product (a product variant with its finish options set) or of a room's treatment (a scheme), prepared by the designer and packed into an asset pack before the world is built; the end user chooses between configurations and never edits one (D65). | Catalogue |
| Motion group | The bodies of a product that its motion definition moves together (a door leaf, a drawer), on its own input unless a mechanism links it to others; the finest level the world sees below the product (D46, D65, D97). | Catalogue |
| Version | One geometry of a product (with or without storage, queen or king), on which its product variants stand: one version is one part model, with its geometry source; handed copies are versions of one product (D49, D63). | Catalogue |
| Fixture | A product chosen for the room in its own right: a basin, a downlight, a socket, a pump. The branch Fixtures groups them: Sanitary ware, Lighting, Switches and outlets, Appliances, Equipment, Mirrors, Railings. Furniture, fitted or loose, is its own branch beside Fixtures, never a fixture; whether a thing is fixed to the building is its *fitted* attribute, not its branch (owner, 30 November 2026; D48, D59, D63, D70, D79). | Catalogue |
| Fitting | A product there only because something else needs it: it joins, mounts or operates a fixture or a run (a conduit bend, a pipe elbow, a bracket, a hinge, a handle, a valve), or is the run itself (conduit, pipe, gutter). The branch Fittings (alias *Hardware*); "light fitting", "bath fittings" and "fixtures and fittings" are search aliases only (D59, D63, D70). | Catalogue |
| Carpentry | A subdomain and the carpenter's trade: the making and fitting of cabinets, wardrobes, vanity units, shelving, worktops and panelling, with their build-up, cut lists and cabinet fittings (D61, D64). Not a branch of the classification: what carpentry produces is Furniture (and panelling and skirting, Finishes), which carries the carpentry layer; *Carpentry* and *Joinery* are search aliases of Furniture's group Cabinetry (D70, D79). | Catalogue |
| Cut list | The panels needed to make one of our own designs, each with its finished size, board, grain, edging per edge and count, with the board and edging totals and the fittings and fixing sets it contains; derived from the part model, part of the carpentry bill of materials (D61, D64). | Quantities |
| Fabrication list | What a fabricator needs to make and cost one metal product: the stock by section with each member's cut length and end preparation, the material's mass, the joints (welds by type, size and process; bolts) and the fixing to the building; for aluminium also the extrusion series, its hardware and the glazing. Derived from the part model; the block of the steel and aluminium fabrication layers, the metal counterpart of the cut list (D97, D98). | Quantities |
| Fabrication drawing | A drawing to make one metal product from: its views, member marks with cut lengths and end preparation, the cutting list, weld callouts and fixing details, and for aluminium the glazing and hardware schedules; laid out from the fabrication list by Parti's SolidCraft plugin (D98). | Quantities |
| Weld schedule | The welds recorded in a design, listed and totalled by type and size, read from the CAD by Parti's plugin; a weld whose edges no longer exist is orphaned (D97). | Quantities |
| Cut-ready | Said of an own design whose every panel is its own body in the part model, with a board material, a grain direction and an edging for each visible edge, so its cut list can be derived; a build-up in words is not cut-ready (D64). | Quantities |
| Panel | One flat piece of board in an own design, modelled as its own body, from which a cut list line is made (D64). | Quantities |
| Fastener | A bolt, nut, screw, washer or anchor. Never a product on its own and never modelled for the catalogue: it appears only as a line of a fixing set (D59, D63). | Catalogue |
| Mounting fitting | A fitting that carries a fixture on the structure: a bracket, a hanger, a clamp, a base plate, or a purpose-made assembly of them. A class of Fittings (D59, D63, D70). | Catalogue |
| Purpose-made fitting | A mounting fitting designed for one situation in one building (an angle iron on a base plate anchored to a beam's side, to hang a fan beside the beam): one product, an own design, with its fasteners as its fixing set (D63). | Catalogue |
| Door and window fitting | A fitting that hangs, guides, holds or locks a door, gate or window: a hinge, a handle, a lock, a stay, a closer, a track. A class of Fittings (D59, D63, D70). | Catalogue |
| Cabinet fitting | A fitting that hangs, guides or operates a part of a cabinet: a hinge, a drawer runner, a handle, a pull-out rack, a leg. A class of Fittings, carrying the carpentry layer (D59, D63, D70). | Catalogue |
| Maker | Who makes or sells the product; for an own design, the studio (Anthill Design Studio for JohnnyHouse) (D59, D63). | Catalogue |
| Default set | The products placed in the building when it is first furnished; the set a swap starts from (D63). | Catalogue |
| Stand-in | A model with sizes guessed, for which no product has been chosen yet (a motor, a towel ring): shown, never priced, and marked as a stand-in (D63). | Catalogue |
| Geometry source | Where a version's shape comes from: the maker's 3D file; rebuilt from the maker's mesh; ours, from the maker's drawings or pictures; a stand-in; or, for our own designs, the design itself (`own-design`) (D63, D64). | Catalogue |
| Cabinetry | The group of Furniture the cabinet maker builds to the room and fixes in place, a carcass or boards made to the room: wardrobes, kitchen cabinets, vanity units, storage cabinets, shelving, worktops. It carries the Carpentry layer; aliases *Carpentry*, *Joinery* (D79). | Catalogue |
| Vanity unit | A cabinet of a bathroom or a wash place, made by the cabinet maker, of two sub types: the **basin unit**, the cabinet a wash basin stands on with its top (the basin and tap are sanitary ware set on it), and the **mirror cabinet**, a wall cabinet with a mirrored door over a basin (D79). | Catalogue |
| Bathroom accessory | A small fitted item of a bathroom with no carcass, held by a fixing set: a towel ring or rail, a paper holder, a soap dish, a robe hook (D63, D79). | Catalogue |
| Ladder chassis | The timber frame inside a floor-standing cabinet's plinth, rails and rungs of 50 × 100 timber on edge as high as the toe boards, to which the toe boards fix; a body of the cabinet's part model, never a product. Every floor-standing cabinet of Cabinetry has one, floor-standing meaning that its underside rests on the top of a slab, at any level. Alias *ladder base* (D79). | Catalogue |
| Storage cabinet | A cabinet that stores things behind doors or in drawers, outside the kitchen and the bathroom, and is not for hanging clothes: a tall cupboard, a base unit, a dressing unit, a desk unit, a media cabinet (a low cabinet along a wall housing audio and video equipment). A class of Furniture › Cabinetry (D66, D79). | Catalogue |
| Setting | Interior or exterior: the top level of the catalogue's tree. A class gives a default, a product records the settings it suits, and a placement's follows from where it is placed (D67). | Catalogue |
| Weather rating | What an exterior product withstands, as applies: IP rating, UV, frost and slip resistance; required of every product whose settings include exterior (D67). | Catalogue |
| Utility | A supply the building is served with: **Power** (alias Electrical), **Data** (Communications, Low voltage), **Water** (Plumbing), **Gas**, **Air** (Ventilation). Each is served by a trade whose layer selects the classes that provision it, with the attributes it expects; a product appears in every utility's layer it serves (a water heater: Power and Water) (D68, D70, D71). | Catalogue |
| Equipment | A group of Fixtures: fixed equipment that serves a utility, neither sanitary ware nor an appliance: a distribution board, a water tank, a pump, a meter, a gas cylinder, a Wi-Fi access point, a router, a signal booster, a smart home hub, a sensor, a fan, an air terminal (D70). | Catalogue |
| Fixing set | The fasteners a product or a placement needs to be fixed, as lines of class, size and count ("4 anchor bolts M10 × 100"), kept in the base layer's quantities, so a bill of materials can count them (D59, D63). | Catalogue |
| In use, offered | Said of a product in the catalogue, for one project: **in use** when it has at least one placement in that project (from its CAD model's references and the World builder's and Quantities' updates, D86); **offered** when it has none, an option for swapping, complete in every respect (record, version models, meshes, definitions, asset pack) and never removed for being unplaced (D59, D63). | Catalogue |
| Origin | Where a product's design comes from, one of two: a **maker's product**, or an **own design** of the studio; recorded apart from the maker. An own design made in another project and imported names that project (the corner storage lift) (D59, D63). | Catalogue |
| Composite product | A product that **contains** other products (the part-of relation, D62): made up of other products, each with its own maker's code, price and variants, following the maker's system: an electrical point of a plate and its modules, a kitchen unit of its carcass, doors and hinges ; it may be described by function, independent of any maker, and resolved into a maker's series (D49, D58). | Catalogue |
| Maker's series | A maker's range of matching products, such as a switch and socket series with its plates and modules; a composite described by function is resolved into one (D58). Own designs may form a series too, with the studio as maker (the pilot's *Emora, by Anthill Design Studio*) (D66). *Product line* and *range* are aliases. | Catalogue |
| Product variant | What a maker sells of a product: size, kind and finish, with its own price and page, standing on one of the product's versions (D49). *Proposed*: the makers' word is "variant", which names the designer's alternative here. | Catalogue |
| Finish option | A choice a product offers: the material slot it applies to and the finish it switches that slot to (D49). | Catalogue |
| Asset class | Which products may be swapped for each other at an anchor (a queen bed on its head wall) (D49). | Catalogue |
| Anchor | The place in a room a product of an asset class stands at, so one may be swapped for another there (D49). | Design |
| Decor and accessories | The branch of small loose things that dress a room: **decor**, there only to be looked at (an ornament, a vase, a picture), and **accessories**, small and also used (tableware, kitchenware, books, bottles and jars); placed in the renderer from asset packs, never linked into the CAD model. Aliases *Props*, *Decor*, *Accessories* (D47, D63). | Catalogue |
| Attribute graph | How a thing's attributes are resolved: from its classes (*is a*) through the product, its version and its product variant to each placement, the deepest definition winning, like a scene graph (D52). | Catalogue |
| Layer block | The attributes a layer expects, as one instance on a product's record, on a placement where the instance differs, or on a building element where the layer's module plans (a room's circuits, a wall's runs) (D50, D71). | Catalogue |
| Product catalogue | The products a project uses, each with its type, maker, model, sources, assumptions and every place it is used, so the bills of materials count from placements (D45). | Catalogue |
| Size source | Where a size in the data tables came from: read from a sheet, taken from a rule, or an assumption for the owner to ratify (D42). | Workflow |
| Skill | One useful step an agent can take: it wraps one or more tools and changes the state of one thing the project holds (a source's calibration, a data table, a feature group in the model, a check result, the declaration) (D43). | — |
| Building | The architectural model of one building: its geometry, referenced through labelled elements. The base every layer sits on. (Replaces "Model", which had three meanings.) | Building |
| Room | A declared space of the building (a bathroom, a bedroom), with its id, name, storey and floor level. Rooms are declared before their surfaces. | Building |
| Space | A part of a room with its own name and use (study space 1 and 2 in one study), declared by an outline inside the room's, without walls of its own; placements, room types and quantities may name it (D81). Alias *area* (owner, 30 November 2026), as a search alias only: an **exterior area** and a **site area** keep their own meanings, and an area measured in square metres is a quantity. | Building |
| Room use | What a room is for (bedroom, bathroom, porch, kitchen), with the names people call it by (aliases). A room may have several (an open-plan hall, kitchen and dining room) (D50). | Building |
| Site area | A part of the site outside the rooms: the drive, the garden, the approach. | Building |
| Exterior area | A part of the building's exterior that locates exterior surfaces and products, the counterpart of a room's uses: a facade by elevation, the roof, a terrace or balcony, the entrance and porch, the compound (a site area), a utility yard (D67). | Building |
| Exterior surface | A face of the building envelope that can take a finish, declared from outside per elevation or roof, in an exterior area; zoned and finished like a room face (D67). | Building |
| True north | The geographic north, given as an angle from the drawings' north (plan north); with the site's latitude and longitude it places the building on the map and the sun in the sky. | Building |
| Element | Any bounded unit Parti identifies and labels, with a name, a kind, an id and tags: a part of the building (level, room, wall, floor, ceiling, opening, stair), a surface, a zone, a region, a product in the model, and their lesser primitives (a product's parts and faces, a surface's pieces), each with an id under its parent. Tied to its 3D object and to its 2D drawing elements; what the pointer points at (D31). | Building |
| Label | An element's name, kind and tags; labelling is how elements are defined. Populated early from the CAD model and the drawings, proposed by the project agent, confirmed by the user (D31). | Building |
| Surface | A face of a room that can take a finish (a wall face, a floor), declared from inside the room. One wall or slab may carry faces of several rooms, so a surface is never just one CAD object. | Building |
| World scale | The real size of the building. Parti keeps every length at world scale (1:1) in millimetres; each system it works with (CAD, Unreal, a printed model, the map) has its own declared units and scale. | — |
| Drawing sheet | One page of the architect's drawings (a plan, an elevation, a section), registered as a source and calibrated from a known dimension before anything is read from it (D25, D33). | Workflow |
| Data table | The project's numbers a model is built from: levels, the wall set-out, slabs, openings and named parameters, read from the sources; a model is generated from its data tables, never edited by hand (D33). | Workflow |
| Feature group | The bodies one build step makes from the data tables (the walls of a level, the slabs), built, checked and checkpointed together. | Workflow |
| Model inventory | What the CAD model holds, read from the running CAD application: its bodies, components, part properties, materials with their looks, and faces; read again when the model's revision moves (`parti.model/1`, D33). | Building |
| Calibration | Setting a working model's scale from a known dimension ("this door is 2100 mm"); the same dimension is re-checked on every import and export. | Workflow |
| Display units | How a quantity is shown to the user, by kind: areas in square feet, room dimensions in feet and inches, components in millimetres; in bills of materials and estimates, square and running feet, SI for the rest (kg, litres, metres), pieces and boxes. Parti always stores millimetres. | — |
| Interactive tool | A tool the user handles in the Unreal world: pick and select, smart menu, compare, operate a moving part, navigate, measuring tape, conditions controls, notes, guide. | World builder |
| Measuring tape | The walkthrough's tool for measuring between two points or along a surface, read in feet and inches and in metres together. | World builder |
| Running foot | A length of one foot along an edge (skirting, border, cornice), the usual unit for linear items in a bill of materials. | Quantities |
| Face frame | A surface's own 2D frame: origin at its bottom-left corner as seen from inside the room, x along the face, y up; zones, openings and regions are rectangles in it, in millimetres. | Building |
| Opening | A part of a surface that takes no finish: a door, a window, a ventilator, a niche. | Building |
| Region | A part of a surface marked by a fitting or a moving part: keep clear (no tiles) or tile behind (tiled though covered). | Building |
| Declaration | The file in which a target project declares its rooms, surfaces, openings and regions, in the format Parti defines; reading it again gives a building revision. | Building |
| Zone | A part of a surface, described by numbers in its face frame. Kinds: field (the whole surface), band (a height range on a wall), panel (a rectangle on a wall), area (a rectangle on a floor), border (an edge inset on a floor). Zones lie in tiers; the upper shows. | Design |
| Tier | The stacking order of zones on a surface: the field below, bands and borders above, panels and areas on top. Not to be confused with a layer. | Design |
| Domain | Parti's one model of a building project: its contexts (Building, Design, Catalogue, Workflow, Session, …) and their rules, the single source of truth every engine and agent works from (A8). | — |
| Base model | What every project has and every subdomain builds on: the building (its elements and placements) and, for each product, its base layer (A8, D17, D51). | — |
| Subdomain | An area of knowledge within the domain with its own vocabulary, rules and layer: electrical, plumbing, gas, data, ventilation, carpentry, finishes, Material, Render; served by a trade; added as Parti evolves, never a change to the base model; its boundary is an anti-corruption boundary (A8, R11, D50, D60). | — |
| Engine | The logic that serves one part of the domain or one subdomain, reading only the layers it declares: the catalogue engine, Quantities, the World builder, later electrical planning and design (A8, D53). | — |
| Catalogue engine | The engine of the Catalogue: it searches (by facts and by meaning), resolves products through the attribute graph for the layers a caller declares, and acquires, mines and stores what the catalogue holds, for the other engines and the agents (D53, D54). | Catalogue |
| Information layer | A kind of information on the building that places no products: the site and geospatial layer (D17). | Building |
| Layer | A trade's view of the catalogue: a selection of the classes (and sub types) relevant to the trade, and the attributes the trade expects on them, in its own schema (`parti.layer.<trade>/1`). A layer belongs to a subdomain; layers overlap, so a product may have several (a water heater: Electrical and Plumbing). Version 1's: Electrical, Plumbing, Gas, Data, Ventilation, Carpentry, the finishing trades', Material and Render (D50, D51, D71). | Catalogue |
| Design | The user's layer planning for the building: one plan per layer, with its schemes and shortlist. What the user is making. (Not the architect's design of the building, which is "the building".) The business word; in code, each layer's plan is a `LayerPlan`. | Design |
| Plan | The placements of one layer within a design (the finishes plan, the furniture plan). In code: `LayerPlan`. | Design |
| Revision | A numbered state of the building, of a plan or of a scenario (D19). | each owning context |
| Stale | Downstream of a change and not yet brought up to date (D19). | Workflow |
| Follow-up action | One thing to do to bring something stale up to date: re-check placements, recompute quantities, rebuild the scene (D19). | Workflow |
| Orphaned placement | A placement whose zone or surface is gone; flagged for the user to re-place or drop (D19). | Design |
| Placement | A product put on an element, a surface or a zone, with its details (for a finish: laying pattern, grout, offset, rotation). A placement may have a parent placement and move with it (D58). (Generalises "assignment".) | Design |
| Laying pattern | How the tiles of a placement are set out: stack (grid) or an offset bond (half, third), at 0 or 90 degrees; herringbone and diagonal later. | Design |
| Handrail | A railing along a flight of steps or a ramp, to hold; post-and-rail or wall-mounted. A class of Fixtures › Railings (D84). | Catalogue |
| Guard rail | A railing at an edge to stop a fall (a balcony, a landing, a roof walkway, a terrace); a bar railing or a glass balustrade. A class of Fixtures › Railings (D84). | Catalogue |
| Grille | A screen of metal bars fixed over an opening or in front of a wall to keep people out, made apart from the building by a steel fabricator and fitted; a window grille or a planter grille. A class of Fixtures › Screens; not a guard rail (stops a fall) nor a gate (opens) (D97). | Catalogue |
| Operation | How a door or window opens: fixed, side-hung, top-hung, bottom-hung, pivot, sliding, folding, louvre, after IFC's operation types; an attribute of the product, never a sub type (D97). | Catalogue |
| Finish set | The designer's named choice of one finish record per slot role (exterior, interior, counter top), with the room types and classes it suits, applied across products at once and checked by the designer's rules; chosen by the end user as a configuration and packed by the world builder as a texture pack (D83). Alias *finish bundle*; plain *bundle* is the client bundle. | Design |
| Slot role | The standard role of a material slot across products (exterior, interior, counter top, …), by which a finish set addresses many products (D83). | Catalogue |
| Swatch scale | The real size a finish record's picture covers, in millimetres, or unknown (a maker's printed swatch, a stone photograph) (D83). | Catalogue |
| Scheme | A named, saved set of placements that can be applied again ("Bath 1, scheme A"). | Design |
| Shortlist | Products set aside, each with a note and, optionally, its target: the room, surface and role (base, band, border, feature) it is chosen for. | Design |
| Setting-out | How a placement's grid is fixed on its zone: a rule (centre, full start, manual), the origin it gives and the edge cuts it leaves. Data of the placement. | Design |
| Module | The period of a tile grid: the tile's size plus the joint, or the size alone when it includes the joint. | Design |
| Product | Something chosen, bought and placed: a door, a basin, a socket, a wardrobe. In one class (*is a*), with a block for each layer that selects it (*has layer*), placed in the building (*placed in*), possibly made of products (*contains*); its base layer is its identity, form, build-up, versions and variants (D51, D62, D69, D71). | Catalogue |
| Classification | The one tree of what things physically are, built by *is a* alone: eight branches, Structure, Openings, Finishes, Fixtures, Fittings, Furniture, Decor and accessories and Landscape, with their classes. Every product, finish record and building element is in exactly one class; trades and utilities are layers, never branches (D32, D70). | Catalogue |
| Branch | One of the classification's eight top-level classes: Structure, Openings, Finishes, Fixtures, Fittings, Furniture, Decor and accessories, Landscape (D60, D70). | Catalogue |
| Is a | The relation of a thing to its one class; the only relation along which attributes are inherited (D62, D70). | Catalogue |
| Has layer | The relation of a product to each layer that selects it, adding the attributes that layer's trade expects (D62, D71). | Catalogue |
| Property | The plot with its buildings and site; the root of *placed in* (D80). | Building |
| Placed in | The relation of an instance to its parent: the property › building › storey › room or exterior area › space › building element › placement, and a placement in a parent placement (D58, D62, D80). | Design |
| Connected to | The relation of a placement to the placements it joins (a waste set to a basin and a drain; a conduit to two junction boxes), or to a declared end that is no placement; used for routing, the trades' runs, bills of materials and staleness; passes no attributes (D85). | Design |
| Pipework | The group of Fittings for pipes and what joins and controls them: pipe, pipe fitting, valve, drainage (D85). | Catalogue |
| Drainage | The pipes and couplings that carry waste water away from a fixture: a waste set, a waste pipe, a coupling. A class of Fittings › Pipework (D85). | Catalogue |
| Contains | The relation of a composite product to the other products it is made of, each with its own maker, code and price; never to the parts of one product, which are bodies of its part model. Carried in the base layer as `contains`; bills of materials and cut lists walk it (D49, D62, D80). | Catalogue |
| Class | A node of the classification: Parti's own word for a kind of thing (Fixtures › Sanitary ware › WC), mapped to an IFC entity type; it decides the attributes inherited down the tree (*is a*), its sub types, default setting, default layers and counting unit. A class with classes under it is a group (Sanitary ware) (D32, D70). | Catalogue |
| Form | A product's shape and dimensions (a tile 300 × 300 × 9 mm; a bottle of 750 ml) (DM-10). | Catalogue |
| Material | What an element or a part is made of (teak, MDF, brick, concrete, granite, ceramic, glass, steel), with its own properties (texture, colour, roughness, sheen; later density, fire class), which an element made of it takes by default unless updated separately (DM-10). | Catalogue |
| Build-up | An element's or a product's materials, coatings and finishes in order from the core outwards (concrete, 15 mm of plaster, paint); the outermost exposed one gives the look, the whole the physical facts and the quantities. Not *layer*, which names a trade's view (DM-10, D71). | Catalogue |
| Texture | The image maps a renderer uses (colour, normal, roughness), with the real size they cover. A source scan is one kind; a finish is a texture plus its stain (DM-10). | Catalogue |
| Base layer | The layer every catalogue product has: identity, class, form, build-up, versions and product variants with their prices, the animatable flag, and the quantities bills of materials count by (D51). | Catalogue |
| Material layer | The World builder's and renderers' layer of a product's materials: each material slot with its material, look (finish rows, textures and their real size) and the physical properties motion and physics need (density, friction, mass) (D51, D71). | Catalogue |
| Render layer | The renderers' layer of a product's metadata for the Unreal world: meshes and asset references, motion definitions, physics and collision, realisation hints; it reads the Material layer (D51, D71). | Catalogue |
| Finish | The covering on a surface zone or on a product's material slot: an attribute whose value is a finish record of one kind (a tile, a wood veneer, a laminate, a paint, a metal, an exposed material left as built, or a glaze), on the outside of a build-up. The asset browser filters the whole tree by it (D69). | Catalogue |
| Stone | A class of Finishes: natural stone (granite, marble, limestone, slate) sold as slabs, cut pieces and tiles, each record with its stone, trade name, source, form, sizes, thicknesses and surface finish. A tile that only looks like stone is a Tile (D82). | Catalogue |
| Finish record | One finish a maker sells (a tile, a paint, a veneer), with its code, price and pieces per box; held in the finish catalogue, bought, counted and priced (D69). | Catalogue |
| Finish catalogue | The Finishes branch of the classification: the finish records a finish attribute takes its value from, kept apart from the product branches (D69). | Catalogue |
| Building element | What the building is made of and modelled in CAD, never chosen from a maker: a wall, a partition, a slab, a roof, a column, a beam, a lintel, a stair, a ramp, an opening as a hole (a railing is a product, D84). Classified under Structure; carries attributes (its surfaces' finishes, build-up, setting) but no maker or price (D69). | Building |
| Source scan | The texture a wood veneer or laminate is made from, with the real size it covers, its grain direction and its maps; one scan can back several finishes. | Catalogue |
| Stain | A tint applied over a source scan; a finish is a scan plus its stain, and its colour is the colour after the stain. | Catalogue |
| Catalogue | The products available to a layer, with the facts used to filter and match them. Searched (by its facts and by meaning) and resolved through the catalogue engine, by the other engines and directly by agents (D53); the engine also acquires, mines and stores what the catalogue holds (D54). | Catalogue |
| Product draft | A product found and described from an outside source (a maker's site or feed, another system), with its source and the terms its data and images come under, waiting for a person to accept it into the catalogue; a draft is never placed or counted (D41). | Catalogue |
| Intake agent | An agent of the project's harness that fills the catalogue from outside sources when the project agent calls it up: it searches, fetches and extracts, and writes product drafts (D41). | — |
| Suitable use | Where a product may be used: room use (bathroom, interior, outdoor) and surface kind (wall, floor). *Proposed*: the JohnnyHouse tile records call the room use `zone`; their translator maps it here. | Catalogue |
| Quantity | How much of a product a plan needs, wastage included, computed from the placements and their setting-outs, and always stated with its counting rule. | Quantities |
| Counting rule | How a quantity was counted: for tiles, every grid tile of which any part shows is one, cut tiles are whole, offcuts not reused; the wastage and where the rounding is applied. | Quantities |
| Bill of materials | The quantities of one or more plans, grouped for one trade. Shown to the user as the **BOM**, of what the workflow is on (the active room › surface; a surface laid house-wide as a whole). | Quantities |
| Trade | Who is engaged for work or expertise on the building project: the tiler, the painter, the carpenter, the electrician, the plumber, the gas fitter, the network installer, the steel fabricator, the aluminium fabricator, and the architect, the interior designer, the structural engineer. *Profession* is a synonym. A trade has its layer (what it works on and the attributes it expects) and a team of trade agents with its skills; its bill of materials is what its layer selects, walked through *contains*. Formerly *work-contract role* (D60, D61, D71, D72, D97, D98). | Quantities |
| Semantic search | Finding products, rooms, design decisions or knowledge by meaning rather than by exact words ("warm matt tiles like this one"). Its index is fed by importing the data through Nai's embeddings pipeline, so it is available only with Nai active. It indexes the catalogue's text and images and the makers' documents (project knowledge later), always ranks within structured filters and shows why each hit matched (D53, D89, D90). | Catalogue |
| Embedding anchor | What ties an embedding to the structured record it indexes: the entity and its version, the kind of chunk (description, datasheet, web passage, swatch, photo), its source, licence and span. No embedding exists without one (D91). | Catalogue |
| Canonical vocabulary | The catalogue's own attributes for each class, named in this language and mapped to IFC 4.3's property sets, with their sets of values (a sheen's matt, satin, semi-gloss, gloss) where they have one; what every maker's terms are mapped into. Declared once, in the classification's schema, never a second list (D32, D51, D92). | Catalogue |
| Source mapping | A versioned record, per maker or source, of how its terms, attribute names and units map to Parti's attributes and canonical values; proposed with embeddings, made by the intake agent, approved once by a checker, then applied to every import from that source (D92). | Catalogue |
| Knowledge base | The project's lasting knowledge that agents draw on: workflow lessons, product knowledge, the trades' rules. | Workflow |
| File catalogue | Every file Parti uses (drawings, models, textures, designs, exports), known by an id and its metadata rather than by a path on one machine. | Building |
| Telemetry | Records of how Parti is used and how it performs: actions taken, timings, agent runs. Kept to improve the product, never part of a design. | Workflow |
| Cost estimate | The price of a bill of materials, computed once price data exists. Later. | Quantities |
| World builder | The engine and subdomain that builds the property's 3D model end to end: the CAD model in SolidCraft (the Model phase) and the Unreal world with the building at the centre of all activity, staged as an experience (the Present and World phases). Its subdomain holds the world's metadata terms: moving parts, sub-assemblies, motion tables, motion primitives and the motion library, scenarios and conditions. Its roles keep their names: the CAD builder, and the world builder and its checker (D18, D86). | World builder |
| Scenario | One way of experiencing the building: which layers and schemes show, the conditions, the experience mode, the routes. | World builder |
| Conditions | The state of the world around the building: time of day, date, weather simulation, light, site. (Replaces "Setting", owner, 24 November 2026, so that *Settings* can name the menu; earlier "Presentation".) | World builder |
| World state | The live state of the world, held in Unreal as its single store: each placed thing's state (a door's position, a lamp on or off, the configuration shown) and the world's scenario (conditions, routes, viewpoints). Parti keeps no copy: it finds an instance by its placement id and reads the state by query; a change worth keeping returns to Design. Every change worth recovering is an event in Nai's history, whose derived view holds the latest state per placement; Unreal restores from it after rebuilding the level from its sources (D88). | World builder |
| Build stamp | What an instance in the Unreal world carries besides its placement id: the product, version, variant, configuration or finish set, and the revision of each catalogue entry it was built from; when one is revised the instance is stale (D94). | World builder |
| Site | The land and surroundings of the building in its world: terrain, neighbours, roads, vegetation, built from geospatial data and map providers. | World builder |
| Moving part | A part of the building or its world that can be animated: door, drawer, gate, louvre. | World builder |
| Sub-assembly | A moving part built as its own CAD part (a louvre window, a sliding door, the garage gate), brought into Unreal once as its own component and placed in the building from the CAD's placement tables. | World builder |
| Motion table | The World builder's metadata for a moving part or sub-assembly, computed from the same CAD generators that build it: which bodies turn or slide, about which axis, how far, driven by which input, with their interlocks; a composition of motion primitives. The World builder generates from it the kinematics code that makes the world interactive (Unreal Blueprints, later C++ components). A product's motion table is stored with it as its motion definition (D46, D86). The term comes from the pilot's use. | World builder |
| Animatable | Said of a product that can move (an appliance, a cabinet, furniture, a door or gate, a mechanism): a core attribute, defaulted by its class; an animatable product carries a motion definition (D46). | Catalogue |
| Motion definition | An animatable product's motion, kept with the product and reused wherever it is placed: which bodies move, how (a motion primitive), which way, how far, about which pivot, what rides along, where it stops; measured from the CAD once; with its interlocks (a body that moves only while another is in a range) and the input of each motion group: groups are independent, each on its own input, and only a mechanism links several to one input (D46, D97). | Catalogue |
| Motion primitive | A generic, reusable motion with its parameters and limits: hinge, slide, follower or linkage, gear or ratio, lift and fold, telescope, continuous rotation. | World builder |
| Motion library | The world builder's set of motion primitives, which the agent composes into a sub-assembly's motion and its interactive scripts in Unreal. | World builder |
| Experience mode | How a person experiences a scenario: a VR walkthrough, or a monitor with keyboard, mouse or gamepad. | World builder |
| Route, viewpoint | A path, or a fixed place, that a scenario offers to move along or look from. | World builder |
| Navigation mode | A way of moving through the world: walk, teleport, orbit or fly, follow a route, jump to a viewpoint. | World builder |
| Avatar | The user's presence in the walkthrough (a mannequin, or the first-person camera), which navigation moves, also on the agent's request. Not the assistant (see Guide). | World builder |
| Guide | The assistant embodied as a figure in the world, which walks with the user and talks with them by voice or text. Not the user's avatar. | Session |
| Navigation data | A project's walkable areas, collision, stairs and levels, doors as passages, viewpoints, routes, teleport points and no-go areas, derived from the building. | World builder |
| Edition | A packaging of Parti for one kind of user: the designer edition or the client viewer (D22). | — |
| Designer edition | Parti for architects and interior designers: the full workflow and authoring, through the guided chat and components such as the asset browser. | — |
| Suggestion | A one-click prompt offered at each point of the workflow (a next action, a gate's option), in the chat and beside the selection everywhere in the Project Environment, so the user types little (D22). | — |
| To-do | A short task within a workflow step, open or done, listed when the step is completed: seeded from the step's checklist, or added by the user or the agent (FR-WF-15). | Workflow |
| Checklist | The validation items a step definition carries, held in the skill behind its step kind; they guide the agent and become the step run's to-dos (FR-WF-15). | Workflow |
| Project Environment | The designer edition's main interface, where the architect or interior designer works: the workflow panel, the workspace and the guided chat, with the asset browser docked at the bottom; every panel resizes, minimises, undocks and attaches again at any edge (D22). It augments the CAD and Unreal with assisted interactions and never duplicates their editing. | — |
| Workspace | The Project Environment's middle panel, a viewport the project agent commands (the workflow step in 0.1.0): it shows what the current step needs, a view or an editor of what Parti owns, never the geometry, titled by what it shows (*Design · Bath 1 › East wall*) (D22). | — |
| Workspace command | What the workspace is told to show: a view or an editor, its subject and its title; issued by the workflow step in 0.1.0, by the project agent later (D22). | Workflow |
| View | What the workspace shows to be looked at and acted on, not edited: the project, the BOM, the walkthrough, offers (D22). | — |
| Editor | What the workspace shows to change something Parti owns (labels and tags, zones and placements on a surface, Settings), never the geometry, which stays in the CAD or Unreal (D22). | — |
| Interaction event | A user's pointing, selection, clip or click, recorded with its elements, area, world bounds, CAD references, view and step: it gives the agent its context and feeds telemetry, and changes nothing in the design, unlike a design event, which goes into the design's history and versions (D29). | Session |
| Clip | An area taken with the rectangle clip, or any selection, sent into the guided chat with the elements it holds, for a question or an action by the agent (D22). | Session |
| Settings | The menu where a project is configured: the project, units and display, world defaults, design defaults, backend connections, the agent and skills, layout, telemetry (D22). | — |
| Guided chat | The Project Environment's conversation with the project agent: it follows the embedded workflow and guides the design workflow, puts each decision as options with pictures, in the user's own terms (D22). | — |
| Asset browser | Parti's central feature: where everything that can be chosen is found and chosen for a target. Its tree is the classification, filtered by layer (trade), setting, room type or exterior area, finish, maker's series, origin and status; a palette over the results, a detail and the shortlist; it can be detached to its own window (D22, D40, D71). | Catalogue |
| Palette | A few colours picked by the user, taken from a scheme or proposed by the agent, on which every kind of asset in the asset browser can be filtered (D22). | Catalogue |
| Consumer | A person who consumes a project's deliverables, above all the walkthrough with or without VR: a home buyer, a business buyer, or the client who commissioned the project (D28). | — |
| Client viewer | Parti for the consumer: a self-contained walkthrough viewer, on a monitor or in VR, with the offered options, on Windows or Linux. | — |
| Smart menu | In the client viewer, a menu that opens in the 3D world at the zone or element the client points at, listing only its offered options; choosing one applies it at once. | World builder |
| UI helper | The client viewer's limited agent: it helps the client search and apply offered sets (tile sets, interior sets), and does nothing the client could not do. | Session |
| Offer | What the designer lets the client decide, per zone or element: a set of options with a default. | Design |
| Option | One choice within an offer, holding one configuration: of a product (its placement in one product variant and finish) or of a room's treatment (a whole scheme) (D65). | Design |
| Client bundle | A filesystem package, published for one client project and revision, holding everything the client viewer needs to run: the building, the offer, the scenarios, the stills and films, and every asset they use. Delivered as a filesystem package (offline: asset files plus their metadata in SQLite) or served remotely by Nai (online); the content is the same. | Asset delivery |
| Render | A still or a film made in Unreal (a Level Sequence through the Movie Render Queue: an orbit, a fly-through, a pre-scripted walkthrough), for review and for the client viewer (D78). | Workflow |
| Client selection | The client's choices among the offered options, returned to the designer's project. | Design |
| Session | One sitting in which participants work on the target project together. | Session |
| Participant | A user or an agent taking part in a session. | Session |
| Client review session | A session in which the client walks the building and decides among the offered options, guided by menus and by the assistant in chat or by voice; it ends in a client selection. | Session |
| Selection | What a participant has picked: an element, a surface, a zone or a group, by a click, a shift-click or a rectangle select. It can take a placement, define and label a zone on a surface, or be clipped into the chat (D22). | Session |
| Workflow definition | The workflow as data, versioned: its phases, step definitions (each naming the agent roles and skills that fulfil it), checks, caveats and gates; registered as domain schemas in Nai's registry from 0.2.0, Nai's provider calling each step with its event data. The same for every architectural project; a target project may adapt it (D26, D72, D73). | Workflow |
| Catalogue workflow | The workflow that makes catalogue objects, run in parallel with the building's: intake, model the product in CAD (one part model per version), record its metadata (class, layers, motion table, slot roles), check, pack its assets, accept it; its output reaches the building only through the catalogue engine (D87). | Workflow |
| Workflow run | What has happened in one target project's workflow, as one event stream ordered in time (by Nai from 0.2.0): step runs, check results, corrections, decisions, variants and step records (D26, D73). | Workflow |
| Plan onboarding | The first phase: the project's design brought into Parti, guided by the project agent: drawing PDFs, renders (texture and style cues), later other design tools' files, converted into Parti's metadata (D26). | Workflow |
| Phase | A broad, ordered, gated part of the workflow: Plan onboarding, Model, Declare, Design, Present, World, Deliver. Its order is data the owner may change (D26). | Workflow |
| Step | One unit of work within a phase, an instance of a step kind, run through the step cycle. Its definition names the agent roles and the skills that fulfil it; the skills are loaded into each agent when the step runs (D26, D72). | Workflow |
| Duration class | How long a step's work lasts, declared on its definition: short (answered at once), long (minutes or more) or gate (waiting on a person); it decides how the step's events reach the harness (D76). | Workflow |
| Step kind | One of the twelve kinds every step is an instance of: intake, build from data, consolidate, declare, transfer, restore after transfer, apply by rule, derive, compose the scene, choose, render or package, trial (D26). | Workflow |
| Step cycle | What every step does: read the sources, write the data, generate, apply, check against the expected numbers, checkpoint, record; on a failed check, fix the data, never the output (D26). | Workflow |
| Check | A measurement that proves a step worked, with its pass rule (body count and bounds exact; layer area equals room area). | Workflow |
| Model integrity check | The proof that a CAD model is sound, against two references: **unchanged** against its last committed version (recipe, result and the tool's report equal) and **faithful** to the calibrated drawings (plan positions, heights and levels, openings, within each sheet's tolerance; differences reported as departs from the drawing, a drawing conflict, or not drawn); run after a CAD tool update, before a commit, before the declaration is confirmed and before a hand-off to Unreal (D95). | Workflow |
| Drawing review | The agent's cross-check of the provided plans, elevations, sections, sketches and renders against one another, before a model is built and whenever a source is revised; it records source findings for the owner (D96). | Workflow |
| Source finding | A discrepancy the drawing review found in the sources: a design incongruity, a measurement ambiguity, a misplaced feature, or a render that departs from the drawings; with its sheets, marked regions, evidence and a proposed reading; resolved by the owner's decision, which becomes the affected data's size source (D96). | Workflow |
| Human-use check | A check that people can use the building as modelled: the clear width and height of doorways, passages and stairs, measured on the built model against the check figure and pass figures (D42). | Workflow |
| Check figure | The person the human-use checks are made for, declared by the project with its source (an adult about 1.80 m tall, slightly portly); the walkthrough's character is the same figure (D42). | Workflow |
| Widening survey | What comes with a failed human-use check: how far the opening or passage can grow, and what stops it (a column, a fixture, a screen, a wall end, the open leaf) (D42). | Workflow |
| Check result | A check's outcome: pass or fail, the measured values, the worst offender, and what it did not prove. | Workflow |
| Caveat | A known trap of a step or a tool, carried with it and stated with its results ("lives in the world; replayed after an import"). | Workflow |
| Gate | A point where the owner decides before the workflow goes on, of one of four kinds: review, option, permission, trial (D26). | Workflow |
| Decision | An owner's decision recorded in the workflow run: pointing at a fault, choosing an option, giving a rule, or choosing from the catalogue. | Workflow |
| Pointer | What the owner refers to (a view, a selection, words, a picture), resolved to elements and confirmed before anything changes. With the pointer and selection tools on every 2D display, a point or a selection names its elements itself, the 2D bridge to the 3D model (D22, FR-WF-14). | Workflow |
| Correction | A revision of a step already done: its trigger, pointer, cause, fix, checks, and the step it lands in, which may be in an earlier phase. Its revision flows forward (D19, D26). | Workflow |
| Audit | A systematic re-check of a phase against its sources, run on purpose; its findings become corrections. | Workflow |
| Variant | An alternative kept beside the main line for comparison, never replacing it until chosen. (An option is what the client is offered; a variant is the designer's.) | Workflow |
| Step record | The log entry a step run writes itself: asked, done, checked with numbers, not checked, files. | Workflow |
| Checkpoint | A saved state of the target project after a step (a CAD file, an Unreal level). Not the harness's own saved agent state. | Workflow |

## Change log

| Date | Change |
|---|---|
| 2026-11-22 | First version, from the architecture review. Owner's names: Zone kept (kinds: area, panel, …); Design kept (character: layer planning; Layer and Plan as terms); Session kept. |
| 2026-11-22 | Added Revision, Stale, Follow-up action, Orphaned placement (D19) and Cost estimate (D17). Design is the business word; `LayerPlan` is its name in code (owner). |
| 2026-11-23 | Added Knowledge base, File catalogue (D9) and Site (D18). |
| 2026-11-23 | Added Telemetry (D9). |
| 2026-11-23 | Added Edition, Designer edition, Client viewer, Offer, Option, Client bundle, Client selection (D22). |
| 2026-11-23 | Added Render; Client bundle carries stills and films (D22). |
| 2026-11-23 | Client bundle: a filesystem package with everything the viewer needs to run. |
| 2026-11-23 | Client bundle: offline (filesystem package) or online (served by Nai). |
| 2026-11-23 | Added UI helper (D22). |
| 2026-11-23 | Added Smart menu (D22). |
| 2026-11-23 | Step: building and packaging the client viewer is usually the last step. |
| 2026-11-23 | From the domain PRD (draft): Room, Face frame, Opening, Region, Declaration, Tier, Laying pattern; Surface and Zone sharpened. |
| 2026-11-23 | Added Sub-assembly, Motion table (T4 trial, JohnnyHouse #1640). |
| 2026-11-23 | Added Motion primitive, Motion library (D18 direction). |
| 2026-11-23 | Added Navigation mode, Navigation data (D18). |
| 2026-11-23 | Added Avatar (D18), Semantic search (D9). |
| 2026-11-23 | Added Room use, Site area (D24). |
| 2026-11-23 | Added True north (D24). |
| 2026-11-23 | Layer: product layers and information layers (D17). |
| 2026-11-23 | Added Client review session (D22). |
| 2026-11-23 | Added Guide (D22); Avatar distinguished from it. |
| 2026-11-23 | Added Display units (D25). |
| 2026-11-23 | Added World scale (D25). |
| 2026-11-23 | Display units extended to bills of materials; added Running foot (D25). |
| 2026-11-23 | Added Measuring tape (D25). |
| 2026-11-23 | Added Interactive tool (D18). |
| 2026-11-23 | Added Calibration (D25). |
| 2026-11-23 | Finish widened to four kinds; added Source scan and Stain (DM-8). |
| 2026-11-23 | Finish: fifth kind, metal. |
| 2026-11-24 | Added Setting-out, Module, Counting rule; Shortlist with targets; Finish kinds exposed and glaze. |
| 2026-11-24 | D26: Step narrowed to a unit within a phase; Gate gains its kinds; Checkpoint distinguished from the harness's state; added Workflow definition, Workflow run, Phase, Step kind, Step cycle, Check, Check result, Caveat, Decision, Pointer, Correction, Audit, Variant, Step record. |
| 2026-11-24 | Added Project agent (D28). |
| 2026-11-24 | Added Consumer; Client viewer is the consumer's (D28). |
| 2026-11-24 | Added Guided chat, Asset browser; Designer edition through them (D22). |
| 2026-11-24 | Added Project Environment; Guided chat follows the workflow and guides the design (D22). |
| 2026-11-24 | Added Project type, Project template (D30). |
| 2026-11-24 | Added Suggestion (D22). |
| 2026-11-24 | Suggestion available everywhere; added To-do (FR-WF-15). |
| 2026-11-24 | Added Checklist; To-do seeded from it. |
| 2026-11-24 | Added Plan onboarding; first phase renamed from Intake. |
| 2026-11-24 | Setting renamed Conditions, so that Settings names the menu (owner); added Settings. |
| 2026-11-24 | Element widened to every bounded unit and its lesser primitives; added Label (D31). |
| 2026-11-24 | Added Product class (D32); Form, Material, Build-up, Texture, Aspect (DM-10); Finish, Source scan reworded. |
| 2026-11-24 | Added Workspace, Workspace command, View, Editor, Interaction event, Clip, Palette; Project Environment, Asset browser, Selection, Pointer, Bill of materials (BOM) sharpened (D22). |
| 2026-11-24 | Rule 7: the language is the schema. |
| 2026-11-24 | Added Drawing sheet, Data table, Feature group and Model inventory (the building from CAD, D33; CR-PRT-003's gap analysis); Asset browser restated as the central feature (D40). |
| 2026-11-25 | Added Agent role, Skill; Project agent is the orchestrator (D43). Added Human-use check, Check figure, Widening survey (D42). |
| 2026-11-26 | Added Authoring skill, Project tool (D44), Product catalogue (D45), Size source (D42). |
| 2026-11-26 | Added Animatable, Motion definition; Motion table kept with the product (D46). |
| 2026-11-28 | Added Props and decoratives; the classification's tenth branch (D47). |
| 2026-11-29 | Added Fitted and loose, Asset pack (D48); Version, Product variant (*proposed*, kept apart from Variant), Finish option, Asset class, Anchor (D49). |
| 2026-11-29 | Added Layer block; the catalogue organised by room type (D50). |
| 2026-11-29 | Added Base layer, Material layer, Render layer; Aspect retired, its sets moved into layers (D51). |
| 2026-11-29 | Added Attribute graph (D52). |
| 2026-11-29 | Added Maintenance agent (D55). |
| 2026-11-29 | Added Shared catalogue, Maker integration (D56). |
| 2026-11-29 | Added Domain, Base model, Subdomain, Engine, Catalogue engine: the architecture's growth terms are part of the ubiquitous language (owner). |
| 2026-11-29 | Added Composite product (D49). |
| 2026-11-29 | Added Maker's series; Placement may nest; Composite product by function (D58). |
| 2026-11-30 | Added Hardware, Fixing set, In use and offered, Origin (D59). |
| 2026-11-30 | Added Fixture, Fitting; Hardware narrowed; Props and decoratives renamed Decor and accessories (D47, D59). |
| 2026-11-30 | Work-contract role renamed Trade; Trade, Subdomain and branch kept apart (D60). |
| 2026-11-30 | Added Carpentry (Joinery renamed), Cut list; Trade's bill of materials across its subdomains (D61). |
| 2026-11-30 | Composite product tied to the *contains* relation; the four relations between products named (D62, Architecture A8). |
| 2026-11-30 | The pilot's definitions adopted (DN-013 §3): Fixture, Fitting, In use and offered, Origin, Decor and accessories, Fixing set reworded; added Fastener, Mounting fitting, Purpose-made fitting, Door and window fitting, Cabinet fitting, Maker, Default set, Stand-in, Geometry source; Version sharpened (D63). |
| 2026-11-30 | Added Cut-ready, Panel; Cut list and Geometry source sharpened (D64). |
| 2026-11-30 | Added Configuration, Motion group; Asset pack widened to one configuration of any product; Option holds a configuration (D65). |
| 2026-11-30 | Added Storage cabinet; Maker's series covers own designs, aliases Product line and Range (D66). |
| 2026-11-30 | Added Setting, Weather rating, Exterior area, Exterior surface (D67). |
| 2026-11-30 | Added Utilities, Utility; Services and Lighting retired as branches (D68). |
| 2026-11-30 | Finish reworded as an attribute; added Finish record, Finish catalogue, Building element (D69). |
| 2026-11-30 | The classification by D62's relations (D70): Fixture and Fitting also roots; Carpentry, Utilities, Hardware no longer branches; Utility a layer; added Equipment; Storage cabinet and the fitting classes moved. |
| 2026-11-30 | Layer: a trade's view of the catalogue (a selection and its attributes); Utility reworded (D71). |
| 2026-11-30 | Narrowed to the latest definitions (owner): added Classification, Branch, Is a, Has layer, Placed in, Contains, Information layer; Product class renamed Class; Layer, Layer block, Subdomain, Trade, Product, Catalogue, Fitted and loose, Fixture, Fitting, Decor and accessories, Attribute graph, Asset browser, Material and Render layers rewritten; Hardware and Utilities removed (aliases only) (D70, D71). |
| 2026-11-30 | Trade widened (professions; synonym *profession*); added Trade agent; Step names its agents and skills (D72). |
| 2026-11-30 | Workflow definition and Workflow run: registered and ordered on Nai (D73). |
| 2026-11-30 | Added Duration class (D76). |
| 2026-11-30 | Blender removed from the pipeline (D78): Render, Render layer, Checkpoint and the systems' lists reworded. |
| 2026-11-30 | Added Cabinetry, Vanity unit, Bathroom accessory, Ladder chassis; Storage cabinet and Carpentry reworded (D79). |
| 2026-11-30 | Added Property; Placed in and Contains sharpened; Fixtures gains Mirrors (D80). |
| 2026-11-30 | Added Space (D81). |
| 2026-12-01 | Added Stone (D82). |
| 2026-12-01 | Added Finish set, Slot role, Swatch scale (D83). |
| 2026-12-01 | Added Handrail, Guard rail; railing a product, out of Structure (D84). |
| 2026-12-01 | Added Connected to, Pipework, Drainage (D85). |
| 2026-12-01 | World builder spans CAD and Unreal; In use is per project (D86). |
| 2026-12-01 | Motion table: the metadata the World builder generates kinematics code from; World builder holds the world's metadata terms (D86). |
| 2026-12-01 | Added World state, Catalogue workflow (D87, D88). |
| 2026-12-01 | Semantic search sharpened (D90); added Embedding anchor (D91). |
| 2026-12-01 | Added Canonical vocabulary, Source mapping (D92). |
| 2026-12-01 | Added Build stamp (D94). |
| 2026-12-01 | Added Model integrity check (D95). |
| 2026-12-01 | Added Drawing review, Source finding (D96). |
| 2026-12-02 | Added Grille, Operation, Fabrication list, Weld schedule; the metal fabricator a trade; Motion group and Motion definition: each group on its own input (D97). |
| 2026-12-02 | Added Fabrication drawing; Trade: the steel fabricator and the aluminium fabricator; Fabrication list widened (D98). |
