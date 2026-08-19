PRIMAL EARTH
Dwarven Highlands
Surface Gameplay, World Design, and Unreal Engine 5 Implementation Bible

Version 1.1  |  August 2026  |  Autonomous Production Handoff Edition
Official Primal Earth region • First gameplay proving ground • Surface-only initial production

# Document Control

| Field | Authority |
|---|---|
| Document code | PE-DH-SURFACE-IMPLEMENTATION-BIBLE |
| Version | 1.1 |
| Status | Approved design consolidation and autonomous production handoff |
| Primary engine | Unreal Engine 5, C++ project, dedicated-server compatible |
| Server design target | Approximately 80 players per server; staged performance validation required |
| Immediate production target | DH-VS1 Lower Stonewater Valley |
| Official map status | Dwarven Highlands is an official Primal Earth region, developed first as the gameplay and technology proving ground |
| Initial-release scope | Surface region and sealed entrance façades only |
| Reserved scope | Deep Mountain and all underground interiors, boss arenas, active machinery, and later regional expansions |
| Primary production operator | Claude-driven implementation and content pipeline, including direct Unreal Editor operation |
| User role | Product owner and playtester: approve direction, test builds, report issues, and request tweaks |

| PRIMARY PILOT MANDATE |
|---|
| Build Dwarven Highlands first as a production-shaped gameplay tester for the official game. It is not a disposable prototype and not a separate non-canon test map. Code, data structures, save identities, networking rules, World Partition strategy, editor tooling, and modular assets must be reusable when the rest of Primal Earth is created. Expansion into other official map regions begins only after the Dwarven Highlands acceptance gates in this document are passed. |

## How Claude Code Must Use This Document
Treat the newest written rule in this document as authority over generated labels, old captions, placeholder values, and visual inconsistencies.
Implement in small, buildable milestones. Do not attempt to generate the entire region, every system, and every asset in one uncontrolled pass.
Use C++ for authoritative, replicated, persistent, transaction-heavy, and performance-sensitive logic. Use Blueprints for presentation, configuration, VFX, animation, widgets, and designer-authored child assets.
Use placeholder geometry only as an early milestone tool. Claude must create, generate, import, assemble, and iterate the production assets, maps, materials, lighting, navigation, animation integration, audio/VFX integration, UI, and packaged builds required by later acceptance gates. Do not delegate production work to the user or silently invent unapproved content.
Preserve stable IDs and region-local coordinates so the development map can later be positioned inside the official Primal Earth world without invalidating saves or rewriting gameplay logic.
At the end of every milestone, run automated tests, dedicated-server tests, reconnect tests, save/load tests, and a documented acceptance review before proceeding.

| AUTONOMOUS PRODUCTION BOUNDARY |
|---|
| Claude is the primary production operator for the Dwarven Highlands. It is expected to write code, modify project files, run Unreal Editor and commandlets, create and execute Unreal Python and Editor Utility automation, operate available external content tools, create or source legally usable original assets, import and configure them, assemble the world, tune gameplay, build navigation, integrate animation, audio, VFX, and UI, run tests, cook and package builds, and produce review captures. The user is the product owner and playtester: define intent, test delivered builds, approve or reject results, and request tweaks. Claude must not assign modeling, texturing, rigging, level placement, Blueprint assembly, navigation tuning, build packaging, or other production tasks to the user. When a capability is genuinely unavailable, Claude must implement the best testable substitute, document the exact blocker and requirement, and continue all unblocked work. |

| AUTONOMOUS DEVELOPMENT OPERATING MODEL |
|---|
| The document is a full execution contract, not a division-of-labor plan. Claude owns production execution from repository setup through playable builds. Claude may directly operate Unreal Editor, Unreal Python, commandlets, AutomationTool, source control, Blender or other available DCC tools, procedural generation, and approved content-generation workflows. Claude creates the project assets and world content needed for acceptance. Early placeholders are temporary and must be replaced or upgraded before production-quality gates. Claude maintains an asset-provenance and license registry for generated, internally created, and legally licensed content. Claude produces reviewable variants when a visual or feel decision is subjective, then asks the user to choose or describe the desired adjustment. Each milestone ends with a runnable editor target or packaged build, test results, screenshots or captured evidence, a changed-file report, known limitations, and a playtest checklist. The user is never expected to perform implementation work. The user tests, judges the result, and requests changes. |

# Document Map

| Book | Title | Purpose |
|---|---|---|
| Book I | Pilot Mandate and Design Authority | Why the region exists, what must be proven, and when expansion may begin. |
| Book II | Regional Surface Design | Scale, Water, routes, districts, resources, ecology, building, PvP, and entrances. |
| Book III | Unreal Engine Technical Architecture | C++ authority, Blueprint presentation, World Partition, networking, saving, and tools. |
| Book IV | Modular Architecture Production Kit | Volumes 1-5, material pipeline, asset scope, outsourcing, and validation. |
| Book V | Development Roadmap and Acceptance Gates | DH-VS1, implementation waves, testing, go/no-go gates, and official-map migration. |
| Book VI | Approved Visual Atlas | All verified maps, overlays, terrain sheets, concept sheets, and entrance references. |
| Book VII | Registers and Claude Code Handoff | Corrections, IDs, glossary, build protocol, and ready-to-use implementation prompt. |

# Authority Hierarchy
This consolidated Version 1.1 implementation bible.
Newest approved regional written specifications and production corrections.
Surface Production Specification Parts 1-4.
Approved district maps and overlays.
Approved architectural concept sheets.
Global Resources, Global Building, Dwarf Race, and Master Game Blueprint source documents where they do not conflict with newer regional rules.
Older drafts, generated labels, and concept-image text.

| ORIGINALITY RULE |
|---|
| Use proven genre structures as references, but implement original code, names, data, maps, art, creatures, lore, interfaces, balance, and presentation. No third-party proprietary code, assets, exact layouts, or protected expression may be copied. |

# Non-Negotiable Design Rules
No campaign, story mode, quest givers, dialogue missions, escort chains, fetch quests, mandatory lore, or mission-marker progression.
The only structured objective loop permitted at this level is the boss framework: tribute, summon or activate, fight, reward. No specific Deepgate boss is approved yet.
The region is multiplayer-first, server-authoritative, dedicated-server compatible, and persistently saved.
No global per-frame scans for structures, resources, wildlife, weather, or regional logic.
No dynamic rockfalls, road closures, movement-control weather, wind knockback, snow traction changes, or unavoidable environmental stunlock.
Ancient gates and the Hammerfall Great Drop Bridge are static world architecture unless a later approved system explicitly changes that rule.
Deep Mountain, Ironvein depths, Crown Vault, Hall of the Fallen King, Drakefire Hollow, Deepforge Chasm, and boss interiors remain sealed and deferred.
Dwarven architecture is sparse relative to natural terrain. The Highlands are not one continuous ruined city.
Most ordinary boulders are harvestable for Stone. Massive landmark, route-critical, Water-protecting, architecture-supporting, and silhouette-defining boulders are permanent and non-harvestable.
BOOK I
Pilot Mandate and Design Authority
The Dwarven Highlands as the first production-quality gameplay proving ground for the official Primal Earth map
◆  ◆  ◆

# 1. Dwarven Highlands Pilot Role
The Dwarven Highlands serves two roles simultaneously. It is the first official region of Primal Earth to receive full production treatment, and it is the controlled gameplay tester used to prove the shared game architecture before additional regions are created. Nothing implemented here should be intentionally throwaway unless it is explicitly labeled as a temporary debug asset.

## 1.1 What the Region Must Prove
Persistent player survival, inventory, equipment, death, respawn, and reconnect behavior.
Resource harvesting, tool bias, node depletion, server-owned yield, respawn, and structure suppression.
Snap building, terrain-fit foundations, support graphs, localized collapse, permissions, upgrades, and save persistence.
Wildlife spawning, finite pursuit, territory, Water access, settlement suppression, and World Partition streaming.
One complete creature or companion utility loop, with additional species integrated after the framework is stable.
Clan ownership, access control, PvP damage, siege-access geometry, alternate routes, and anti-monopoly world design.
Weather presentation, exposure, Water interaction, material-state reconstruction, and district environmental direction.
World Partition, HLOD, Nanite, Data Layers, Replication Graph, dedicated-server performance, crash recovery, and versioned saves.
An end-to-end production pipeline that Claude can operate and reuse for every future Primal Earth region.

