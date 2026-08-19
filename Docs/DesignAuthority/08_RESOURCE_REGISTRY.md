# RESOURCE REGISTRY — COMPLETE REFERENCE

Every resource value in one place. Machine-readable equivalent:
`tuning/resource_defaults.yaml`.

**Source:** Global Resources, Harvesting & Early Crafting Design Bible, Rev 1.0 July 29 2026
(Copy B), plus the numeric provisions Copy B omitted that survive only in the July revision
(Copy A). **Every Copy-A-sourced value is marked.** See conflict C-20 — this is not optional
bookkeeping; the tool-bias table P1-005 tests is one of them.

---

## 1. Raw core materials — 17

| Material | Primary source | Primary uses |
|---|---|---|
| Stone | Common rocks, boulders, rubble | Tools, structures, stations, ammunition |
| Flint | Rocks and flint-rich nodes | Primitive tools, ignition, weapon components |
| Metal Ore | Metal-bearing rocks and veins | Smelted into Refined Metal |
| Coal | Coal deposits and seams | Fuel, forging, selected crafting |
| Clay | Riverbanks, wet sediment, clay beds | Binding Paste, pottery, station and building parts |
| Salt | Mineral deposits, caves, dried beds | Food preservation, recipes, crafting |
| Wood | Trees, logs, fallen branches | Structures, tools, stations, fuel, saddles |
| Fiber | Grass, shrubs, reeds, selected plants | Clothing, building, beds, tools, saddles |
| Berries | Berry shrubs | Food, creature feeding, farming, recipes |
| Medicinal Herbs | Recognizable herb patches | Healing, antidotes, creature care |
| Bindroot Sap | Bindroot clusters, roots, selected logs | Binding Paste |
| Seeds | Plants, shrubs, berries, herbs | Farming and cultivation |
| Raw Meat | Ordinary creatures | Food, carnivore feed, cooking, preservation |
| Hide | Creatures with usable skin | Clothing, armor, saddles, beds, grips |
| Bone | Creatures and bone piles | Primitive crafting, decorations, fertilizer, **Hide armor reinforcement** |
| Fur | Cold-adapted and heavily furred creatures | Insulation, saddles, bedding, **Fur-Lined armor** |
| Water | Freshwater sources and containers | Drinking, cooking, farming, medicine |

## 2. Secondary and processed

| Material | Source or production | Role |
|---|---|---|
| Hardwood | Mature/ancient trees, large logs | Midgame reinforcement, saddles, gates, siege frames |
| Common Mushrooms | Forests, caves, wetlands, damp ruins | Food, medicine, taming, fertilizer |
| River Reeds | Riverbanks and wetlands | Usually yields Fiber; specialized woven recipes may use Reeds |
| Fallen Branches | Forest floors, storm damage | Usually converts directly into Wood |
| **Refined Metal** | 2 Metal Ore @ Basic Forge | Metal tools, weapons, armor, stations, structures, machinery |
| **Binding Paste** | 2 Bindroot Sap + 3 Clay @ Mortar and Pestle | Metal construction, reinforced gates, advanced components |
| **Fertilizer** | Composted creature waste and organic matter | Crop growth; exact recipe deferred to farming balance |
| **Blasting Powder** | 3 Coal + 2 Salt + 1 Bindroot Sap @ Mortar and Pestle | Explosives. **APPROVED addition — see C-21** |
| Cooked Meat | Raw Meat @ Campfire or Cooking Pot | Safer food, longer shelf life |
| Preserved Meat | Raw Meat + Salt @ drying/preservation | Long-duration travel and storage food |
| **Granite** *(regional)* | Dwarven Highlands granite | Granite Reinforcement Kit. **Weight and stack unpriced — C-19** |

### Simplification rules — do not add

One Metal Ore → one Refined Metal; **no copper-tin-bronze chain.** Fiber replaces thatch.
Hide replaces leather. Coal is the solid-fuel role; no charcoal. Raw Meat is the animal-food
baseline; regional meats only where they create meaningful gameplay.
**Binding Paste is the only universal construction binder** — no alternate cement, mortar,
resin adhesive, or regional substitute.

