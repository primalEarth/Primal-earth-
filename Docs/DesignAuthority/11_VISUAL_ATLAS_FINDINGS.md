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

**Review status:** 11 of 62 read in detail — the regional atlases and the district masters that
carry the legends. The remaining ~51 are per-district variants of the same overlay types
(resource, ecology, build/PvP, terrain, locator) plus architectural concept sheets. Findings
below are from the 11.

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

### P — PvP exposure, taxonomy not found

DH_03 carries a **PvP Flow Overlay** (Major Conflict Corridor · High Visibility Pass /
Chokepoint · Flanking / Alternative Pressure · Convoy / Staging Area) and DH_55 marks discrete
**PVP Pressure / Conflict** points. Neither is a numbered 1–3 scale. **P remains undecoded.**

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
