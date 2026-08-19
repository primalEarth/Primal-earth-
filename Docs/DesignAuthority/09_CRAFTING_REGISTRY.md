# CRAFTING REGISTRY — EVERY RECIPE

Complete recipe list. Machine-readable equivalent: `tuning/resource_defaults.yaml`.

**Progression:** Hand Crafting → Camp Crafting → Primitive Workbench → Basic Metal Crafting.

Recipes unlock through ordinary character progression and learned crafting knowledge.
**No global resource or starter recipe requires an NPC quest, campaign objective, or dialogue
chain.** Standard-quality starter equipment is **always craftable without rare blueprints.**
Blueprints later improve durability, damage, armor, weight, resistance, or crafting cost, but
**do not gate basic survival.**

---

## 1. Transaction flow

```
Select recipe and quantity
→ Server validates unlock, station, power/fuel, inventory, permissions,
  queue capacity, recipe version
→ Reserve or consume ingredients atomically
→ Start server-timed craft job
→ Complete output into valid inventory or approved overflow container
→ Record transaction and XP
```

Crafting UI supports craft one, craft multiple, craft maximum, queue cancellation, clear
ingredients, station requirements, search, favorites, and clan permissions.

---

## 2. Primitive tools and weapons — hand crafting

| Item | Recipe | Role |
|---|---|---|
| Stone Pick | 5 Stone + 3 Wood + 2 Fiber | Mining Stone, Flint, Metal Ore, Coal |
| Stone Axe | 6 Stone + 4 Wood + 3 Fiber | Harvesting Wood and basic Stone |
| Flint Knife | 4 Flint + 2 Wood + 2 Fiber | Harvesting Meat, Hide, Fur, Bone |
| Primitive Sickle | 3 Flint + 3 Wood + 4 Fiber | Fiber, Reeds, Herbs, Berries, Bindroot |
| Wooden Club | 6 Wood + 3 Fiber | Early defense and knockout |
| Stone Spear | 8 Wood + 4 Flint + 5 Fiber | Hunting and melee combat |
| Primitive Bow | 12 Wood + 20 Fiber | Ranged hunting and combat |
| Stone Arrows ×5 | 5 Wood + 5 Flint + 5 Fiber | Primitive bow ammunition |
| Torch | 2 Wood + 4 Fiber + 1 Coal | Light and warmth |

## 3. Starter survival equipment

| Item | Recipe | Function |
|---|---|---|
| Fiber Clothing Set | 40 Fiber | Minimal armor and basic temperature protection. Production may split into five equipment pieces; the Addendum retains it as a one-piece garment occupying Chest and Legs |
| Waterskin | 12 Hide + 8 Fiber | Portable Water container |
| Bedroll | 25 Fiber + 12 Hide | Temporary sleeping and respawn point |
| Primitive Backpack | 18 Hide + 20 Fiber | Dedicated backpack slot; **+20 Weight capacity** |
| Small Storage Crate | 25 Wood + 10 Fiber | 20 slots; 200 Weight capacity |
| Repair Bundle | 8 Wood + 8 Fiber + 4 Hide | Field repair of primitive items |

## 4. Early crafting stations

| Station | Recipe | Primary functions |
|---|---|---|
| Campfire | 15 Stone + 8 Wood + 4 Flint | Cooking, warmth, light, melting snow/ice |
| Mortar and Pestle | 40 Stone + 10 Wood | Binding Paste, **Blasting Powder**, medicine, antidotes, compounds |
| Clay Cooking Pot | 20 Clay + 15 Stone + 5 Wood | Soups, feed mixtures, preserved-food preparation |
| Drying Rack | 30 Wood + 15 Fiber | Drying Meat and Herbs; Salt preservation |
| Primitive Rain Collector | 35 Wood + 20 Fiber + 10 Hide | Collects Water during rainfall |
| Compost Bin | 25 Wood + 15 Fiber + 10 Clay | Produces Fertilizer from approved organic inputs |
| Primitive Workbench | 60 Wood + 25 Stone + 20 Fiber | Improved primitive equipment, saddles, storage, farming and hauling parts, **Hide armor** |
| **Basic Forge** | **120 Stone + 60 Clay + 40 Wood + 20 Coal** | Smelts Metal Ore into Refined Metal |
| **Smithing Bench** | **10 Refined Metal + 30 Wood + 50 Stone** | Basic Metal tools, weapons, armor components, mechanical parts, **Granite Reinforcement Kits** |

> The Basic Forge haul is **75 weight of raw materials** — 75% of base capacity, a genuine
> expedition that lands you Encumbered on the walk home. This is deliberate.

## 5. Basic metal equipment

**Station: Smithing Bench. None of these require Binding Paste.**