> Blasting Powder is an **approved exception**, not a violation.

## 3. Item weight and stack registry

`[weight per unit, stack size, spoils]`

| Item | Weight | Stack | Spoils | Spoil duration |
|---|---|---|---|---|
| Stone | 0.40 | 100 | No | — |
| Flint | 0.20 | 200 | No | — |
| Metal Ore | 0.80 | 100 | No | — |
| Refined Metal | 0.60 | 100 | No | — |
| Coal | 0.25 | 200 | No | — |
| Clay | 0.20 | 200 | No | — |
| Salt | 0.10 | 300 | No | — |
| Wood | 0.25 | 100 | No | — |
| Hardwood | 0.50 | 100 | No | — |
| Fiber | 0.02 | 500 | No | — |
| Berries | 0.03 | 200 | **Yes** | **45 min** ᴬ |
| Medicinal Herbs | 0.02 | 200 | **Yes** | **120 min** ᴬ |
| Bindroot Sap | 0.10 | 200 | No | — |
| Seeds | 0.01 | 300 | **No** — see D-006 | — |
| Raw Meat | 0.10 | 100 | **Yes** | **20 min** ᴬ |
| Hide | 0.05 | 300 | No | — |
| Bone | 0.15 | 200 | No | — |
| Fur | 0.08 | 200 | No | — |
| Common Mushrooms | 0.05 | 100 | **Yes** | **60 min** ᴬ |
| Specialized Reeds | 0.03 | 200 | No | — |
| Binding Paste | 0.10 | 250 | No | — |
| Fertilizer | 0.50 | 50 | No | — |
| **Blasting Powder** | **0.15** | **100** | No | — |
| Cooked Meat ᴿ | 0.10 | 100 | **Yes** | **60 min** ᴬ |
| Preserved Meat ᴿ | 0.08 | 100 | **Yes** | **8 hours** ᴬ |
| **Granite** | **0.50 (D-003, NOT APPROVED)** | **100** | No | — |

**ᴬ** = value exists only in the superseded July revision (Copy A). Copy B replaced the
duration column with a boolean, so **`FMRItemInstance.SpoilAtUtc` cannot be populated from
Copy B alone.** See C-20.
**ᴿ** = restored as an omission by product-owner ruling. Copy B defines the processing chains
that produce these but omits them from its weight registry.

**Spoilage uses stack timers, not per-item freshness percentages** ᴬ.

**Non-spoiling:** Stone · Flint · Metal Ore · Refined Metal · Coal · Clay · Salt · Wood ·
Hardwood · Fiber · Bindroot Sap · Hide · Bone · Fur · Binding Paste · Fertilizer.

### Water and containers

Water is tracked as **container volume**, not loose inventory stacks. Empty primitive
Waterskin 0.5; full ~2.0. Larger containers define their own empty weight and filled
capacity. **Water transfer is server-authoritative.** Snow and ordinary Ice may temporarily
exist as inventory inputs for melting; their production role is subordinate to Water.

## 4. Carried equipment weights

| Item | Weight | Stack |
|---|---|---|
| Stone Pick | 2.5 | 1 |
| Stone Axe | 3.0 | 1 |
| Flint Knife | 1.0 | 1 |
| Primitive Sickle | 1.5 | 1 |
| Wooden Club | 2.0 | 1 |
| Stone Spear | 3.5 | 1 |
| Primitive Bow | 2.0 | 1 |
| Stone Arrow | 0.05 | 100 |
| Torch | 1.0 | 10 |
| Fiber Clothing Set | 2.0 | 1 set |
| Waterskin (empty) | 0.5 | 1 |
| Waterskin (full) | 2.0 | 1 |
| Bedroll | 3.0 | 5 |
| Primitive Backpack | 2.0 | 1 |
| Small Storage Crate | 10.0 | 1 |
| Repair Bundle | 2.0 | 5 |
| Metal Pick | 3.0 | 1 |
| Metal Axe | 3.5 | 1 |
| Metal Knife | 1.2 | 1 |
| Metal Sickle | 2.0 | 1 |
| Metal Sword | 4.0 | 1 |
| Metal Shield | 6.0 | 1 |
| Metal Hammer ᴿ | 3.0 | 1 |