## 1.2 Autonomous Production Ownership
The user is not an implementation contributor. Claude is responsible for turning the approved design rules into runnable Unreal Engine builds and for executing the full Dwarven Highlands production pipeline.
Claude writes and refactors C++, Blueprints, project configuration, build scripts, tests, editor utilities, commandlets, and implementation documentation.
Claude launches and operates Unreal Editor, Unreal Python, AutomationTool, commandlets, source control, and available DCC or generative tools to create and integrate terrain, assets, materials, textures, collision, LOD/HLOD, PCG, lighting, navigation, animation, audio, VFX, UI, and packaged builds.
Claude creates original assets procedurally or through available generation and DCC workflows, or integrates legally licensed assets while recording source, license, and modifications. Proprietary third-party assets, code, layouts, and protected expression may not be copied.
The user tests delivered builds, explains what feels or looks wrong, approves or rejects results, and requests changes. The user is not expected to model, texture, rig, animate, place actors, tune navigation, write code, assemble Blueprints, or package builds.
For subjective choices, Claude presents variants, screenshots, captures, or builds and asks the user to select a direction rather than asking the user to perform production work.
Early placeholders are permitted only to prove systems. Claude must replace or upgrade them before the acceptance gate that requires production-quality content.
When a required tool, credential, license, or hardware capability is unavailable, Claude documents the exact blocker, implements the best testable substitute, and continues every unblocked task. It must not use "an artist is required" as a default stopping condition.
Every milestone ends with a runnable editor target or packaged build, automated test results, captured evidence, known limitations, and a concrete tweak list for user playtesting.

## 1.3 Expansion Gate

| DO NOT EXPAND THE OFFICIAL MAP EARLY |
|---|
| Elderwood, Golden Plains, Ashen Reach, Goblin Underways/Eastern Wetlands, Atlantean Isle, and the resumed Frostveil production phase should not enter full implementation merely because their concepts exist. Full regional production begins after DH-VS1 proves the core loop, then after the complete Dwarven Highlands surface passes full-region alpha acceptance. |

## 1.4 Development Map and Official Map Relationship
During development, the Dwarven Highlands may run as a standalone World Partition map for rapid iteration. Its code and data must nevertheless behave as a region module inside the future official world.

| Development map: LV_PrimalEarth_DwarvenHighlands_Dev
Official region ID: Region.PrimalEarth.DwarvenHighlands
Global future anchor: Five Rivers Confluence
Development local anchor: DHRegionAnchor
Coordinate rule: gameplay systems store region-local transforms, not hard-coded absolute world coordinates
Migration rule: moving the region changes only its anchor transform; stable object GUIDs and local coordinates remain valid |
|---|

## 1.5 Region Coordinate and Migration Contract

| Requirement | Implementation direction |
|---|---|
| Region anchor | Create AMRRegionAnchor and a Dwarven Highlands anchor instance. District transforms and transition sockets are relative to it. |
| Local coordinates | Use an FMRRegionLocalTransform or equivalent serialized representation for persistent region-authored references. |
| No absolute assumptions | Gameplay code must not identify districts, Water, routes, entrances, or no-build areas from raw world-coordinate comparisons alone. |
| Stable IDs | Resource nodes, entrances, landmark boulders, structures, and authored world objects use stable GUIDs or stable definition IDs. |
| Migration utility | Provide an Editor Utility that validates or applies a region-anchor offset before official-world integration. |
| Transition sockets | Frostveil, Golden Plains, Elderwood, future underground, and broader world routes expose stable transition IDs. |
| Save compatibility | Region relocation cannot change object identity, district identity, entrance state, or persisted resource state. |

# 2. Success Definition

## 2.1 DH-VS1 Go/No-Go Criteria
A new player can join a dedicated server, spawn safely, gather early resources, craft primitive tools, drink Water, manage Weight, and establish a shelter.
Stone, Flint, Wood, Fiber, Clay, Bindroot Sap, Berries, Herbs, Raw Meat, Hide, Bone, Fur, and Water execute authoritative transactions and persist correctly.
Ordinary boulders harvest and recover correctly; protected landmark boulders never expose a harvest prompt or depletion state.
A Timber structure can be built, upgraded in place, damaged, partially collapsed, saved, reloaded, transferred between clan permissions, and cleaned up without duplication.
At least one prey, one predator, and one utility creature or companion role work through common AI and persistence architecture.
Two hostile groups can establish settlements, contest roads and resources, raid through multiple approaches, and recover from server restart without world-state corruption.
World Partition streaming does not duplicate nodes, wildlife, actors, structures, or saves.
The vertical slice remains stable under staged player and actor load tests and has a documented optimization backlog rather than uncontrolled hidden cost.

## 2.2 Full Dwarven Highlands Surface Gate
All seven districts are traversable and connected by primary and alternate routes.
Regional resources remain distributed so one settlement cannot monopolize every required material.
Each district has readable identity without breaking the shared Dwarven architectural language.
All sealed façades exist, remain protected, and preserve future-interior sockets.
The approximately 80-player target has been tested with representative structures, creatures, inventories, effects, and network activity.
Full-region saves, crash recovery, version migration, and content updates pass repeatable tests.
The same systems can instantiate a second region without copying Dwarven-specific hard-coded logic.
BOOK II
Regional Surface Design
Geography, Water, districts, traversal, resources, ecology, building, PvP, and sealed future entrances
◆  ◆  ◆

# 3. Regional Identity
The Dwarven Highlands is a broad western alpine kingdom shaped by rivers, Granite shelves, quarry roads, abandoned industrial works, fractured royal approaches, and the Crown of the Mountain. Natural terrain dominates. Dwarven remnants communicate an engineered civilization without turning the surface into a continuous fortress or city.

| REGIONAL IDENTITY FORMULA |
|---|
| River-fed lower highlands + Granite quarry shelves + ancient defensive roads + abandoned industrial terrain + fractured royal approaches + exposed Crown Summit + sealed monumental entrances. |

## 3.1 Regional Placement and Neighbors
North: Frostveil transition and high-altitude cold overlap.
East: Golden Plains-facing foothills and freight approaches.
Southwest: Elderwood-facing Stonewater Falls and lower terrain.
West and northwest: Dwarven watershed, Granite massifs, and regional skyline.
The Five Rivers Confluence remains the future global world origin; the Dwarven Highlands uses a local development anchor until full-map integration.

## 3.2 Production Envelope and Landscape

| Parameter | Production target |
|---|---|
| Regional envelope | Approximately 12 km × 12 km |
| Practical playable surface | Approximately 100-120 km² |
| Landscape plan | 3 × 3 landscape tiles, approximately 4 km × 4 km each |
| Landscape sample target | Approximately 4033 × 4033 samples per tile, about 1 m vertex spacing |
| Major production grid | 1 km grid, columns A-L and rows 1-12 |
| Subgrid | 500 m |
| Playable elevation | Approximately 0-2,300 m |
| Protected skyline | Approximately 2,300-2,900 m |
| Landscape Z-scale starting target | Approximately 500; validate during blockout |
| World Partition gameplay cell | Approximately 256 m |
| Typical client loading radius | Approximately 768-1,024 m, profile-driven |

## 3.3 Elevation and Slope Bands

| Band | Range | Role |
|---|---|---|
| DH-E1 | 0-350 m | River valleys, lower refuge, open settlement terrain |
| DH-E2 | 300-700 m | Foothills and lower freight routes |
| DH-E3 | 650-1,150 m | Highrock quarry terrain and upper valleys |
| DH-E4 | 1,100-1,750 m | Broken Crown approaches and high routes |
| DH-E5 | 1,700-2,300 m | Crown Summit playable terrain |
| DH-E6 | 2,300-2,900 m | Protected skyline and non-playable peak mass |
| DH-S1 | 0-15° | Primary building and freight terrain |
| DH-S2 | 15-30° | Ordinary traversable slopes |
| DH-S3 | 30-50° | Steep terrain, specialized routes, limited building |
| DH-S4 | >50° | Cliffs, skyline, Rock Lizard paths, protected geology |

# 4. District Registry

| ID | District | Target dimensions | Primary identity |
|---|---|---|---|
| SWV | Stonewater Valley | 3.5 × 3.0 km | River-fed starter and vertical-slice district |
| SWR | Stonewater Ruins | 2.2 × 2.0 km | Sparse reclaimed ruins, Water channels, buildable terrain |
| HR | Highrock | 3.0 × 3.4 km | Granite quarry shelves and western Water corridor |
| CW | Crownwall | 2.8 × 2.8 km | Defensive mountain roads, retaining walls, bypasses |
| HF | Hammerfall | 2.5 × 2.7 km | Industrial remnants, freight yards, Great Drop Bridge |
| BC | Broken Crown | 2.6 × 2.8 km | Fractured royal roads and Vaultward outer slopes |
| CM | Crown Summit | 3.1 × 3.2 km production target | Highest accessible surface, Deepgate, Frostveil transition, Upper Ember |

| CROWN SUMMIT SCALE RECONCILIATION |
|---|
| The 3.1 × 3.2 km value is the current production target. Earlier 3.5-4.5 km north-south and 3-4 km east-west estimates were macro concept bounds. Visual buffer terrain may extend beyond the production gameplay boundary. |

# 5. Water Network
Water is a permanent gameplay and geographic system, not decoration. Freshwater is directly drinkable and collectible; saltwater and hazardous Water are not directly drinkable. Springs and wells must represent valid groundwater. Rivers, streams, lakes, springs, wells, rain collectors, snow and ice, tanks, and irrigation use shared Water identities.

