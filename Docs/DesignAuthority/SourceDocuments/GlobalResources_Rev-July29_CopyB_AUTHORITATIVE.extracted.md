PRIMAL EARTH
GLOBAL RESOURCES, HARVESTING,
AND EARLY CRAFTING DESIGN BIBLE
Authoritative first-pass gameplay and production specification
Revision 1.0  |  July 29, 2026

| DOCUMENT STATUS
This bible consolidates the approved global resource, harvesting, encumbrance, inventory, and early crafting rules. All numeric values are the official first-pass balance baseline and remain exposed to server and playtest configuration. Regional materials, creatures, landmarks, caves, and Dwarven Highlands environment design are intentionally excluded and belong in separate regional documents. |
|---|

## Design Commitments
The game is a multiplayer survival sandbox. Global gathering and crafting never require a campaign, story mission, NPC quest giver, or dialogue chain.
Ordinary progression stays readable: shared global materials, a small number of processed materials, and reusable resource-node families.
All harvesting, crafting, inventory, respawn, structure-suppression, ownership, and transfer operations are server-authoritative.
Common systems are globally reusable; environments may change materials, surface dressing, and availability without creating unnecessary duplicate items.
Boss preparation and boss fights are the only quest-like structured objectives elsewhere in the game.

# Contents
1. Global Resource Philosophy
2. Approved Global Resource Registry
3. Global Harvestable Tree System
4. Global Mineable Node System
5. Water and Environmental Resource Sources
6. Respawn and Structure Suppression
7. Harvesting Methods and Tool Efficiency
8. Weight, Encumbrance, and Inventory
9. Global Item Weight and Stack-Size Registry
10. Storage, Logistics, and Resource Transport
11. Spoilage, Preservation, and Processing
12. Farming and Fertilizer
13. Early Crafting Progression
14. Primitive Tools and Weapons
15. Starter Survival Equipment
16. Early Crafting Stations
17. Basic Metal Crafting
18. Durability, Repair, Recycling, and Demolition
19. Dropped Items, Death Bags, and Ownership
20. Biome Availability Matrix
21. Server Configuration
22. UE5 Data and Multiplayer Architecture
23. Approved Visual Concept Index

# 1. Global Resource Philosophy
Primal Earth uses a compact universal resource economy. Materials keep the same item name, inventory identity, crafting purpose, and technical ID wherever they appear. A resource may be globally recognized without being naturally available in every environment. Ashen Reach, for example, must import nearly all plant-based resources.

| GLOBAL DOES NOT MEAN EVERYWHERE
A global material belongs to the shared economy and recipe system. Its natural abundance is controlled by biome availability. This preserves trade, logistics, and regional identity without multiplying inventory items. |
|---|

## Inventory Simplification Rules
One common Metal Ore smelts into one common Refined Metal; there is no mandatory copper-tin-bronze chain in early progression.
Fiber replaces a separate universal thatch material.
Hide replaces a separate universal leather material.
Coal provides the ordinary solid-fuel role; a separate charcoal resource is not required.
Binding Paste is the only universal construction binder. There is no alternate cement, mortar, resin adhesive, or regional substitute.
Raw Meat is the ordinary animal-food baseline; regional meats are added only when they create meaningful gameplay.

# 2. Approved Global Resource Registry

## Raw Core Materials

| Material | Primary Source | Primary Uses |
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
| Bone | Creatures and bone piles | Primitive crafting, decorations, fertilizer inputs |
| Fur | Cold-adapted and heavily furred creatures | Insulation, saddles, bedding |
| Water | Freshwater sources and containers | Drinking, cooking, farming, medicine |

## Common Secondary Materials

| Material or Source | Source | Role |
|---|---|---|
| Hardwood | Mature/ancient trees and large logs | Midgame reinforcement, saddles, gates, siege frames |
| Common Mushrooms | Forests, caves, wetlands, damp ruins | Food, medicine, taming, fertilizer |
| River Reeds | Riverbanks and wetlands | Usually yields Fiber; specialized woven recipes may use Reeds |
| Fallen Branches | Forest floors and storm-damaged areas | Usually converts directly into Wood |