### Placeable station carried weights

| Station | Weight |
|---|---|
| Campfire | 8 |
| Mortar and Pestle | 12 |
| Clay Cooking Pot | 10 |
| Drying Rack | 15 |
| Primitive Rain Collector | 20 |
| Compost Bin | 20 |
| Primitive Workbench | 25 |
| Basic Forge | 40 |
| Smithing Bench | 30 |

## 5. Harvesting — tool bias (LOCKED, source Copy A §7.2 ᴬ)

| Resource group | Primary | Secondary |
|---|---|---|
| Stone / Flint | Pick 1.00× | Axe 0.45× |
| Metal Ore / Coal / Salt | Pick 1.00× | Axe 0.25× |
| Wood / Hardwood | Axe 1.00× | Pick 0.35× |
| Fiber / Reeds / Herbs / Berries | Sickle 1.00× | Hands 0.55× |
| Bindroot Sap | Sickle or Axe by node 1.00× | Hands 0.40× |
| Meat / Hide / Bone / Fur | Knife 1.00× | Axe 0.50× |

**Tool roles.** Hands — Fiber, Berries, Herbs, Seeds, loose pickups; no tool needed, lowest
bulk rate. Pick — primary mining. Axe — primary tree and log. Sickle — high plant efficiency.
Knife — primary creature harvest. Specialized creature — species-dependent family, high
volume plus weight reductions. Automated system — approved late-game categories only, with
server-validated rates and storage permissions.

**Wrong-tool behavior.** A wrong tool still gathers a compatible resource at lower yield so
players are never hard-blocked, but it must **never** match the intended tool or a
specialized gathering creature.

> **SEPARATION RULE:** combat damage, harvest damage, structure damage, and resource
> efficiency are **separate values.**

**Dwarf mining bonus:** `FinalYield = BaseNodeYield × ToolModifier × RegionModifier ×
(1.00 + DwarfMiningBonus)`. Round only after all approved multipliers. **Yield only, never
node damage.** Valid targets: Stone, Flint, Metal Ore, Coal, Salt, Granite, approved regional
mineables.

## 6. Mineable node families

| Family | Outputs | Visual identity |
|---|---|---|
| Common Rock | Stone; secondary Flint | Most common global node |
| Flint-Rich Rock | High Flint; lower Stone | Dark, sharp fractures, glossy broken edges |
| Metal-Bearing Rock | Metal Ore; Stone | Rust-red and metallic mineral veins |
| Coal Deposit | Coal; small Stone | Matte-black brittle layers or wall seam |
| Clay Deposit | Clay | Soft damp sediment mound or exposed bank |
| Salt Deposit | Salt; small Stone | Pale mineral crust, crystalline surface |

### Node size and quality tiers ᴬ

| Tier | Health | Total yield | Rare/secondary chance | Respawn | Placement |
|---|---|---|---|---|---|
| Small | 0.55× | 0.50× | 0.75× | 0.75× | Starter zones, scattered pickups |
| Standard | 1.00× | 1.00× | 1.00× | 1.00× | Most world placement |
| Large | 1.80× | 2.00× | 1.20× | 1.35× | Resource-rich and dangerous areas |
| Rich | 2.50× | 3.00× | 1.50× | 1.75× | High-risk extraction zones |

**All four columns are Copy A only.** Copy B replaced this table with qualitative
Fast/Normal/Slow and Low/Normal/High. The rare-chance and respawn multipliers appear in **no
downstream document at all** — add them to `tuning/resource_defaults.yaml` before P1-005.

**~80–90% of ordinary mineable nodes** in each environment use the global geometry and
gameplay families ᴬ. Biomes change material instances and dressing only: moss and wetness in
forests, dust in plains, frost in cold regions, ash and heat staining in Ashen Reach, mud in
wetlands, salt or sand weathering on islands.

### Node health (Addendum, PROPOSED)

