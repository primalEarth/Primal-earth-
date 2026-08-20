# VISUAL ATLAS — EXTRACTED SPEC CONTENT

**The 62 approved Dwarven Highlands maps are not illustrations. They carry production data
that exists nowhere in the written bible**, and several of the overlays are explicitly labeled
**"Phase 2A"** and **"Phase 2D"** — which makes them pieces of the **Surface Production
Specification** the DH bible cites at rank 3 of its own authority hierarchy and which was
believed missing.

Images live in `VisualAtlas/DwarvenHighlands/`, named `DH_01` … `DH_62` to match
`SourceDocuments/VisualAtlasIndex.md`.

> **The Visual Authority Rule still governs.** Images establish geography, mood, density,
> composition, and art direction. They are **not** exact heightmaps, GIS data, final
> measurements, or code specifications. **Written rules override image typos, generated labels,
> and older percentages.** Nothing below overrides a written spec — but where the written spec
> is *silent*, these are the only source, and where they *disagree*, that is a conflict to
> report.

**Review status: 29 of 62 read in detail.** That covers **every distinct sheet type**, all
seven district masters, all three regional atlases, the build/PvP poster, both resource concept
sheets, all six architectural concept sheets read, the façade collection, and the underground
map. The 33 unread are per-district *variants* of types now characterised (resource overlay,
ecology map, build/PvP sheet, terrain overview, regional locator) plus three atmosphere pieces.
Their **taxonomies are captured**; what remains in them is per-district specifics —
sector-by-sector creature assignments, local PvP notes, local densities — which matter when
P4–P6 reach those districts. See §9 for the exact unread list.

| # | Map | Why it matters |
|---|---|---|
| DH_04 | Route Atlas | Travel-capability classes, 8 named regional roads, crossings, external connectivity |
| DH_05 | Elevation & Terrain-Band Map | **Slope-degree ranges per travel class** — the key legend |
| DH_06 | Surface Resources & Danger Map | **Danger bands**, 8 unregistered resources, river transport |
| DH_13 | Stonewater Valley Phase 1 Layout | VS1 terrain levels, build zones, fords, no-build zones |
| DH_14 | Stonewater Valley Final Gameplay Layout | VS1 per-district resource identity, creature territories |
| DH_03 | Broken Crown Master | BC route classes, PvP flow overlay, resource density |
| DH_25 | Highrock Master | HQ sectors, quarry extraction system, hauling |
| DH_31 | Highrock Placement & Water Locator | **DH-CR-001 verified** |
| DH_55 | Crown Summit Master | CM routes, elevation bands, PvP pressure points |
| DH_56 | Crown Summit Resource & Logistics Overlay | **N1–N8 / CG1–CG4 verified**, salvage tiers, logistics circuits |
| DH_62 | Deferred Entrance Façade Collection | **Clearance dimensions and no-build thresholds** |

---

## 1. The route classification legend — T/D/E/P largely decoded

The written CM route table reads `CM-R1 Summit Threshold Road — T4 / D2-3 / E4 / P3` and no
document defines T, D, E, or P. Three of the four axes now have identified taxonomies.

### T — Travel & Slope Capability (DH_05, five classes with degree ranges)

| Class | Slope range | Inferred T |
|---|---|---|
| Cart-Capable Route | 0°–8° | **T5** |
| Walkable Route | 8°–15° | **T4** |
| Steep Route | 15°–25° | **T3** |
| Large-Creature Route | 25°–35° | **T2** |
| Player-Only Route | 35°+ | **T1** |

**The mapping is testable and it holds.** CM-R2 Deepgate **Freight** Road is T5 → cart-capable.
CM-R8 **Rock Lizard** Crownwall Route is T1 → player-only, 35°+. CM-R7 Royal Summit Spine Path
is T1-2. CM-R1 Summit Threshold Road is T4 → walkable. Every code matches its road's stated
function.

Corroborating taxonomies: DH_04 gives **Cart-Capable (Caravan/Wagon) · Large-Creature Capable ·
Player/Small Group Only**, and DH_03 classes BC routes as **Main Road · Pack Route · Agile
Route**. DH_55 uses **Major Road · Road/Freight · Traverse/Path · Maintenance Route**.

### D — Danger Bands (DH_06, four named tiers)

| Band | Definition |
|---|---|
| SAFE | Starter wildlife, minimal threats |
| STANDARD | Predators present, use caution |
| HIGH RISK | Strong creatures, group advised |
| APEX RISK | Extreme threats, avoid unprepared |

Route codes run to **D5**, so either the scale has five points with SAFE split, or D1 is
unmapped. **Needs one line of confirmation.**

### E — local elevation band

Each district master prints its **own five-band elevation key**. Crown Summit routes use E3–E5,
and CM's key has exactly five bands, so E indexes the district's local key rather than the
region-wide DH-E1…E6. See §5 — this is entangled with a datum problem.

### P — PvP Exposure (DH_28, three tiers) ✅ DECODED

The Highrock **Build-Zone and PvP Exposure Detail Sheet** prints exactly three tiers:

| Tier | Inferred P |
|---|---|
| High Exposure | **P3** |
| Moderate Exposure | **P2** |
| Low Exposure | **P1** |

Crown Summit routes use only P2 and P3, which fits: CM-R2 Deepgate Freight Road — the district's
main artery — is **P3 / High Exposure**, while the Royal Summit Spine Path is P2.

The same sheet supplies the **Build Suitability** scale — Strong (Ideal Build) · Moderate
(Buildable) · Limited (Challenging) — and a full approach taxonomy: Primary Siege Approach ·
Secondary Attack Route · Cliff-Flank Route (Infantry) · **Cliff-Flank Route (Rock Lizard)** ·
Heavy-Haul/Cart Route · Pack-Creature Route · Retreat/Reinforcement Route. Markers include
Overlook/Sniper Point, Chokepoint, Loading Site, and Protected/No-Build Buffer.

> **This sheet type is the one DH-CR-012 reports missing for Crown Summit.** The format exists
> for Highrock, so the absent CM sheet can be reconstructed from this template rather than
> invented.

**All four axes now have identified taxonomies.** Only D's 4-vs-5 tier count is open.

---

## 2. Regional structure the written bible does not contain

### District lettering A–L (DH_04, DH_05, DH_06)

The regional maps subdivide the Highlands into **twelve lettered areas**, not the seven written
districts:

| | | | |
|---|---|---|---|
| **A** Crown of the Mountain (Summit Stronghold) | **B** Stonewater Valley | **C** Crownwall Slopes / Upper Stonewater Headlands | **D** Hammerfall Bridge Corridor |
| **E** Stonewater Ruins / Old Dwarven District | **F** Highrock Shoulder / Quarry Shelves | **G** Eastern Highland Meadows | **H** Stonewater Falls / Elderwood Verge |
| **I** Ironvein Mine Entrances | **K** Broken Crown Pass (Mountain Saddle) | **L** Drakefire Hollow (Heated Scar Zone) | *(J used inconsistently — see C-38)* |

This is a **finer, differently-bounded scheme** than SWV/SWR/HR/CW/HF/BC/CM. Several lettered
areas — Eastern Highland Meadows, Stonewater Falls/Elderwood Verge, Ironvein Mine Entrances,
Crown of the Mountain — have **no written district at all.**

### Region-wide terrain bands 1–8 (DH_05)