## Universal Processed Materials

| Material | Production | Role |
|---|---|---|
| Refined Metal | Metal Ore + forge fuel | Metal tools, weapons, armor, stations, structures, machinery |
| Binding Paste | 2 Bindroot Sap + 3 Clay | Metal construction, reinforced gates, selected advanced components |
| Fertilizer | Composted creature waste and organic matter | Crop growth; exact recipe finalized with farming balance |

Figure 1. Approved Global Standard Mineable Materials concept sheet.

Figure 2. Approved Global Standard Wood and Plant Resources concept sheet.

Figure 3. Approved Global Standard Animal Resources concept sheet.

Figure 4. Approved Global Secondary Gathered Resources concept sheet.

Figure 5. Approved Global Processed Materials concept sheet.

# 3. Global Harvestable Tree System
Approximately 95% of ordinary gameplay trees are harvestable.
The remaining 5% may be non-harvestable distant forest, landmark, cliff-integrated, protected-spawn, or traversal-preservation scenery.
The approved temperate/alpine harvestable visual foundation includes Stonepine, Crown Fir, Highland Birch, and Mountain Cedar.
Each environment may add unique non-harvestable tree species for visual identity. A regional tree becomes harvestable only after explicit design approval.
A small number of reusable base models should create variety through scale, rotation, branch condition, bark tint, foliage density, moss, frost, snow, and regional material overlays.

## Tree Size Classes

| Size | Relative Health | Relative Yield | Role |
|---|---|---|---|
| Young | 0.5x | 0.4x | Fast early gathering; uncommon in dense base fields |
| Standard | 1.0x | 1.0x | Most common tree size |
| Mature | 1.8x | 2.0x | Longer harvest; better Wood and Hardwood chance |
| Ancient | 3.0x | 3.5x | Uncommon large tree; highest normal Wood yield |

## Tree Harvest Outputs
Axe-type tools prioritize Wood and Hardwood.
Pick-type tools can obtain some Wood but at reduced efficiency.
Mature and Ancient trees have the best Hardwood chance.
Large trees take longer to cut down and use a louder, larger falling presentation.
Fallen logs and stumps may provide Wood, occasional Hardwood, and occasional Bindroot Sap from root-heavy variants.

# 4. Global Mineable Node System

| Node Family | Outputs | Visual/Gameplay Identity |
|---|---|---|
| Common Rock | Stone; secondary Flint | Most common global node |
| Flint-Rich Rock | High Flint; lower Stone | Dark, sharper fractured form |
| Metal-Bearing Rock | Metal Ore; Stone | Rust-red and metallic mineral veins |
| Coal Deposit | Coal; small Stone | Matte-black brittle layers or wall seam |
| Clay Deposit | Clay | Soft sediment bank, not a hard rock |
| Salt Deposit | Salt; small Stone | Pale mineral crust and crystalline surface |

## Node Size and Quality

| Class | Harvest Time | Yield | Placement |
|---|---|---|---|
| Small | Fast | Low | Starter and open areas |
| Standard | Normal | Normal | Most common placement |
| Large | Slow | High total | Dangerous or resource-rich areas |
| Rich configuration | Higher health | Higher target resource yield | Uses shared model with denser visible veins |

# 5. Water and Environmental Resource Sources

Figure 6. Approved Water and Environmental Resource Sources concept sheet.

## Water Categories

| Category | Sources | Rule |
|---|---|---|
| Freshwater | Rivers, streams, lakes, springs, wells, rain, melted snow/ice | Drinkable and collected as Water |
| Saltwater | Ocean and saline coastal water | Not directly drinkable; later processing may desalinate |
| Hazardous water | Clearly corrupted, volcanic, or otherwise designated sources | Not drinkable; no complex microorganism simulation |

