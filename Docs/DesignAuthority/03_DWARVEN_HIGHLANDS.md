# DWARVEN HIGHLANDS — THE ACTIVE PRODUCTION REGION

## 1. Pilot mandate

> Build Dwarven Highlands first as a **production-shaped gameplay tester for the official
> game.** It is not a disposable prototype and not a separate non-canon test map. Code,
> data structures, save identities, networking rules, World Partition strategy, editor
> tooling, and modular assets must be reusable when the rest of Primal Earth is created.

**Regional identity formula:** river-fed lower highlands + granite quarry shelves +
ancient defensive roads + abandoned industrial terrain + fractured royal approaches +
exposed Crown Summit + sealed monumental entrances.

Natural terrain dominates. Dwarven remnants communicate an engineered civilization
**without turning the surface into a continuous fortress or city.**

**Neighbors.** North: Frostveil transition and high-altitude cold overlap. East: Golden
Plains-facing foothills and freight approaches. Southwest: Elderwood-facing Stonewater
Falls and lower terrain. West/northwest: Dwarven watershed, granite massifs, regional
skyline.

## 2. Non-negotiable regional rules

1. No campaign, story mode, quest givers, dialogue missions, escort chains, fetch quests,
   mandatory lore, or mission markers
2. Multiplayer-first, server-authoritative, dedicated-server compatible, persistently saved
3. **No global per-frame scans** for structures, resources, wildlife, weather, or regional
   logic
4. **No dynamic rockfalls, road closures, movement-control weather, wind knockback, snow
   traction changes, or unavoidable environmental stunlock**
5. Ancient gates and the **Hammerfall Great Drop Bridge are static world architecture**
6. Deep Mountain, Ironvein depths, Crown Vault, Hall of the Fallen King, Drakefire Hollow,
   Deepforge Chasm, and boss interiors remain **sealed and deferred**
7. Dwarven architecture is **sparse relative to natural terrain** — the Highlands are not
   one continuous ruined city
8. Most ordinary boulders harvest Stone; landmark, route-critical, water-protecting,
   architecture-supporting, and silhouette-defining boulders are **permanent and
   non-harvestable**

## 3. Production envelope

| Parameter | Target |
|---|---|
| Regional envelope | ~12 km × 12 km |
| Practical playable surface | ~100–120 km² |
| Landscape plan | 3 × 3 tiles, ~4 km × 4 km each |
| Landscape sample target | ~4033 × 4033 per tile (~1 m vertex spacing) |
| Major production grid | 1 km, columns A–L, rows 1–12 |
| Subgrid | 500 m |
| Playable elevation | ~0–2,300 m |
| Protected skyline | ~2,300–2,900 m (non-playable) |
| Landscape Z-scale start | ~500 — validate during blockout |
| World Partition gameplay cell | ~256 m |
| Client loading radius | ~768–1,024 m, profile-driven |
| Server design target | ~80 players |

**Elevation bands:** DH-E1 0–350 m (river valleys, refuge, open settlement) ·
DH-E2 300–700 m (foothills, lower freight) · DH-E3 650–1,150 m (Highrock quarry, upper
valleys) · DH-E4 1,100–1,750 m (Broken Crown approaches) · DH-E5 1,700–2,300 m (Crown
Summit playable) · DH-E6 2,300–2,900 m (protected skyline, non-playable).

**Slope bands:** DH-S1 0–15° (primary building and freight) · DH-S2 15–30° (ordinary
traversable) · DH-S3 30–50° (steep, specialized routes, limited building) ·
DH-S4 >50° (cliffs, skyline, Rock Lizard paths, protected geology).

## 4. Districts

| ID | District | Dimensions | Identity |
|---|---|---|---|
| **SWV** | Stonewater Valley | 3.5 × 3.0 km | River-fed starter — **DH-VS1 proving ground** |
| SWR | Stonewater Ruins | 2.2 × 2.0 km | Sparse reclaimed ruins ~15%, water channels, buildable terrain |
| HR | Highrock | 3.0 × 3.4 km | Granite quarry shelves, **mandatory western water corridor**, ~5–8% remnants |
| CW | Crownwall | 2.8 × 2.8 km | Defensive mountain roads, retaining walls, bypasses |
| HF | Hammerfall | 2.5 × 2.7 km | Industrial remnants, freight yards, Great Drop Bridge |
| BC | Broken Crown | 2.6 × 2.8 km | Fractured royal roads, Vaultward slopes — 2–4% remnants, 5% max per sector |
| CM | Crown Summit | 3.1 × 3.2 km | Highest surface, Deepgate, Frostveil transition, Upper Ember — 1–3% remnants, 3–5% at Deepgate |