1 Lower Foothills / Refuge Lands · 2 Habitable Valley Basins · 3 Highland Slopes / Quarry
Shelves · 4 Crownwall Alpine Heights · 5 Ravines / Fractured Terrain · 6 Upper Passes / Summit
Terrain · 7 Drakefire Heated Scar Zone · 8 Southern Falls / Forest Transition

A **third** elevation scheme, alongside the written DH-E1…E6 and the per-district five-band keys.

### Eight named regional roads (DH_04)

1 Lower Highland Road · 2 Old Stonewater Road · 3 East Meadow Road · 4 Fallsward Road ·
5 Crownwall Road · 6 Hammerfall Road · 7 Highrock Track · 8 Drakefire Approach

### External connectivity (DH_04, DH_06)

Four named gates: **Frostveil Gate** (N/NE, high-altitude expedition routes) · **Golden Plains
Gate** (E, broad caravan and trade access) · **Elderwood Gate** (S, river and falls transition)
· **Western Foothill Gate** (W, safer regional entry, outer-world access, early-game safe
passage).

**"Western Foothills" as a named western neighbor is new** — the written bible describes the
west only as "Dwarven watershed, Granite massifs, and regional skyline."

---

## 3. DH-VS1 — the active production target

DH_13 and DH_14 are the richest maps in the set and effectively constitute the VS1 production
sheet.

### Terrain levels A–D (DH_13)

| Level | Terrain | Gameplay role |
|---|---|---|
| **A** | River Channel | Lowest terrain, deep water, river flow, gravel bars, islands |
| **B** | Lower Flood Terraces | Fertile floodplain, good farming, moderate building |
| **C** | Upper Settlement Terraces | **Best building zones.** Flat to gently sloped, defensive advantage |
| **D** | Rocky Shoulders & Foothills | Mountain transition, cliffs, mineral resources, defensible ground |

### River depth classes (DH_13) — directly implements P3-003

| Depth | Behavior |
|---|---|
| Shallow | **Walkable**, slow current |
| Medium | **Swim, mount crossable** |
| Deep | **Swim only**, strong current |

Maps cleanly onto the Addendum's swim thresholds — ford below 120 cm, swim state above 150 cm.

### Seven VS1 sub-districts with resource identity (DH_13, DH_14)

| # | Sub-district | Character | Resource identity |
|---|---|---|---|
| 1 | Upper Stonewater Headlands | Narrow headwaters, mountain routes | Stone, Granite, limited Metal & Coal, Mountain Herbs |
| 2 | Westbank Terraces | Stepped terraces, large clan settlements | Wood, farming, mixed survival materials |
| 3 | Eastbank Meadows | Open meadows, trade routes, creature access | Fiber, Seeds, Herbs, open agriculture |
| 4 | Splitstone Riverlands | Floodplain islands, shallow channels, temporary camps | Reeds, Clay, Bindroot, **Riverstone** |
| 5 | Highrock Shoulder | Rocky heights, cliffs, defensive positions | Granite, Metal, Coal, **Quarry Rubble** |
| 6 | Longford Basin | Wide central basin, trade hub, **major confrontation area** | Balanced materials, crafting, logistics |
| 7 | Fallsward Lower Valley | Narrowing valley, deep river, mist, Elderwood transition | Herbs, Mushrooms, Hardwood, Bindroot, wet-forest |

### Eight major build zones A–H (DH_13, DH_14)

| Zone | Location | Tactical character |
|---|---|---|
| A | Westbank Lower Terrace | Large, flat, close to water, good farming |
| B | Westbank Upper Terrace | More defensible, mountain access |
| C | Eastbank North Meadow | Broad open space, easy Crownwall route |
| D | Eastbank South Meadow | Good farming, trade-route access |
| E | Highrock Lower Shelf | Cliffside building, mining outpost |
| F | Longford West Rise | **Overlooks ford, strong strategic position** |
| G | Longford East Rise | Caravan access, **exposed rear approach** |
| H | Fallsward Upper Terrace | Smaller, scenic, near Elderwood |

Zone types also distinguish **Large Settlement / Medium Outpost / Small Hidden Outpost**, which
maps onto the written **DH-B1 / DH-B2 / DH-B3** build categories.

### Six named crossings (DH_13)

| # | Crossing | Class |
|---|---|---|
| 1 | Longford Crossing | Main Ford — widest natural ford, main trade route **and conflict zone** |
| 2 | Splitstone West Ford | Shallow |
| 3 | Splitstone East Ford | Shallow |
| 4 | Upper Granite Crossing | Narrow |
| 5 | Deepwater Natural Shelf | **Difficult** |
| 6 | Fallsward Stone Crossing | **Dangerous** |

Plus **P markers = recommended player-built bridge locations.** Crossings 1, 3, 4, 6 are
"natural crossings (always present)."

### Five VS1 routes A–E (DH_13) — probably VS-R1…VS-R5

Route A Old Stonewater Road (main cart / large creature) · Route B East Meadow Track ·
Route C Fallsward Trail · Route D Highrock Mountain Track · Route E Riverbank Trail.
Count matches the written VS-R1…VS-R5 exactly.

### Named VS1 features

Crownwater Convergence (three streams join; cold water, Granite, Metal nearby) · Splitstone
Islands (shallow channels; Riverstone, Clay, Bindroot, Reeds) · Longford Crossing · Deepwater
Bend (deeper water, good fishing, defensible upper terrace) · Fallsward Narrows (fast current,
wet rock, limited crossings, leads to Stonewater Falls).

### VS1 design notes, verbatim intent

- Multiple routes **prevent single choke control**
- **Every major zone has at least two approaches**
- Roads and crossings are **protected corridors**
- Resource nodes and creature paths are **outside permanent no-build zones**
- Designed for large creatures, caravans, and mountain construction
- Resource zones indicate **abundance bias, not exclusive harvest**
- Creature territories **overlap in transition edges — plan defensively**
- **Cold water in upper tributaries and near falls causes chill and reduced stamina** —
  independently matches the Addendum's "Cold tributaries, falls −12" thermal modifier

---

## 4. Entrance façade clearances — production data, previously absent

DH_62 gives every sealed entrance a measured opening and protected threshold. **This is what
`DA_DH_ClearanceProfile` needed and C-09 was blocked on.**

| # | Entrance | Clearance W × H | No-build threshold |
|---|---|---|---|
| 1 | Ironvein Mine | ~8–10 m × ~6–7 m | **15 m** |
| 2 | Crown Vault | ~14–16 m × ~10–12 m | **20 m** |
| 3 | Hall of the Fallen King | ~12–14 m × ~9–10 m | **18 m** |
| 4 | Drakefire Hollow | ~10–12 m × ~7–8 m | **18 m** |
| 5 | Deepforge Chasm | ~13–15 m × ~10–11 m | **20 m** |
| 6 | Deepgate Main Portal | ~20–22 m × ~15–18 m | **25 m** |

**Clearance-class silhouettes: Player · Human · Pack Beast · Rock Lizard · Cyclops.** Five
classes, and the **Tree Ent is absent from all six sheets** — confirming C-09 precisely. With a
Tree Ent at 18–24 ft (5.5–7.3 m), it clears Deepgate and Crown Vault comfortably but is
marginal at Ironvein's ~6–7 m.

Each entrance also carries an **Approach Directions compass** distinguishing Major Approach,
Alternate Approach, Protected Zone (No-Build), and Threshold Boundary — satisfying the written
requirement that "multiple exterior approach routes exist for each entrance."