## Water Interaction Rules
Players can drink directly from a valid freshwater source without equipping a container.
Portable containers include a primitive waterskin, clay vessel, reinforced canteen, barrels, and tanks as progression expands.
Rivers, lakes, and springs are permanent world systems and are never removed by ordinary harvesting.
Player structures may use intake pipes, channels, tanks, irrigation, rain collection, and valid-groundwater wells.
Ordinary snow and ice may be melted into Water; rare Ancient Ice remains a separate regional resource.
Water quality stays understandable: freshwater is valid, saltwater is invalid, and visibly hazardous water is invalid.

## Environmental Pickups and Direct Conversion

| World Source | Output | Role |
|---|---|---|
| Loose Stone | Stone; occasional Flint | Hand gathered before a Pick is available |
| Fallen Branch | Wood; occasional Fiber | Hand gathered before an Axe is available |
| River Reeds | Fiber; occasional Seeds | Separate Reeds item only for specialized woven recipes |
| Berry Bush | Berries, Seeds, small Fiber chance | Hand gathering and farming loop |
| Herb Patch | Medicinal Herbs, Seeds | Medicine and creature treatment |
| Mushroom Cluster | Common Mushrooms | Food, medicine, taming, fertilizer |
| Bindroot Cluster | Bindroot Sap; small Fiber/Wood | Binding Paste ingredient |
| Bone Pile | Bone; rare contextual byproducts | Dens, caves, nesting grounds |
| Clay Bank | Clay | Wet sediment near water |
| Salt Crust | Salt | Mineral springs, caves, dried beds |

# 6. Respawn and Structure Suppression

| CORE RESOURCE LOOP
A resource is harvested, its server-side respawn timer begins, the server checks the original node location, and the resource returns only when the location is valid and clear. |
|---|

## Shared Rules
Resource identity and original transform remain server-authoritative.
Nearby player structures suppress resource return; nodes remain dormant rather than being deleted from the world registry.
When the blocking structure is removed, the node waits for its next valid recheck instead of reappearing instantly.
Resources never respawn directly inside a player, creature, vehicle, or invalid collision volume.
Server restarts do not reset destroyed resources or bypass cooldowns.
Resource respawn speed and suppression radius remain configurable by server mode.

## Tree Respawn Baselines

| Tree Class | Base Respawn | Suppression Radius |
|---|---|---|
| Young | 20-30 minutes | 8-10 m |
| Standard | 25-40 minutes | 10-14 m |
| Mature | 35-50 minutes | 14-18 m |
| Ancient | 45-70 minutes | 18-24 m |

## Mineable Node Respawn Baselines

| Node | Base Respawn |
|---|---|
| Common Rock | 20-35 minutes |
| Flint-Rich Rock | 25-40 minutes |
| Metal-Bearing Rock | 35-55 minutes |
| Coal Deposit | 35-55 minutes |
| Clay Deposit | 20-35 minutes |
| Salt Deposit | 30-50 minutes |
| Rich mineral node | 50-80 minutes |

## Environmental Node Respawn Baselines

| Source | Base Respawn |
|---|---|
| Loose Stone | 10-20 minutes |
| Fallen Branch | 10-20 minutes |
| Fiber Plant | 10-20 minutes |
| Berry Bush | 15-25 minutes |
| Medicinal Herbs | 20-35 minutes |
| Mushrooms | 20-35 minutes |
| River Reeds | 15-30 minutes |
| Bindroot Cluster | 30-50 minutes |
| Bone Pile | 30-60 minutes |

# 7. Harvesting Methods and Tool Efficiency

| Method | Best For | Rule |
|---|---|---|
| Hands | Fiber, Berries, Herbs, Seeds, loose pickups | No tool required; lowest bulk rate |
| Pick | Stone, Flint, Metal Ore, Coal, Salt | Primary mining tool |
| Axe | Wood and Hardwood | Primary tree and log tool |
| Sickle | Fiber, Reeds, Herbs, Berries, Bindroot growth | High plant-gathering efficiency |
| Knife | Raw Meat, Hide, Bone, Fur | Primary creature-harvest tool |
| Specialized creature | Species-dependent resource family | High-volume gathering and weight reductions |
| Automated system | Approved late-game resource categories | Server-validated rates and storage permissions |