| Item | Recipe | Role |
|---|---|---|
| Metal Pick | 4 Refined Metal + 3 Wood + 2 Hide | Improved mining |
| Metal Axe | 5 RM + 4 Wood + 2 Hide | Improved Wood and Hardwood gathering |
| Metal Knife | 3 RM + 2 Wood + 1 Hide | Improved creature harvesting |
| Metal Sickle | 4 RM + 3 Wood + 2 Hide | Improved plant gathering |
| Metal Sword | 8 RM + 4 Wood + 3 Hide | General combat weapon |
| Metal Shield | 12 RM + 8 Wood + 6 Hide | Directional defense |
| **Metal Hammer** | **6 RM + 5 Wood + 3 Hide** | Construction, repair, **structure breaching (40 damage)** |

**These are the post-cost-reduction values**, confirmed deliberate by the product owner.
Previous values, for reference: Pick 5 RM · Axe 6 · Knife 4 RM + 2 Hide · Sickle 5 RM + 3 Hide
· Sword 12 RM + 4 Hide · Shield 15 RM + 10 Wood + 5 Hide.

The **Metal Hammer** was absent from the authoritative revision entirely but the Building
bible defines repair costs and a Field Repair Station, and `BP_RepairHammer` is registered.
Something must perform repair. Copy A priced it at 8 RM + 5 W + 3 H; the confirmed pass cut
metal costs 20–33%, so the value above applies a consistent 25% reduction. **Status: PROPOSED
— confirm before the P1-007 gate.**

> **BINDING PASTE LIMIT.** Basic Metal tools and the Smithing Bench do **not** require Binding
> Paste. Binding Paste begins at Metal construction, reinforced gates, selected advanced
> stations, pipes, traps, mechanical components, advanced saddles, and siege equipment.

## 6. Armor — PROPOSED (Gameplay Systems Addendum Part C)

Five slots. Combined damage reduction from all sources is **hard-capped at 75%.** No separate
movement penalty — the weight system already charges for heavy armor.

| Tier | Head | Chest | Legs | Hands | Feet | Set |
|---|---|---|---|---|---|---|
| Fiber Clothing | — | 5% | 3% | — | — | 8% |
| Hide | 5% | 9% | 6% | 3% | 2% | 25% |
| Metal | 9% | 16% | 11% | 5% | 4% | 45% |

### Hide armor — Primitive Workbench

| Piece | Recipe | Weight |
|---|---|---|
| Hide Cap | 12 Hide + 8 Fiber + 2 Bone | 1.5 |
| Hide Chestpiece | 25 Hide + 15 Fiber + 4 Bone | 3.5 |
| Hide Leggings | 18 Hide + 12 Fiber + 3 Bone | 2.5 |
| Hide Gloves | 8 Hide + 6 Fiber | 1.0 |
| Hide Boots | 10 Hide + 8 Fiber + 2 Bone | 1.5 |
| **Full set** | **73 Hide + 49 Fiber + 11 Bone** | **10.0** |

### Fur-Lined upgrade — applied in place, insulation only, no reduction change

Cap 8 Fur → Chest 16 → Legs 12 → Gloves 5 → Boots 6 = **47 Fur total**, +1.5 weight.
Raises cold insulation from 12 to **22** and drops heat insulation to −2.

### Metal armor — Smithing Bench, no Binding Paste

| Piece | Recipe | Weight |
|---|---|---|
| Metal Helm | 8 RM + 4 Hide + 3 Fiber | 3.5 |
| Metal Chestplate | 16 RM + 8 Hide + 5 Fiber | 8.0 |
| Metal Greaves | 12 RM + 6 Hide + 4 Fiber | 5.5 |
| Metal Gauntlets | 6 RM + 3 Hide + 2 Fiber | 2.5 |
| Metal Boots | 7 RM + 4 Hide + 3 Fiber | 3.5 |
| **Full set** | **49 RM + 25 Hide + 17 Fiber** | **23.0** |

**Durability:** Hide 250, Metal 500 per piece. Hide repairs from inventory; Metal requires the
Smithing Bench.

49 Refined Metal = 98 Metal Ore = **~78 weight of raw ore** — roughly six swords' worth of
metal. A full metal set is a genuine mid-game project.

> **Bone and Fur appeared in ZERO recipes** anywhere in the source documents despite both
> being in the locked 17-item raw registry. Hide armor and the Fur-Lined line are what give
> them a purpose.

## 7. Explosives — PROPOSED, P4+

**Not required for P3-008.** That gate passes on Timber bases with a Metal Hammer.

| Device | Recipe | Station | Weight |
|---|---|---|---|
| Fire Flask | 2 Clay + 3 Coal + 4 Fiber | Camp | 0.8 |
| Smoke Flask | 2 Clay + 2 Coal + 6 Fiber | Camp | 0.6 |
| Blasting Charge | 6 Blasting Powder + 4 Fiber + 2 Clay | Primitive Workbench | 2.5 |
| Demolition Charge | 18 Blasting Powder + 6 RM + 4 Binding Paste | Smithing Bench | 6.0 |
| Siege Charge | 45 Blasting Powder + 15 RM + 10 Binding Paste | Smithing Bench | 14.0 |