Six **functional themes**: Extraction · Royal Security · Tomb & Heritage · Geothermal ·
Industry · Gateway. **Deepgate is labeled "Future boss-fight entrance candidate"** — consistent
with DH-CR-007.

---

## 5. Crown Summit and Highrock — systems the written spec omits

### Salvage tiers with rotating eligibility (DH_56, DH_25)

| Tier | Content |
|---|---|
| Tier 1 | Summit Road Debris |
| Tier 2 | Freight & Maintenance Remnants |
| **Tier 3G** | Deepgate Caches — **5 eligible / 1 active** |
| **Tier 3U** | Upper-Slope Caches — **5 eligible / 1 active** |

Highrock repeats the pattern: Tier 1 Quarry Debris · Tier 2 Mining/Loading Remnants ·
**Tier 3 Cache Eligible (5 locations)** · Abandoned Stonework (Sparse).

**A rotating cache system — five candidate sites, one live at a time — is a real gameplay
mechanic that appears in no written document.**

### Logistics circuits and hubs (DH_56)

Seven circuits CSL-1…CSL-7 (Summit Threshold Supply · Western Crown Granite · Crownpeak
Redistribution · Deepgate Freight (Protected) · Frostward Supply · Upper Ember Extraction ·
Royal Spine Exposure) and seven named hubs. Flow: **Threshold Supply → Western Granite →
Crownpeak Hub → Redistribution → Deepgate Freight → Frostward / Upper Ember / Royal Spine
Exposures → Exports via Transfer Shelves & Pass Routes.**

### Quarry extraction system (DH_25)

Upper Extraction Shelf · Quarry Shelf 1 Upper / 2 Middle / 3 Lower · Quarry Face / Extraction
Floor · Cut-Block Storage Yard · Rubble Field / Debris Area · Loading Platform · Transfer /
Descent Point. Hauling adds **Heavy-Haul Route (Carts) · Secondary Pack Route · Convoy Transfer
Point · Loading Ramp / Shelf Descent.**

### Verified against the correction register

| Correction | Status |
|---|---|
| **DH-CR-001** Highrock water corridor | ✅ **Verified.** DH_31's Water Connection note: "The Highrock River Corridor flows southward through the Western Lower Highlands and empties into the Stonewater System via the Stonewater River." Corridor drawn on the district's western edge |
| **DH-CR-009** creature label artifacts | ✅ **Verified, with the exact artifacts identified.** DH_03 prints **"Bighorn Ram"** (→ Armored Ram) and **"Gray Wolf"** (→ Mountain Wolf) |
| **DH-CR-011** no N9 node | ✅ **Verified.** DH_56 prints exactly CM-N1…CM-N8 and CG1…CG4 |
| **C-31** Stonewind Arch | ✅ **RESOLVED.** A real, drawn, labeled feature at Highrock's northwest, with adjacent "Stonewind Steps" |
| Sector and route names | ✅ **All verified.** BC1–BC7, CM1–CM7, CM-R1…R9, HQ1–HQ7, HQ-R1…R8, and build zones BC-A–F, CM-A–E, HQ-A–F all match the written spec exactly |

One new typo: DH_25 labels build zone HQ-E **"Ironwind Service Shelf"**; DH_31's table says
**"Ironvein Service Shelf"**, matching sector HQ5. Use **Ironvein**.

---

## 6. What the maps add that needs a ruling

Full entries are in `07_CONFLICT_REGISTER.md` as **C-36 … C-44**. Summary:

**Eight resources not in the locked registry** — Riverstone · Quarry Rubble · Silver Ore ·
Runestone · Storm Crystal · Sulfur · Dwarven Salvage · Dwarven Alloy Scrap. Silver appears on
three separate maps with a dedicated "Rare Eligibility" mechanic and a scarcity rating; Storm
Crystal has its own protected "Exposure Cores." **These are not label typos.** The
simplification rules forbid adding materials, so this needs an explicit approve-or-strike.

**Creatures not in the written DH roster** — Highland Deer *(which partly vindicates the
Addendum, see C-23)* · Forest Panther in Southern Fallsward *(an Elderwood species)* · Storm
Roc *(on two maps)* · Lynx · Dire Boar · Rabbits · Small Birds · and **"Ruins & Undead —
undead guardians, dwarven constructs."**

**A third elevation scheme and a datum mismatch.** Every district master uses a local five-band
absolute key with a **900 m valley floor** — Highrock 900–2,100 m+, Crown Summit 900–2,600 m+.
The written bands are 0–2,300 m region-relative. **This means V-02 is not an isolated Highrock
map typo but one instance of a consistent parallel scheme**, and it needs a single ruling
covering all districts rather than a caption fix. *(This revises the earlier recommendation to
downgrade V-02.)*

**Dynamic events** — Stonewater Rise seasonal channel change that floods lowland farms and
crossings · Seasonal Herd Passage · Fallsward Forage Bloom · "Dynamic Event Zone" · Drakefire
described as "unstable terrain." The regional prohibition bans **dynamic road closures** and
movement-control environment. Seasonal flooding of crossings sits directly on that line.

**River Transport Route** as a hauling mechanic — "River Transport is fastest for stone & ore."
No written support.

**VS1 dimensions** — DH_13 states valley length ~4–5 km and width ~1.5–2.5 km; the written spec
says ~3.5 × 3.0 km.

**Fire Drake surface territory** drawn at Drakefire Hollow, against "interior-only."

---

## 7. How to use this file

**For P3 work**, DH_13 and DH_14 are effectively the VS1 production sheet — terrain levels,
build zones, crossings, resource identity, creature territories, and the design intent behind
each. Read them before P3-002 through P3-007.

**For P4**, DH_25 and DH_31 give Highrock's sectors, quarry system, hauling routes, and the
mandatory water corridor.

**For clearance work**, DH_62 is the only source of measured entrance dimensions.

**Before implementing any number from a map**, check whether a written spec covers it. If the
written spec is silent, the map is the source and the value should be recorded in the
DecisionLog as map-derived. If they disagree, it is a conflict — report it.

---

## 8. Second review pass — the remaining eighteen sheets

### 8.1 `DA_DH_ClearanceProfile` exists, with measurements (DH_60)

The Crown Summit monumental architecture sheet prints the clearance-class scale as figures with
dimensions. **This is the profile `DA_DH_ClearanceProfile` was specified to hold.**

| Class | Dimension |
|---|---|
| Player | ~2 m |
| Pack Beast | ~2.5 m |
| Freight Cart | ~4 m wide |
| Cyclops Scale Freight | ~10 m+ long |
| **Large Creature** | **~6 m+ tall** |

**This likely resolves C-09.** The Tree Ent at 18–24 ft (5.5–7.3 m) falls inside the existing
**Large Creature (~6 m+ tall)** class — so the class is not missing, the Ent simply is not named
in it. The Royal Freight Gate is additionally annotated "Freight Clearance ~6 m+ Wide," and the
Great Drop Bridge sheet gives a ~10–15 m deck scale.

### 8.2 The unregistered resources have full production concept art (DH_07, DH_08)

**This escalates C-36 from "map legend entries" to "approved node art."**

`DH_07` is a dedicated sheet titled **"Dwarven Highlands Rare and Special Resources"** rendering
seven harvestable nodes: **Granite · Silver Ore · Runestone · Storm Crystal · Sulfur · Dwarven
Salvage Pile · Quarry Rubble Pile.** Runestone is a standing stone with *glowing* rune carvings.

