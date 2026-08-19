PRIMAL EARTH

# Global Resources, Harvesting,
and Early Crafting Design Bible

*Universal materials, resource nodes, encumbrance, crafting recipes, storage, respawn logic, and server-authoritative implementation*

Approved global processed-material concept reference

Version 1.0  |  July 2026
Project title remains in development. “Primal Earth” is the official world-map name.

# Document Purpose
This document defines the resource, harvesting, inventory-weight, storage, water, respawn, and early crafting systems shared across Primal Earth. Regional geography, biome-specific landmarks, regional creatures, and Dwarven Highlands sub-area design are intentionally excluded and belong in separate environment documents.

| Authority Rule
Written tables and rules in this document control implementation. Concept-sheet text is visual reference only; where an image contains placeholder text or an older number, the finalized written registry in this document supersedes it. |
|---|

## Scope
Global raw, secondary, processed, animal, plant, and environmental resources.
Global harvestable-tree and mineable-node architecture.
Resource respawn, structure suppression, harvesting efficiency, and server settings.
Player Weight, stack size, slot limits, storage, dropped-item, and encumbrance rules.
Early hand crafting, survival equipment, camp stations, basic Metal processing, and starter recipes.
Approved visual concept sheets for every global category completed to date.

## Out of Scope
Dwarven Highlands geography, ruins, caves, landmarks, regional resources, and creature ecology.
Full farming, cooking, armor, building-piece, saddle, power, siege, and endgame technology registries.
Campaigns, NPC missions, quest chains, and story-mode progression. Primal Earth remains a multiplayer survival sandbox.

# Table of Contents

| 1. Global Design Principles | 6. Environmental Water and Pickup Sources | 11. Inventory, Storage, and Dropped Items | 16. Early Crafting Stations |
|---|---|---|---|
| 2. Approved Concept Reference Library | 7. Harvesting Efficiency and Node Tiers | 12. Processing and Spoilage | 17. Basic Metal Crafting |
| 3. Global Resource Registry | 8. Respawn and Structure Suppression | 13. Early Crafting Progression | 18. Biome Availability Matrix |
| 4. Harvestable Trees and Plant Sources | 9. Player Weight and Encumbrance | 14. Primitive Tools and Weapons | 19. Multiplayer and Server Architecture |
| 5. Mineable Nodes and Geological Resources | 10. Item Weight and Stack Registry | 15. Starter Survival Equipment | 20. Production Checklist |

# 1. Global Design Principles

## 1.1 Simple Universal Economy
The global economy uses a compact material foundation. Common recipes should rely on recognizable resources rather than splitting ordinary materials into unnecessary variants. One Metal Ore becomes one Refined Metal category; Hide covers ordinary leather needs; Fiber covers common plant cordage; Coal covers the universal solid-fuel role; and Binding Paste is the only construction-binding compound.

## 1.2 Global Does Not Mean Naturally Available Everywhere
A global resource keeps the same item identity, icon family, crafting role, weight, stack rules, and network ID across Primal Earth. Individual environments may classify it as abundant, common, limited, imported, or naturally unavailable. Ashen Reach is the major exception: it contains no naturally renewable trees, shrubs, grass, roots, berries, herbs, Fiber plants, or Bindroot growth.

## 1.3 Natural-First World Design
Harvestable resources should look integrated into terrain rather than arranged like artificial loot markers. Most visual variation comes from material instances, scale, rotation, weather overlays, damage states, and environmental dressing, while core gameplay geometry and logic remain reusable.

## 1.4 Sandbox Progression
Recipes unlock through ordinary character progression and learned crafting knowledge. No global resource or starter-crafting recipe requires an NPC quest, campaign objective, or dialogue chain. Boss preparation is handled separately from ordinary crafting progression.

## 1.5 Server Authority
All inventory mutations, harvesting results, crafting queues, respawn timers, structure-suppression checks, container transfers, death bags, and item-quality rolls are validated by the server. Clients present effects and prediction but do not authoritatively grant resources.

# 2. Approved Concept Reference Library
The following approved images establish the visual baseline for global resources and early crafting. Regional implementations may change surface weathering and environmental dressing while preserving the same resource identity.

## 2.1 Global Harvestable Tree Baseline
Stonepine, Crown Fir, Highland Birch, and Mountain Cedar establish the shared harvestable-tree language. Their regional placement percentages remain biome-specific. Environments may also contain unique scenic tree species that are normally non-harvestable and used for identity, landmark composition, and distant vistas.

Figure 1. Approved reusable harvestable-tree concept set

## 2.2 Global Standard Mineable Materials

Figure 2. Common Rock, Flint-Rich Rock, Metal-Bearing Rock, Coal Deposit, Clay Deposit, and Salt Deposit

## 2.3 Global Wood and Plant Resources

Figure 3. Wood, Fiber, Berries, Medicinal Herbs, Bindroot Sap source, and Seeds

## 2.4 Global Animal Resources

Figure 4. Raw Meat, Hide, Bone, and Fur

## 2.5 Global Secondary Gathered Resources