## Wrong-Tool Behavior
A wrong tool may still gather a compatible resource, but at lower yield and efficiency.
A Pick can obtain some Wood, but much less than an Axe.
An Axe can damage ordinary rock, but provides less Flint and Metal than a Pick.
A Knife produces better animal-resource yields than a mining tool.
A Sickle gathers plants faster than bare hands.

# 8. Weight, Encumbrance, and Inventory

| LOCKED PLAYER WEIGHT BASELINE
Base carrying capacity: 100. Each invested Weight point: +10. Primitive Backpack: +20. Slowdown begins at 50%. Severe encumbrance begins near 85%. Movement stops at 100%. Temporary overflow is allowed up to 125%. |
|---|

| Carried Percentage | Gameplay Effect |
|---|---|
| 0-50% | Full movement and normal stamina use |
| 50-70% | Slight movement reduction and slightly greater stamina use |
| 70-85% | Noticeable slowdown, higher stamina drain, weaker climbing and swimming |
| 85-100% | Encumbered: no sprinting or jumping; very slow climbing; slower weapon swapping |
| 100-125% | Immobile but may rotate, defend in place, open inventory, craft, drop, or transfer items |
| Above 125% | No additional item intake until Weight is reduced |

## Global Character Rules
Weight is an abstract gameplay value, not literal pounds or kilograms.
Male and female versions of every race use equal capacity.
All playable races begin with the same 100 capacity unless a specific race bonus is later approved.
The Dwarf mining bonus improves harvesting, not base carrying capacity.
Equipped armor, weapons, tools, food, ammunition, containers, and carried structures all count toward Weight.
A mounted player inventory counts against the mount capacity.
Encumbrance never prevents inventory access or dropping items.
Clear feedback includes a changing Weight bar, heavy breathing, posture, footsteps, an encumbrance icon, and warnings.

## Inventory Layout

| Inventory Element | Baseline |
|---|---|
| Player general inventory | 60 slots |
| Hotbar | 10 slots |
| Equipment | Dedicated slots; equipped items still count toward Weight |
| Equipment slots | Head, Chest, Hands, Legs, Feet, Backpack, Main Hand, Off Hand; accessories later |
| Primitive Backpack | +20 capacity; one equipped; backpack item weight 2.0 |

# 9. Global Item Weight and Stack-Size Registry
The following registry is the official first-pass balance baseline. Weight is the main hauling restriction, while stack size controls organization and network payload. Stack-size multipliers remain server-configurable.

| Item | Weight/Unit | Stack | Spoils | Design Note |
|---|---|---|---|---|
| Stone | 0.40 | 100 | No | Heavy universal building resource |
| Flint | 0.20 | 200 | No | Primitive crafting and ignition |
| Metal Ore | 0.80 | 100 | No | Heaviest common raw mineral |
| Refined Metal | 0.60 | 100 | No | Processed metal; lighter than ore |
| Coal | 0.25 | 200 | No | Forge fuel and crafting |
| Clay | 0.20 | 200 | No | Binding Paste and pottery |
| Salt | 0.10 | 300 | No | Preservation and recipes |
| Wood | 0.25 | 100 | No | Core building and crafting resource |
| Hardwood | 0.50 | 100 | No | Midgame reinforcement |
| Fiber | 0.02 | 500 | No | Light, high-stack crafting resource |
| Berries | 0.03 | 200 | Yes | Food, creature feed, farming |
| Medicinal Herbs | 0.02 | 200 | Yes | Medicine and treatment |
| Bindroot Sap | 0.10 | 200 | No | Binding Paste ingredient |
| Seeds | 0.01 | 300 | Yes | Crop-specific stacks may replace Common Seeds later |
| Raw Meat | 0.10 | 100 | Yes | Cooking, feeding, preservation |
| Hide | 0.05 | 300 | No | Clothing, saddles, crafting |
| Bone | 0.15 | 200 | No | Primitive crafting and fertilizer input |
| Fur | 0.08 | 200 | No | Insulation and equipment |
| Common Mushrooms | 0.05 | 100 | Yes | Food, medicine, taming |
| Specialized Reeds | 0.03 | 200 | No | Only for recipes requiring physical reeds |
| Binding Paste | 0.10 | 250 | No | Only universal construction binder |
| Fertilizer | 0.50 | 50 | No | Farming input |