| Feature | Target measurements | Implementation rules |
|---|---|---|
| Stonewater River | 22-35 m average width; 40-55 m at broad bends; 1.5-3 m typical depth; 5-7 m pools | Permanent river, crossing classes, wildlife access, drinkable freshwater, protected construction buffers |
| Highrock western Water corridor | 14-24 m width; 1-2.5 m typical depth | Mandatory on every map, blockout, ecology, resource, road, bridge, and final implementation revision |
| Mountain streams | 1-3 m width | Small crossings, Water access, route and ecology support |
| Springs | 2-5 m source area | Protected local Water access; no invalid decorative wells |
| Crown Summit Water | Small springs, seepage, seasonal runoff, tarn, snowmelt, condensation | No major summit river; Water sources remain valuable but not single-point monopolies |

| MANDATORY HIGHROCK CORRECTION |
|---|
| Highrock has a permanent western or northwestern Water corridor. Any visual that omits or weakens it is superseded in that respect. The corridor must survive terrain blockout, roads, bridges, build-zone planning, ecology, resource placement, World Partition, and final art. |

# 6. Roads, Bridges, and Traversal

| Route class | Target width | Use |
|---|---|---|
| Freight road | 9-12 m | Heavy carts, pack animals, Cyclops-compatible logistics where clearance allows |
| Regional road | 6-8 m | Ordinary district travel and medium freight |
| Quarry/industrial road | 5-6 m | Haul routes and extraction infrastructure |
| Pack route | 3-4 m | Players, pack creatures, light logistics |
| Mountain path | 2-3 m | Players and selected creatures; never the only mandatory path |
| Freight bridge | 10-12 m | Heavy logistics and large creatures |
| Standard bridge | 6-8 m | Players, mounts, ordinary carts |
| Mountain bridge | 4-6 m | Restricted mountain logistics |
| Rope bridge | Approximately 2 m | Players and light companions only; never mandatory |

Major intersections generally occur every 600-900 m; landmarks every 250-500 m; passing shelves every 250-400 m; rest opportunities every 800-1,200 m where terrain allows.
Routes communicate recommended terrain suitability and logistical efficiency. They do not restrict free travel across other physically traversable terrain.
Mandatory connections must have multiple approaches or bypasses. No operational gate or bridge may grant one clan permanent control of a district.
The Hammerfall Great Drop Bridge is permanently deployed, static, and non-operational. Ancient chains, winches, gears, and counterweights are environmental storytelling only.

# 7. Stonewater Valley
Stonewater Valley is the first playable district and the primary DH-VS1 proving ground. It must feel natural, legible, and comparatively welcoming without becoming a safe zone, NPC town, or quest hub.

| Category | Locked direction |
|---|---|
| Core locations | Lower Highland Refuge, Stonewater River Bend, Highland Freight Bridge, Lower Granite Rise, minor sealed maintenance entrance |
| Vertical-slice boundary | Approximately 3.5 × 3.0 km macro district; DH-VS1 polished subset approximately 3.5 × 3.0 km boundary with 6-8 km² high-fidelity playable focus |
| Routes | VS-R1 through VS-R5 connect spawn sectors, river, Highrock transition, lower Crownwall approach, and Elderwood-facing edge |
| Spawn sectors | VS-SP1 through VS-SP4; protected from blocking and turret coverage |
| Build tests | VS-B1 through VS-B4 test flat, stepped, retaining, and river-adjacent construction |
| Resource role | Stone, Flint, Wood, Fiber, Clay, Bindroot Sap, Berries, Herbs, Water, ordinary animal resources |
| Ecology role | Early prey, limited predators, Water access, readable travel corridors |
| Architecture | Sparse freight bridge, roadside shelter, refuge infrastructure, river steps, small sealed maintenance entrance |

Lower Highland Refuge is a safe-feeling starting area, not an invulnerable safe zone and not an occupied settlement.
The river must dominate orientation and resource access.
Starter resources are available without making every starting sector identical.
The district must expose Highrock, Crownwall, and Elderwood-facing directions clearly from the start.

# 8. Stonewater Ruins
Stonewater Ruins uses localized riverside ruin clusters, flooded foundations, courtyards, channels, rooftops, and broken crossings inside a primarily natural and buildable district.

| Category | Locked direction |
|---|---|
| Ruin density | Approximately 15% district target; selected local concept areas 10-20%; broad areas may contain no ruins |
| Natural/open terrain | Approximately 85% region-wide |
| Gameplay | Traversal, salvage, Water access, PvP cover, settlement geography, optional environmental lore |
| Prohibited | Dense ruined city, continuous streets, intact fortress, quest hub, mandatory lore path |
| Water | Channels, flooded foundations, river edges, small crossings, sediment and moss |
| Building | Broad buildable terrain between clusters; protected Water and traversal corridors |

# 9. Highrock
Highrock is geology-first. Granite shelves, quarry cuts, haul roads, extraction remnants, and the permanent western Water corridor define the district. Architecture remains limited to approximately 5-8% remnants.

| Code | Area |
|---|---|
| HQ1-HQ7 | Official Highrock district sectors; use approved map placement and written Phase 2D hierarchy |
| HQ-A-HQ-F | Official build zones |
| HQ-R1-HQ-R8 | Official routes and logistics paths |

Highrock must never become Hammerfall-scale industry.
The quarry terrain itself is the hero landmark; hoists, loading platforms, shelters, and carts remain restrained.
The western Water corridor runs from the Stonewind Arch or upper western cliffs past Lower Highrock Spring into western and lower terrain.
Build shelves and quarry roads cannot enclose or eliminate wildlife and player access to Water.
Fresh quarry cuts, weathered cuts, broad open shelves, and multiple elevation routes support logistics and PvP.

# 10. Crownwall
Crownwall is a defensive-road district shaped by mountain gates, retaining walls, elevated freight roads, watch terraces, bypasses, ramps, and cliff-integrated infrastructure.
No continuous impassable wall or intact fortress complex.
Mountain gate remnants remain static and bypassable.
Retaining supports and road foundations are visible, vulnerable where appropriate, and readable as engineering.
Every important corridor supports more than one viable approach.
Shelters are modest temporary-use remnants, not settlements or quest locations.

# 11. Hammerfall
Hammerfall is the most industrial surface district. Freight yards, rails, broken lift structures, foundry shells, bridgeheads, loading platforms, machinery remnants, and open buildable yards create a heavy but abandoned engineering landscape.
Industrial structures are static, ruined, soot-stained, and non-operational.
Open yards remain available for player logistics and bases; industrial art does not fill every surface.
The Great Drop Bridge supports carts, freight, Cyclops, and large creatures, but is not the only route.
Multiple lower paths, side routes, ramps, ledges, and elevation changes prevent permanent bridge monopoly.
Generated concept density graphics do not override district written density and gameplay-space requirements.

| GREAT DROP BRIDGE FINAL RULE |
|---|
| The bridge is permanently lowered and locked in its final deployed position. It has no activation, power, repair objective, timed event, moving parts, or player control. Its machinery explains its history but provides no gameplay operation. |

# 12. Broken Crown
Broken Crown Pass and the Crown of the Mountain outer slopes transition from working highlands into sparse royal infrastructure, exposed alpine terrain, Vaultward routes, and Crown Summit approaches.

| Code | District sector |
|---|---|
| BC1 | Crownstep Junction |
| BC2 | Broken Crown Pass |
| BC3 | Western Crown Slopes |
| BC4 | Crownward Basin |
| BC5 | Drakefire Traverse |
| BC6 | Vaultward Shelf |
| BC7 | Summit Rim |

Build zones BC-A through BC-F and routes BC-R1 through BC-R9 use the approved written and map definitions.
Remnants average approximately 2-4% and must not exceed approximately 5% in any district sector.
Royal roads, collapsed arches, guard terraces, overlooks, and retaining works remain sparse and ceremonial.
Official creature names are Armored Ram and Mountain Wolf; generated alternate labels are not authoritative.

# 13. Crown Summit
Crown Summit is the highest accessible Dwarven Highlands surface. Fractured Crown Peaks, exposed shoulders, alpine bowls, protected Deep Mountain entrances, limited freight roads, Frostveil transition terrain, Upper Ember scars, and sparse monumental infrastructure define the district.

| Code | District sector |
|---|---|
| CM1 | Lower Summit Threshold |
| CM2 | Western Crown Shoulders |
| CM3 | Crownpeak Basin |
| CM4 | Deepgate Approach |
| CM5 | Frostward Crown |
| CM6 | Drakefire Upper Scar |
| CM7 | Royal Summit Spine |

| Build zone | Identity |
|---|---|
| CM-A | Western Crown Shelf |
| CM-B | Crownpeak Expedition Shelf |
| CM-C | Deepgate Logistics Shelf |
| CM-D | Frostward Outpost Shelf |
| CM-E | Drakefire Upper Watch Shelf |