**Blasting Powder:** 3 Coal + 2 Salt + 1 Bindroot Sap → 1, at the Mortar and Pestle.

One Siege Charge decomposes to **135 Coal, 90 Salt, 65 Bindroot Sap, 30 Clay, 30 Metal Ore =
~79 weight** of raw materials, for a single wall. Raiding a metal base is an expedition.

## 8. Siege engines — PROPOSED, P4+

| Engine | Recipe | Crew |
|---|---|---|
| Ballista | 60 Wood + 20 RM + 8 Binding Paste | 1 |
| Catapult | 120 Wood + 40 RM + 15 Binding Paste + 30 Stone | 1 |
| Battering Ram | 90 **Hardwood** + 35 RM + 12 Binding Paste | 2 players or 1 large creature |

> **Open:** the Battering Ram needs 90 Hardwood but **no Hardwood regional abundance is listed
> in either Resources revision.**

## 9. Defensive structures — PROPOSED, P4+

| Piece | Recipe / effect |
|---|---|
| Reinforced Gate | + 8 Binding Paste over base gate; tier health ×1.5 |
| Arrow Slit | 15 Stone + 4 Binding Paste |
| Spike Barricade | 30 Wood + 12 Fiber — 25 damage + 40% slow for 2 s |
| Ballista Emplacement | See siege engines |

**Automated turrets remain deferred. Defense is manual-only.**
Intended loop: companion defends → ballista counters companion → infantry escorts ballista.

## 10. Granite Reinforcement Kit

| Field | Value |
|---|---|
| Recipe | **20 Granite + 5 Refined Metal + 4 Binding Paste** |
| Station | Smithing Bench |
| Application | In place, to one eligible **Masonry** module |
| Target durability | **+20–30% health** over equivalent Masonry, below Forged Metal |
| Identity | Preserves stable ID, ownership, transform, snaps, and attachments |

**Kits required per piece:** Large Archway 2 · Battlement Wall 2 · Retaining Wall 2 · Bridge
Anchor 2 · Quarry Platform 4.

**Not eligible:** Timber, Forged Metal, Worldforged, temporary structures, furniture,
stations, pipes, crop plots.

**Available to any player who obtains Granite — not a Dwarf-character privilege.**

## 11. Durability and repair

- At zero durability an item is broken but remains in inventory, unusable until repaired
- Repair costs **~20–50%** of the original recipe depending on damage, quality, and item type
- Primitive gear repairs **from inventory**; metal and advanced gear generally require its
  station
- A later recycling station may convert equipment and salvage into partial base materials
  using server-authoritative anti-duplication rules

## 12. Known recipe gaps

**Do not invent values for these.**

| Missing | Why it matters |
|---|---|
| **Hot prepared meal recipes** | The +6 temperature bonus for 8 minutes has no dish behind it; Clay Cooking Pot outputs are entirely unauthored |
| **Healing items and rates** | Bleed is cancelled by "any healing" and Medicinal Herbs removes Poison, but neither has an authored value |
| **Fire fuel burn duration** | The campfire +12 insulation assumes a lit fire; burn time and fuel cost are unspecified |
| **Fertilizer exact recipe** | Intentionally deferred to farming balance |
| **Worldforged** | **Intentionally not craftable.** Its recipe depends on a future cross-region rare-material economy. **Do not invent a placeholder ingredient** |

## 13. Building, storage, and settlement recipes

All structure, perimeter, bridge, mountain-kit, temporary, and settlement-utility recipes live
in **`10_BUILDING_REGISTRY.md`** — roughly 138 entries across the twelve approved sheets. That
includes several things a reader might look for here:

| Looking for | Where |
|---|---|
| Storage containers — Large Wooden Storage, Reinforced Storage, Resource Vault, Mineral Storage Bin, Wood and Hardwood Rack, Preserving Container | `10` §16 |
| Doors, gates, portcullis, drawbridge | `10` §11 |
| Crop plots, wells, water tanks, rain collectors, feeding troughs, nesting platforms | `10` §16 |
| Temporary shelters, tents, tether posts, Field Repair Station | `10` §15 |
| Mountain Building Kit — all 13 pieces | `10` §13 |
| Bridges, piers, docks, shoreline foundations | `10` §14 |
| Granite Reinforcement Kit and its nine in-place upgrades | `10` §17 |

**Five recipes appear in both bibles and are identical** — Bedroll, Campfire, Small Storage
Crate, Drying Rack, Primitive Rain Collector. Verified, no conflict.

**One recipe disagrees between bibles:** the Spike Barricade. See **C-33**.