## Water and Container Weight
Water is tracked as container volume rather than loose inventory stacks.
An empty primitive Waterskin weighs 0.5; a full Waterskin weighs approximately 2.0.
Larger containers define their own empty weight and filled capacity. Water transfer is server-authoritative.
Snow and ordinary Ice may temporarily exist as inventory inputs for melting; their production role is subordinate to Water.

## Early Equipment Weights and Stacks

| Item | Carried Weight | Stack |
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
| Fiber Clothing Set, total | 2.0 | 1 set |
| Waterskin, empty | 0.5 | 1 |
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

## Crafting Station Carried Weights

| Finished Placeable | Inventory Weight |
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

# 10. Storage, Logistics, and Resource Transport

| Container | Slots | Weight Capacity | Role |
|---|---|---|---|
| Small Storage Crate | 20 | 200 | Early personal or small-group storage |
| Large Wooden Storage | 40 | 600 | Established base storage |
| Reinforced Storage | 60 | 1,200 | Midgame protected storage |
| Resource Vault | 100 | 3,000 | Large-clan bulk storage |
| Creature Inventory | Species-dependent | Species-dependent | Combat, gathering, or hauling role |
| Wagon or Cart | Configuration-dependent | High | Bulk structure and resource transport |

## Transport Rules
A container rejects new items when either its slot count or Weight capacity is reached.
Players are not intended to be the best bulk transporter; creatures, carts, and clan logistics should move large volumes.
Specialized carriers may reduce the Weight of selected resources by approximately 25-75% while those resources remain in that inventory.
Examples include Stone/Metal hauling creatures, Wood carriers, structure/siege carriers, wagons, and lower-capacity fast flyers.
Weight reductions never persist after transfer to a player or unrelated container.

## Crafting from Storage
Hand crafting uses only the player inventory.
Early stations use their own inventory.
Advanced stations may later access nearby authorized storage.
Remote access respects clan permissions and reserves ingredients server-side when crafting begins.
Destroying connected storage cannot duplicate reserved crafting ingredients.

# 11. Spoilage, Preservation, and Processing

| Spoilable | Non-Spoilable |
|---|---|
| Raw Meat; Berries; Medicinal Herbs; Common Mushrooms; selected Seeds | Stone; Flint; Metal Ore; Refined Metal; Coal; Clay; Salt; Wood; Hardwood; Fiber; Bindroot Sap; Hide; Bone; Fur; Binding Paste; Fertilizer |

## Preservation Methods
Salt-based preservation
Drying racks
Preserving containers
Cold storage and Frostveil-derived cooling later
Advanced powered storage later

## Universal Processing Chains

| Inputs | Station or Process | Output |
|---|---|---|
| Metal Ore + forge fuel | Basic Forge | Refined Metal |
| 2 Bindroot Sap + 3 Clay | Mortar and Pestle | 1 Binding Paste |
| Raw Meat | Campfire or Cooking Pot | Cooked Meat |
| Raw Meat + Salt | Drying/Preservation Process | Preserved Meat |
| Snow or ordinary Ice + heat | Campfire or heating container | Water |

# 12. Farming and Fertilizer
Farmable categories include Berries, Medicinal Herbs, Fiber crops, food crops, selected Mushrooms, and Bindroot where the environment permits it.
Farming requires Seeds, a crop plot, Water, Fertilizer, and suitable environmental conditions when applicable.
Fertilizer is a global processed farming material created through composting creature waste, plant matter, spoiled organic material, and Fiber.
The exact Fertilizer recipe and growth rates are intentionally deferred to the dedicated farming system balance.
Ashen Reach cannot naturally farm Wood, Fiber, Bindroot, Berries, Herbs, or other living plant resources without imported supplies and protected systems.