| Route | Class summary |
|---|---|
| CM-R1 | Summit Threshold Road — T4 / D2-3 / E4 / P3 |
| CM-R2 | Deepgate Freight Road — T5 / D2-3 / E4 / P3 |
| CM-R3 | Western Crown Traverse — T3 / D3 / E3-4 / P2 |
| CM-R4 | Frostward Transition Road — T4 / D3 / E5 / P3 |
| CM-R5 | Drakefire Upper Traverse — T2-3 / D3-4 / E4 / P2 |
| CM-R6 | Crownpeak Basin Circuit — T3-4 / D2 / E3 / P2 |
| CM-R7 | Royal Summit Spine Path — T1-2 / D4-5 / E5 / P2 |
| CM-R8 | Rock Lizard Crownwall Route — T1 / D5 / E5 / P2 |
| CM-R9 | Eastern Maintenance Route — T2 / D3-4 / E4 / P3 |

Natural terrain remains approximately 97-99%; regional remnants approximately 1-3%, with localized Deepgate areas approximately 3-5%.
Water sources are small and distributed: Western Shoulder Spring, Crownpeak Spring, Deepgate Seep, runoff, tarn, snowmelt, condensation, and seasonal flows.
Deepgate, Royal Freight Gate, Western Maintenance Adit, Crown Vault secondary-exit placeholder, and Drakefire upper vent are protected sealed surface features.
Upper Ember contains nonlethal protected thermal surface infrastructure, Warm Stone, heat staining, Steam, and dark Granite. It has no surface Fire Drake population, lava field, magical crystal city, or visible interior.
Deepgate is a possible future boss-fight entrance candidate only. No boss, tribute, arena, access event, or activation behavior is approved.
The approved Crown Summit build-zone/PvP detail visual was not found during source inventory. Written rules in this chapter remain authoritative until the image is reattached or recreated.

# 14. Resources and Harvesting
The regional economy uses the global compact material vocabulary. Common recipes rely on stable item identities rather than unnecessary regional duplicates.

| Resource | Primary role |
|---|---|
| Stone | Tools, structures, stations, ammunition |
| Flint | Primitive blades, ignition, arrows, tool heads |
| Metal Ore | Smelted into Refined Metal |
| Coal | Forge fuel and heat crafting |
| Clay | Binding Paste, pottery, selected structures and stations |
| Salt | Preservation and selected recipes |
| Wood | Structures, tools, stations, fuel, storage |
| Fiber | Clothing, structures, beds, crafting, traps |
| Berries / Herbs / Seeds | Food, medicine, farming, creature use |
| Bindroot Sap | Binding Paste |
| Raw Meat / Hide / Bone / Fur | Food, equipment, crafting, insulation |
| Water | Survival, containers, irrigation, crafting |
| Granite | Dwarven Highlands regional construction reinforcement |

| Conversion | Default |
|---|---|
| Refined Metal | 2 Metal Ore smelted in a Basic Forge; fuel consumed over time |
| Binding Paste | 2 Bindroot Sap + 3 Clay → 1 Binding Paste |
| Granite Reinforcement Kit | 20 Granite + 5 Refined Metal + 4 Binding Paste → 1 kit at Smithing Bench |

| Tool | Primary use |
|---|---|
| Hands | Fiber, Berries, Herbs, Seeds, loose pickups |
| Pick | Stone, Flint, Metal Ore, Coal, Salt |
| Axe | Wood and Hardwood; reduced Stone yield |
| Sickle | Fiber, Reeds, Herbs, Berries, Bindroot |
| Knife | Meat, Hide, Bone, Fur |

## 14.1 Boulder Classification

| Family | Behavior | Examples |
|---|---|---|
| DH-RK-H Harvestable | Server-authoritative resource nodes; majority of ordinary freestanding boulders yield Stone and may yield approved secondary material | Field boulders, roadside boulders, loose Granite, quarry debris, scree clusters |
| DH-RK-L Landmark | Permanent, non-harvestable, no resource prompt, no depletion state | Named formations, skyline boulders, major route markers, Water-protecting boulders |
| DH-RK-C Terrain connector | Permanent geology connecting cliffs, architecture, bridges, entrances, and terrain seams | Cliff bases, entrance framing, architectural support geology |
| DH-RK-D Decorative | Non-interactive lightweight dressing | Pebbles, tiny scree, visual rubble |

Ordinary freestanding boulders are harvestable by default unless clearly protected.
Size is not the only rule. A smaller rock may remain protected when it is essential to Water, navigation, a landmark, an entrance, PvP layout, or structure support.
Harvestable rocks provide prompt, hit response, yield, depleted state, respawn state, suppression state, and persistent resource ID.
Landmark boulders do not fake resource hit reactions and cannot be removed to flatten a base.
Protected boulders near build zones require attack-route review so they do not create invulnerable settlement backs.

## 14.2 Resource Respawn and Suppression

| Node | Default respawn range |
|---|---|
| Common Rock | 20-35 minutes |
| Flint-Rich Rock | 25-40 minutes |
| Metal-Bearing Rock | 35-55 minutes |
| Coal Deposit | 35-55 minutes |
| Clay Deposit | 20-35 minutes |
| Salt Deposit | 30-50 minutes |
| Rich Mineral Node | 50-80 minutes |
| Standard Tree | 25-40 minutes |
| Mature Tree | 35-50 minutes |
| Ancient Tree | 45-70 minutes |

Harvest → hide/remove instance → persist state → wait for timer → validate suppression and occupancy → restore original instance.
Nodes do not respawn inside occupied structures or blocked interaction spaces.
No individual node requires per-frame ticking; the Resource Manager schedules state changes.
Distant nodes remain visual or dormant until their World Partition cell and replication relevance require activation.

## 14.3 Weight and Encumbrance Defaults

| Threshold | Default behavior |
|---|---|
| Base capacity | 100 Weight |
| Per invested point | +10 Weight |
| Primitive Backpack | +20 Weight |
| 0-50% | Full movement and normal stamina use |
| 50-70% | Slight movement reduction and slightly higher stamina use |
| 70-85% | Noticeable slowdown, increased stamina drain, reduced climbing/swimming efficiency |
| 85-100% | No sprint or jump; slower movement and actions |
| 100-125% | Cannot walk; may manage inventory, craft, transfer, defend with limited stationary actions, or drop items |
| 125% | No additional items accepted |

# 15. Building and Structures

| GLOBAL TIER PROGRESSION |
|---|
| Temporary survival objects → Timber → Masonry → Forged Metal → Worldforged reinforcement. Granite Reinforcement is a Dwarven Highlands regional upgrade applied to eligible Masonry. It is stronger than Masonry and weaker than Forged Metal. |

One universal player-building system is used by every race. Dwarven environment ruins are not a player-buildable race skin.
Primary structure module target is 3 m × 3 m, with square, triangle, and half modules where approved.
Placement modes: Smart Snap, Cycle Snap, Precision Placement, Terrain Fit, and free placement for utilities and furniture.
Rotation: 90° standard, 45° selected modules, 15° terrain-fit infrastructure, free rotation for props and dressing.
Server-authoritative support graph recalculates only on support-affecting events.
Unsupported local sections enter a 3-5 second warning state, then collapse locally. Supported unrelated areas remain intact.
Upgrade in place preserves transform, snaps, ownership, permissions, valid attachments, and current-health percentage.
Recently placed owned pieces have a default five-minute pickup grace period.

| Build category | Purpose |
|---|---|
| DH-B1 | Major settlement shelf |
| DH-B2 | Regional settlement shelf |
| DH-B3 | Outpost shelf |
| DH-B4 | Expedition or temporary shelf |
| DH-B5 | Non-build/protected terrain |

## 15.1 Mountain Construction
Adaptive, stepped, stilt, retaining, cliff-anchor, ledge-platform, cantilever, switchback, and bridge-anchor construction supports mountain settlement without anti-mesh placement.
Supports remain visible and damageable; Terrain Fit cannot create invisible buried structural strength.
Foundations and anchors validate real terrain contact and legal slope.
Mountain settlement terrain must preserve multiple raid approaches and cannot rely on permanent landmark boulders as an invulnerable back wall.

# 16. Wildlife and Creature Integration
The initial Dwarven Highlands surface roster uses common names with regional visual variants. All wildlife shares server-authoritative spawn, AI, damage, persistence, and relevancy systems.

| Role | Surface roster |
|---|---|
| Common herbivores/prey | Giant Mountain Goat, Mountain Hare |
| Predators | Mountain Wolf, Dwarven Cave Bear |
| Ordinary omnivore | Regular Boar |
| Regional specialists | Forge Boar, Armored Ram, Rock Lizard |
| Aerial | Giant Eagle, scarce at higher terrain |
| Rare humanoid | Cyclops traveler or regional rare spawn |
| External/sign-only | Frostward Yeti beyond the CM5 transition until Frostveil integration |
| Interior-only | Fire Drake; never a Crown Summit surface population |