| Node | Health |
|---|---|
| Common / Flint Rock | 150 |
| Metal-Bearing Rock | 220 |
| Coal Deposit | 200 |
| Clay Deposit | 120 |
| Salt Deposit | 140 |
| Standard tree | 200 |
| Fiber / berry / herb | 40 |
| Bone pile | 90 |

**Harvest damage:** Hands 8 · Stone/Flint tools 25 · Metal tools 40. Multiplied by the
tool-bias table, not replacing it.

## 7. Harvestable trees

~95% of ordinary gameplay trees are harvestable. The remaining ~5% may be non-harvestable
distant forest, landmark, cliff-integrated, protected-spawn, or traversal-preservation
scenery. **A regional tree becomes harvestable only after explicit design approval.**

Approved temperate/alpine foundation: **Stonepine · Crown Fir · Highland Birch · Mountain
Cedar.** A small number of reusable base models create variety through scale, rotation,
branch condition, bark tint, foliage density, moss, frost, snow, and regional overlays.

| Size | Health | Yield | Role |
|---|---|---|---|
| Young | 0.5× | 0.4× | Fast early gathering; uncommon in dense base fields |
| Standard | 1.0× | 1.0× | Most common |
| Mature | 1.8× | 2.0× | Longer harvest; better Hardwood chance |
| Ancient | 3.0× | 3.5× | Uncommon; highest normal Wood yield |

Axe-type tools prioritize Wood and Hardwood; Pick-type can obtain some Wood at reduced
efficiency. Mature and Ancient trees have the best Hardwood chance. Large trees take longer
and use a louder, larger falling presentation. **Fallen logs and stumps** may provide Wood,
occasional Hardwood, and occasional Bindroot Sap from root-heavy variants.

## 8. Environmental pickups and direct conversion

| World source | Output | Role |
|---|---|---|
| Loose Stone | Stone; occasional Flint | Hand gathered before a Pick exists |
| Fallen Branch | Wood; occasional Fiber | Hand gathered before an Axe exists |
| River Reeds | Fiber; occasional Seeds | Separate Reeds item only for specialized woven recipes |
| Berry Bush | Berries, Seeds, small Fiber chance | Hand gathering and farming loop |
| Herb Patch | Medicinal Herbs, Seeds | Medicine and creature treatment |
| Mushroom Cluster | Common Mushrooms | Food, medicine, taming, fertilizer |
| Bindroot Cluster | Bindroot Sap; small Fiber/Wood | Binding Paste ingredient |
| Bone Pile | Bone; rare contextual byproducts | Dens, caves, nesting grounds |
| Clay Bank | Clay | Wet sediment near water |
| Salt Crust | Salt | Mineral springs, caves, dried beds |

## 9. Respawn and suppression

```
Harvest → hide/remove instance → persist node state → wait for server timer
       → validate suppression and occupancy → restore original instance
```

Resource identity and original transform stay server-authoritative. Nearby player structures
suppress return; **nodes remain dormant rather than being deleted from the world registry.**
When the blocking structure is removed the node waits for its **next valid recheck** instead
of reappearing instantly. Resources never respawn inside a player, creature, vehicle, or
invalid collision volume. **Server restarts do not reset destroyed resources or bypass
cooldowns.**

### Mineable and environmental respawn (minutes)

| Node | Range | Node | Range |
|---|---|---|---|
| Common Rock | 20–35 | Loose Stone | 10–20 |
| Flint-Rich Rock | 25–40 | Fallen Branch | 10–20 |
| Metal-Bearing Rock | 35–55 | Fiber Plant | 10–20 |
| Coal Deposit | 35–55 | Berry Bush | 15–25 |
| Clay Deposit | 20–35 | Medicinal Herbs | 20–35 |
| Salt Deposit | 30–50 | Mushrooms | 20–35 |
| Rich Mineral Node | 50–80 | River Reeds | 15–30 |
| | | Bindroot Cluster | 30–50 |
| | | Bone Pile | 30–60 |

### Tree respawn and suppression