Figure 5. Hardwood, Mushrooms, River Reeds, and Fallen Branches

## 2.6 Global Processed Materials

Figure 6. Refined Metal and Binding Paste

## 2.7 Water and Environmental Resource Sources

Figure 7. Rivers, springs, wells, rain collection, snow and ice, loose pickups, Clay banks, Reeds, and Bindroot

## 2.8 Primitive Tools and Weapons

Figure 8. Primitive tools and weapons concept sheet. Final recipes appear in Section 14.

## 2.9 Starter Survival Equipment

Figure 9. Starter survival equipment and approved crafting costs

## 2.10 Early Crafting Stations

Figure 10. Early crafting stations and approved construction costs

## 2.11 Basic Metal Crafting

Figure 11. Basic Metal crafting concept sheet. Final recipes appear in Section 17.

# 3. Global Resource Registry

## 3.1 Raw Core Materials

| Material | Primary Source | Primary Uses |
|---|---|---|
| Stone | Common rocks, boulders, rubble | Stone tools, structures, stations, ammunition |
| Flint | Common rocks and Flint-rich nodes | Primitive blades, ignition, arrows, tool heads |
| Metal Ore | Metal-bearing rocks and veins | Smelted into Refined Metal |
| Coal | Coal deposits and seams | Forge fuel, heat-based crafting, selected recipes |
| Clay | Riverbanks, wet sediment, Clay deposits | Binding Paste, pottery, stations, selected building components |
| Salt | Mineral deposits, caves, dried beds, coastlines | Food preservation, recipes, selected crafting |
| Wood | Trees, logs, branches | Construction, tools, stations, fuel, storage, saddles |
| Fiber | Grass, shrubs, Reeds, plants | Clothing, structures, beds, crafting, traps |
| Berries | Berry shrubs and farming | Food, creature feeding, recipes, farming |
| Medicinal Herbs | Recognizable herb patches | Healing, antidotes, creature treatment, consumables |
| Bindroot Sap | Bindroot clusters, selected roots and logs | Binding Paste |
| Seeds | Plants, Berries, Herbs, Reeds | Farming and cultivation |
| Raw Meat | Creature harvesting | Food, carnivore feeding, cooking, preservation |
| Hide | Creature harvesting | Clothing, armor, saddles, beds, grips, storage |
| Bone | Creatures and bone piles | Primitive components, decorations, fertilizer systems |
| Fur | Furred creatures | Cold gear, insulation, bedding, saddles |
| Water | Freshwater sources and containers | Hydration, cooking, farming, medicine, creature care |

## 3.2 Common Secondary Materials

| Material / Source | Acquisition | Role |
|---|---|---|
| Hardwood | Mature/ancient trees and large logs | Reinforced weapons, saddles, gates, siege frames, advanced stations |
| Common Mushrooms | Forests, caves, wetlands, damp ruins | Food, medicine, antidotes, taming food, fertilizer |
| River Reeds | Shallow water and wetlands | Usually converts to Fiber; specialized Reeds item for baskets, mats, traps, watercraft |
| Fallen Branches | Forest floor and storm debris | Usually converts directly to Wood; early fuel and primitive crafting |

## 3.3 Universal Processed Materials

| Processed Material | Baseline Conversion | Use |
|---|---|---|
| Refined Metal | 2 Metal Ore smelted in a Basic Forge; fuel consumed over time | Metal tools, weapons, armor, structures, stations, mechanical systems |
| Binding Paste | 2 Bindroot Sap + 3 Clay -> 1 Binding Paste | Metal structures, reinforced gates, advanced stations, saddles, traps, pipes, siege |
| Fertilizer | Produced through composting; exact farming recipe remains a farming-phase decision | Crop growth, Herb and Berry cultivation, Bindroot farming where permitted |
| Cooked Meat | Raw Meat cooked at a Campfire or Cooking Pot | Safer food with longer shelf life |
| Preserved Meat | Raw Meat plus Salt through a preservation process | Long-duration travel and storage food |

| Material Simplification Rules
Do not add separate Thatch, Charcoal, Leather, Mortar, Cement, basic Copper/Tin/Bronze chains, or many ordinary meat types. Fiber, Coal, Hide, Binding Paste, Metal Ore, Refined Metal, and Raw Meat already cover those roles. |
|---|

# 4. Harvestable Trees and Plant Sources

## 4.1 Shared Harvestable Tree Architecture
The four approved tree families form the reusable global harvestable baseline. The same underlying assets may be duplicated with scale, rotation, branch damage, bark tint, foliage density, moss, frost, snow, ash, and moisture variations. Regional scenic trees may be unique and non-harvestable.

| Tree Family | Silhouette | Primary Yield | Secondary Yield |
|---|---|---|---|
| Stonepine | Tall straight trunk, narrow conifer crown | Wood | Hardwood chance on large variants |
| Crown Fir | Broad dense alpine conifer | Wood | Hardwood chance on mature variants |
| Highland Birch | Pale bark, lighter deciduous crown | Wood | Small Bindroot Sap chance on exposed-root variants |
| Mountain Cedar | Wide twisted trunk, strong roots | High Wood | Best ordinary Hardwood chance |