# 13. Early Crafting Progression

| EARLY PROGRESSION
Hand Crafting -> Camp Crafting -> Primitive Workbench -> Basic Metal Crafting |
|---|

Recipes unlock through ordinary player progression and crafting knowledge, never through campaign missions or NPC dialogue.
Standard-quality starter equipment is always craftable without rare blueprints.
Blueprints later improve durability, damage, armor, weight, resistance, or crafting cost, but do not gate basic survival.
Crafting UI supports craft one, craft multiple, craft maximum, queue cancellation, clear ingredients, station requirements, search, favorites, and clan permissions.

# 14. Primitive Tools and Weapons

Figure 7. Approved Primitive Tools and Weapons concept sheet.

| Item | Crafting Cost | Primary Role |
|---|---|---|
| Stone Pick | 5 Stone + 3 Wood + 2 Fiber | Mining Stone, Flint, Metal Ore, and Coal |
| Stone Axe | 6 Stone + 4 Wood + 3 Fiber | Harvesting Wood and basic Stone |
| Flint Knife | 4 Flint + 2 Wood + 2 Fiber | Harvesting Meat, Hide, Fur, and Bone |
| Primitive Sickle | 3 Flint + 3 Wood + 4 Fiber | Fiber, Reeds, Herbs, Berries, Bindroot growth |
| Wooden Club | 6 Wood + 3 Fiber | Early defense and knockout |
| Stone Spear | 8 Wood + 4 Flint + 5 Fiber | Hunting and melee combat |
| Primitive Bow | 12 Wood + 20 Fiber | Ranged hunting and combat |
| Stone Arrows x5 | 5 Wood + 5 Flint + 5 Fiber | Primitive bow ammunition |
| Torch | 2 Wood + 4 Fiber + 1 Coal | Light and warmth |

# 15. Starter Survival Equipment

Figure 8. Approved Starter Survival Equipment concept sheet.

| Item | Crafting Cost | Function |
|---|---|---|
| Fiber Clothing Set | 40 Fiber | Minimal armor and basic temperature protection; production may split into five equipment pieces |
| Waterskin | 12 Hide + 8 Fiber | Portable Water container |
| Bedroll | 25 Fiber + 12 Hide | Temporary sleeping and respawn point |
| Primitive Backpack | 18 Hide + 20 Fiber | Dedicated backpack slot; +20 Weight capacity |
| Small Storage Crate | 25 Wood + 10 Fiber | 20 slots; 200 Weight capacity |
| Repair Bundle | 8 Wood + 8 Fiber + 4 Hide | Field repair of primitive items |

# 16. Early Crafting Stations

Figure 9. Approved Early Crafting Stations concept sheet.

| Station | Crafting Cost | Primary Functions |
|---|---|---|
| Campfire | 15 Stone + 8 Wood + 4 Flint | Cooking, warmth, light, melting snow/ice |
| Mortar and Pestle | 40 Stone + 10 Wood | Binding Paste, medicine, antidotes, compounds |
| Clay Cooking Pot | 20 Clay + 15 Stone + 5 Wood | Soups, feed mixtures, preserved-food preparation |
| Drying Rack | 30 Wood + 15 Fiber | Drying Meat and Herbs; Salt preservation |
| Primitive Rain Collector | 35 Wood + 20 Fiber + 10 Hide | Collects Water during rainfall |
| Compost Bin | 25 Wood + 15 Fiber + 10 Clay | Produces Fertilizer from approved organic inputs |
| Primitive Workbench | 60 Wood + 25 Stone + 20 Fiber | Improved primitive equipment, saddles, storage, farming and hauling parts |

# 17. Basic Metal Crafting

Figure 10. Approved Basic Metal Crafting concept sheet.