| Class | Respawn | Suppression radius |
|---|---|---|
| Young | 20–30 min | 8–10 m |
| Standard | 25–40 min | 10–14 m |
| Mature | 35–50 min | 14–18 m |
| Ancient | 45–70 min | 18–24 m |

### Suppression radius by object class

Small plant/pickup 6–8 m · berry/herb/mushroom/reed cluster 8–10 m · young tree or small
rock 8–10 m · standard tree or node 10–14 m · mature tree or large node 14–18 m · ancient
tree or rich node 18–24 m.

**No per-node Tick.** A subsystem schedules state changes with queued, batched validation.
Trees and common nodes use instanced foliage or instanced meshes; a **harvest proxy** is
created or activated only when interaction requires health, hit validation, damage stages, or
destruction presentation — see C-27 and D-007.

## 10. Water categories

| Category | Sources | Rule |
|---|---|---|
| Freshwater | Rivers, streams, lakes, springs, wells, rain, melted snow/ice | Drinkable and collected as Water |
| Saltwater | Ocean, coastal lagoons, tidal channels | Not directly drinkable; later processing may desalinate |
| Hazardous | Volcanic, corrupted, clearly toxic pools | Not drinkable; no microorganism simulation |

Players may drink directly from a valid freshwater source **without equipping a container.**
Portable containers: primitive waterskin, clay vessel, reinforced canteen, barrels, tanks as
progression expands. Rivers, lakes, and permanent springs are permanent world systems and
**never removed by ordinary harvesting** — they do not respawn because they are not removed.
Player structures may use intake pipes, channels, tanks, irrigation, rain collection, and
**valid-groundwater wells.** Water quality stays understandable: freshwater valid, saltwater
invalid, visibly hazardous invalid.

## 11. Storage and logistics

| Container | Slots | Weight capacity | Recipe | Role |
|---|---|---|---|---|
| Small Storage Crate | 20 | 200 | 25 Wood + 10 Fiber | Early personal or small-group storage |
| Large Wooden Storage | 40 | 600 | 60 Wood + 20 Fiber | Established base storage |
| Reinforced Storage | 60 | 1,200 | 50 Wood + 12 RM + 15 Fiber | Midgame protected storage |
| Resource Vault | 100 | 3,000 | 80 RM + 120 Stone + 20 BP | Large-clan bulk storage |
| Creature Inventory | Species-dependent | Species-dependent | — | Combat, gathering, or hauling role |
| Wagon or Cart | Configuration-dependent | High | — | Bulk structure and resource transport |

A container rejects new items when **either** its slot count or weight capacity is reached.

### Specialized storage — static weight reduction

The carrier-reduction mechanic also applies to fixed containers, at lower rates than creatures.

| Container | Recipe | Benefit | Restriction |
|---|---|---|---|
| **Mineral Storage Bin** | 50 Stone + 20 Wood + 6 RM | Up to **25%** weight reduction for Stone, Metal Ore, Coal, **Granite**, approved minerals | Only while items remain inside |
| **Wood and Hardwood Rack** | 35 Wood + 10 Fiber | Up to **25%** weight reduction for Wood and Hardwood | No reduction for unrelated items |
| **Preserving Container** | 40 Clay + 20 Wood + 8 Salt + 4 RM | Up to **50%** slower spoilage for meat, fish, herbs, berries, prepared foods | Requires Salt or later preservation fuel |
| Resource Vault | see above | High capacity and structure health | **No** universal item-weight reduction; requires heavy floor support |

Full recipes and placement validation in `10_BUILDING_REGISTRY.md` §16.

**Players are not intended to be the best bulk transporter** — creatures, carts, and clan
logistics move large volumes. Specialized carriers reduce the weight of selected resources by
**25–75%** while those resources remain in that inventory. Examples: Stone/Metal hauling
creatures, Wood carriers, structure/siege carriers, wagons, lower-capacity fast flyers.
**Weight reductions never persist after transfer** to a player or unrelated container.

*(Giant Mountain Goat, the VS1 utility species: Stone / Metal Ore / Coal / Granite 40%;
Clay / Salt 25%; everything else 0%.)*