`DH_08` **"Mineral Variants"** adds five node visuals: Highland Granite Boulder · **Alpine
Riverstone Cluster** · Dwarven Quarry Stone · **Mountain Wall Metal Seam** · **Mountain Wall
Coal Seam.**

Two consequences beyond C-36. **Riverstone now has art too.** And the two "Mountain Wall" seams
are **wall-integrated nodes, not freestanding boulders** — which the harvest-proxy architecture
(C-27) must handle as a distinct placement class.

### 8.3 Build suitability has six classes, not five (DH_12)

`DH_12` is actually titled **"Build Suitability and PvP Flow Map"**, not "Strategy Map Poster."

| Map class | Written equivalent |
|---|---|
| 1 Large Settlement Zones (Best for Cities & Strongholds) | DH-B1 |
| 2 Medium Defensive Zones (Strong Defensive Advantage) | DH-B2 |
| 3 Hidden Outpost Zones (Concealed / Hard to Find) | DH-B3 |
| 4 Temporary Camp Zones (Short-Term / Forward Camps) | DH-B4 |
| 5 Limited-Build Zones (Utility Pockets / Restricted) | **DH-B5 (part)** |
| 6 Permanent No-Build Zones (World Objects / Corridors) | **DH-B5 (part)** |

**Written DH-B5 collapses two distinct map classes.** Limited-build utility pockets and
permanent no-build cores are different rules and should be separate tags.

The sheet's stated design purpose is worth quoting: *"Guides where players can build, how
attackers can reach, and where routes must remain open to ensure fair play and strategic
diversity."* Its PvP overlay adds **Bypass Routes (Prevent Full Lockdown)** and **Protected
Travel Corridors (Must Remain Open)** — the anti-monopoly rules made spatial.

### 8.4 Stonewater Ruins, Crownwall, and Hammerfall gain full structure

The written bible gives these three districts **prose only — no sector, route, or build-zone
codes.** The masters supply all of it.

**Stonewater Ruins (DH_17)** — R1 Lower Stonewater Gate · R2 Western Masonry Quarter · R3 Old
Civic Spine · R4 Workshop & Foundry Ward · R5 Aqueduct & Waterworks Quarter · R6 Ironvein
Freight District · R7 Hallward Heights. Routes **R-R1…R-R9**, including **R-R9 Rooftop & Parapet
Network.** Build zones **R-A…R-F.**

**Crownwall (DH_33)** — C1 Crownwater Lower Apron · C2 Western Crownwall Shelves · C3 Seven
Kings Road · C4 Central Crownwater Steps · C5 Eastern Crownwall Traverse · C6 Northern Alpine
Bowl · C7 Frostline and Broken Crown Approaches. Build zones **C-A…C-F.** Its regional note
introduces an economic mechanic: *"Control roads & chokepoints to **tax trade** and secure
resource flows."*

**Hammerfall (DH_39)** — H1 Stonewater Approach · H2 Fallen Foundry · H3 Western Bridgehead ·
H4 Central Bastion (Protected) · H5 Gorge Floor · H6 Eastern Bridgehead · H7 Broken Crown Pass.

### 8.5 Two whole traversal systems with no written basis

**Rooftop Movement classes (DH_20)** — RT-1 Open Rooftops (Easy Traverse) · RT-2 Partial Cover ·
RT-3 High/Vertical · RT-4 Restricted/Hazardous. A four-tier vertical traversal grammar for ruin
districts, tied to R-R9.

**Migration Routes (DH_20)** — nine named creature migration corridors, RM-1…RM-9: North
Crownwall · Highland Shelf · Western Ridge · Ironvein Supply · Aqueduct Corridor · Eastern
Terrace · Southern Valley · Watercourse Migration · Trade Road Migration.

### 8.6 Creature AI behaviour, in production detail

`DH_39` is the richest ecology sheet in the set. It carries **five species absent from every
written roster** — **War Boar · River Stalker · Grove Stalker · Stone Hound · Gore Mauler** —
plus Scavengers (rats, vultures), each with an authored behaviour spec:

| Species | Behaviour |
|---|---|
| River Stalker | Lurks in deep pools and under bridges; ambushes swimmers and creatures drinking; most active at night and during storms |
| Grove Stalker | Stealth hunter in trees and brush; strikes ambushers and isolated players |
| Stone Hound | Pack hunter in rocky mid-terrain; guards pathways and resource shelves; more active in daylight |
| Gore Mauler | Aggressive, territorial; charges from brush and cave mouths; roams riverbanks and lower gorge |
| Giant Mountain Goat | Herds along upper cliffs; flees combat; **can be spooked into stampedes** |

`DH_33` adds **movement-pattern classes** usable directly by the Wildlife Director: Goat
**Grazing Circuit** · Wolf **Territory Chain** · Forge Boar **Mineral Route** · Eagle **Nesting
Cliffs** · Cyclops **Rotating Patrol.**

`DH_39` also defines **weather-driven behaviour**: rain makes river creatures more active ·
foundry venting attracts scavengers · gust winds send eagles soaring and goats to sheltered
ledges · night gives predators the gorge. And a five-tier **Activity Intensity** scale.

**Alpha variants (DH_20)** — "**Alpha Wolf Eligible Territory**" and "**Alpha Cave Bear Eligible
Territory**" use the same rotating-eligibility pattern as the salvage caches. Alpha wild variants
appear in no written document; the level model's Apex tier is a different concept.

Also from `DH_20`: **"Cave Bear dens reset on server cycles"** — a persistence rule — and a
designed **low-hostility transit core** (R3, "no normal hostile habitats") plus **Emergency Route
Buffers**.

### 8.7 Storm Roc — C-37 corrected

`DH_20` states plainly: **"Storm Roc (External Presence Only) — Not a local habitat; periodic
overflight,"** and its notes repeat *"Storm Roc appears only as external event (not a local
habitat)."*

**Storm Roc is therefore not an unregistered DH species.** It is an explicit flyover event,
consistent with the written roster placing it under Sky/Mythical. **Struck from C-37.**

### 8.8 Great Drop Bridge and Upper Ember — DH-CR-002 and the thermal rules verified

`DH_47` is the Great Drop Bridge hero sheet, and it forecloses any operational reading:
subtitled *"STATIC ENVIRONMENTAL LANDMARK • PERMANENTLY DEPLOYED • NON-MECHANICAL,"* with
*"Purely decorative—no gameplay function"* on the chains and counterweights, *"Machinery
explains functionality but is not interactive,"* and in the gameplay notes **"No activation, no
power, no repair objectives."** It also confirms *"Bridge is a major route, not the only route"*
and details six route layers across the gorge including **Alternate Bypasses** that
*"prevent total bridge monopolization."*

`DH_61` Upper Ember: *"**Non-functional and ancient—no power, no mechanisms**"* ✓. Nine named
material studies and six Dwarven thermal warning glyph designs. The **rune-etched service marks
and pressure runes** ground Runestone (§8.2) in the established visual language.

### 8.9 Engine-level direction the written docs omit

`DH_32` Highrock quarry sheet carries an **Unreal Engine Notes** panel: modular rock faces and
quarry cuts · layered landscape materials (granite, scree, soil) · **Nanite for rock detail,
Lumen for lighting** · foliage sparse and localised in cracks and soil.

**Lumen is specified nowhere in the written documents.** The DH bible names Nanite, HLOD, and
material strategy but never a global illumination choice.