> **Crown Summit scale reconciliation:** 3.1 × 3.2 km is the current production target.
> Earlier 3.5–4.5 km N-S and 3–4 km E-W estimates were macro concept bounds. Visual buffer
> terrain may extend beyond the production gameplay boundary.

**Sector codes.**
BC1 Crownstep Junction · BC2 Broken Crown Pass · BC3 Western Crown Slopes ·
BC4 Crownward Basin · BC5 Drakefire Traverse · BC6 Vaultward Shelf · BC7 Summit Rim.
CM1 Lower Summit Threshold · CM2 Western Crown Shoulders · CM3 Crownpeak Basin ·
CM4 Deepgate Approach · CM5 Frostward Crown · CM6 Drakefire Upper Scar ·
CM7 Royal Summit Spine.
Highrock: HQ1–HQ7 sectors · HQ-A–HQ-F build zones · HQ-R1–HQ-R8 routes.
Broken Crown: BC-A–BC-F build zones · BC-R1–BC-R9 routes.
Crown Summit build zones: CM-A Western Crown Shelf · CM-B Crownpeak Expedition Shelf ·
CM-C Deepgate Logistics Shelf · CM-D Frostward Outpost Shelf ·
CM-E Drakefire Upper Watch Shelf. Routes CM-R1–CM-R9.

> **Undefined:** the CM route classification codes (e.g. `CM-R1 — T4 / D2-3 / E4 / P3`)
> use a **T/D/E/P legend that is defined nowhere in the supplied set.** Likely in the
> unsupplied Surface Production Specification Parts 1–4. Blocks correct CM route metadata.

**Build categories:** DH-B1 major settlement shelf · DH-B2 regional settlement shelf ·
DH-B3 outpost shelf · DH-B4 expedition/temporary shelf · DH-B5 non-build/protected terrain.

### District prohibitions

| District | Do not introduce |
|---|---|
| Stonewater Valley | Heavy industry, dense ruins, royal monument density, thermal architecture |
| Stonewater Ruins | Intact fortress, continuous roofed streets, active settlement economy, broad summit snow |
| Highrock | Hammerfall-scale industry, royal architecture, dense settlement ruins, water-corridor enclosure |
| Crownwall | Continuous impassable wall, intact castle, closed operational gate, giant factory machinery |
| Hammerfall | Active machinery, modern hydraulics, royal palace language, lush moss dominance |
| Broken Crown | Dense city ruins, active industry, magical royal ornament, huge surface palace |
| Crown Summit | Summit city, glowing portal, visible interiors, active Deepgate machinery, surface Fire Drake settlement |

## 5. DH-VS1 — Lower Stonewater Valley

The first playable district and primary proving ground. It must feel natural, legible, and
comparatively welcoming **without becoming a safe zone, NPC town, or quest hub.**

| Category | Locked direction |
|---|---|
| Boundary | ~3.5 × 3.0 km macro district; **6–8 km² high-fidelity playable focus** |
| Core locations | Lower Highland Refuge, Stonewater River Bend, Highland Freight Bridge, Lower Granite Rise, minor sealed maintenance entrance |
| Routes | VS-R1 … VS-R5 — connect spawn sectors, river, Highrock transition, lower Crownwall approach, Elderwood-facing edge |
| Spawn sectors | VS-SP1 … VS-SP4 — protected from blocking and turret coverage |
| Build tests | VS-B1 … VS-B4 — flat, stepped, retaining, river-adjacent construction |
| Resources | Stone, Flint, Wood, Fiber, Clay, Bindroot Sap, Berries, Herbs, Water, ordinary animal resources |
| Ecology | Early prey, limited predators, water access, readable travel corridors |
| Architecture | Sparse freight bridge, roadside shelter, refuge infrastructure, river steps, small sealed maintenance entrance |

- Lower Highland Refuge is a **safe-feeling** starting area — not an invulnerable safe zone
  and not an occupied settlement