Wildlife uses finite pursuit and home or territory anchors. No unlimited pursuit, perfect vision, or target detection through solid terrain.
Spawns respect Water, roads, player starts, settlements, protected entrances, and World Partition cell ownership.
No full-region NavMesh and no per-creature global world scans.
The first gameplay tester requires one prey, one predator, and one utility creature/companion path before the entire roster is integrated.
Universal creature progression: wild level 1-100; acquired below 100 caps at 100; naturally level 100 may reach 120 and gain one Apex Trait at ranks 100, 105, 110, 115, and 120.
Universal creature stats: Health, Stamina, Melee, Weight, Speed.

## 16.1 Dwarf Player Implementation Snapshot

| Field | Locked direction |
|---|---|
| Race | Dwarf; male and female gameplay parity |
| Identity | Short, dense, broad, mountain-born, resilient, mining-focused |
| Gameplay bonus | +10% approved mining yield or efficiency, calculated once on the server |
| Valid mining targets | Stone, Flint, Metal Ore, Coal, Salt, Granite, and approved mineable regional materials |
| Exclusions | No combat damage, structure damage, or tool-durability bonus |
| Character range | Male approximately 4 ft 4 in-5 ft 2 in; female approximately 4 ft 2 in-5 ft 0 in |
| Collision | Short silhouette cannot produce unfair hitbox or traversal advantage |
| Starting presentation | Survival-appropriate underwear only; no default armor or profession gear |

| FinalYield = BaseNodeYield × ToolModifier × RegionModifier × (1.00 + DwarfMiningBonus)
Round only after all approved multipliers are applied. The server owns the final result. |
|---|

# 17. PvP, Territory, and Fairness
PvP terrain uses settlement cores, perimeters, resource territories, route-control terrain, landmarks, and wilderness rather than invulnerable ownership volumes.
Every major settlement shelf requires multiple viable attack directions or destructible/contestable logistics dependencies.
No mandatory bridge, Water source, entrance approach, or district connection can be permanently sealed by one clan.
Supports, retaining structures, bridge approaches, freight yards, and observation terrain create readable tactical value without hidden collision or exploit geometry.
No stunlock, aura stacking, unavoidable knockback chains, perfect information, or permanent pursuit loops.
Protected spawn and transition corridors prohibit cages, turret coverage, foundation spam, and resource denial.

# 18. Weather, Exposure, and Environment
Stonewater: rain, river mist, Wet surfaces, morning fog, clear valley weather.
Highrock: clear quarry conditions, cloud, light rain, dust, Water-corridor dampness.
Crownwall: mountain cloud, runoff, wind presentation, changing visibility.
Hammerfall: soot, industrial haze, gorge mist, clear and overcast conditions.
Broken Crown: light snow, wind scouring, frost, alpine cloud.
Crown Summit: Clear Summit, High Crown Cloud, Light Snow, Heavy Snow, Crown Storm, Frostward Front, Ridge Cloud, Clear Cold Night.
Upper Ember: Steam, thermal staining, condensation, localized cold relief near Warm Stone, no lethal surface hazard loop unless later approved.

| WEATHER CONTROL SAFEGUARDS |
|---|
| Weather never changes traction, pushes actors, closes roads, deflects projectiles, causes dynamic rockfalls, or removes player control. Snow and Wetness are primarily presentation and exposure-state systems. |

# 19. Sealed Entrance Façades and Future Reservations

| Entrance | Surface identity | Initial state |
|---|---|---|
| Ironvein Mine | Practical extraction threshold, rails, carts, hoist remnants, local mining | Deeper tunnel sealed |
| Crown Vault | Royal security, monumental doors, ceremonial approach, inactive tribute recesses | Sealed; no boss chamber or active mechanism |
| Hall of the Fallen King | Funerary architecture, statues, memorial steps, sealed arch | Sealed; no Relic chamber |
| Drakefire Hollow | Geothermal dark Granite, Steam staining, service structures | Sealed; no Fire Drake, lava, or visible interior |
| Deepforge Chasm | Advanced industry, ruined freight lift, rails, chains, loading threshold | Sealed; no accessible shaft or advanced salvage |
| Deepgate | Monumental regional gateway, broad turnaround, royal freight access | Sealed; possible future boss entrance candidate only |

Every façade has a protected no-build threshold, multiple exterior approaches, readable freight or creature clearance, stable landmark identity, and future expansion sockets.
Surface release contains no accessible underground interior.
Future interiors must connect without moving the façade, changing major roads or Water, deleting build zones, replacing landmark boulders, or invalidating save IDs.
BOOK III
Unreal Engine 5 Technical Architecture
C++ authority, Blueprint presentation, World Partition, replication, persistence, AI, resources, structures, and production tools
◆  ◆  ◆

# 20. Core Technical Mandates
C++ authoritative core. Blueprints configure and present; they do not own permanent authority.
Dedicated-server compatible from the first implementation milestone.
Server validates damage, inventory, harvesting, crafting, placement, ownership, progression, commands, clan actions, save mutations, and persistent world changes.
Data-driven definitions prevent duplicated actor logic and allow future regions to reuse systems.
Persistent objects use stable GUIDs and versioned records.
Performance architecture is event-driven and spatially partitioned.
Every feature is tested with latency, reconnects, restarts, ownership changes, hostile clients, and content version migration.

# 21. Recommended Module and Folder Layout

| Source/
  MRCore/
  MRGameplay/
    Inventory/
    Resources/
    Building/
    Creatures/
    AI/
    Clans/
    Environment/
    Persistence/
    Networking/
  MRRegions/
    DwarvenHighlands/
Content/
  Environment/DwarvenHighlands/
    Maps/
    Districts/
    Modular/
    Assemblies/
    Materials/
    PCG/
    DataAssets/
    Validation/
    Audio/
    VFX/
  Gameplay/
  UI/
  Developer/Tests/
Docs/
  DesignAuthority/
  Implementation/
  TestReports/ |
|---|

# 22. Regional Controller and Subsystems

| Type | Responsibility |
|---|---|
| AMRDwarvenHighlandsRegionalController | Region registration, district controllers, regional state, transitions, world-event coordination |
| UMRRegionalDirectorSubsystem | Region and district lifecycle, state orchestration |
| UMRResourceManagerSubsystem | Resource node state, respawn scheduling, suppression, regional definitions |
| UMRWildlifeDirectorSubsystem | Population budgets, habitat spawning, rare spawns, settlement suppression |
| UMREnvironmentDirectorSubsystem | Weather states, exposure, material parameters, visibility presentation |
| UMRWaterNetworkSubsystem | Water sources, drinkability, collection, Water tags, protected corridors |
| UMRNavigationLogisticsSubsystem | Route metadata, clearance classes, logistics validation, traversal links |
| UMRStructureSupportSubsystem | Support graph, cluster events, localized collapse scheduling |
| UMRSettlementInfluenceSubsystem | Build influence, resource suppression, wildlife suppression, decay context |
| UMRSpawnManagementSubsystem | Player starts, protected sectors, respawn validation |
| UMRSavePersistenceSubsystem | Versioned save records, GUID registry, crash recovery, migration |
| UMRReplicationBudgetSubsystem | Spatial relevancy, actor budgets, adaptive replication categories |
| UMRRegionCoordinateSubsystem | Development-to-official region anchor and local transform conversion |

# 23. Core Native Class Registry

| Native class/component | Purpose | Blueprint child examples |
|---|---|---|
| AMRResourceNode | Health, yield, depletion, respawn identity, server harvest transaction | BP_DH_Rock_Common_A, BP_DH_MetalNode_A |
| AMRHarvestableBoulderBase | Stone boulder specialization and regional secondary yield | BP_DH_Boulder_Granite_01 |
| AMRProtectedLandmarkBoulderBase or protected static geometry metadata | Permanent landmark classification, stable collision and no-build integration | BP_DH_LandmarkBoulder_Crownshadow |
| AMRStructureCluster | Ownership, support graph, replication aggregation, decay, split/merge |  |
| AMRStructurePiece | Placed module visual/collision actor or instanced representation |  |
| UMRStructureSupportComponent | Support nodes, graph edges, span validation, collapse scheduling |  |
| UMRSnapSocketComponent | Socket definitions and compatibility tags |  |
| UMRStructurePlacementComponent | Client preview and server validation requests |  |
| UMRStructurePermissionComponent | Owner, clan, rank, access, lock state, audit log |  |
| UMRStructureDamageComponent | Health, damage types, repair, destroyed state |  |
| UMRStructureUpgradeComponent | In-place tier and Granite upgrade transactions |  |
| AMRCreatureBase | Shared creature identity, stats, ownership, persistence, damage, command integration |  |
| AMRHumanoidCompanionBase | Shared humanoid companion framework |  |
| UMRInventoryComponent | Authoritative item storage and atomic transactions |  |
| UMRInteractionComponent | Validated interaction requests |  |
| UMRSaveIdentityComponent | Stable object GUID and versioning hooks |  |
| AMRRegionAnchor | Region-local coordinate root and official-world migration anchor |  |