The same sheet gives hard dimensions: **Cart Road 6–8 m wide · Pack Path 2–3 m wide · Vertical
Change 5–20 m · Remnant Density ~5–8%** (matching written Highrock). `DH_16` gives the Highland
Freight Bridge **10–12 m usable width for carts and pack animals**, matching the written
freight-bridge class exactly.

### 8.10 Ruin-density conflicts — and proof the correction register works

`DH_54` Broken Crown Royal Road sheet states **"Moderate ruins density ~10–15%"** and
**"Sparse ruins ~10% coverage."** **DH-CR-005 sets Broken Crown at ~2–4%, max ~5% per sector** —
a 3–5× contradiction, and the atlas index annotates this very image with the corrected figure.

**This is the Visual Authority Rule and the correction register doing exactly their job**: the
sheet carries a stale percentage and the written rule overrides it. Logged as **C-45** with the
image located, so nobody art-passes to 15%.

`DH_46` Hammerfall then prints a **Ruin Density Guide of 30%** — and Hammerfall has **no written
density figure at all**. Given that BC's sheet needed a 3–5× correction, 30% should not be
trusted without a ruling.

### 8.11 The underground map is reference-only, and that matters

`DH_11` is correctly quarantined, but it contains content the surface rules forbid: a legend
class for **Relic / Boss Areas**, **Sealed Progression Gates**, a **Boss Activation Chamber** at
Crown Vault, **Trap Corridors**, and the note *"Sealed gates require keys or progression events
to open."*

**The surface spec states Crown Vault is "Sealed — no boss chamber or mechanism."** The
underground map contradicts that directly. Because interiors are deferred under DH-CR-006 this
is a **future** conflict, not a live one — but it must never be read as authorization. Logged as
**C-48.**

One useful detail: *"Vertical shafts may have lifts, winches, or **climb routes**"* — evidence
the **climb system of C-30 was intended**, not merely referenced by accident. It also confirms
the VS1 "small sealed maintenance entrance" as the underground map's **Stonewater Valley Edge
(Vent Shaft)**.

### 8.12 Label artifacts and naming, newly located

| Artifact | Where | Correct form |
|---|---|---|
| "Bighorn Ram" | DH_03 | **Armored Ram** (DH-CR-009) |
| "Gray Wolf" | DH_03 | **Mountain Wolf** (DH-CR-009) |
| "HIGHIROCK" in title | DH_31 | Highrock — the typo the atlas index flags |
| "Ironwind Service Shelf" | DH_25, zone HQ-E | **Ironvein** Service Shelf, per DH_31's table |
| "Emberwash Reach — Dominion of Emberwash" | DH_33 global inset | **Ashen Reach** is the region; Emberwash is the river |
| "Downaren Highlands" | DH_28 | Unattested elsewhere. Probably an artifact like "Drenatter Falls" |
| "The Isolded" | DH_61 | Presumably "The Isolated" |

### 8.13 More objective-flavoured language

Beyond C-41's seasonal events, three sheets carry progression or NPC implications:

- `DH_17` design notes: **"Restore aqueduct flow to unlock water systems"** and **"Reopen roads
  to reestablish trade connectivity."** "Unlock" is objective language.
- `DH_39` bridge notes: **"Maintenance crews work during daylight hours"** — implies ambient
  NPCs, and no NPC system exists in any written document.
- `DH_39`: **"Bridge cache rotation draws traffic multiple times per day"** — a scheduled
  rotation cadence.
- `DH_16`: **"Fishing Access Shelf"** and **"Deep Current (Navigation)"** — reinforcing C-42's
  river-transport question and implying a fishing loop.

All are logged under C-41 and C-42 rather than as new entries, since they are the same two
questions: are dynamic/scheduled world events approved, and is river transport a system?

### 8.14 Density caution on the atmosphere pieces

`DH_09` Rivers and Ruins is a pure vista with four labels and no legend — but it renders **ruins
scattered densely across the whole landscape**, far above the 1–15% district targets and against
*"the Highlands are not one continuous ruined city."* It is a mood piece and the Visual Authority
Rule covers it, but it is exactly the image most likely to mislead an art pass. **Use the written
density figures, not this composition.**

---

## 9. Coverage — complete

**All 62 files have been read. They contain 60 unique images:**

| Duplicate pair | md5 |
|---|---|
| `DH_01` ≡ `DH_02` — the cover is reused as "Fantasy Map" | `cb21ecd3…` |
| `DH_03` ≡ `DH_48` — Broken Crown master committed twice | `b3304bac…` |

That reduced the 33 sheets listed as unread in the second pass to **31 genuinely unread**, all of
which are covered in §10 below.

> **Correction to the second pass.** §9 previously said the unread sheets contained "nothing
> structural — every taxonomy, legend, and scale in the atlas has now been captured." **That was
> wrong.** The per-district sheets carry taxonomies that appear nowhere else: a five-category
> salvage system with tier contents, terrain-grade and access-class scales, four incompatible
> elevation schemes, a six-event dynamic-environment system, turret buffer distances, creature
> movement classes, build-zone footprints in metres and hectares, and the only region-scale bar
> in the corpus. Assuming a per-district variant is a variant of a characterised type was the
> error; the sheets are cheap to read and were not.

**See also `12_APPROVED_SHEETS_FINDINGS.md`** for the 27 approved images embedded in the *other*
bibles — the thirteen Global Building sheets, eleven Global Resources figures, and the
authoritative world map. Those were outside this document's scope and had never been extracted.

---

## 10. Third pass — the 31 remaining sheets

Every sheet named here is newly read. Nothing in §1–§8 is retracted except the §9 sentence
quoted above.

### 10.1 Four incompatible elevation schemes — C-40 escalates, and gains its key

| District sheet | Scheme | Range |
|---|---|---|
| Stonewater Ruins (DH_18, DH_22) | 5 bands, absolute | Valley Floor 900–1,200 → Upper Heights 2,200 m+ |
| Highrock (DH_29) | 5 bands, absolute | Valley Floor 900–1,200 → High Peaks 2,100 m+ |
| Crownwall (DH_37) | **6 bands, region-relative** | Valley Floor 0–100 → Frostline 700–1,000 m |
| Hammerfall (DH_43) | **qualitative, no metres** | Gorge Floor → High Ridge |
| Broken Crown (DH_52) | 6 bands, **local datum stated** | 0–600 → Crown Peaks **2,600 m+** |
| Crown Summit (DH_58) | 6 bands | 1,700–2,100 → Protected Crown Peaks **3,850–4,400 m+** |

**DH_52 supplies the missing convention:** *"Heights are relative to Crownstep Lower Approaches
(0 m)."* Each district sheet is relative to its own local zero — which reconciles Stonewater
Ruins' 900 m floor with Crownwall's 0 m floor without either being wrong.

**What it does not reconcile:** Broken Crown reaches 2,600 m and Crown Summit 4,400 m against a
written playable envelope of **0–2,300 m**. One ruling on the datum convention covers all
districts; the ceiling needs a separate one. Both are C-40; the ceiling half is logged as
**C-62**.

### 10.2 The slope taxonomy is region-wide — with one outlier

Four sheets (DH_22, DH_29, DH_52, DH_58) print the identical key: **Easy 0–15° · Moderate 15–30°
· Hard 30–50° · Near-Vertical 50°+**.

**DH_43 (Hammerfall) alone prints Hard 30–45° and Very Hard 45°+**, and is also the only sheet
tying slope to buildability: *ideal for building · some terracing · limited building · **not
buildable***. Four-to-one makes 50° the likely intent, but the number gates build-placement
validation, so it needs a ruling rather than a majority vote. Logged as **C-63**.