| Item or Station | Crafting Cost | Primary Role |
|---|---|---|
| Basic Forge | 120 Stone + 60 Clay + 40 Wood + 20 Coal | Smelts Metal Ore into Refined Metal |
| Smithing Bench | 10 Refined Metal + 30 Wood + 50 Stone | Crafts basic Metal tools, weapons, armor components, and mechanical parts |
| Metal Pick | 4 Refined Metal + 3 Wood + 2 Hide | Improved mining |
| Metal Axe | 5 Refined Metal + 4 Wood + 2 Hide | Improved Wood and Hardwood gathering |
| Metal Knife | 3 Refined Metal + 2 Wood + 1 Hide | Improved creature harvesting |
| Metal Sickle | 4 Refined Metal + 3 Wood + 2 Hide | Improved plant gathering |
| Metal Sword | 8 Refined Metal + 4 Wood + 3 Hide | General combat weapon |
| Metal Shield | 12 Refined Metal + 8 Wood + 6 Hide | Directional defense |

| BINDING PASTE LIMIT
Basic Metal tools and the Smithing Bench do not require Binding Paste. Binding Paste begins with Metal construction, reinforced gates, selected advanced stations, pipes, traps, mechanical components, advanced saddles, and siege equipment. |
|---|

# 18. Durability, Repair, Recycling, and Demolition
Tools, weapons, clothing, and armor have durability.
At zero durability, an item becomes broken but remains in inventory and cannot be used until repaired.
Primitive equipment may be repaired from player inventory; Metal and advanced equipment generally require the associated station.
Repair cost begins around 20-50% of original materials depending on damage, quality, and item type.
Recently placed owned structures return a high percentage of materials when voluntarily demolished; established structures return a lower portion.
Enemy-destroyed structures provide little or no direct owner recovery.
A later recycling station may convert equipment and salvage into partial materials using server-authoritative anti-duplication rules.

# 19. Dropped Items, Death Bags, and Ownership
When a player dies, carried and equipped inventory moves into a server-authoritative body inventory or death bag according to server rules.
The death bag inherits full item Weight but remains stationary.
PvP looting permissions follow server mode and temporary ownership settings.
Ordinary dropped bags use shorter decay timers than death bags.
Harvesting-creature overflow, structure demolition, and crafting refunds may temporarily exceed normal Weight but cannot duplicate items.
Reconnects and server restarts never recreate claimed, transferred, or decayed inventory.

# 20. Biome Availability Matrix

| Resource | Dwarven Highlands | Elderwood | Golden Plains | Frostveil | Ashen Reach | Eastern Wetlands | Atlantean Isle |
|---|---|---|---|---|---|---|---|
| Stone | Abundant | Common | Common | Common | Abundant | Common | Common |
| Flint | Abundant | Common | Common | Common | Abundant | Common | Common |
| Metal Ore | Abundant | Limited | Common | Common | Abundant | Common | Limited |
| Coal | Abundant | Limited | Limited | Common | Abundant | Limited | Limited |
| Clay | Common | Abundant | Common | Limited | Limited | Abundant | Common |
| Salt | Common | Limited | Common | Common | Common | Common | Abundant coastal |
| Wood | Abundant | Abundant | Common | Limited | Imported | Limited/Common | Abundant |
| Fiber | Common | Abundant | Abundant | Limited | Imported | Abundant | Abundant |
| Berries | Common | Abundant | Abundant | Limited | Imported | Common | Abundant |
| Medicinal Herbs | Common | Abundant | Common | Limited | Imported | Common | Abundant |
| Bindroot Sap | Common | Abundant | Limited | Scarce | Imported | Common | Common |
| Freshwater | Abundant | Abundant | Common | Frozen sources | Extremely scarce | Abundant | Common |
| Fur | Common | Limited | Limited | Abundant | Limited | Limited | Limited |

| ASHEN REACH EXCEPTION
Ashen Reach is biologically dead and naturally provides no trees, shrubs, grass, vines, roots, berries, herbs, Fiber plants, Bindroot growth, or other renewable plant materials. Permanent settlement depends on imported Wood, Fiber, Bindroot Sap or finished Binding Paste, food, farming supplies, and Water. |
|---|