- **The river must dominate orientation and resource access**
- Starter resources are available without making every starting sector identical
- The district must expose Highrock, Crownwall, and Elderwood-facing directions clearly
  from the start

**VS1 wildlife roster:** Mountain Hare (prey) · Mountain Wolf (predator) ·
**Giant Mountain Goat (utility)**.

## 6. Water network

| Feature | Target |
|---|---|
| Stonewater River | 22–35 m avg width · 40–55 m at broad bends · 1.5–3 m typical depth · 5–7 m pools |
| **Highrock western corridor** | **14–24 m width · 1–2.5 m depth — MANDATORY** |
| Mountain streams | 1–3 m |
| Springs | 2–5 m source area |
| Crown Summit | Small springs, seepage, seasonal runoff, tarn, snowmelt, condensation — no major summit river |

> **MANDATORY HIGHROCK CORRECTION (DH-CR-001):** Highrock has a permanent western or
> northwestern water corridor. **Any visual that omits or weakens it is superseded.** The
> corridor must survive terrain blockout, roads, bridges, build-zone planning, ecology,
> resource placement, World Partition, and final art. It runs from the Stonewind Arch or
> upper western cliffs past Lower Highrock Spring into western and lower terrain.
> *(See C-31 — "Stonewind Arch" appears in no map or atlas entry.)*

**Water rules:** freshwater is drinkable and collectible; saltwater and hazardous water
are not. Springs and wells must represent valid groundwater. Rivers, lakes, and permanent
springs do not respawn because they are not removed. Build shelves and quarry roads
**cannot enclose or eliminate wildlife and player access to water.**

## 7. Routes

| Class | Width | Use |
|---|---|---|
| Freight road | 9–12 m | Heavy carts, pack animals, Cyclops-compatible logistics |
| Regional road | 6–8 m | Ordinary district travel, medium freight |
| Quarry/industrial | 5–6 m | Haul routes, extraction infrastructure |
| Pack route | 3–4 m | Players, pack creatures, light logistics |
| Mountain path | 2–3 m | Players and selected creatures — **never the only mandatory path** |
| Freight bridge | 10–12 m | Heavy logistics, large creatures |
| Standard bridge | 6–8 m | Players, mounts, ordinary carts |
| Mountain bridge | 4–6 m | Restricted mountain logistics |
| Rope bridge | ~2 m | Players and light companions — **never mandatory** |

Major intersections every 600–900 m · landmarks every 250–500 m · passing shelves every
250–400 m · rest opportunities every 800–1,200 m.

**Routes communicate recommended suitability and logistical efficiency. They do not
restrict free travel across other physically traversable terrain.** Mandatory connections
must have multiple approaches or bypasses. **No operational gate or bridge may grant one
clan permanent control of a district.**

> **GREAT DROP BRIDGE FINAL RULE (DH-CR-002):** permanently lowered and locked in its
> final deployed position. No activation, power, repair objective, timed event, moving
> parts, or player control. Its machinery explains its history but provides **no gameplay
> operation.**

## 8. Boulder classification

| Class | Behavior | Examples |
|---|---|---|
| **DH-RK-H Harvestable** | Server-authoritative resource nodes; majority of ordinary freestanding boulders yield Stone plus approved secondary | Field boulders, roadside boulders, loose Granite, quarry debris, scree clusters |
| **DH-RK-L Landmark** | Permanent, non-harvestable, no resource prompt, no depletion state | Named formations, skyline boulders, major route markers, water-protecting boulders |
| **DH-RK-C Terrain connector** | Permanent geology connecting cliffs, architecture, bridges, entrances, terrain seams | Cliff bases, entrance framing, architectural support geology |
| **DH-RK-D Decorative** | Non-interactive lightweight dressing | Pebbles, tiny scree, visual rubble |

**Size is not the only rule.** A smaller rock remains protected when essential to water,
navigation, a landmark, an entrance, PvP layout, or structure support. Landmark boulders
**do not fake resource hit reactions** and cannot be removed to flatten a base.
**Landmark boulders never instantiate a harvest component.** Protected boulders near build
zones require attack-route review so they cannot create invulnerable settlement backs.

## 9. Sealed entrance façades