DH_58 states the consequence explicitly and is the most implementable line in the atlas:
**"Slope affects build viability, traversal speed, and logistics cost."**

### 10.3 The salvage system — five categories, four tiers, with contents

Stonewater Ruins (DH_19) defines the categories: **Civic · Industrial · Crafting · Freight ·
Rooftop Salvage**, with tier markers T1 Common / T2 Uncommon / T3 Rare / T4 Exceptional.
*(Note the letter collision: this "T" is a salvage tier, unrelated to the T1–T4 travel classes
in §1.)*

Hammerfall (DH_40) supplies what the tiers actually yield:

| Tier | Contents |
|---|---|
| T1 | Quarry rubble, chain fragments, broken brackets |
| T2 | Mechanical parts, common industrial debris |
| T3 | Refined metal fragments, quality components |
| T4 | **Rare silver scrap, dwarven alloy scrap** |

Broken Crown (DH_49) splits T3 by eligibility — **T3V Vaultward Eligible (5 sites)** and **T3D
Drakefire Eligible (5 sites)** — matching the "eligibility overlay" pattern that recurs across
the atlas (silver-eligible seams, cache-eligible remnants, den eligibility, nesting eligibility).

**"Dwarven alloy" is a material name with no registry entry.** Logged as **C-64**.

### 10.4 Rotating caches and seasonal resets — an unwritten world-state system

- DH_40: **Rotating Maintenance Cache** — "caches move between designated cache points," with
  three points on the bridge (West Platform, Central Bastion, East Platform).
- DH_26: **Tier 3 Cache-Eligible Remnant — 5 locations**, numbered on the map.
- DH_49 footer: *"Resources, salvage sites, and routes **reset on seasonal cycles**. Active-cache
  locations **rotate**. Plan expeditions accordingly."*

Seasonality appears on five separate sheets — seasonal water levels (DH_15), seasonal migration
saddles (DH_35), seasonal tarns and snowmelt (DH_52, DH_57, DH_58), seasonal water sources
(DH_49), and DH_57's note *"seasonal variation applies (see design docs)"* — **which references a
written document that has never been supplied.** Logged as **C-65**.

### 10.5 Dynamic environmental events — a direct prohibition collision

DH_44 prints an "Environment & Dynamic Events" panel naming six events with their affected
districts:

| Event | Districts |
|---|---|
| Hammerfall River Rise | H5, lower H2/H6 edges |
| Gorge Washdown | H5 |
| Industrial Stormwash | H2, H3, H6 |
| Foundry Venting | H2 |
| Maintenance Cache Rotation | H3, H4, H6 |
| Gorge Thermal Mist | H2, lower H4, H5 |

DH_40 adds: *"Gorge routes are hazardous — watch for **flash floods** and debris."*

The locked prohibition bans "dynamic rockfalls, road closures, movement-control weather, wind
knockback, snow traction changes, or unavoidable environmental stunlock." River rise, washdown,
stormwash and flash floods are dynamic water events capable of closing a route. **Reported, not
resolved.** Logged as **C-66**.

### 10.6 Building and PvP data the written spec lacks

**Build-zone footprints, in real units.** Stonewater Ruins gives metres (DH_21): R-A ~220×160 m,
R-B ~200×150, R-C ~200×140, R-D ~190×140, R-E ~210×150, R-F ~200×150. Broken Crown gives
hectares (DH_52): BC-A ~5.2 ha, BC-B ~4.1, BC-C ~6.3, **BC-D ~18.7**, BC-E ~7.4, BC-F ~4.8.

**Terrain grade.** DH_21 prints a four-step guide — 1 Level Ground (easy build) · 2 Terraced/
Shelved (moderate) · 3 Sloped/Uneven (difficult) · 4 Cliff/Steep (very difficult). DH_51 prints
the same concept as a **five-pip meter** labelled "Terrain Grade / Foundation Difficulty." Four
steps or five is unsettled. Logged with C-63.

**Access classes per zone** (DH_21): Cart (Road) · Heavy-Haul (Large Cart) · Pack-Creature ·
Agile Mount · Foot (Paths/Stairs). Broken Crown's route-suitability key (DH_49) is the same idea:
Cart Suitable · Heavy-Haul Convoy · Pack Creature · **Agile-Scout Only**.

**Road classes** (DH_51): **Main Road · Pack Route · Agile Route** — a clean three-class taxonomy
applied across BC-R1…BC-R9.

**Turret restrictions — the only hard numbers anywhere.** DH_42: *"Turret Restriction Edge — 25 m
buffer from H-R7 route"* and *"15 m buffer from foundry route."* DH_21 marks "Turret Restriction
Corridors" without distances. Turrets have **no written bible** (the Siege and Automated Defenses
bible was never supplied), so these are the only figures in existence. Logged as **C-67**.

**Structure-suppression areas** (DH_40): *"reduced structure / deployable effectiveness within
area"* — a building-effectiveness modifier zone with no written counterpart, and directly
relevant to the P2 placement validator. Logged with C-67.

**Named siege equipment** (DH_42): *"Catapults, trebuchets, and rams have clear line-of-approach,"*
plus "infantry and **cavalry** approaches." Catapult, trebuchet, ram and cavalry are all absent
from the written combat spec.

**Spawn-protection geography** (DH_21): "Ironvein Freight Gate (**Protected Spawn Buffer**)",
"Hallward Gate (Emergency Buffer)"; DH_57: "**Deepgate Spawn-Free Buffer**."

**Anti-monopoly placement law** (DH_19), stated as four rules: resources distributed across
multiple districts · no single district provides all resources or salvage types · key high-value
nodes protected by terrain or approach restrictions · transfer points enable balanced trade and
redistribution. This is a genuine design law for resource placement and belongs in the resource
registry.

### 10.7 Creatures — the approved roster, and three incompatible rarity tables

**DH_41 is the most authoritative creature sheet in the atlas.** It prints an "**Approved
Hammerfall Creature Roster**" of twelve species under the banner "**approved roster only — no
unapproved species**": Giant Mountain Goat, Mountain Hare, Mountain Wolf, Regular Boar, Forge
Boar, Armored Ram, **Rock Lizard**, Dwarven Cave Bear, Giant Eagle, **Cyclops**, Alpha Mountain
Wolf, Alpha Cave Bear — with **Storm Roc (External Only)** listed separately.

This **confirms §8.7**: Storm Roc is an external flyover event, not a resident species. DH_50 and
DH_57 restate it — *"rare sky-event pass over the region, not a resident spawn"* — and DH_50 adds
airspace rules: a **Storm Roc Airspace (Inaccessible Zone)**, a **no-fly buffer**, and "eagles
perch below the airspace limit and avoid the storm zone."

**The rarity assignments do not agree:**

| Species | DH_35 (Crownwall) | DH_41 (Hammerfall) | DH_44 (Hammerfall) |
|---|---|---|---|
| Armored Ram | Common | **Rare** | — |
| Rock Lizard | Common | Uncommon | — |
| Giant Eagle | Scarce | Uncommon | **Rare** |
| Dwarven Cave Bear | Uncommon | **Rare** | — |
| Cyclops | Uncommon | (roster only) | **Rare** |

DH_41 also writes "**Forest** Boar" where every other sheet says "**Forge** Boar" — typo or a
distinct species is unclear. Rarity drives spawn weighting, so this cannot be averaged. Logged as
**C-68**.