## 4.2 Tree Size Classes

| Size | Harvest Health | Yield | Respawn Multiplier | Suppression Radius |
|---|---|---|---|---|
| Young | 0.5x | 0.4x | 0.75x | 8-10 m |
| Standard | 1.0x | 1.0x | 1.0x | 10-14 m |
| Mature | 1.8x | 2.0x | 1.35x | 14-18 m |
| Ancient | 3.0x | 3.5x | 1.75x | 18-24 m |

## 4.3 Plant Sources
Fiber grass and common shrubs provide Fiber and occasional Seeds.
Berry shrubs provide Berries, Seeds, and a small Fiber chance.
Medicinal Herb patches provide Medicinal Herbs, Seeds, and a small Fiber chance.
Bindroot clusters provide Bindroot Sap and small Fiber or Wood yields depending on tool.
River Reeds primarily convert to Fiber; specialized Reeds are created only for recipes where physical reeds matter.
Mushroom clusters provide the single Common Mushrooms inventory material even when regional visuals differ.

# 5. Mineable Nodes and Geological Resources

## 5.1 Shared Node Families

| Node Family | Visual Read | Primary Yield | Secondary Yield |
|---|---|---|---|
| Common Rock | Ordinary natural stone; no bright markings | Stone | Flint chance |
| Flint-Rich Rock | Dark, sharp fractures and glossy broken edges | Flint | Stone |
| Metal-Bearing Rock | Gray/dark body with rust-red and metallic veins | Metal Ore | Stone |
| Coal Deposit | Matte black layered mineral and dark dust | Coal | Small Stone |
| Clay Deposit | Soft damp sediment mound or exposed bank | Clay | None |
| Salt Deposit | White/cream mineral crust or pale crystalline rock | Salt | Small Stone |

## 5.2 Global Reuse and Regional Dressing
Approximately 80-90% of ordinary mineable nodes in each environment should use the global geometry and gameplay families. Biomes mainly change material instances and dressing: moss and wetness in forests, dust in plains, frost in cold regions, ash and heat staining in Ashen Reach, mud and water staining in wetlands, and salt or sand weathering on islands.

## 5.3 Node Size and Quality Tiers

| Tier | Health | Total Yield | Rare/Secondary Chance | Respawn | Typical Role |
|---|---|---|---|---|---|
| Small | 0.55x | 0.50x | 0.75x | 0.75x | Starter zones and scattered pickups |
| Standard | 1.00x | 1.00x | 1.00x | 1.00x | Most world placement |
| Large | 1.80x | 2.00x | 1.20x | 1.35x | Resource-rich and dangerous areas |
| Rich | 2.50x | 3.00x | 1.50x | 1.75x | High-risk extraction zones |

# 6. Environmental Water and Pickup Sources

## 6.1 Water Categories

| Category | Rule | Examples |
|---|---|---|
| Freshwater | Drinkable and collectible | Rivers, streams, lakes, springs, wells, rainwater, melted snow/ice |
| Saltwater | Not directly drinkable | Ocean, coastal lagoons, tidal channels |
| Hazardous Water | Not drinkable unless a later system explicitly treats it | Volcanic, corrupted, or clearly toxic pools |

Water is primarily a survival stat and container content rather than a loose inventory stack. Players may drink directly from valid freshwater. Portable containers, wells, rain collectors, tanks, and irrigation systems move or store Water.

## 6.2 Source Logic
Rivers, lakes, permanent springs, and oceans are permanent world systems and do not respawn because they are not removed.
Wells provide inland access. Player-built wells require valid groundwater placement and appropriate terrain.
Rain collectors accumulate Water during valid weather. Rain reliability varies by environment.
Snow and ordinary ice can be melted into Water. Rare materials such as Ancient Ice remain regional and separate.
Freshwater quality remains simple at launch: freshwater is drinkable, saltwater and visibly hazardous water are not.

## 6.3 Hand-Gathered Environmental Sources

| Source | Direct Result | Notes |
|---|---|---|
| Loose Stone | Stone; occasional Flint | Early gathering before a Pick |
| Fallen Branch | Wood; occasional Fiber | Early gathering before an Axe |
| River Reeds | Fiber; occasional Seeds | Optional Reeds item for specialized recipes |
| Berry Bush | Berries, Seeds; small Fiber chance | Hand or Sickle gathering |
| Herb Patch | Medicinal Herbs, Seeds; small Fiber chance | Recognizable visual cluster |
| Mushroom Cluster | Common Mushrooms | Regional visuals share one material |
| Bindroot Cluster | Bindroot Sap; small Fiber/Wood | Hand or tool depending on size |
| Bone Pile | Bone | Near dens, caves, battle remnants, nests |
| Clay Bank | Clay | Wet sediment source |
| Salt Crust | Salt | Caves, springs, dry beds, coasts |

# 7. Harvesting Efficiency and Node Tiers

## 7.1 Tool Roles