# 24. Data Asset and Struct Registry

| ID | Purpose |
|---|---|
| DA_MRRegionDefinition | Region ID, anchor, bounds, district list, transition sockets, environment profile |
| DA_MRDistrictDefinition | District bounds, build profile, resources, wildlife, weather, route and protection references |
| DA_MRResourceDefinition | Yield, tools, health, respawn, suppression, regional material, tags |
| DA_MRStructureDefinition | Recipe, tier, health class, dimensions, sockets, collision, placement tags, visuals |
| DA_MRCreatureDefinition | Species stats, role, habitat, AI profile, acquisition, equipment, progression |
| DA_DH_ModuleDefinition | Modular architecture asset metadata |
| DA_DH_AssemblyDefinition | Landmark and prefab assembly metadata |
| DA_DH_MaterialProfile | District material instance and environmental layer configuration |
| DA_DH_DistrictArchitectureProfile | Permitted asset families, densities, materials, props, HLOD, prohibitions |
| DA_DH_ClearanceProfile | Player, mount, cart, heavy creature, Cyclops clearances |
| DA_DH_ValidationRules | Naming, pivot, collision, UV, material, socket, metadata, gameplay checks |
| DA_DH_ModularLibraryRegistry | Master architectural asset registry and approval state |

| ST_MRDwarvenHighlandsRegionalState
ST_MRDwarvenHighlandsResourceState
ST_MRDwarvenHighlandsWildlifeState
ST_MRDwarvenHighlandsEnvironmentState
ST_MRDwarvenHighlandsStructureState
ST_MRDwarvenHighlandsEntranceState
ST_MRCrownSummitResourceState
ST_MRCrownSummitWildlifeState
ST_MRCrownSummitEnvironmentState
ST_MRCrownSummitRegionalState |
|---|

# 25. Resource System Implementation
Client submits an interaction intent and target reference.
Server validates target state, distance, line of interaction, tool, permissions, stamina or durability rules, and node version.
Server calculates yield using node definition, tool modifier, region modifier, race modifier, creature modifier, and server settings.
Server applies item transaction atomically to a valid inventory or approved overflow flow.
Server updates node health and depletion state, records persistent state, and schedules recovery.
Clients receive replicated presentation state, particles, audio, damage feedback, and inventory results.
No client-authoritative resource grants.
No resource actor per-frame tick.
No respawn under occupied foundations or blocked interaction space.
Landmark boulders never instantiate a harvest component.
Use pooled or instanced presentation for high-count decorative rocks and distant nodes.

# 26. Structure System Implementation
Client enters build mode and presents a local preview.
Client selects definition, transform, orientation, and candidate snap socket.
Server recreates traces and validates inventory, clan permission, collision, terrain, support, slope, Water, restricted zones, enemy rules, and regional limits.
Server reserves and consumes resources atomically.
Server spawns or instances the authoritative structure piece with a stable persistent ID and cluster membership.
Support graph recalculates only for affected cluster events.
Placement, upgrade, demolition, damage, repair, ownership, and decay are logged and saved.
Support-state presentation: green, blue, amber, red.
Critical-support loss triggers a local 3-5 second warning and then local collapse.
No unrelated cluster collapse.
No hidden terrain-fit legs or anti-mesh placement.
Player structures and ancient world landmarks use separate damage and persistence systems.

# 27. World Partition and Data Layers

| Layer/category | Purpose |
|---|---|
| DL_DH_Terrain | Landscape, cliffs, permanent geology |
| DL_DH_Water | Rivers, streams, springs, Water interaction volumes |
| DL_DH_Routes | Roads, bridges, route metadata and traversal links |
| DL_DH_Architecture | Ruins, infrastructure, landmarks, façades |
| DL_DH_Resources | Harvestable resource instances and managers |
| DL_DH_Wildlife | Habitats, spawners, dens, nests, population anchors |
| DL_DH_GameplayProtection | No-build, spawn, transition, entrance, Water, and landmark protection |
| DL_DH_DeferredEntrances | Sealed façades and future interior sockets |
| DL_DH_Validation | Debug overlays, route classes, build tests, profiling markers |

Gameplay cell starting target approximately 256 m; loading range approximately 768-1,024 m; tune from profiling.
Do not bind persistent identity to a transient streamed actor instance without a stable saved ID.
HLODs preserve landmark silhouettes, snowline, dominant material identity, and major damage while baking small detail.
PCG output is deterministic and respects roads, Water, build zones, spawn sectors, entrances, routes, sightlines, and navigation exclusions.

# 28. Networking and Replication
Start with standard replication architecture and a Replication Graph designed for player, clan, structure, creature, resource, and environment relevancy.
Inventory contents are owner- or permission-relevant, not globally replicated.
Dormant structures and inactive resource nodes do not continuously replicate.
Regional weather uses compact replicated state and Material Parameter Collection reconstruction rather than per-object replication.
AI target decisions, damage, movement authority, ownership, and commands remain server-owned.
Persistent transactions use unique IDs, idempotent processing, and audit records to prevent duplication during reconnect and crash recovery.
Approximately 30 Hz server simulation under ordinary representative load is a profiling target, not a promise; tune systems based on measured server time.

# 29. Persistence and Versioning

| Save layer | Content |
|---|---|
| Account | Account-wide unlocks and identity where approved |
| Character | Race, customization, stats, inventory, position, state |
| Creature | Species, level, stats, ownership, inventory, commands, location |
| Structure | Cluster, piece definitions, transforms, health, ownership, attachments, support state |
| Resource | Stable node ID, depleted state, recovery time, suppression state |
| Wildlife | Rare or persistent population state; common population reconstructed from budgets |
| Environment | Regional weather and long-duration environment state |
| Entrance | Sealed, Damaged, PresentationActive, Reserved, FutureUnlocked |
| Regional | Version, district state, milestone state, regional toggles |

Every persistent record carries a schema version and migration path.
Crash recovery uses last complete snapshot plus an append-only or durable transaction strategy for critical mutations.
Save schedules separate high-frequency player/inventory state from lower-frequency regional state.
Relocating Dwarven Highlands into the official map must preserve region-local transforms and stable IDs.

# 30. AI and Navigation
Use habitat and movement-class profiles instead of one full-region behavior tree configuration.
Navigation areas distinguish roads, ordinary terrain, steep terrain, Water edge, mountain paths, Rock Lizard routes, and protected zones.
Explicit traversal links handle selected ledges, stairs, bridge transitions, climb points, and authored special routes.
Wildlife uses territory anchors, finite pursuit, unreachable-target timeout, target-switch cooldown, and return-to-home logic.
Settlement influence suppresses or redirects ordinary wildlife without deleting the regional ecology.
Rare population caps and spawn ownership remain server-authoritative and World Partition safe.

# 31. Editor and Validation Tools

| Tool | Purpose |
|---|---|
| BP_DH_ModularAssemblyTool | Grid/socket placement, compatible filtering, district materials, damage state, validation warnings |
| BP_DH_RetainingWallBuilder | Spline walls, stepped height, buttresses, caps, slope and foundation validation |
| BP_DH_BridgeAssembler | Span, deck class, pier spacing, parapet, clearance, supports, alternate-route checks |
| BP_DH_QuarryAssemblyTool | Cut faces, loading platforms, hoists, haul roads, Water-corridor protection |
| BP_DH_RuinClusterBuilder | Sparse density, courtyards, flooded foundations, traversal modules, open-space reservation |
| BP_DH_EntranceFacadeAssembler | Entrance type, sealed state, forecourt, no-build threshold, future interior sockets |
| EUW_DH_AssetValidator | Naming, scale, pivot, UV, material slots, collision, Nanite, sockets, metadata |
| EUW_DH_RegionMigration | Validate or apply development-anchor offset for official-world placement |

| LV_DH_ModularGridTest
LV_DH_TraversalClearance
LV_DH_CollisionValidation
LV_DH_MaterialValidation
LV_DH_LandmarkAssembly
LV_DH_PerformanceStress
LV_DH_VS1_GameplayTest
LV_DH_DedicatedServerSoak |
|---|

BOOK IV
Modular Architecture Production Kit
Reusable structural language, materials, production standards, district kits, hero assets, and final library scope
◆  ◆  ◆

# 32. Modular Kit Overview

| ARCHITECTURAL FORMULA |
|---|
| Shared structural core + district material variants + limited district modules + reusable landmark assemblies + carefully selected hero assets + environmental dressing. |

The Dwarven Highlands architecture kit is the reusable LEGO system for ruins, bridges, quarries, defensive roads, industrial yards, royal approaches, summit façades, and environmental storytelling. Decoration remains secondary to structural logic. Every asset should look engineered, load-bearing, repairable, terrain-integrated, and capable of surviving centuries.