**DH_35 supplies the spawn-frequency taxonomy** the written docs lack: Common ("abundant spawns
across habitat") · Uncommon ("regular but limited") · Scarce ("infrequent and localized") · Rare
("very rare, unique spawns") · External ("not native; external presence").

**Two species are deliberately absent rather than missing:**
- **Fire Drake** — DH_50: "**Fire Drake surface population: ZERO.** No Fire Drakes on the
  surface. Drakefire activity is subterranean only." *"No emergence."*
- **Yeti** — DH_57: "**Yeti (Signs Only)**", "Yeti Signs Only (Beyond CM5)", with CSMG-10 as a
  "Yeti Signs Boundary."

Both are clean devices: the species exists in the fiction and leaves traces without appearing on
the surface roster.

**Cyclops is a working animal.** DH_57 labels it "**Cyclops (Freight)**" with a Cyclops Freight
Route and a Protected Freight Turnaround; DH_40 has "Cyclops Heavy-Haul Routes." That matches the
`DA_DH_ClearanceProfile` class "Cyclops Scale Freight ~10 m+ long" in §8.1 — and Cyclops is also
one of the five companions (267–640 cm table in `12_APPROVED_SHEETS_FINDINGS.md` §6).

**Movement classes CSM-1…CSM-6** (DH_57), effectively an AI state list: Inert/Minimal (roosting)
· Slow/Grazing/Foraging · Moderate/Patrol/Roam · Fast/Hunting/Pursuit · Traversal/Migration ·
Airspace/Aerial.

**Behaviour rules with mechanical shape:** "**Wolf Pursuit Corridor (finite range)**" and "pursuit
ranges" (DH_50) — a leash rule bound to geography; "**Cyclops route rotates on a timed regional
loop**" (DH_50); "**Drakefire-Edge React Zone — responds to interior sounds**" (DH_50); "all
wildlife reacts to CM6 without Drake pressure (**no apex threat**)" (DH_57).

**A time-of-day contradiction.** DH_27 (Highrock): "activity increases dawn/dusk/night. Night and
storm increase predator activity." DH_41 (Hammerfall bridge): "Peak activity Dawn–Midday ·
Moderate Midday–Dusk · **Low Night**." DH_41 is also internally odd — it names dawn as both peak
activity *and* one of the two "safest crossing windows." Bridge traffic and predator activity may
be different measures, but the sheets do not say so. Logged with C-68.

### 10.8 Boss-framework geography for two unapproved sites

The canon permits exactly one structured objective loop — **tribute → summon/activate → fight →
reward** — and states that **no specific boss is approved**, with Deepgate named as "a possible
future candidate only."

**Both candidate sites are fully sited on approved maps.**

*Crown Vault* (DH_49, DH_50, DH_51, DH_52): a **Vaultward Tribute Staging Terrace** (BC-F) · a
**Crown Vault Plaza (Activation Zone)** with a **No-Build / Activation Perimeter** · **Vaultward
Final Approach Routes** · a Crown Vault Gate · "Crown Vault (carved into massif)" with six
numbered approaches including a "Lower Tribute-Staging Terrace" and "Protected Entrance Plaza" ·
BC-F's role given as "**Vault Preparation** / Forward Base" · and the rule "no creatures camp at
the Crown Vault Gate or plaza."

That is tribute-staging, activation and approach control — the boss loop's first two steps, built.
**Crown Vault is not mentioned in the conflict register at all.**

*Deepgate* (DH_57, DH_58, DH_59): district **CM4 "Deepgate Approach"** · **Deepgate Main Portal**
· Deepgate Seep · **Deepgate Spawn-Free Buffer** · an exit arrow "**To Deepgate Interior (Deep
Mountain)**" · "Deepgate is carved directly into the massif with a broad freight approach and
turning yard" · "Deepgate links to Deep Mountain via Deepgate Main Portal."

Logged as **C-69**. Concept maps depicting these do not authorize building them — that is exactly
what the prohibition covers — but the design intent is now explicit enough that a ruling is
cheaper than repeated rediscovery.

**Interior destinations named on approved surface maps:** "To Drakefire Hollow **Interior**"
(DH_49, DH_51), "To Deepgate **Interior** (Deep Mountain)" (DH_57), "To Hall of the Fallen King
(Beyond Hallward Gate)" (DH_18), plus sealed-entrance props — **Ironvein Service Adit** (DH_26,
DH_29), **Maintenance Adit** and Western Maintenance Adit (DH_57), Cave-Mouth Turnaround (DH_52),
Upper Vent (Blocked) (DH_57). Every entrance façade ships sealed, so these are prop-and-signage
work, not interior work — but they should be checked against the DH_62 façade collection, which
does not obviously list all of them.

### 10.9 More prohibition-adjacent language

- **DH_27 prints the word "questing."** Its PvE threat guide reads: "Safer Pockets — lower
  activity zones ideal for travel, gathering, and **questing**." "No quests" is a locked rule and
  a literal pass condition in the content-validation matrix. Almost certainly generated-text
  slippage on a legend, but it is on an approved sheet and cannot be silently ignored.
  Logged as **C-70**, joining the §8.13 entries.
- **DH_37 lists a "Lift / Pack Elevator"** in its icon key, and **DH_45 describes "abandoned
  liftworks and hauling infrastructure, useful for salvage and repurposing."** The static
  abandoned reading is consistent with the ban on active machinery; a functional route icon is
  not. Logged with C-66.
- **DH_22 traversal legend: "Rooftop-Wall Route (parkour, ladders, zip)"** — ziplines appear
  nowhere in writing. Joins the §8.5 traversal systems.
- **DH_37 "Summit Wall (No Access)"** — a hard impassable boundary type, and the atlas's only
  statement of how the playable area is closed off.
- **DH_45 vs the Great Drop Bridge.** DH_45 calls the Hammerfall Bridge "the main crossing and
  trade route between upper and lower levels" over the **Stonewater Drop**, and DH_41 shows heavy
  traffic across it. If Hammerfall Bridge and the Great Drop Bridge are the same structure, "main
  crossing and trade route" collides with "permanently lowered, static, non-operational." §8.8
  verified DH-CR-002 on the Great Drop Bridge; whether the two names denote one bridge is not
  stated anywhere. Logged as **C-71**.

### 10.10 Scale — the atlas's only region-level metrology, and it is 16× off

DH_59 prints three scale bars:

| Bar | Range |
|---|---|
| World Map | 0–1,000 km |
| **Dwarven Highlands** | **0–200 km** |
| Crown Summit inset | 0–10 km |

The written envelope is **~12 × 12 km**. The DH bar implies ~200 km across — a ~16× discrepancy.
The sheet's own footer says "all locations, routes, and boundaries are approximate and intended
for gameplay navigation and development reference," and the visual authority rule keeps images
from setting measurements, so the written envelope governs. It is recorded because it is the only
world-and-region scale statement in the corpus and it disagrees with canon by an order of
magnitude. Logged as **C-72**.

District sheet scales, by contrast, are consistent and usable: Stonewater Ruins and Highrock
0–500 m, Crownwall / Hammerfall / Broken Crown / Crown Summit 0–1,000 m, with "1 cm ≈ 125 m"
(DH_21, DH_22) and "1 cm = ~250 m (in-game scale)" (DH_36).

### 10.11 Remnant density — a per-district ladder, with one district contradicting itself