| Method | Best For | Secondary Capability |
|---|---|---|
| Hands | Fiber, Berries, Herbs, Seeds, loose pickups | Very low yield from small organic nodes |
| Pick | Stone, Flint, Metal Ore, Coal, Salt | Low Wood yield |
| Axe | Wood and Hardwood | Reduced Stone yield |
| Sickle | Fiber, Reeds, Herbs, Berries, Bindroot growth | Limited cutting utility |
| Knife | Meat, Hide, Bone, Fur | Emergency light cutting |
| Specialized Creature | High-volume species-specific gathering | Configured resource weight reduction |

## 7.2 Baseline Relative Yield

| Resource Group | Primary Tool | Primary Yield | Secondary Tool | Secondary Yield |
|---|---|---|---|---|
| Stone / Flint | Pick | 1.00x | Axe | 0.45x |
| Metal Ore / Coal / Salt | Pick | 1.00x | Axe | 0.25x |
| Wood / Hardwood | Axe | 1.00x | Pick | 0.35x |
| Fiber / Reeds / Herbs / Berries | Sickle | 1.00x | Hands | 0.55x |
| Bindroot Sap | Sickle or Axe by node | 1.00x | Hands | 0.40x |
| Meat / Hide / Bone / Fur | Knife | 1.00x | Axe | 0.50x |

| Balance Rule
The wrong tool may still produce a small amount of material so players are not hard-blocked, but it should never match the efficiency of the intended tool or specialized gathering creature. |
|---|

# 8. Respawn and Structure Suppression

## 8.1 Universal Resource Flow
Harvested resources are not recreated immediately. Each node stores an original transform and persistent node identity. The server starts a respawn timer, validates the original location, and restores the node only when placement, player, creature, and structure checks pass.

| Authoritative Flow
Harvest -> hide/remove instance -> store node state -> wait for timer -> validate suppression and occupancy -> restore original instance. |
|---|

## 8.2 Locked Respawn Ranges

| Resource Node | Default Respawn Range |
|---|---|
| Young Tree | 20-30 min |
| Standard Tree | 25-40 min |
| Mature Tree | 35-50 min |
| Ancient Tree | 45-70 min |
| Common Rock | 20-35 min |
| Flint-Rich Rock | 25-40 min |
| Metal-Bearing Rock | 35-55 min |
| Coal Deposit | 35-55 min |
| Clay Deposit | 20-35 min |
| Salt Deposit | 30-50 min |
| Rich Mineral Node | 50-80 min |
| Loose Stone / Fallen Branch | 10-20 min |
| Fiber Plant | 10-20 min |
| Berry Bush | 15-25 min |
| Medicinal Herbs | 20-35 min |
| Mushrooms | 20-35 min |
| River Reeds | 15-30 min |
| Bindroot Cluster | 30-50 min |
| Bone Pile | 30-60 min |

## 8.3 Structure Suppression
Foundations, walls, ceilings, pillars, gates, crafting stations, storage, defenses, and other persistent structures suppress nearby node return.
Harvested nodes remain dormant rather than deleted from the persistent node registry.
When blocking structures are removed, the node waits until its next valid server check; it does not instantly appear.
Nodes do not respawn directly beneath players, inside creatures, inside valid structures, or while their original space is obstructed.
Server restarts preserve destroyed, suppressed, and scheduled node states and do not reset resources immediately.

## 8.4 Default Suppression Radius

| Node Type | Default Radius |
|---|---|
| Small plant or loose pickup | 6-8 m |
| Berry/Herb/Mushroom/Reed cluster | 8-10 m |
| Young tree or small rock | 8-10 m |
| Standard tree or node | 10-14 m |
| Mature tree or large node | 14-18 m |
| Ancient tree or rich node | 18-24 m |

# 9. Player Weight and Encumbrance

## 9.1 Locked Player Carrying Rules

| Setting | Default |
|---|---|
| Base player Weight capacity | 100 |
| Capacity per invested Weight point | +10 |
| Primitive Backpack bonus | +20 |
| Movement penalty begins | 50% carried capacity |
| Strong movement/stamina penalty | 70% |
| Encumbered state | 85% |
| Movement stops | 100% |
| Maximum temporary overflow | 125% |

Weight is an abstract gameplay value, not pounds or kilograms. Male and female characters share the same capacity. Playable races begin with the same base capacity unless a future racial trait is explicitly approved. Equipped items still count toward Weight.

## 9.2 Encumbrance Stages

| Carried Percentage | Movement and Combat Effects |
|---|---|
| 0-50% | Full movement and normal stamina use. |
| 50-70% | Slight movement reduction and slightly higher stamina use. |
| 70-85% | Noticeable slowdown, increased stamina drain, reduced climbing and swimming efficiency. |
| 85-100% | No sprinting or jumping; slow climbing and swimming; slower weapon swaps and reduced dodge distance where applicable. |
| 100-125% | Cannot walk. May rotate, defend with limited stationary actions, open inventory, craft, transfer, or drop items. No additional items accepted at 125%. |