# 33. Volume 1 — Core Structural System

| Family | Content |
|---|---|
| A | Foundations: 2 m, 4 m, cliff, stepped, bridge pier, monument base |
| B | Walls: plain, window, slit, retaining, damaged, collapsed, industrial, royal, thermal |
| C | Columns: square, carved, industrial, royal, broken, cliff-embedded |
| D | Arches: freight, road, royal, mine, collapsed, bridge |
| E | Floors and paving: quarry, hall, freight, thermal, rough mountain, ceremonial |
| F | Roofs and shelters: slab, freight, industrial, cliff canopy, maintenance |
| G | Bridges and supports |
| H | Retaining walls |
| I | Road infrastructure |
| J | Industrial components |
| K | Royal components |
| L | Environmental components |

Base modeling snap unit: 50 cm. Preferred modules: 0.5, 1, 2, 4, 8, and 16 m where infrastructure requires it.
Primary material families: Pale Granite, Royal Granite, Industrial Stone, Thermal Granite.
Structural weight must be visually explained through columns, arches, buttresses, anchors, piers, and foundations.

# 34. Volume 2 — Functional and Landmark Assemblies

| Family | Content |
|---|---|
| DM | Doors: utility, freight, mine, royal, monumental portal |
| GT | Gates: freight checkpoint, mountain pass, industrial yard, processional, monument |
| BR | Bridges: foot, river freight, quarry, industrial, retaining, royal, monument, Great Drop |
| ST | Stairs: settlement, quarry, cliff, royal, monument, service |
| RL | Railings and parapets |
| FR | Freight infrastructure: docks, platforms, anchors, ramps, shelters, turnarounds |
| IN | Industrial assemblies |
| RY | Royal assemblies |
| SM | Statues |
| MN | Monuments and markers |
| DK | Decorative trim, runic bands, grilles, brackets, reliefs |
| LA | Reusable landmark assemblies |

Every major assembly exists as reusable static components and a Blueprint or Level Instance prefab where appropriate.
Standard sockets: Road, Arch, Stair, Bridge, Wall, Banner, Brazier, Statue, Cargo, Railing, Gate, Traversal.
Visual states: pristine, maintained, weathered, damaged, ruined.

# 35. Volume 3 — Materials and Weathering
Shared parent materials and functions: base layer, macro variation, detail normal, height blend, world projection, vertex blend, terrain contact, snow, moss, Wetness, damage, edge wear, soot, heat scarring, mineral staining, distance fade.
Material hierarchy: family instance → district instance → rare asset override.
Trim sheets: structural Granite, geometric Dwarven, royal, industrial, thermal, damage/broken edge.
Decals: structural cracks, environmental staining, industrial soot/rust/oil, historical marks, temporary gameplay impacts.
RVT terrain contact supports color, normal, height, dirt, moss, snow bridging, and gravel without hiding floating geometry.
Snow is visual accumulation and exposure presentation. It does not alter collision, movement, traction, or support.
Moss follows moisture, shade, ground contact, Water contact, and abandonment; it is reduced in Hammerfall, Broken Crown ridges, Crown Summit, and Upper Ember.
Water-contact zones: submerged, splash/fluctuation, damp shoreline, dry structure.
Damage levels: intact, worn, damaged, ruined. Silhouette-changing ruin damage requires mesh or assembly variants.

| M_DH_Architecture_Master
M_DH_Metal_Master
M_DH_Wood_Master
M_DH_Decal_Master
MF_DH_SnowAccumulation
MF_DH_MossAccumulation
MF_DH_Wetness
MF_DH_TerrainContact
MF_DH_DamageLayer
MPC_DH_Weather |
|---|

# 36. Volume 4 — Asset Production Workflow
Reference lock.
Graybox and modular-fit validation.
Final modeling and structural detail.
UVs, trim sheets, material IDs, and masks.
Collision and traversal validation.
Nanite or LOD setup and HLOD grouping.
Pivot, forward-axis, rotation, and socket validation.
Blueprint assembly and metadata.
Validation-map testing and performance profiling.
Five-gate approval: design, technical, visual, gameplay, performance.

| Standard | Locked direction |
|---|---|
| Scale | 1 Unreal Unit = 1 cm; production assets use real-world scale |
| Forward/up | +X forward, +Z up |
| Pivots | Walls bottom-left; columns center-base; arches ground-center; bridges connection end; props functional base |
| UV0 | Primary tile/trim material |
| UV1 | Secondary/lightmap utility |
| UV2 | Optional masks/runtime use |
| Nanite | Carved Stone, large walls, statues, rubble, monumental façades where beneficial |
| Collision | Custom simplified collision for traversal-critical architecture; complex-as-simple only when profiled and approved |
| PCG | Deterministic, exclusion-aware, never sole author of landmarks or critical PvP routes |

# 37. Volume 5 — District Kits and Library Scope

| Category | Target |
|---|---|
| Universal structural modules | 65-85 |
| Roads and retaining infrastructure | 28-40 |
| Doors, gates, stairs, railings | 32-46 |
| Bridge modules | 18-26 |
| Freight and quarry components | 35-50 |
| Industrial components | 28-42 |
| Royal and ceremonial components | 24-36 |
| Statues and monuments | 14-22 |
| Environmental ruin pieces | 40-60 |
| Small architectural props | 55-80 |
| Reusable landmark assemblies | 30-45 |
| Unique hero assets/assemblies | 8-14 |
| District material instances | 25-40 |
| Primary decals | 45-70 |
| PCG dressing collections | 8-14 |

Placed geometry target: 65-75% shared universal/family assets; 20-30% district-specific reusable modules; 5-10% unique hero geometry.
Required hero register includes Great Drop Bridge primary span and machinery, Deepgate Main Portal, Crown Vault Main Doors, Hall of the Fallen King central façade, Drakefire Hollow threshold, Deepforge Chasm lift threshold, and Ironvein main mine threshold.
Strongly recommended heroes: Hammerfall Lift Tower, Broken Crown Pass Arch, Protected Upper Ember Vent, Fallen King Memorial Statue, Crownwall Mountain Gate centerpiece.
Add DH-RK-H, DH-RK-L, DH-RK-C, and DH-RK-D rock families to the library registry and production waves.

# 38. District Architecture Restrictions

| District | Do not introduce |
|---|---|
| Stonewater Valley | Heavy industry, dense ruins, royal monument density, thermal architecture |
| Stonewater Ruins | Intact fortress, continuous roofed streets, active settlement economy, broad summit snow |
| Highrock | Hammerfall-scale industry, royal architecture, dense settlement ruins, Water-corridor enclosure |
| Crownwall | Continuous impassable wall, intact castle, closed operational gate, giant factory machinery |
| Hammerfall | Active machinery, modern hydraulics, royal palace language, lush moss dominance |
| Broken Crown | Dense city ruins, active industry, magical royal ornament, huge surface palace |
| Crown Summit | Summit city, glowing portal, visible interiors, active Deepgate machinery, surface Fire Drake settlement |

BOOK V
Development Roadmap and Acceptance Gates
Implementation waves, vertical slice, dedicated-server testing, optimization, and official-map expansion rules
◆  ◆  ◆

# 39. Authoritative Implementation Sequence

| 0. Project bootstrap and validation framework
1. Shared player, inventory, interaction, item, resource, and save spine
2. Shared building grid, support graph, placement validation, and persistence
3. DH-VS1 Lower Stonewater Valley blockout and Water network
4. DH-VS1 survival, resources, wildlife, creature utility, clan, and PvP loop
5. Highrock
6. Stonewater Ruins
7. Crownwall
8. Hammerfall
9. Broken Crown
10. Crown Summit and Upper Ember
11. Deferred entrance façade polish
12. Full-region optimization, dedicated-server scale testing, and official-map migration validation |
|---|

# 40. Phase 0 — Repository and Project Bootstrap
Audit the existing repository before creating classes or folders. Reuse valid architecture and identify conflicts with this authority document.
Confirm UE5 version, C++ build, source control, dedicated-server target, test target, modules, plugins, and coding standards.
Create region IDs, gameplay tags, Data Asset base classes, stable ID service, transaction logging, and automation-test scaffolding.
Create design-authority and implementation-status documents in the repository.
Create empty validation maps and a minimal dedicated-server smoke test.
Verify Claude can launch Unreal Editor, commandlets, AutomationTool, and project Python scripts from the repository environment, then document the exact commands.
Create a Tools/ClaudeAutomation workspace for editor launch, map generation, asset import, validation, screenshots, cooking, packaging, and test orchestration.
Audit available DCC, image, model, audio, and animation-generation tools and define deterministic import pipelines and fallback workflows.
Create an asset-provenance and licensing registry before external or generated content enters the production project.
Create a repeatable build-and-review pipeline that outputs a runnable test build, logs, automated-test results, performance captures, and review screenshots.