**Crafting from storage.** Hand crafting uses only player inventory. Early stations use their
own inventory. Advanced stations may later access nearby authorized storage, respecting clan
permissions and reserving ingredients server-side. **Destroying connected storage cannot
duplicate reserved ingredients.**

## 12. Processing chains

| Inputs | Station or process | Output |
|---|---|---|
| 2 Metal Ore + forge fuel | Basic Forge | 1 Refined Metal |
| 2 Bindroot Sap + 3 Clay | Mortar and Pestle | 1 Binding Paste |
| 3 Coal + 2 Salt + 1 Bindroot Sap | Mortar and Pestle | 1 Blasting Powder |
| Raw Meat | Campfire or Cooking Pot | Cooked Meat |
| Raw Meat + Salt | Drying / preservation | Preserved Meat |
| Snow or ordinary Ice + heat | Campfire or heating container | Water |
| Composted waste, plant matter, spoiled organics, Fiber | Compost Bin | Fertilizer |

**Forge fuel** ᴬ is consumed **over time**, not embedded per-craft. One Coal unit burns long
enough for approximately **eight** Refined Metal batches. Wood substitutes at lower
efficiency — approximately **four Wood** per one Metal batch equivalent. Final burn times
remain tunable.

**Preservation methods:** salt-based · drying racks · preserving containers · cold storage and
Frostveil-derived cooling later · advanced powered storage later.

## 13. Farming

Farmable categories: Berries, Medicinal Herbs, Fiber crops, food crops, selected Mushrooms,
and Bindroot where the environment permits. Farming requires **Seeds, a crop plot, Water,
Fertilizer**, and suitable environmental conditions where applicable.

Fertilizer is a global processed farming material made by composting creature waste, plant
matter, spoiled organic material, and Fiber. **The exact Fertilizer recipe and growth rates
are intentionally deferred** to dedicated farming balance.

Ashen Reach cannot naturally farm Wood, Fiber, Bindroot, Berries, Herbs, or other living
plant resources without imported supplies and protected systems.

## 14. Durability, repair, recycling, demolition

- Tools, weapons, clothing, and armor have durability
- At zero durability an item is **broken but remains in inventory**, unusable until repaired
- Primitive equipment repairs from player inventory; **Metal and advanced equipment generally
  require the associated station**
- Repair cost begins around **20–50%** of original materials depending on damage, quality, and
  item type
- **Recently placed** owned structures return a high proportion of materials when voluntarily
  demolished, to correct placement mistakes
- **Established** structures return a smaller configurable portion
- **Enemy destruction provides little or no automatic recovery** unless salvage is
  intentionally generated
- A later recycling station may convert equipment and salvage into partial base materials
  using server-authoritative anti-duplication rules

## 15. Dropped items, death bags, ownership

On death, carried and equipped inventory moves into a server-authoritative body inventory or
death bag per server rules. **The death bag inherits full item weight but remains
stationary.** PvP looting permissions follow server mode and temporary ownership settings.
Ordinary dropped bags use **shorter** decay timers than death bags.

Harvesting-creature overflow, structure demolition, and crafting refunds may temporarily
exceed normal weight but **cannot duplicate items.** Reconnects and server restarts **never
recreate claimed, transferred, or decayed inventory.**

## 16. Biome availability matrix

**Global does not mean naturally available everywhere.** A global resource keeps identical
item identity, icon family, crafting role, weight, stack rules, and network ID across Primal
Earth. Biomes control **natural abundance only.**