## 9.3 Multiplayer Logistics
A rider’s carried inventory counts against the mounted creature’s Weight capacity.
Specialized creatures, carts, wagons, and companions remain the best bulk-transport options.
Resource-specific carrier reductions generally range from 25-75% and apply only while items remain in that carrier inventory.
A heavily Weight-invested player may reach roughly 200-350 capacity, while logistics creatures and vehicles should carry several times more.

# 10. Global Item Weight and Stack Registry
The following values are the first complete balancing baseline. They are authoritative defaults for the design bible but remain exposed to server and balance configuration. “Spoil” means the default real-time duration under ordinary storage conditions.

| Item | Weight / Unit | Stack Size | Default Spoil |
|---|---|---|---|
| Stone | 0.40 | 100 | No |
| Flint | 0.20 | 200 | No |
| Metal Ore | 0.80 | 100 | No |
| Coal | 0.25 | 200 | No |
| Clay | 0.20 | 200 | No |
| Salt | 0.10 | 300 | No |
| Wood | 0.25 | 100 | No |
| Fiber | 0.02 | 500 | No |
| Berries | 0.05 | 100 | 45 min |
| Medicinal Herbs | 0.03 | 200 | 120 min |
| Bindroot Sap | 0.10 | 200 | No |
| Seeds | 0.01 | 100 | No |
| Raw Meat | 0.10 | 100 | 20 min |
| Hide | 0.05 | 300 | No |
| Bone | 0.15 | 200 | No |
| Fur | 0.10 | 200 | No |
| Hardwood | 0.50 | 100 | No |
| Common Mushrooms | 0.05 | 100 | 60 min |
| Reeds - specialized item | 0.03 | 200 | No |
| Refined Metal | 0.60 | 100 | No |
| Binding Paste | 0.10 | 250 | No |
| Fertilizer | 0.30 | 100 | No |
| Cooked Meat | 0.10 | 100 | 60 min |
| Preserved Meat | 0.08 | 100 | 8 hours |

| Direct-Conversion Sources
Fallen Branches usually grant Wood directly, River Reeds usually grant Fiber directly, and Water is stored as a stat or container content. These sources therefore do not always occupy their own inventory stack. |
|---|

## 10.1 Early Equipment Weight Registry

| Item | Finished Weight | Stack |
|---|---|---|
| Stone Pick | 2.0 | 1 |
| Stone Axe | 2.5 | 1 |
| Flint Knife | 1.0 | 1 |
| Primitive Sickle | 1.5 | 1 |
| Wooden Club | 2.0 | 1 |
| Stone Spear | 2.5 | 1 |
| Primitive Bow | 2.0 | 1 |
| Stone Arrow | 0.05 | 50 |
| Torch | 1.0 | 5 |
| Fiber Clothing Set - total | 4.0 | Equipped pieces |
| Waterskin - empty/full | 0.5 / 1.5 | 1 |
| Bedroll | 4.0 | 1 |
| Primitive Backpack | 2.0 | 1 |
| Small Storage Crate - packed | 10.0 | 1 |
| Repair Bundle | 1.0 | 10 |
| Metal Pick | 2.5 | 1 |
| Metal Axe | 3.0 | 1 |
| Metal Knife | 1.25 | 1 |
| Metal Sickle | 1.75 | 1 |
| Metal Sword | 3.5 | 1 |
| Metal Shield | 6.0 | 1 |
| Metal Hammer | 3.0 | 1 |

## 10.2 Placeable Station Weight Registry

| Packed Placeable | Inventory Weight |
|---|---|
| Campfire | 8 |
| Mortar and Pestle | 12 |
| Clay Cooking Pot | 10 |
| Drying Rack | 15 |
| Primitive Rain Collector | 20 |
| Compost Bin | 25 |
| Primitive Workbench | 25 |
| Basic Forge | 40 |
| Smithing Bench | 30 |

# 11. Inventory, Storage, and Dropped Items

## 11.1 Player Inventory

| Inventory Element | Default |
|---|---|
| General inventory slots | 60 |
| Hotbar slots | 10 |
| Equipment slots | Head, Chest, Hands, Legs, Feet, Backpack, Main Hand, Off Hand; accessories later |
| Equipped item Weight | Counts toward player Weight |
| Hand crafting material source | Player inventory only |

## 11.2 Storage Capacity

| Container / Station | Slots | Weight Capacity |
|---|---|---|
| Small Storage Crate | 20 | 200 |
| Large Wooden Storage | 40 | 600 |
| Reinforced Storage | 60 | 1,200 |
| Resource Vault | 100 | 3,000 |
| Campfire inventory | 8 | 100 |
| Mortar and Pestle inventory | 12 | 200 |
| Cooking Pot inventory | 12 | 150 |
| Drying Rack inventory | 20 | 250 |
| Compost Bin inventory | 20 | 500 |
| Primitive Workbench inventory | 30 | 500 |
| Basic Forge inventory | 30 | 800 |
| Smithing Bench inventory | 40 | 1,000 |