| District | Printed density |
|---|---|
| Stonewater Ruins | **10–20%** ruin coverage (DH_24), "~15%" (DH_21) |
| Broken Crown | "approx. **95–98% natural**, **2–4% dwarven remnants**" (DH_53) |
| Crown Summit | "approx. **97–99% natural**, **1–3% remnants**, localized max ~5% near Deepgate" (DH_59) — but DH_58 says "approx. **10–20%** ruins/structures for clarity" |

DH_58 and DH_59 disagree about the same district by roughly an order of magnitude. This extends
the §8.10 density conflicts. Logged with C-72.

### 10.12 District and build-zone identifiers — three letter conflicts

| District | Disagreement | Majority |
|---|---|---|
| Highrock | DH_27 gives HQ-E = Crownstep Lower Bench and omits HQ-F; DH_29 and DH_30 give HQ-E = Ironvein Service Shelf, HQ-F = Crownstep Lower Bench | DH_29 + DH_30 |
| Broken Crown | DH_51 gives BC-C = Crownshadow Terrace, BC-F = Vaultward Lower Terrace; DH_52 and DH_53 give BC-C = Vaultward Lower Terrace, BC-F = Eastern Service Shelf | DH_52 + DH_53 |
| DH-VS1 | DH_15 labels the build zones **1–8**; DH_13 and DH_14 name them **A–H** | DH_13 + DH_14 |

Crownwall district names also drift between sheets (C2 "Western Quarry Shelves" vs "Western
Crownwall Shelves"; C4 "Central Steps Plateau" vs "Central Crownwater Steps"; C5 "Eastern
Traverse" vs "Eastern Crownwall Traverses"), and DH_15 shortens VS1's sub-district 1 from "Upper
Stonewater Headlands" to "Upper Headlands." These are the identifiers that become Data Asset
names and save-data keys, so they need settling before P0-005 creates them, not after. Logged as
**C-73**.

### 10.13 Route and district systems, now fully enumerated

| District | Routes | Districts | Build zones |
|---|---|---|---|
| Stonewater Ruins | R-R1…R-R9 (Old Stonewater Road, Highrock Masonry Road, Hammerfall Industrial Road, Ironvein Freight Road, Hallward Processional Road, Aqueduct Service Route, Western Outer Bypass, Eastern Ruin Bypass, Rooftop & Parapet Network) | R1…R7 | R-A…R-F |
| Highrock | HQ-R1…HQ-R8 (Highrock Quarry Road, Crownstep Road, Ironvein Service Road, Great Cut Haul Circuit, Western Ridge Road, Stonewater Service Descent, Eagle Ridge Path, Lower Forest Bypass) | HQ1…HQ7 | HQ-A…HQ-F |
| Crownwall | named hauling routes (Lower Granite Run, Eastern Ore Road, Highrock Quarry Link, Hammerfall Industrial Route, Alpine Expedition Loop) | C1…C7 with C2-A…D and C5-A…D sub-shelves | C-A…C-F |
| Hammerfall | H-R1…H-R7 (Hammerfall Great Road, Fallen Foundry Road, Broken Crown Road, Gorge Floor Route, Northern Rim Bypass, Southern Industrial Bypass, Bridge Maintenance Route) | H1…H7 | H-A…H-E |
| Broken Crown | BC-R1…BC-R9 (see §10.6 for classes) | BC1…BC7 | BC-A…BC-F |
| Crown Summit | CM-R1…CM-R9 (Heavy Freight Road, Cart-Compatible Road, **Partial-Cart** Mountain Road, Pack-Creature Traverse, Royal Spine Ledge, Rock Lizard Wall Route, Frostward Transition, Maintenance Route, Natural Regional Bypass) | CM1…CM7 | CM-A…CM-E |

Six named hauling loops at Hammerfall (DH_40) and five commodity hauling routes at Broken Crown
(DH_49) — including a **water hauling route** — give the logistics layer real structure. Broken
Crown also names seven logistics nodes by function (convoy assembly, load and staging, pack
transfer, caravan muster, freight staging, tribute staging, pack rest and repair).

### 10.14 Other named content worth keeping

**New geography:** Seven Kings Road and its no-build landmark core (DH_18, DH_34) · Stonewater
Drop (DH_45) · Ember Scar geothermal rift (DH_52) · Stormwatch/Stormrift Crown and Broken Diadem
(DH_49, DH_50) · Frostward Saddle to Frostveil (DH_57) · Crownwater Convergence and three named
tributaries (DH_34, DH_35) · Chainhouse, Blackhammer Coal Yard, Fallen Foundry (DH_40) · Mason's
Exchange, Founders' Forum, Broken Gearworks (DH_18) · King's Shoulder and Royal Freight Gate
(DH_57, DH_58).

**Resource classifications that conflict with each other:** granite is graded three different
ways — plain "Granite" in the registry, **Standard / Dense / Rich** concentrations at Highrock
(DH_26), and **Granite Bands G1–G4** at Broken Crown (DH_49). Logged with C-64.

**More unregistered resources**, extending C-36: **Copper** and "rare metals" (DH_49) · **Storm
Crystal** exposure (DH_34, DH_50) · **Dwarven Salvage** as a resource type with "rare finds"
abundance (DH_34) · Silver as a "**chance node**" (DH_34) and "Rare Silver Seam (Cliff)" (DH_26).
DH_34 also supplies an abundance vocabulary — Abundant / Rich Veins / Dense Seams / High Volume /
Rare Finds / Chance Node / Sparse Exposure — and DH_49 a five-step intensity scale (Sparse /
Light / Moderate / Rich / Very Rich).

**Hydrology as a build constraint (DH_15):** three water levels — **Maximum Stonewater Rise**
(seasonal high) / Average (normal flow) / Minimum (dry season) — with the production note "**build
terraces positioned above maximum seasonal rise**," and a cross-section dedicated to it. This is a
placement rule with a hydrology dependency and no written counterpart. Logged with C-65.

**Biome ladder (DH_58):** "distinct biome transitions: **temperate → alpine → subalpine →
snowline → glacial peaks**." DH_59 states that Crown Summit "**is not a separate biome** and
remains part of the mountain realm."

**Crownwall build guidance (DH_36)**, unusually concrete: only C-A has viable river-terrace soil
and "all other zones have minimal arable land" · C-F is coldest, C-B and C-D see frequent snow
exposure · C-A, C-D, C-E have direct cart access, C-B needs a short spur · C-B, C-D, C-F are
overlooked from above. Broken Crown adds "**water sources are limited and highly contested**" and
"**no area is invulnerable; layered defenses and mobility win**" (DH_51).

**Restoration language (DH_18):** "**restore aqueduct flow to unlock water systems**" and
"**reopen roads to reestablish trade connectivity**." Whether these are player-facing unlocks or
level-design intent is not stated; as written they read as world-state progression, which sits
close to the objective-loop prohibition without being a quest. Logged with C-70.

### 10.15 Sheets that are art direction only

`DH_01`/`DH_02` (cover) and `DH_10` ("Kingdom of Stonewater") are illustration plates whose only
new content is naming — Crown of the Mountain, Hammerfall Bridge, Stonewater River, Stonewater
Falls, Elderwood. `DH_23`, `DH_30`, `DH_53`, `DH_59` are world locators; their world-label
disagreements are resolved by the authoritative Master Vision map — see
`12_APPROVED_SHEETS_FINDINGS.md` §5. `DH_24` is a ruin-density and material-palette concept sheet
(useful for the 10–20% figure). `DH_15` and `DH_22` are terrain blockouts carrying the data above.