| Entrance | Surface identity | State |
|---|---|---|
| Ironvein Mine | Extraction threshold, rails, carts, hoist remnants | Deeper tunnel sealed |
| Crown Vault | Royal security, monumental doors, ceremonial approach, inactive tribute recesses | Sealed — no boss chamber or mechanism |
| Hall of the Fallen King | Funerary architecture, statues, memorial steps, sealed arch | Sealed — no relic chamber |
| Drakefire Hollow | Geothermal dark granite, steam staining, service structures | Sealed — no Fire Drake, lava, or visible interior |
| Deepforge Chasm | Advanced industry, ruined freight lift, rails, chains, loading threshold | Sealed — no accessible shaft |
| **Deepgate** | Monumental regional gateway, broad turnaround, royal freight access | **Sealed — possible future boss entrance candidate only. No boss, tribute, arena, access event, or activation approved.** |

Every façade has a protected no-build threshold, multiple exterior approaches, readable
freight/creature clearance, stable landmark identity, and future expansion sockets.
**Surface release contains no accessible underground interior.** Future interiors must
connect **without** moving the façade, changing major roads or water, deleting build zones,
replacing landmark boulders, or invalidating save IDs.

**Entrance save states:** Sealed · Damaged · PresentationActive · Reserved · FutureUnlocked.

## 10. Wildlife roster

| Role | Species |
|---|---|
| Common herbivores/prey | Giant Mountain Goat · Mountain Hare |
| Predators | Mountain Wolf · Dwarven Cave Bear |
| Ordinary omnivore | Regular Boar |
| Regional specialists | Forge Boar · Armored Ram · Rock Lizard |
| Aerial | Giant Eagle — scarce at higher terrain |
| Rare humanoid | Cyclops traveler or regional rare spawn |
| External/sign-only | Frostward Yeti beyond CM5 until Frostveil integration |
| Interior-only | Fire Drake — **never a Crown Summit surface population** |

**Official creature names are Armored Ram and Mountain Wolf (DH-CR-009).** Generated
alternate labels are not authoritative. *(See C-23 — "Highland Deer" appears in the
Addendum but is not on this roster.)*

Wildlife uses finite pursuit and home/territory anchors. **No unlimited pursuit, perfect
vision, or target detection through solid terrain.** Spawns respect water, roads, player
starts, settlements, protected entrances, and World Partition cell ownership. **No
full-region NavMesh and no per-creature global world scans.**

## 11. Weather

Stonewater: rain, river mist, wet surfaces, morning fog, clear valley · Highrock: clear
quarry, cloud, light rain, dust, corridor dampness · Crownwall: mountain cloud, runoff,
wind presentation, changing visibility · Hammerfall: soot, industrial haze, gorge mist,
overcast · Broken Crown: light snow, wind scouring, frost, alpine cloud · Crown Summit:
Clear Summit, High Crown Cloud, Light Snow, Heavy Snow, Crown Storm, Frostward Front,
Ridge Cloud, Clear Cold Night · Upper Ember: steam, thermal staining, condensation,
localized cold relief near Warm Stone.

> **WEATHER CONTROL SAFEGUARDS:** weather **never** changes traction, pushes actors,
> closes roads, deflects projectiles, causes dynamic rockfalls, or removes player control.
> Snow and wetness are primarily presentation and exposure-state systems. Snow does not
> alter collision, movement, traction, or support.

## 12. Correction register (binding)

| ID | Subject | Final authority |
|---|---|---|
| DH-CR-001 | Highrock water | Permanent western/northwestern corridor is mandatory |
| DH-CR-002 | Great Drop Bridge | Static, permanently deployed, non-operational |
| DH-CR-003 | Crown Summit remnants | ~1–3% region-wide; localized Deepgate 3–5% |
| DH-CR-004 | Stonewater Ruins density | ~15% district target; local areas 10–20%; natural terrain dominates |
| DH-CR-005 | Broken Crown remnants | ~2–4% average, max ~5% per sector |
| DH-CR-006 | Underground access | All interiors sealed and deferred for initial surface production |
| DH-CR-007 | Deepgate boss use | Possible future entrance candidate only; no approved boss or activation |
| DH-CR-008 | Boulders | Most ordinary boulders harvest Stone; landmark/connector permanent |
| DH-CR-009 | Creature labels | Use official common names including Armored Ram and Mountain Wolf |
| DH-CR-010 | Technical authority | C++ authoritative core, Blueprint presentation/configuration |
| DH-CR-011 | Crown Summit resource labels | No N9 node; written N1–N8 and CG1–CG4 framework authoritative |
| DH-CR-012 | Crown Summit PvP visual | Source image missing; written CM rules remain authoritative |