## 11.3 Crafting from Storage
Hand crafting uses only the player inventory.
Early stations consume items from their own inventories.
Advanced stations may later access nearby authorized storage through clan permissions.
Materials are reserved server-side when a queue begins. Destroying or disconnecting storage cannot duplicate reserved ingredients.
Queue cancellation returns the configured fraction of unconsumed ingredients to a valid inventory or protected drop bag.

## 11.4 Death Bags and Dropped Items
Player death transfers carried and equipped items into a server-authoritative body inventory or death bag according to server rules.
Death bags inherit full item Weight but remain stationary and use configurable decay timers.
Ordinary dropped bags decay sooner than death bags and may receive brief owner pickup protection.
Server restart, reconnect, inventory overflow, and structure destruction must never duplicate bag contents.
At 125% player overflow, further pickups and transfers are rejected until Weight is reduced.

# 12. Processing, Fuel, Spoilage, and Recycling

## 12.1 Universal Processing Chains

| Input | Station / Process | Output |
|---|---|---|
| 2 Metal Ore | Basic Forge plus active fuel | 1 Refined Metal |
| 2 Bindroot Sap + 3 Clay | Mortar and Pestle | 1 Binding Paste |
| Raw Meat | Campfire or Cooking Pot | Cooked Meat |
| Raw Meat + Salt | Drying / preservation process | Preserved Meat |
| Snow or ordinary Ice | Heated container | Water |
| Creature waste + plant matter + compostables | Compost Bin | Fertilizer; exact quantities reserved for farming phase |

## 12.2 Forge Fuel Baseline
Fuel is consumed over time rather than embedded as a separate ingredient in every Refined Metal craft. One Coal unit should burn long enough to complete approximately eight Refined Metal batches at the Basic Forge. Wood may substitute at lower efficiency, with approximately four Wood required to match one Metal batch. Final burn times remain tunable.

## 12.3 Spoilage Rules
Raw Meat, Berries, Medicinal Herbs, Mushrooms, Cooked Meat, and selected future foods spoil.
Stone, minerals, Wood, Fiber, Hide, Bone, Fur, Hardwood, Refined Metal, Binding Paste, Salt, Seeds, and Fertilizer do not spoil under ordinary rules.
Salt, Drying Racks, cold storage, preserving containers, and later powered storage extend food life.
Spoilage uses clear stack timers rather than per-item freshness percentages.

## 12.4 Demolition and Recycling
Recently placed player-owned structures return a high portion of materials to correct placement mistakes.
Established structures return a smaller configurable portion when deliberately demolished.
Enemy destruction provides little or no automatic material recovery unless salvage is intentionally generated.
A later recycling station may convert equipment and salvage into partial base materials using server-authoritative anti-duplication rules.

# 13. Early Crafting Progression
Early development is divided into four understandable stages. Players may build, gather, tame, trade, or fight freely; the progression is not a campaign sequence.

| Stage | Capability | Representative Outputs |
|---|---|---|
| 1. Hand Crafting | No station required | Primitive tools, weapons, Torch, basic clothing, Waterskin, Bedroll |
| 2. Camp Crafting | Simple placeable stations | Cooking, Binding Paste, drying, rain collection, composting |
| 3. Primitive Workbench | More complex non-Metal assembly | Improved primitive gear, storage, saddles, traps, farming and hauling parts |
| 4. Basic Metal Crafting | Forge plus Smithing Bench | Refined Metal, Metal tools, weapons, shield, early mechanical components |

## 13.1 Durability and Repair
Tools, weapons, clothing, and armor have durability.
At zero durability, the item remains in inventory but becomes unusable until repaired.
Primitive equipment may be repaired from inventory; Metal and advanced equipment generally require its crafting station.
Repair cost starts around 20-50% of the original recipe depending on damage, quality, and server configuration.
Quality blueprints may improve durability, damage, armor, Weight, cost, or resistance, but standard starter recipes never require a blueprint.

# 14. Primitive Tools and Weapons
All recipes below are hand-crafted and are the finalized first-pass values for the design bible.

| Item | Crafting Resources | Primary Role |
|---|---|---|
| Stone Pick | 5 Stone + 3 Wood + 2 Fiber | Stone, Flint, Metal Ore, Coal |
| Stone Axe | 6 Stone + 4 Wood + 3 Fiber | Wood; emergency Stone gathering |
| Flint Knife | 4 Flint + 2 Wood + 2 Fiber | Meat, Hide, Bone, Fur |
| Primitive Sickle | 3 Flint + 3 Wood + 4 Fiber | Fiber, Reeds, Herbs, Berries, Bindroot |
| Wooden Club | 6 Wood + 3 Fiber | Early defense and knockout damage |
| Stone Spear | 8 Wood + 4 Flint + 5 Fiber | Hunting and melee combat |
| Primitive Bow | 12 Wood + 20 Fiber | Ranged hunting |
| Stone Arrows x5 | 5 Wood + 5 Flint + 5 Fiber | Bow ammunition |
| Torch | 2 Wood + 4 Fiber + 1 Coal | Light and warmth |

Approved primitive tools and weapons visual reference