# 21. Server Configuration

| Setting | Purpose / Baseline |
|---|---|
| Harvest Yield Multiplier | Scales item yield from valid resource hits |
| Resource Health Multiplier | Scales time/hits required to harvest |
| Resource Respawn Multiplier | Scales respawn duration |
| Structure Suppression Radius | Scales no-respawn distance around construction |
| Player Base Weight | Default 100 |
| Weight per Stat Point | Default +10 |
| Item Weight Multiplier | Server-wide item Weight scaling |
| Stack-Size Multiplier | Server-wide stack scaling |
| Encumbrance Thresholds | Default 50/70/85/100/125% stages |
| Backpack Bonus | Default Primitive Backpack +20 |
| Creature Resource Reductions | Species-specific 25-75% ranges |
| Container Capacities | Slot and Weight limits |
| Spoilage-Speed Multiplier | Food and organic decay |
| Dropped-Item Decay | Ordinary bag lifetime |
| Death-Bag Decay | Death inventory lifetime |
| Demolition Recovery | Owned-structure material return |
| Crafting Speed | Station and player queue speed |

# 22. UE5 Data and Multiplayer Architecture
C++ provides authoritative inventory, Weight, resource-node state, crafting reservation, ownership, and save-state logic.
Blueprints provide presentation, effects, animation, environment placement, station interaction, and data-driven configuration.
Trees and common nodes should primarily use instanced foliage or instanced meshes rather than thousands of permanently ticking Blueprint Actors.
A harvest proxy is created or activated only when interaction requires health, hit validation, damage stages, or destruction presentation.
Destroyed resource states persist through node IDs, original transforms, respawn timestamps, and suppression state.
Crafting removes or reserves ingredients atomically on the server and validates output capacity before completion.
All save data is versioned for future migration.

## Recommended Asset and Data Structure
UMRResourceDefinition / DA_MRResourceDefinition
UMRItemDefinition / DA_MRItemDefinition
UMRRecipeDefinition / DA_MRRecipeDefinition
UMRHarvestToolDefinition / DA_MRHarvestToolDefinition
UMRContainerDefinition / DA_MRContainerDefinition
AMRHarvestableResourceManager
AMRHarvestableTreeProxy
AMRHarvestableNodeProxy
UMRInventoryComponent
UMRCraftingComponent
FMRResourceNodeState
FMRItemStack
FMRRecipeIngredient
FMRServerResourceSettings

# 23. Approved Visual Concept Index

| Figure | Approved Concept | Source File |
|---|---|---|
| Figure 1 | Global Standard Mineable Materials | global_standard_mineable_materials.png |
| Figure 2 | Global Standard Wood and Plant Resources | primal_earth_resource_field_guide.png |
| Figure 3 | Global Standard Animal Resources | global_standard_animal_resources.png |
| Figure 4 | Global Secondary Gathered Resources | global_gathered_resources_guide.png |
| Figure 5 | Global Processed Materials | refined_metal_and_binding_paste_crafting_guide.png |
| Figure 6 | Water and Environmental Resource Sources | primal_earth_resource_guide.png |
| Figure 7 | Primitive Tools and Weapons | 83BF2451-E56A-4728-9784-43E90283F65C.jpeg |
| Figure 8 | Starter Survival Equipment | starter_survival_equipment_crafting_guide.png |
| Figure 9 | Early Crafting Stations | early_crafting_stations_guide.png |
| Figure 10 | Basic Metal Crafting | E272F8B2-1424-4D51-940F-BDA88AE2D452.jpeg |

| DOCUMENT COMPLETION STANDARD
The global resource, harvesting, encumbrance, storage, and early crafting foundation is ready for implementation planning. Regional resource variants, advanced construction, farming detail, cooking depth, saddles, power, siege, and automation should extend this foundation without duplicating or replacing its core materials and rules. |
|---|