## 13. Modular architecture kit

**Structural families (Volume 1):** A Foundations · B Walls · C Columns · D Arches ·
E Floors and paving · F Roofs and shelters · G Bridges and supports · H Retaining walls ·
I Road infrastructure · J Industrial components · K Royal components · L Environmental
components.

**Assembly families (Volume 2):** DM Doors · GT Gates · BR Bridges · ST Stairs ·
RL Railings and parapets · FR Freight infrastructure · IN Industrial assemblies ·
RY Royal assemblies · SM Statues · MN Monuments and markers · DK Decorative trim ·
LA Reusable landmark assemblies.

**Base modeling snap unit 50 cm.** Preferred modules 0.5 / 1 / 2 / 4 / 8 / 16 m.
**Material families:** Pale Granite · Royal Granite · Industrial Stone · Thermal Granite.
**Standard sockets:** Road · Arch · Stair · Bridge · Wall · Banner · Brazier · Statue ·
Cargo · Railing · Gate · Traversal.
**Visual states:** pristine · maintained · weathered · damaged · ruined.
**Damage levels:** intact · worn · damaged · ruined. Silhouette-changing ruin damage
requires mesh or assembly variants.

**Standards:** 1 UU = 1 cm, real-world scale · +X forward, +Z up · walls pivot
bottom-left, columns center-base, arches ground-center, bridges connection end, props
functional base · UV0 primary tile/trim, UV1 secondary/lightmap, UV2 optional masks ·
Nanite for carved stone, large walls, statues, rubble, monumental façades · custom
simplified collision for traversal-critical architecture · **PCG deterministic,
exclusion-aware, never sole author of landmarks or critical PvP routes.**

**Materials:** `M_DH_Architecture_Master` · `M_DH_Metal_Master` · `M_DH_Wood_Master` ·
`M_DH_Decal_Master` · `MF_DH_SnowAccumulation` · `MF_DH_MossAccumulation` ·
`MF_DH_Wetness` · `MF_DH_TerrainContact` · `MF_DH_DamageLayer` · `MPC_DH_Weather`.
Hierarchy: family instance → district instance → rare asset override.
Water-contact zones: submerged · splash/fluctuation · damp shoreline · dry structure.
Moss follows moisture, shade, ground contact, water contact, and abandonment; reduced in
Hammerfall, Broken Crown ridges, Crown Summit, and Upper Ember.

**Library scope.** Per-category targets sum to ~455–670 entries; geometry-only is
~377–546, consistent with the "~400–600 assets" figure quoted elsewhere.
Placed geometry target: **65–75% shared universal/family assets · 20–30% district-specific
reusable modules · 5–10% unique hero geometry.**

**Required hero assets:** Great Drop Bridge primary span and machinery · Deepgate Main
Portal · Crown Vault Main Doors · Hall of the Fallen King central façade · Drakefire Hollow
threshold · Deepforge Chasm lift threshold · Ironvein main mine threshold.
**Strongly recommended:** Hammerfall Lift Tower · Broken Crown Pass Arch · Protected Upper
Ember Vent · Fallen King Memorial Statue · Crownwall Mountain Gate centerpiece.

**Editor tools:** `BP_DH_ModularAssemblyTool` · `BP_DH_RetainingWallBuilder` ·
`BP_DH_BridgeAssembler` · `BP_DH_QuarryAssemblyTool` · `BP_DH_RuinClusterBuilder` ·
`BP_DH_EntranceFacadeAssembler` · `EUW_DH_AssetValidator` · `EUW_DH_RegionMigration`.

**Validation levels:** `LV_DH_ModularGridTest` · `LV_DH_TraversalClearance` ·
`LV_DH_CollisionValidation` · `LV_DH_MaterialValidation` · `LV_DH_LandmarkAssembly` ·
`LV_DH_PerformanceStress` · `LV_DH_VS1_GameplayTest` · `LV_DH_DedicatedServerSoak`.