# 15. Starter Survival Equipment

| Item | Crafting Resources | Gameplay Role |
|---|---|---|
| Fiber Clothing Set | 40 Fiber | Minimal armor and light environmental protection |
| Waterskin | 12 Hide + 8 Fiber | Portable Water |
| Bedroll | 25 Fiber + 12 Hide | Temporary sleeping and respawn point |
| Primitive Backpack | 18 Hide + 20 Fiber | Dedicated backpack slot; +20 Weight capacity |
| Small Storage Crate | 25 Wood + 10 Fiber | 20 slots and 200 Weight capacity |
| Repair Bundle | 8 Wood + 8 Fiber + 4 Hide | Field repair support for primitive equipment |

Approved starter survival equipment visual reference

# 16. Early Crafting Stations

| Station | Construction Resources | Primary Functions |
|---|---|---|
| Campfire | 15 Stone + 8 Wood + 4 Flint | Cooking, warmth, light, melting snow/ice |
| Mortar and Pestle | 40 Stone + 10 Wood | Binding Paste, Herbs, antidotes, powders |
| Clay Cooking Pot | 20 Clay + 15 Stone + 5 Wood | Soups, healing food, creature mixtures |
| Drying Rack | 30 Wood + 15 Fiber | Meat and Herb drying, Salt preservation |
| Primitive Rain Collector | 35 Wood + 20 Fiber + 10 Hide | Collects Water during rain |
| Compost Bin | 25 Wood + 15 Fiber + 10 Clay | Creates Fertilizer from organic inputs |
| Primitive Workbench | 60 Wood + 25 Stone + 20 Fiber | Improved primitive gear, storage, saddles, traps, farming parts |

Approved early crafting stations visual reference

# 17. Basic Metal Crafting

## 17.1 Stations

| Station | Construction Resources | Function |
|---|---|---|
| Basic Forge | 120 Stone + 60 Clay + 40 Wood + 20 Coal | Smelts Metal Ore into Refined Metal |
| Smithing Bench | 10 Refined Metal + 30 Wood + 50 Stone | Crafts basic Metal tools, weapons, shields, and components |

## 17.2 Basic Metal Equipment Recipes

| Item | Crafting Resources | Primary Role |
|---|---|---|
| Metal Pick | 5 Refined Metal + 3 Wood + 2 Hide | Improved mining |
| Metal Axe | 6 Refined Metal + 4 Wood + 2 Hide | Improved Wood and Hardwood gathering |
| Metal Knife | 4 Refined Metal + 2 Wood + 2 Hide | Improved creature harvesting |
| Metal Sickle | 5 Refined Metal + 3 Wood + 3 Hide | Improved plant gathering |
| Metal Sword | 12 Refined Metal + 4 Wood + 4 Hide | General melee combat |
| Metal Shield | 15 Refined Metal + 10 Wood + 5 Hide | Directional defense |
| Metal Hammer - written registry | 8 Refined Metal + 5 Wood + 3 Hide | Construction, repair, and crafting utility |

| Basic Metal Rule
Basic Metal tools do not require Binding Paste. Binding Paste enters progression through Metal construction, reinforced gates, advanced stations, mechanical parts, traps, pipes, siege equipment, and selected advanced saddles. |
|---|

Approved Basic Metal crafting visual reference. Written recipes above supersede any placeholder image text.

# 18. Biome Availability Matrix
Availability labels describe natural supply, not whether the item exists globally. “Imported” means the environment cannot provide a reliable native source and established logistics are expected.

| Resource | Dwarven Highlands | Elderwood | Golden Plains | Frostveil | Ashen Reach | Eastern Wetlands | Atlantean Isle |
|---|---|---|---|---|---|---|---|
| Stone | Abundant | Common | Common | Common | Abundant | Common | Common |
| Flint | Common | Common | Common | Common | Common | Common | Common |
| Metal Ore | Abundant | Limited | Common | Common | Abundant | Common | Limited |
| Coal | Abundant | Limited | Limited | Common | Abundant | Common underground | Scarce |
| Clay | Common | Common | Common near rivers | Scarce | Limited volcanic sediment | Abundant | Common |
| Salt | Limited | Limited | Common | Limited | Common mineral deposits | Common coast/underways | Abundant coast |
| Wood | Abundant | Abundant | Common/limited | Limited | Imported | Common | Common |
| Fiber | Common | Abundant | Abundant | Scarce | Imported | Abundant | Common |
| Berries | Common | Abundant | Common | Scarce/seasonal | Imported | Common | Common |
| Medicinal Herbs | Common | Abundant | Common | Scarce | Imported | Common | Common |
| Bindroot Sap | Common | Abundant | Limited | Scarce | Imported | Common | Common |
| Mushrooms | Common | Abundant | Limited | Limited caves | Imported | Abundant | Common |
| River Reeds | Common waterways | Common waterways | Common rivers | Scarce | Unavailable | Abundant | Common |
| Raw Meat / Hide / Bone | Common | Common | Abundant | Abundant | Common from creatures | Common | Common |
| Fur | Common highlands | Limited | Scarce | Abundant | Scarce | Limited | Scarce |
| Freshwater | Abundant | Abundant | Common rivers/wells | Frozen sources | Extremely scarce/imported | Abundant, some brackish | Common springs/rain |