| Resource | Dwarven Highlands | Elderwood | Golden Plains | Frostveil | Ashen Reach | Eastern Wetlands | Atlantean Isle |
|---|---|---|---|---|---|---|---|
| Stone | **Abundant** | Common | Common | Common | Abundant | Common | Common |
| Flint | **Abundant** ᶜ | Common | Common | Common | Abundant | Common | Common |
| Metal Ore | **Abundant** | Limited | Common | Common | Abundant | Common | Limited |
| Coal | **Abundant** | Limited | Limited | Common | Abundant | Limited | Limited |
| Clay | Common | Abundant | Common | Limited | Limited | Abundant | Common |
| Salt | **Common** ᶜ | Limited | Common | Common | Common | Common | Abundant coastal |
| Wood | **Abundant** | Abundant | Common | Limited | **Imported** | Limited/Common | Abundant |
| Fiber | Common | Abundant | Abundant | Limited | **Imported** | Abundant | Abundant |
| Berries | Common | Abundant | Abundant | Limited | **Imported** | Common | Abundant |
| Medicinal Herbs | Common | Abundant | Common | Limited | **Imported** | Common | Abundant |
| Bindroot Sap | Common | Abundant | Limited | Scarce | **Imported** | Common | Common |
| Freshwater | **Abundant** | Abundant | Common | Frozen sources | **Extremely scarce** | Abundant | Common |
| Fur | Common | Limited | Limited | Abundant | Limited | Limited | Limited |

**ᶜ** = upgraded in the July 29 revision. **Flint Common → Abundant** and **Salt Limited →
Common.** Both directly affect P3-006 VS1 resource distribution — Flint-Rich Rock density and
Salt Deposit placement must be checked against "Abundant" and "Common", not the older values.
The Salt upgrade is also what makes the Blasting Powder economy viable in the first region.

> **Note:** this matrix names the eastern region **"Eastern Wetlands"**; the world map and
> Master Vision call it **"Goblin Underways."** Related to C-08.

### Ashen Reach exception

Ashen Reach is **biologically dead** and naturally provides no trees, shrubs, grass, vines,
roots, berries, herbs, fiber plants, Bindroot growth, or other renewable plant materials.
Permanent settlement depends on imported Wood, Fiber, Bindroot Sap or finished Binding Paste,
food, farming supplies, and Water.

## 17. Server configuration

Every setting below is server-exposed. **Defaults are the first-pass baseline, not final
balance.**

| Setting | Purpose / baseline |
|---|---|
| Harvest Yield Multiplier | Scales item yield from valid resource hits |
| Resource Health Multiplier | Scales time/hits required to harvest |
| Resource Respawn Multiplier | Scales respawn duration |
| Structure Suppression Radius | Scales no-respawn distance around construction |
| Player Base Weight | Default 100 |
| Weight per Stat Point | Default +10 |
| Item Weight Multiplier | Server-wide item weight scaling |
| Stack-Size Multiplier | Server-wide stack scaling |
| Encumbrance Thresholds | Default 50 / 70 / 85 / 100 / 125% |
| Backpack Bonus | Default Primitive Backpack +20 |
| Creature Resource Reductions | Species-specific 25–75% ranges |
| Container Capacities | Slot and weight limits |
| Spoilage-Speed Multiplier | Food and organic decay |
| Dropped-Item Decay | Ordinary bag lifetime |
| Death-Bag Decay | Death inventory lifetime |
| Demolition Recovery | Owned-structure material return |
| Crafting Speed | Station and player queue speed |

## 18. Implementation architecture

C++ provides authoritative inventory, weight, resource-node state, crafting reservation,
ownership, and save-state logic. Blueprints provide presentation, effects, animation,
environment placement, station interaction, and data-driven configuration.

**Trees and common nodes should primarily use instanced foliage or instanced meshes rather
than thousands of permanently ticking Blueprint Actors.** A harvest proxy is created or
activated only when interaction requires health, hit validation, damage stages, or destruction
presentation. Destroyed resource states persist through node IDs, original transforms,
respawn timestamps, and suppression state. Crafting removes or reserves ingredients
atomically on the server and validates output capacity before completion. All save data is
versioned.

**Recommended assets and structures** *(several are absent from the Implementation Pack's
registry — see C-26)*: `UMRResourceDefinition` · `UMRItemDefinition` · `UMRRecipeDefinition` ·
`UMRHarvestToolDefinition` · `UMRContainerDefinition` · `AMRHarvestableResourceManager` ·
`AMRHarvestableTreeProxy` · `AMRHarvestableNodeProxy` · `UMRInventoryComponent` ·
`UMRCraftingComponent` · `FMRResourceNodeState` · `FMRItemStack` · `FMRRecipeIngredient` ·
`FMRServerResourceSettings`.