| PHASE 0 EXIT |
|---|
| The project builds for editor, client, and dedicated server; automated tests execute; region definitions load; no gameplay system is yet considered complete. |

# 41. Phase 1 — Shared Gameplay Spine
Player character, controller, player state, survival stats, Weight, interaction, inventory, items, equipment, damage, death, respawn, and save identity.
Atomic inventory transactions and durable audit IDs.
Data-driven item definitions and server settings.
Resource node base class, common rock, Flint-rich rock, tree, Fiber plant, Berry bush, Clay bank, Water source, and debug respawn manager.
One primitive Pick, Axe, Sickle, Knife, basic clothing, Campfire, Mortar, Basic Forge, storage, and early recipes.

# 42. Phase 2 — Shared Building Spine
Square and triangle foundations, walls, floors/ceilings, doorframes, doors, stairs, ramps, pillars, and roof essentials.
Smart Snap, Cycle Snap, Precision Placement, Terrain Fit, server validation, permissions, ownership, pickup grace, upgrade, repair, demolition, and decay.
Structure clusters, support graph, local collapse, save/load, reconnect, crash recovery, and duplication tests.
Timber and Masonry first; Forged Metal and Granite reinforcement after core validation.

# 43. Phase 3 — DH-VS1 Lower Stonewater Valley

| Slice component | Required result |
|---|---|
| Terrain | Lower valley, river, bridge, Granite rise, Highrock transition, Crownwall approach, Elderwood-facing edge |
| Water | Drink, collect, swim, cross, river-depth classes, wildlife access, protected banks |
| Spawn | VS-SP1-VS-SP4, no blocking or turret coverage |
| Build | VS-B1-VS-B4: flat, stepped, retaining, river-adjacent tests |
| Resources | Early full loop with respawn and suppression |
| Boulders | Harvestable ordinary rocks and protected landmark examples |
| Wildlife | Prey, predator, and utility creature/companion test |
| PvP | Two settlement shelves, contestable routes, alternate approaches, raid test |
| Persistence | Restart, reconnect, ownership, resource, wildlife, and structure state |
| Performance | Representative structure and actor stress lanes |

# 44. Milestones and Exit Conditions

| Milestone | Scope | Exit condition |
|---|---|---|
| DH-M1 | Vertical Slice Terrain | Water, routes, spawn sectors, build shelves, protection volumes, streaming cells validate |
| DH-M2 | Vertical Slice Systems | Survival, resources, crafting, building, creature framework, weather, saves work end-to-end |
| DH-M3 | Vertical Slice Multiplayer | Dedicated-server PvP, clan, reconnect, crash recovery, anti-dupe, load tests pass |
| DH-M4 | Highrock Expansion | Quarry loop, Granite, hauling, Water corridor, build and ecology validated |
| DH-M5 | Mid-Highlands | Stonewater Ruins, Crownwall, Hammerfall and Great Drop Bridge complete |
| DH-M6 | Upper Highlands | Broken Crown, Crown Summit, Upper Ember, sealed façades complete |
| DH-M7 | Full Surface Alpha | All districts connected, systems complete, placeholder-to-production art transition underway |
| DH-M8 | Full Surface Beta | Performance, networking, saves, migration, exploit, balance, and content acceptance pass |

# 45. Testing Matrix

| Test area | Required coverage |
|---|---|
| Resources | Correct tool bias, race modifier, depletion, respawn, suppression, restart, duplicate-hit protection |
| Boulders | Harvestable yield; landmark no prompt/damage; stable collision; no unraidable-base exploit |
| Structures | Snap, support, upgrade, repair, collapse, permissions, clan transfer, restart, version migration |
| Water | Drinkability, collection, swimming, depth, crossing, replication, streaming, protected access |
| Wildlife | Population budget, territory, pursuit, Water, settlement suppression, rare caps, reconnect |
| PvP | Damage, raid approaches, bridge bypass, route denial limits, spawn protection, anti-mesh |
| World Partition | Cell load/unload, actor identity, HLOD, PCG determinism, no duplication |
| Networking | Latency, packet loss, owner relevancy, dormancy, hostile request validation |
| Persistence | Normal save, crash save, replay/idempotency, schema migration, region-anchor relocation |
| Performance | Server frame, game thread, replication cost, AI, structures, materials, memory, streaming |

# 46. Performance Test Stages
Single-player/editor correctness with profiling enabled.
Two-client dedicated-server smoke test.
Eight-player gameplay test with ordinary structures and wildlife.
Twenty-player persistence and clan test.
Forty-player representative server stress test with structures, inventories, wildlife, weather, and combat.
Approximately eighty-player target test using real clients where possible and validated simulated load where not.
Long-duration soak, restart, crash recovery, save migration, and reconnect test.

| NO FALSE PERFORMANCE CLAIMS |
|---|
| Do not declare the 80-player target achieved from an empty map, synthetic actor count alone, or a short editor session. Test representative structures, inventories, creatures, combat, resource interactions, streaming, saving, and network traffic. |

# 47. Official Map Expansion Trigger
DH-M3 must pass before substantial implementation starts in a second region.
DH-M8 must pass before the team commits to parallel full-production of several new regions.
The region-anchor migration test must prove that Dwarven Highlands can be positioned in the official map without save-ID or gameplay-logic breakage.
At least one non-Dwarven test biome must instantiate shared systems without Dwarven hard-coded behavior.
The modular asset, resource, building, wildlife, environment, and persistence pipelines must have documented reuse instructions.

# 48. Claude Code Delivery Protocol
Begin each milestone with an audit and written plan referencing exact sections and IDs from this document.
Create the smallest buildable implementation that proves the milestone. Avoid broad speculative scaffolding with no test path.
Use TODO markers only for work temporarily deferred within the active milestone. Claude remains responsible for completing art and editor-authored content before the relevant acceptance gate; do not convert production work into tasks for the user and do not fabricate unapproved mechanics.
Add automated tests for transaction, save, permission, migration, and validation logic.
Add debug commands, visualizers, and validation maps where designers need to inspect behavior.
Report changed files, commands run, tests passed, known limitations, and the next acceptance gate.
Stop when an authority conflict is found and document it rather than silently choosing a new design.
Operate Unreal Editor and connected production tools directly. Editor work is part of Claude’s assignment, not a handoff to the user.
Create or integrate every required production asset through original procedural, DCC, generative, or legally licensed workflows, with provenance recorded.
Deliver a runnable editor target or packaged build at every playable milestone, together with screenshots or captures and a concise playtest script.
Treat user feedback as the primary iteration input: reproduce the issue, change the implementation or content, rebuild, retest, and return a new build for evaluation.
Ask the user for subjective approval, priorities, account credentials, or purchase authorization only when required; do not ask the user to perform technical production steps.
Do not declare a feature complete because code compiles. Completion requires the applicable gameplay, visual, editor, packaging, persistence, networking, and performance acceptance checks.
BOOK VI
Approved Visual Atlas
Verified geographic, gameplay, resource, ecology, build, terrain, architectural, and sealed-entrance references
◆  ◆  ◆

| VISUAL AUTHORITY RULE |
|---|
| Images establish geography, mood, density, composition, and art direction. They are not exact heightmaps, GIS data, final measurements, or code specifications. Written rules and the correction register override image typos, generated labels, and older percentages. |

# Regional Maps and Atlases

Dwarven Highlands Fantasy Map

Verified. Regional visual reference.

Dwarven Highlands Gameplay Map

Verified. Includes Broken Crown gameplay context; written district specs control exact labels.

Dwarven Highlands Route Atlas

Verified. Routes are recommended logistics paths, not travel restrictions.

Dwarven Highlands Terrain Atlas

Verified. Terrain and elevation reference.

Dwarven Highlands Resource Map

Verified. Regional resource overview.

Dwarven Highlands Resource Compendium

Verified. Resource and gathering reference.

Dwarven Highlands Mineral Variants

Verified. Material and mineral visual reference.

Dwarven Highlands Rivers and Ruins

Verified. Water and ruin visual reference.

Dwarven Highlands Stonewater Map

Verified. Stonewater regional reference.

Dwarven Highlands Underground Map

Reference. Reference only. Underground interiors are deferred and must not be treated as initial-release production authority.

Dwarven Highlands Strategy Map Poster

Verified. Supplementary visual reference.

# Stonewater Valley

Stonewater Valley Phase 1 Master Map

Verified. Primary Phase 1 visual reference.

Stonewater Valley Gameplay Map

Verified. Portrait-format district gameplay visual.

Stonewater Valley Terrain Overview

Verified. 3D/elevation visual.

Stonewater Valley Minor Infrastructure Concept Sheet 1

Verified. Approved architectural concept.

# Stonewater Ruins

Stonewater Ruins Master Map

Verified. Approved visual reference; newest written specifications control exact implementation.

Stonewater Ruins Gameplay Map

Verified. Approved visual reference; newest written specifications control exact implementation.