## 18.1 Ashen Reach Exception
Ashen Reach contains no naturally renewable trees, shrubs, grass, vines, roots, Berries, Herbs, Fiber plants, Bindroot growth, or other living plant materials. Wood, Fiber, Bindroot Sap or finished Binding Paste, food, Herbs, Seeds, and farming supplies must be imported. Native strength comes from Stone, Flint, Metal Ore, Coal, Obsidian, Sulfur, Blackglass, Fire Crystal, Molten Core, and creature materials.

# 19. Multiplayer and Server Architecture

## 19.1 Core Data Assets and Structures

| Asset / Structure | Purpose |
|---|---|
| DA_MRResourceDefinition | Item ID, weight, stack, spoilage, icons, yields, tool multipliers |
| DA_MRResourceNodeType | Node geometry family, health, yield table, size tier, respawn, suppression |
| DA_MRRecipeDefinition | Ingredients, outputs, station, time, unlock, cancel/refund rules |
| DA_MRContainerDefinition | Slots, Weight capacity, permissions, accepted categories |
| ST_MRResourceNodeState | Node ID, transform, harvested time, next eligible time, suppression state |
| ST_MRItemStack | Item ID, quantity, quality, durability, spoil data, owner metadata |
| UMRHarvestSubsystem | Server-authoritative harvesting, node state, respawn queues, validation |
| UMRInventoryComponent | Weight, stacks, slots, transfers, overflow, permissions |
| UMRCraftingComponent | Recipe validation, reservations, queues, output and cancellation |
| BPI_MRHarvestable | Blueprint presentation interface for impact effects, damage states, and audio |

## 19.2 Performance Rules
Trees and common foliage should remain instanced rather than thousands of permanently ticking Blueprint Actors.
A harvest proxy or server subsystem activates only when interaction, damage, or state restoration is required.
Respawn checks use queued/batched validation rather than per-node Tick.
Structure suppression uses spatial queries, cached structure volumes, and event-driven rechecks when practical.
Visual debris, falling trees, particles, and sounds are presentation effects; server state remains compact and deterministic.
Persistent node IDs and timestamps prevent server restart from restoring every harvested resource.

## 19.3 Configurable Server Settings
Harvest yield and resource health multipliers.
Respawn-speed and structure-suppression-radius multipliers.
Player base Weight, Weight per stat point, backpack bonuses, and encumbrance thresholds.
Item Weight and stack-size multipliers.
Creature resource reductions and container capacities.
Spoilage speed, dropped-item decay, and death-bag decay.
Demolition recovery percentage and crafting cancellation refund.
Crafting speed, fuel burn rate, and station storage access.

# 20. Production Checklist

| Production Area | Completion Requirement |
|---|---|
| Resource data | Create every approved global resource definition and stable network ID. |
| Concept library | Import approved concept sheets as developer-only reference assets. |
| Tree system | Create four harvestable tree families with size, damage, stump, fall, and environment-overlay variants. |
| Mineable system | Create six shared node families plus small, standard, large, and rich configurations. |
| Plant/pickup system | Create reusable Fiber, Berry, Herb, Mushroom, Reeds, Bindroot, branch, Stone, Bone, Clay, and Salt sources. |
| Water interaction | Implement direct drinking, container filling, freshwater/saltwater validation, wells, rain collection, and snow/ice melting. |
| Harvest validation | Implement server-authoritative tool checks, yields, durability damage, and audiovisual presentation. |
| Respawn manager | Persist node IDs, timers, suppression, restart state, and batched restoration. |
| Inventory | Implement 100 base Weight, encumbrance stages, 125% overflow, 60 slots, 10 hotbar slots, and equipment slots. |
| Storage | Implement slot and Weight capacity, clan permissions, transfer validation, and destruction behavior. |
| Crafting | Implement hand, camp, workbench, forge, and smithing recipes with reservations and cancellation handling. |
| Spoilage | Implement stack spoil timers and preservation modifiers. |
| QA | Test solo, small-clan, and 80-player-server harvesting, hauling, building suppression, restarts, death bags, and anti-duplication cases. |

## 20.1 Locked Final Baseline
Global materials remain compact and recognizable.
Binding Paste is the only construction-binding material.
Basic Metal tools remain accessible and do not require Binding Paste.
The Smithing Bench costs 10 Refined Metal, 30 Wood, and 50 Stone.
Player base Weight is 100; +10 per stat point; Primitive Backpack grants +20.
Resource nodes respawn only after server timers and clear-location validation.
Player structures suppress nearby resource return until removed.
Global crafting is sandbox progression with no campaign or quest dependency.
Document status: Global Resources, Harvesting, Weight, Storage, Water, Respawn, and Early Crafting are complete at design-bible baseline. Further changes should be versioned and tested against the recipes, Weight registry, server performance, and biome availability matrix in this document.