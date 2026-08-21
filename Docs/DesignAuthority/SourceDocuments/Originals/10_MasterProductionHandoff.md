# PRIMAL EARTH — MASTER PRODUCTION HANDOFF

**For:** Claude Code (production operator)
**From:** Design analysis of the complete approved document set
**Compiled:** August 2026
**Status:** Consolidation of 14 source documents + 105 approved visual references. This document does not replace the source bibles — it unifies them, resolves the reading order, and flags every conflict that must not be silently decided.

---

## HOW TO USE THIS DOCUMENT

Read this first, then the source bible for whatever you are implementing. This handoff is authoritative for **the relationship between documents** and for **the conflict register in Part 11**. Individual source bibles remain authoritative for their own subject detail.

**The one rule that overrides everything else:** if a lower-level source contradicts a higher-level source and the conflict cannot be resolved by date or version, **stop that task, report the conflict, and continue all unblocked work.** Never silently choose. (Master Vision §0.2.)

---

# PART 1 — AUTHORITY

## 1.1 The stack

| Rank | Source | Governs |
|---|---|---|
| 1 | Newest explicit product-owner instruction | Everything |
| 2 | **Master Game Vision & Production Authority Bible v1.2** (Aug 2026) | Identity, world, production ownership, top-level locks |
| 3 | **Newest approved global system bible** | The system it covers |
| 4 | **Newest approved active-region bible** — DH Surface Bible v1.1 | The active region |
| 5 | **Implementation pack, phase ticket, schemas, acceptance gates** | Execution |
| 6 | **Race / companion bible** | Species-specific detail |
| 7 | Approved concept art, maps, overlays, visual sheets | Composition and art direction |
| 8 | Older master blueprints, research, superseded drafts, generated labels | Reference only |

## 1.2 Document register

| Document | Version | Standing |
|---|---|---|
| Master Game Vision & Production Authority Bible | v1.2 · Aug 2026 | **Active — umbrella authority** |
| Global Resources, Harvesting & Early Crafting | **Rev 1.0 · July 29 2026** | **Active** — confirmed by product owner |
| Global Resources, Harvesting & Early Crafting | v1.0 · July 2026 | **Superseded** — retain only for the 3 restored items |
| Global Building & Structure Design Bible | v1.0 · July 2026 | **Active** |
| DH Surface Gameplay & Implementation Bible | v1.1 · Aug 2026 | **Active** — see conflict C-03 |
| DH Claude Code Implementation Pack | v0.1 · Aug 2026 | **Active** — operational contract |
| Dwarf Race Design Bible | v1.0 | **Active** |
| Minotaur / Cyclops / Troll / Yeti / Tree Ent bibles | v1.0 each | **Active** for species detail |
| Master Game Blueprint (Untitled Fantasy Survival) | v1.0 | **Reference only — broadly superseded**, see C-07 |
| Primal Earth World Map — Atlantean Isle variant | Approved | **Active** global layout authority |
| Primal Earth World Map — Worldscar Isle variant | — | **DEAD.** Do not use. |

## 1.3 Originality policy — the exact line

This is the rule most likely to be misapplied in either direction. Both halves are binding.

**PERMITTED — study and reimplement genre patterns.** Survival loops, taming, building, inventory, multiplayer, boss progression, creature commands, movement feel, stamina-on-sprint, weight tiers, snap-grid construction with support graphs, and comparable mechanical structures may be referenced as genre systems. *(Master Game Blueprint, Originality and Reference Policy; Master Vision §0.4.)*

**PROHIBITED — copying protected expression.** No third-party code, proprietary data, maps, creature designs, names, lore, art, UI layouts, sounds, animations, **exact balance tables**, or distinctive presentation. *(Named identically in Master Vision §0.4, Master Blueprint originality policy, DH ORIGINALITY RULE, and Master Vision §6.2.)*

**Practical test:** *implementing a stamina-drains-while-sprinting system* is a pattern — permitted. *Setting sprint drain to another game's exact per-second figure* is a balance table — prohibited. Derive numbers from Primal Earth's own geometry and locked values.

ARK: Survival Evolved is a **fidelity and genre-systems reference only.** Target visual fidelity is approximately ARK: Survival Evolved class — explicitly **not** Survival Ascended.

## 1.4 Naming status

The commercial title is **not selected**. "Primal Earth" is the official world-map name, not the product name. Temporary internal names are permitted when clearly marked as development identifiers.

---

# PART 2 — GAME IDENTITY

An **original open-world fantasy survival sandbox** set across Primal Earth. Players enter a dangerous living world, survive by gathering and crafting, construct persistent settlements, explore large connected regions, interact with wild ecosystems, recruit or bond with specialized allies, develop character and possessions, cooperate through clans, defend territory, and optionally engage in PvP.

## 2.1 Absolute content prohibition

**No campaign. No story mode. No quest givers. No dialogue missions. No escort chains. No fetch quests. No mandatory lore. No mission-marker progression.**

The only structured objective loop permitted at this level is the **boss framework**: tribute → summon or activate → fight → reward. No specific boss is approved yet.

This is not a stylistic preference — it is a locked design rule repeated across the Master Vision bible, the Global Resources bible, and the DH Surface Bible, and it appears in the DH content-validation test matrix as a literal pass condition: **"no quests."**

## 2.2 Design pillars

| Pillar | Required outcome |
|---|---|
| Survival with freedom | Hunger, water, temperature, weight, danger, shelter, tools, and preparation matter without becoming constant micromanagement |
| A world worth inhabiting | Terrain, water, ruins, roads, resources, wildlife, settlements, weather, and landmarks create recognizable regional identities |
| Construction as a major playstyle | Practical, defensible, visually coherent settlements via one universal modular system |
| Living creature ecosystems | Wildlife, predators, herds, flyers, rare creatures, and intelligent companions occupy meaningful habitats and respond to the world |
| Specialized allies | Tames and companions provide travel, gathering, hauling, defense, combat, utility, and settlement roles — never cosmetic followers |
| PvE and optional PvP | One world supports exploration, survival, resource competition, clan cooperation, and player conflict without making every location a mandatory choke point |
| Persistent progression | Characters, inventories, structures, creatures, ownership, resources, and world state designed for authoritative multiplayer persistence |
| Regional identity with global consistency | Each region changes geography, ecology, materials, traversal, hazards, and visual culture while reusing stable global foundations |
| Performance is a design feature | World density, AI, structures, networking, assets, and effects designed around real multiplayer budgets |
| Original fantasy identity | Dwarven, forest, frozen, oceanic, aerial, mythical, and future cultures must feel part of one original setting |

## 2.3 Player fantasy

Begin vulnerable in a vast fantasy wilderness. Gradually become capable of surviving, building, traveling, recruiting allies, controlling logistics, mastering dangerous regions, and creating a persistent place in the world. Progress is earned through knowledge, preparation, construction, exploration, equipment, allies, and player skill — never through a linear unlock path.

## 2.4 Gameplay loops

| Loop | Player actions | Desired result |
|---|---|---|
| Immediate | Explore, gather, drink, eat, avoid danger, fight, craft, carry, shelter | Moment-to-moment survival decisions |
| Session | Harvest, craft, build, hunt, recruit/tame, transport, defend, scout, improve | A visible increase in capability or security |
| Long-term | Develop settlements, equipment, allies, logistics, regional knowledge, clan power, exploration reach | Persistent ownership and world presence |
| World progression | Move from safer lower terrain into increasingly demanding regions | Expansion without invalidating earlier systems |

---

# PART 3 — THE WORLD

## 3.1 Global layout authority

The approved **Primal Earth World Map (Atlantean Isle variant)** is the global visual placement authority. Preserve major regional placement and relationships unless the product owner explicitly approves a replacement.

> **Visual atlas reference:** `VISION_00_OFFICIAL_WORLD_MAP_Atlantean_HIRES.png` (1672 × 941) is the highest-resolution copy. The version currently embedded in the Master Vision bible is a 710 × 400 JPEG and should be replaced. See conflict C-14.

## 3.2 Regions

| Region | Subtitle | Character | Production status |
|---|---|---|---|
| **Dwarven Highlands** | Kingdom of Stonewater | Western alpine — rivers, granite shelves, quarry roads, abandoned industry, fractured royal approaches | **ACTIVE — first production region** |
| Frostveil | The Frozen North | Glacial north; Crown River glacial source; The Frozen Throne, Aurora Temple, Shattered Ice Sea | Deferred |
| Elderwood | Kingdom of Elderflow | Forest; The Elder Tree, The Fallen Crown elven ruins, Moonwater Lake, Silverbend Groves | Deferred |
| Golden Plains | The Confluence / The Heartland | Central heartland; Crown Mesa & High Command Keep, Titan's Road, The Broken Arena | Deferred |
| Ashen Reach | Dominion of Emberwash | Volcanic; The Burning Crown, Dragon's Spine — **biologically dead** | Deferred |
| Goblin Underways | The Hidden Kingdoms | Eastern wetlands; Rift Fields, Hidden Canal Network, Sunken Markets | Deferred — **and gated, see C-08** |
| Atlantean Isle | The Sunken Ruins | Northeast island | Deferred |

**Five Rivers Confluence** — approved global geographic landmark and connectivity reference, and the future global world origin. Named rivers: **Crown** (glacial), **Stonewater** (dwarven lifeline), **Elderflow** (life of the forest), **Emberwash** (geothermal). The map's own text promises five; **the fifth is unnamed** — see C-06.

## 3.3 Expansion gate — do not expand early

Elderwood, Golden Plains, Ashen Reach, Goblin Underways, Atlantean Isle, and Frostveil **do not enter full implementation merely because concepts exist.** Full regional production begins only after DH-VS1 proves the core loop, and then only after the complete Dwarven Highlands surface passes full-region alpha acceptance.

**Underground content and future bosses remain deferred.** A concept map depicting underground space does not authorize building it.

---

# PART 4 — GLOBAL SYSTEMS

## 4.1 Survival attributes

Health · Stamina · Food · Water · Oxygen · Temperature state · Insulation · Weight and slot capacity · Environmental pressure · Status effects · Player level and XP.

**Temperature formula:**
```
biome temperature + weather + time of day + wetness + depth
  − armor insulation − food effects − racial modifiers − shelter modifiers
= effective temperature exposure
→ hot/cold severity
→ stamina, food, water, health, visibility, movement consequences
```

**Ocean depth:** track current depth and pressure band; apply resistance from equipment, race, creature, structure, or effect; scale oxygen drain, cold, visibility, audio, and damage by validated depth. **Never trust a client-supplied depth value.**

## 4.2 Weight and encumbrance — LOCKED

| Setting | Default |
|---|---|
| Base capacity | 100 |
| Per invested Weight point | +10 |
| Primitive Backpack | +20 |
| Movement penalty begins | 50% |
| Strong movement/stamina penalty | 70% |
| Encumbered | 85% |
| Movement stops | 100% |
| Maximum temporary overflow | 125% |
| General inventory slots | 60 |
| Hotbar slots | 10 |

| Carried % | Effect |
|---|---|
| 0–50% | Full movement, normal stamina |
| 50–70% | Slight movement reduction, slightly higher stamina use |
| 70–85% | Noticeable slowdown, increased stamina drain, reduced climbing and swimming |
| 85–100% | No sprinting or jumping; slow climbing/swimming; slower weapon swaps |
| 100–125% | Cannot walk. May rotate, defend with limited stationary actions, open inventory, craft, transfer, drop items |
| >125% | No additional intake until Weight is reduced |

**Rules:** Weight is abstract, not kilograms. Male and female share capacity. All races start at 100. Equipped items count. A rider's carried inventory counts against the mount's capacity. Encumbrance never blocks inventory access or dropping items. A heavily Weight-invested player reaches roughly 200–350; logistics creatures and vehicles carry several times more. Carrier weight reductions run 25–75% and apply **only while items remain in that carrier's inventory.**

## 4.3 Resource registry

**Raw core (17):** Stone · Flint · Metal Ore · Coal · Clay · Salt · Wood · Fiber · Berries · Medicinal Herbs · Bindroot Sap · Seeds · Raw Meat · Hide · Bone · Fur · Water

**Secondary:** Hardwood · Common Mushrooms · River Reeds · Fallen Branches

**Processed:** Refined Metal (2 Metal Ore → 1 @ Basic Forge) · Binding Paste (2 Bindroot Sap + 3 Clay → 1 @ Mortar and Pestle) · Fertilizer · Cooked Meat · Preserved Meat

**Regional:** Granite (Dwarven Highlands reinforcement) — **weight and stack unpriced in both revisions, see C-19**

**SIMPLIFICATION RULES — do not add:** separate Thatch, Charcoal, Leather, Mortar, Cement, copper/tin/bronze chains, or many ordinary meat types. Fiber, Coal, Hide, Binding Paste, Metal Ore, Refined Metal, and Raw Meat cover those roles. **Binding Paste is the only construction binder** — no alternate cement, mortar, resin, or regional substitute.

**Global does not mean everywhere.** A global resource keeps identical item identity, icon family, crafting role, weight, stack rules, and network ID across Primal Earth. Biomes control natural abundance only.

**Ashen Reach exception:** no naturally renewable trees, shrubs, grass, vines, roots, berries, herbs, fiber plants, or Bindroot. Wood, Fiber, Bindroot Sap or finished Binding Paste, food, herbs, seeds, and farming supplies must be imported.

## 4.4 Item weight and stack registry — from Rev July 29

| Item | Weight/unit | Stack | Spoils |
|---|---|---|---|
| Stone | 0.40 | 100 | No |
| Flint | 0.20 | 200 | No |
| Metal Ore | 0.80 | 100 | No |
| Refined Metal | 0.60 | 100 | No |
| Coal | 0.25 | 200 | No |
| Clay | 0.20 | 200 | No |
| Salt | 0.10 | 300 | No |
| Wood | 0.25 | 100 | No |
| Hardwood | 0.50 | 100 | No |
| Fiber | 0.02 | 500 | No |
| Berries | 0.03 | 200 | **Yes** |
| Medicinal Herbs | 0.02 | 200 | **Yes** |
| Bindroot Sap | 0.10 | 200 | No |
| Seeds | 0.01 | 300 | **Yes** |
| Raw Meat | 0.10 | 100 | Yes |
| Hide | 0.05 | 300 | No |
| Bone | 0.15 | 200 | No |
| Fur | 0.08 | 200 | No |
| Common Mushrooms | 0.05 | 100 | Yes |
| Specialized Reeds | 0.03 | 200 | No |
| Binding Paste | 0.10 | 250 | No |
| Fertilizer | 0.50 | 50 | No |
| *Cooked Meat* | *0.10* | *100* | *Yes* — restored |
| *Preserved Meat* | *0.08* | *100* | *Yes* — restored |

Use the regenerated `resource_defaults.yaml` shipped with this handoff. It supersedes the version in the implementation pack.

## 4.5 Node families and harvesting

**Mineable node families:** Common Rock (Stone; Flint chance) · Flint-Rich Rock · Metal-Bearing Rock · Coal Deposit · Clay Deposit · Salt Deposit.
**Size tiers:** Small 0.55× health / 0.50× yield · Standard 1.00× · Large 1.80× / 2.00× · Rich 2.50× / 3.00×.
~80–90% of ordinary mineable nodes in each environment use global geometry and gameplay families; biomes change material instances and dressing only.

**Tree families:** Stonepine · Crown Fir · Highland Birch · Mountain Cedar.
**Size classes:** Young 0.5× / 0.4× · Standard 1.0× · Mature 1.8× / 2.0× · Ancient 3.0× / 3.5×.
~95% of ordinary gameplay trees are harvestable; the remaining ~5% may be non-harvestable scenery, landmark, cliff-integrated, or traversal-preservation.

**Tool bias — LOCKED:**

| Resource group | Primary | Secondary |
|---|---|---|
| Stone / Flint | Pick 1.00× | Axe 0.45× |
| Metal Ore / Coal / Salt | Pick 1.00× | Axe 0.25× |
| Wood / Hardwood | Axe 1.00× | Pick 0.35× |
| Fiber / Reeds / Herbs / Berries | Sickle 1.00× | Hands 0.55× |
| Bindroot Sap | Sickle or Axe 1.00× | Hands 0.40× |
| Meat / Hide / Bone / Fur | Knife 1.00× | Axe 0.50× |

The wrong tool still produces a small amount so players are never hard-blocked, but never matches the intended tool or a specialized gathering creature.

**SEPARATION RULE:** combat damage, harvest damage, structure damage, and resource efficiency are **separate values.** A strong weapon is not automatically the best harvesting tool.

## 4.6 Respawn and suppression

```
Harvest → hide/remove instance → persist node state → wait for server timer
       → validate suppression and occupancy → restore original instance
```

Nodes remain **dormant, never deleted** from the persistent registry. Player structures suppress nearby return; when the blocking structure is removed the node waits for its next valid recheck rather than reappearing instantly. Nodes never respawn beneath players, inside creatures, inside valid structures, or in obstructed space. Server restarts preserve destroyed, suppressed, and scheduled states.

**No per-node Tick.** A subsystem schedules state changes with queued/batched validation.

**Respawn ranges (minutes):** Common Rock 20–35 · Flint-Rich 25–40 · Metal-Bearing 35–55 · Coal 35–55 · Clay 20–35 · Salt 30–50 · Rich Mineral 50–80 · Loose Stone/Fallen Branch 10–20 · Fiber Plant 10–20 · Berry Bush 15–25 · Herbs 20–35 · Mushrooms 20–35 · Reeds 15–30 · Bindroot 30–50 · Bone Pile 30–60 · Young Tree 20–30 · Standard Tree 25–40 · Mature Tree 35–50 · Ancient Tree 45–70.

**Suppression radius:** small plant/pickup 6–8 m · berry/herb/mushroom/reed cluster 8–10 m · young tree or small rock 8–10 m · standard tree or node 10–14 m · mature tree or large node 14–18 m · ancient tree or rich node 18–24 m.

## 4.7 Crafting

**Four stages:** Hand Crafting → Camp Crafting → Primitive Workbench → Basic Metal Crafting.

Recipes unlock through ordinary character progression and learned crafting knowledge. **No global resource or starter recipe requires an NPC quest, campaign objective, or dialogue chain.** Standard starter equipment is always craftable without rare blueprints.

**Transaction:**
```
Select recipe and quantity
→ Server validates unlock, station, power/fuel, inventory, permissions, queue capacity, recipe version
→ Reserve or consume ingredients atomically
→ Start server-timed craft job
→ Complete output into valid inventory or overflow container
→ Record transaction and XP
```

**Forge fuel** is consumed over time, not embedded per-craft. One Coal burns roughly eight Refined Metal batches; approximately four Wood substitutes for one Coal-equivalent batch.

**Durability:** at zero durability an item remains in inventory but is unusable until repaired. Repair costs ~20–50% of the original recipe. Primitive gear repairs from inventory; metal and advanced gear generally require its station.

**Primitive recipes:** Stone Pick 5 Stone + 3 Wood + 2 Fiber · Stone Axe 6 + 4 + 3 · Flint Knife 4 Flint + 2 Wood + 2 Fiber · Primitive Sickle 3 Flint + 3 Wood + 4 Fiber · Wooden Club 6 Wood + 3 Fiber · Stone Spear 8 Wood + 4 Flint + 5 Fiber · Primitive Bow 12 Wood + 20 Fiber · Stone Arrows ×5 5 Wood + 5 Flint + 5 Fiber · Torch 2 Wood + 4 Fiber + 1 Coal.

**Stations:** Campfire 15 Stone + 8 Wood + 4 Flint · Mortar and Pestle 40 Stone + 10 Wood · Clay Cooking Pot 20 Clay + 15 Stone + 5 Wood · Drying Rack 30 Wood + 15 Fiber · Rain Collector 35 Wood + 20 Fiber + 10 Hide · Compost Bin 25 Wood + 15 Fiber + 10 Clay · Primitive Workbench 60 Wood + 25 Stone + 20 Fiber · **Basic Forge 120 Stone + 60 Clay + 40 Wood + 20 Coal** · **Smithing Bench 10 Refined Metal + 30 Wood + 50 Stone**.

**Basic metal (post-cost-reduction pass):** Metal Pick 4 RM + 3 W + 2 H · Metal Axe 5 + 4 + 2 · Metal Knife 3 + 2 + 1 · Metal Sickle 4 + 3 + 2 · Metal Sword 8 + 4 + 3 · Metal Shield 12 + 8 + 6 · Metal Hammer 6 + 5 + 3 *(restored, price pending confirmation)*.

**Basic metal tools and the Smithing Bench do NOT require Binding Paste.** Binding Paste enters at metal construction, reinforced gates, advanced stations, pipes, traps, mechanical components, advanced saddles, and siege equipment.

## 4.8 Building — the universal system

**One universal player-building system for every race.** There are no Elven, Human, Orcish, Goblin, Atlantean, or Dwarven cosmetic structure libraries. World ruins, cultural landmarks, mines, temples, and bridges may use unique environment art — **those are not player-buildable race skins.**

**Progression:** Temporary Survival Objects → Timber → Masonry → Forged Metal → Worldforged reinforcement.
**Granite Masonry** sits between Masonry and Forged Metal — the only approved regional upgrade, available to any player who obtains Granite. Not a Dwarf-character privilege.
**Worldforged** is visually approved but intentionally **not craftable**; its recipe depends on future cross-region rare-material economy. Do not invent a placeholder ingredient.

### Authoritative grid

| Spec | Value |
|---|---|
| Square module | 3 m × 3 m |
| Full wall | 3 m wide × 3 m tall |
| Half wall | 3 m × 1.5 m |
| Triangle module | 3 m edge |
| Rotation steps | 15° · 30° · 45° · 90° |
| Adaptive foundation leg range | max 2.5–3 m |
| Standard unsupported span | 2 modules from valid support |
| Pickup grace | 300 seconds |

> **Concept-art dimensions are illustrative.** Sheets 1 and 2 print 4 m labels and Sheet 6 mentions a 1 m grid. Those are **not** production specifications. The 3 m grid above is authoritative.

**Placement modes:** Smart Snap · Cycle Snap · Precision Placement · Terrain Fit · Free Placement (utilities, furniture, decoration only — primary structure pieces remain support-validated).

**Socket families:** Edge · Corner · Center · Top/Bottom · Inside/Outside face · Beam end · Terrain support · Cliff anchor.

### Support graph

Connected pieces form a managed **structure cluster**. The server recalculates support **only on support-affecting events** — placement, removal, destruction, upgrade, validated terrain change, cluster merge/split. **No per-piece Tick.**

| State | Feedback | Meaning |
|---|---|---|
| Stable | Green | Fully supported inside normal span |
| Braced | Blue | Valid through beams, arches, anchors, braces |
| Stressed | Amber + warning sound | Valid but near maximum span or load |
| Unsupported | Red | No valid path to terrain, foundation, pillar, retaining wall, or anchor |

**Valid support sources:** grounded foundation · valid adaptive/stilt legs · terrain-touching pillar · retaining wall · cliff anchor · bridge anchor.
**Does NOT transfer support:** decoration, storage, stations, doors, shutters, crop plots.

**Span:** baseline floors and ceilings extend 2 modules from valid support. Timber beams +1 · Masonry arches +1 · Forged Metal support beams +2 · Cantilever beams give short controlled overhang only.

**Localized collapse:** on critical support loss the server recalculates only the affected connected cluster. Unsupported pieces enter a **3–5 second** unstable state with cracking, dust, sound, and warning feedback, then that local section collapses. **Unrelated supported areas remain intact.** Collapse recovery during enemy destruction is intentionally low.

### Upgrade in place

Preserves position, rotation, snap links, ownership, clan permissions, valid attachments, and current health **percentage**.
Timber → Masonry consumes 100% of the Masonry Stone and 25% of its Wood.
Masonry → Forged Metal consumes 100% Refined Metal, 100% Binding Paste, 50% Stone.
Fractions round up. Severely damaged structures must be repaired before upgrading. Failed validation refunds every reserved ingredient.

### Core recipes

| Piece | Timber | Masonry | Forged Metal |
|---|---|---|---|
| Square Foundation | 30 W + 12 F | 60 S + 20 W | 30 RM + 30 S + 10 BP |
| Triangle Foundation | 20 W + 8 F | 40 S + 12 W | 20 RM + 20 S + 6 BP |
| Full Wall | 20 W + 8 F | 40 S + 12 W | 20 RM + 20 S + 6 BP |
| Half Wall | 12 W + 5 F | 24 S + 8 W | 12 RM + 12 S + 4 BP |
| Square Floor/Ceiling | 20 W + 8 F | 35 S + 12 W | 18 RM + 20 S + 6 BP |
| Doorframe | 18 W + 8 F | 36 S + 12 W | 18 RM + 18 S + 6 BP |
| Full Pillar | 12 W + 6 F | 30 S + 6 W | 12 RM + 15 S + 4 BP |
| Sloped Roof Panel | 24 W + 10 F | 28 S + 16 W | 16 RM + 16 S + 5 BP |
| Full Staircase | 25 W + 10 F | 45 S + 15 W | 22 RM + 20 S + 6 BP |
| Ramp (selectable angle) | 25 W + 10 F | 45 S + 15 W | 22 RM + 20 S + 6 BP |

*W = Wood · F = Fiber · S = Stone · RM = Refined Metal · BP = Binding Paste.* Full registry in the Global Building bible Sheets 2–12.

**Granite Reinforcement Kit:** 20 Granite + 5 Refined Metal + 4 Binding Paste @ Smithing Bench. Applied in place to one eligible Masonry module. Target **+20–30% health** over equivalent Masonry, below Forged Metal. Large Archway needs 2 kits; Battlement Wall 2; Retaining Wall 2; Bridge Anchor 2; Quarry Platform 4. **Not eligible:** Timber, Forged Metal, Worldforged, temporary structures, furniture, stations, pipes, crop plots.

### Mountain Building Kit

The deliberate improvement over standard slope construction — replaces foundation-lowering tricks, hidden pillar forests, and unreliable cliff snapping with explicit adjustable pieces and visible support.

Adaptive Foundation · Stepped Foundation · Adjustable Stilt Foundation · Cliff Anchor · Double Cliff Anchor · Ledge Platform · Retaining Wall · Rock Brace · Cantilever Beam · Cliff Stair Platform · Switchback Landing · Quarry Platform · Cliffside Railing.

**Rules:** Cliff Anchors attach only to approved rock material and surface-angle ranges; the anchor head must remain **visible and damageable.** Adaptive Foundations handle moderate uneven ground — steeper drops require Stilts, Pillars, Retaining Walls, Rock Braces, or Cliff Anchors. Large platforms may not place if their anchor path is inaccessible to attackers. Retaining Walls support believable terraces but **do not deform or permanently flatten the landscape.** Mountain construction must retain valid raid approaches and cannot fully seal mandatory travel routes.

### Restricted zones and anti-spam

No-build volumes protect: spawns · boss caves · boss terminals · artifacts · exploration notes · progression paths · rivers · mountain passes · travel corridors · landmarks · transitions · future-interior entrances.

Prevent spawn blocking and cages on spawn points. Prevent turret coverage of protected spawn areas. Return a **specific server-authored placement failure reason** to the build UI. Isolated fence foundations, support posts, and disconnected single walls decay faster than connected maintained compounds. Fence pieces cannot be deeply buried, placed below world collision, or used to hide invulnerable support geometry.

## 4.9 Combat

**Damage flow:**
```
Attack input
→ Server validates equipped item, attack state, timing, stamina, range, aim tolerance, target, line of sight
→ Server calculates damage profile and resistances
→ Apply validated damage to stats / structure / node
→ Trigger hit reactions, status effects, threat events, durability, logs
→ Confirm death or destruction if thresholds reached
```

**Damage channels:** creature/player physical · structure · harvest · fire · cold · poison · pressure · explosive · siege · electrical/tidal/magical as original systems are defined.

**PvP combat rules:** powerful attacks require wind-up, telegraph, stamina, cooldown, range, and recovery. Crowd control requires immunity windows and diminishing returns. **No permanent stun, unavoidable dismount loop, infinite knockback chain, or wall-vision targeting.** Server validates hit results; client visuals may predict but never decide authority.

**Weapon families:** Melee (Dagger, Sword, Curved Blade, Spear, War Axe, War Hammer, Halberd, Trident, Shield) · Ranged (Shortbow, Longbow, Crossbow, Pistol, Rifle, Shotgun, Sniper, Harpoon Rifle, Hand Cannon) · Atlantean (Tidal Spear, Deepcurrent Blade, Echo Bow, Pressure Harpoon, Longsword, Glaive, Warhammer) · Explosives (Grenade, Fire Flask, Smoke Flask, Satchel, Demolition Charge, Siege Charge, Rocket) · Tools (Picks, Hatchets, Mining Hammer, Repair Hammer, Sickle, Fishing Spear).

**Weapon and creature damage values are undefined in every source document.** See Part 10.

## 4.10 Clans and ownership

The individual who tames, bonds with, recruits, raises, or otherwise acquires an ally becomes the **primary owner**. The ally also stores the owner's clan ID for defense and access. **Clan permission grants access but never silently rewrites the primary owner.** Ownership transfer must be an explicit server transaction.

**Permission categories:** CanBuild · CanDemolish · CanUseStorage · CanUseTames · CanCommandCompanions · CanAccessInventory · CanInvite · CanManageRanks · CanUseTransfers · CanSummonBosses.

Structures separately control: use/open · deposit · withdraw · configure · repair · upgrade · demolish · manage access.

**Clan log events:** player killed · tame killed · companion killed or downed · tame claimed · companion recruited · creature born · structure destroyed · turret destroyed · item transferred · boss summoned · boss defeated · member joined · member left · ownership transferred · permission or rank changed.

Ownership transfer cannot occur while a structure is contested, inside the recent-combat window, or reserved by another operation.

## 4.11 PvP and territory fairness

PvP terrain uses settlement cores, perimeters, resource territories, route-control terrain, landmarks, and wilderness — **not invulnerable ownership volumes.**

- Every major settlement shelf requires **multiple viable attack directions** or destructible/contestable logistics dependencies
- No mandatory bridge, water source, entrance approach, or district connection may be permanently sealed by one clan
- No stunlock, aura stacking, unavoidable knockback chains, perfect information, or permanent pursuit loops
- Protected spawn and transition corridors prohibit cages, turret coverage, foundation spam, and resource denial
- World design must avoid unnecessary single-route monopolies and invulnerable settlement geometry

---

# PART 5 — CREATURES AND COMPANIONS

## 5.1 Base hierarchy

```
AMRCreatureBase
├── BP_Creature_LandBase
├── BP_Creature_FlyerBase
├── BP_Creature_AquaticBase
├── BP_Creature_BurrowerBase
├── AMRHumanoidCompanionBase / BP_Creature_HumanoidBase
├── BP_Creature_BossBase
└── BP_Creature_HiveBase
```

## 5.2 Universal level model — LOCKED

```
MaximumLevel = (LevelAtAcquisition == 100) ? 120 : 100;
```

Wild range 1–100. **`LevelAtAcquisition` is immutable** and permanently recorded at acquisition. A creature acquired at 99 and trained to 100 **never** becomes eligible for 120. Only natural level-100 acquisition unlocks the 120 cap and one Apex heritage.

| Acquired at | Earnable | Final cap | Apex |
|---|---|---|---|
| 1–99 | Until 100 | 100 | No |
| 100 | +20 | 120 | Yes — one heritage |

**Growth:** natural pre-acquisition allocations are server-generated from species curves, individual tendencies, visual heritage, and spawn seed, and stored **separately** from player-directed training so each creature retains a unique identity.

- **1 Training Point** per post-acquisition level
- **1 Species Trait Point** per ten total levels — 10 at level 100, 12 at 120
- **Apex ranks** at 100 (Rank 1) / 105 / 110 / 115 / 120 (Rank 5)

**Universal upgrades:**

| Upgrade | Rate | Cap |
|---|---|---|
| Health | +1.5% max health / rank | Soft cap 30 ranks, then +0.75% |
| Stamina | +2% max stamina / rank | Soft cap 25 ranks |
| Melee Power | +1.25% base physical damage / rank | Soft cap 30 ranks |
| Movement Speed | +0.5% / rank | **Hard cap 20 ranks / +10% max** |

**Build restriction:** the full standard trait tree requires more points than any one creature can obtain. Specialization is intentional.

## 5.3 Global balance law — LOCKED

> **No single creature, tame, or humanoid companion — including a level-120 Apex — may feel unbeatable, replace a coordinated group, or erase meaningful counterplay.**

Every creature requires clear counters, weaknesses, telegraphs, cooldowns, stamina costs, and recovery windows. **Auras and structure-protection effects do not stack** — the strongest valid effect applies. No creature receives every answer: flyers, ranged pressure, flanks, terrain, stamina drain, slows, siege, heat, cold, and depth must remain relevant. Rare and Apex creatures gain **specialization and flexibility, not invulnerability.**

## 5.4 Acquisition framework

**Do not force every species through the same taming or recruitment interaction.**

**Animal taming methods:** Knockout · Passive · Trust · Egg Theft · Tribute Bond · Abyssal Implantation/Birth · Temple Trial · Ritual.

**Humanoid recruitment types:** Submission · Offering · PassiveFeed · Restoration · Rescue · QuestReward.

> **Humanoid recruitment must remain simple, readable, and easier than long multi-stage taming.** Difficulty should come from reaching the companion, surviving its biome, handling its level, and obtaining the correct offering — never from a complicated minigame.

**Difficulty targets:** Common — 1–3 offerings or one short interaction · Uncommon — 3–5 offerings or a modestly dangerous location · Rare — 5–8 offerings or one valuable requirement plus biome danger · **Apex/level 100 — one understandable requirement and a short bond period; combat or environment provides the challenge.**

**Shared recruitment data:** RecruitmentType · RequiredItem · RequiredQuantity · RecruitmentThreshold · RecruitmentDuration · HealthSubmissionPercent · FeedingCooldown · CanLoseProgress · PreferredFoodTags · RecruitmentAnimation.

## 5.5 Command framework

**8 movement orders:** Follow Owner · Follow Selected Ally · Hold Position · Move to Marker · Return Home · Guard Structure · Patrol Route · Wander in Assigned Area

**7 combat stances:**

| Stance | Behavior |
|---|---|
| Passive | Never retaliates unless forced by a special server rule |
| Self Defense | Responds only when personally damaged |
| Guardian | Defends owner, allied players, allied tames/companions, approved structures in range |
| Assist Owner | Prioritizes the owner's attacked or marked target |
| Attack Marked Target | Attacks one validated selected target |
| Territorial | Attacks non-allies entering an assigned protected area |
| Flee | Avoids danger, attempts to reach home or a safe marker |

**5 command scopes:** one selected ally · one command group · all allies following · all commandable allies in range · all defenders assigned to a structure or area. `IgnoreGroupCommands` protects a critical assignment from broad group calls.

**Stored command identity:** UniqueAllyID · OwnerAccountID (server-only) · OwnerPlayerState · OwnerClanID · AssignedCommandGroup · MovementOrder · CombatStance · HomeAnchor · GuardRadius · MaximumPursuitRadius · FollowDistance · CurrentCommandTarget · IgnoreGroupCommands.

**Defense flow:**
```
Hostile damages allied player / tame / companion / structure
→ Server validates hostile damage
→ Damaged actor emits local threat event
→ Nearby allies receive event by relevance and stance
→ Validate clan/alliance, owner permissions, guard assignment, path, distance, target category, pursuit rules
→ Select target by role priority
→ Attack while inside leash
→ Break pursuit when threat ends, becomes unreachable, or leaves boundary
→ Return to exact home anchor and resume job/guard state
```

**Anti-luring toolkit (required):** home anchor · guard radius · warning radius · maximum pursuit radius · return delay · unreachable-target timeout · target-switch cooldown · path validation · ignore-target list · return-to-post crowd-control protection where species traits allow.

## 5.6 The five approved companions

All use `AMRHumanoidCompanionBase` plus nine shared components — `UMRCommandableAllyComponent`, `UMRCompanionRecruitmentComponent`, `UMRCreatureProgressionComponent`, `UMRSpeciesTraitComponent`, `UMRThreatResponseComponent`, `UMRGuardAssignmentComponent`, `UMRStatsComponent`, `UMRInventoryComponent`, `UMRSaveIdentityComponent` — then add **only** species-specific components.

**None is rideable. None carries players. None wears armor in initial production.**

| | Minotaur | Cyclops | Troll | Frostward Yeti | Tree Ent |
|---|---|---|---|---|---|
| **Identity** | Oathbound Labyrinth Sentinel | Stonebound Forge Architect | The Gloamward Troll | The Frostward Yeti | The Elderroot Steward |
| **Height** | 8–9.5 ft | 11–14 ft | **over 14 ft** | 9–11 ft | 18–24 ft |
| **Recruitment** | Submission Bond | Crafting Offer | Food Pact | Warm Meal Bond | Restoration Bond |
| **Method** | Fight to ~20% health, stop, one offering, short bond | Present materials/tools; never hostile on wrong item | Passive repeat feeding, back off, trust meter | Passive warm meals, remain calm | Restorative offerings applied to exposed roots |
| **Primary role** | Gate and structure defense | Construction, repair, hauling, forge, siege | Night warden, chokepoint, rescue/recovery | Mountain rescue, cold protection, extraction | Land restoration, grove defense, fire/blight |
| **Equipment** | 1 melee hand weapon | 1 giant hand tool or melee weapon | **None** | **None** | **None** |
| **Default order/stance** | Follow Owner / **Guardian** | Follow Owner / **Self Defense** | — | — | — |
| **Trait branches** | Sentinel · Vanguard · Warden | Master Architect · Forgekeeper · Siege Engineer | 3 branches | 3 branches | 3 branches |
| **Apex heritages** | Oathforged Bastion · Bloodhorn Champion · Echo of the Labyrinth | Monumental Architect · Eternal Forgekeeper · War-Siege Savant | Gloamheart Ancient · Stonewall Colossus · Hearthden Guardian | 3 heritages | Worldroot Ancient · Ironwood Colossus · Ashwake Redeemer |
| **Visual types** | Oathforged · Bloodhorn · Labyrinth · Wildhorn | Stonebound · Emberforge · Warstone | Stonehide · Gloomroot | Frostward Yeti (single) | Elderbloom · Ironroot |
| **Species components** | `UMRMinotaurCombatComponent` | `UMRCyclopsWorkComponent` `UMRCyclopsForgeComponent` `UMRCyclopsRepairComponent` `UMRCyclopsSiegeComponent` `UMRHaulingRouteComponent` | `UMRTrollCombatComponent` `UMRTrollRegenerationComponent` `UMRTrollEnvironmentComponent` `UMRTrollRescueComponent` | `UMRYetiCombatComponent` `UMRYetiEnvironmentComponent` `UMRYetiRescueComponent` `UMRYetiShelterComponent` `UMRYetiTrackingComponent` | `UMREntRootingComponent` `UMREntRestorationComponent` `UMREntGroveAssignmentComponent` `UMREntFireResponseComponent` `UMREntBlightComponent` `UMREntDormantFormComponent` `UMREntSpawnRarityComponent` `UMREntCombatComponent` |
| **Hard counters** | Ranged, flyers, flanking, stamina drain, elevation, siege outside pursuit radius | Weak peripheral awareness, slow turning, material dependency, poor pursuit and swimming | **Fire**, sustained damage, healing suppression, range, open terrain, daylight | **Heat**, fire, hydration pressure, warm terrain, flanking, ranged | **Fire**, barren ground, siege pressure, Root Reserve depletion, immobile while Rooted |

### Signature systems worth preserving exactly

**Minotaur:** Horn Charge (straight-line, high stamina, vulnerability window on miss, AI must not charge through allied structures) · Ground Lock (movement disabled, strong frontal blocking) · Guardian Roar (non-stacking defensive rally, *not* a damage buff) · Labyrinth Sense (approximate direction and threat level, **never perfect wall vision**) · Horn Sweep · Shoulder Intercept.
Guard defaults: 30 m guard · 40 m warning · 55 m pursuit · 6 s return delay · 4 s unreachable timeout. Submission threshold ~20% (tunable 15–25%).

**Cyclops:** Boulder Cast is an **innate species ability, not an equipped ranged weapon.** Mason's Lift governs oversized work objects and is distinct from universal Weight. Seven jobs: Construction Assistant · Repair Master · Heavy Hauler · Forge Assistant · Siege Engineer · Base Guardian · Mining Worker. 13-state work machine with atomic resume. **Creature weight never breaks floors, ceilings, bridges, platforms, or foundations** — structures fail only from validated damage, decay, demolition, or support loss.

**Troll:** darkness regeneration gated by four-stage **Regeneration Fatigue** (Fresh → Strained → Fatigued → Exhausted) to prevent disengage-and-heal loops. **Sunlight Stress** in four stages. Fire is the primary counter with a burning-duration cap, reduced duration on repeated application, and a short post-extinguish resistance window. Heavy Drag carries downed allies, bodies, bags. **Grab and Throw is deferred** pending network attachment, PvP movement immunity, size validation, anti-exploit rules, and boss exclusions.

**Frostward Yeti:** Sheltering Fur — non-stacking 4–6 m insulation aura; **no healing, no fire protection, no full cold immunity.** Cold Reserve with hard cap, cannot be refreshed by rapid shelter toggling. Blizzard Sense may reveal direction to owner, home anchor, shelter, safe route, downed ally, known hazard — **must never** reveal hidden enemy bases, exact enemies through terrain, unexplored locations, distant loot, or global coordinates. Deep-snow trails are **visible to enemies** as deliberate counterplay. Avalanche Sense warns but never cancels a boss attack.

**Tree Ent:** **Dormant Tree Form** — wild Ents root completely and appear as ancient trees. No nameplate, level display, outline, or tame prompt at ordinary distance. Not a resource node; grants no wood. First harvest strike produces an unusual sound and bark reaction, then begins a **5–8 second** awakening. Elderbloom and Ironroot use **separate dormant meshes** mirroring their awakened designs so players learn to spot them without a UI label. Rooted Stand (4–6 s channel, 3–5 s uproot, both interruptible with repeated-interruption resistance) · Root Reserve · Grove Influence (12–20 m, non-stacking). **Never** creates free resources, instantly respawns forests, repairs normal buildings, or creates permanent crowd-control loops.

## 5.7 Playable races

**Framework supports six:** `E_PlayableRace = Human · Elf · Dwarf · Orc · Goblin · Atlantean`. **Only the Dwarf is specified.** See conflict C-05.

### Dwarf — LOCKED

| Field | Value |
|---|---|
| Identity | Resilience |
| Confirmed bonus | **+10% Mining** |
| Male/female | Full gameplay parity — no differences in movement, damage, stamina, health, weight, mining, or crafting |
| Height | M ~4'4"–5'2" · F ~4'2"–5'0" |
| Starting kit | Survival-appropriate underwear only |
| Homeland | Dwarven Highlands / Kingdom of Stonewater |

```
FinalYield = BaseNodeYield × ToolModifier × RegionModifier × (1.00 + DwarfMiningBonus)
Round only after all approved multipliers. The server owns the final result.
```

**Valid targets:** Stone, Flint, Metal Ore, Coal, Salt, Granite, approved regional mineables.
**Explicit exclusions:** no combat damage bonus · no structure damage bonus · no tool-durability bonus · no exclusive resource access · no hidden-node discovery · no duplication through tool quality, party aura, respawn, transfer, or character recreation.
The bonus must not convert a low-tier tool into a high-tier tool — a Stone Pick remains less efficient than a Metal Pick.

"Resilience" is currently a **thematic label**, not permission to add unapproved passives. Each future numeric effect requires individual approval.

**Anatomy (locked):** broad ribcage and thick upper torso · shorter limbs relative to torso than Humans and Elves · large shoulder girdle · thick forearms, wrists, hands, thighs, calves, ankles · large stable feet · thick neck · low center of mass **without** hunched or clumsy default posture. Both sexes must read as the same race; neither may look like a scaled Human. **Collision must not grant an unadvertised PvP advantage** from shorter stature; cosmetic sliders must not shrink collision below approved minimums.

## 5.8 Wider roster and hostile faction

**Dwarven Highlands:** Mountain Wolf · Dwarven Cave Bear · Giant Mountain Goat · Forge Boar · Giant Eagle · Fire Drake *(interior-only)*.
**Elderwood:** Great Elk · Giant Stag · Forest Panther · Pegasus · Tree Ent.
**Ocean Depths:** Razorfin · Thalor · Tidefang · Bone Squid · Myrrin · Kraken · Alpha Kraken · Rainbow Serpent · Abyssal Maw · Dreadborn.
**Sky/Mythical:** Storm Roc · Frost Wyrm · Ancient Dragon · European Basilisk · La Guita Xica.
**Cave:** Cave Spider · Giant Cave Bat · Cave Horror · Deep Crawler.

**Arachnid Hive — locked roster:** Arachnid Warrior (melee swarm) · Arachnid Hopper (flying assault, anti-flyer) · Arachnid Plasma (artillery trajectory, stationary deployment, long-range structure damage) · Arachnid Tunneler (underground movement, warning tremor, eruption, rider knockoff) · Arachnid Brain (command aura, buffs, psychic effects) · Synapse Leech (wall/ceiling hiding, face pounce, temporary movement disruption, removal interaction).
**The Tanker Bug is removed. Do not reintroduce without a formal design revision.**
Parasite control effects **must preserve player counterplay and never create long unavoidable loss of control.**

**Bosses:** Kraken · Siren Queen · Ancient Dragon · Cyclops · Rainbow Serpent *(pending cultural review)* · Abysmal Maw · Elderroot Titan · Brain Bug.
**Difficulty names:** Initiate · Ascendant · Tyrant.

### Cultural and naming review — binding

- **Wendigo:** do **not** use as a tameable commercial monster. Replace with an original winter-hunger creature such as "The Hollowed" unless a culturally responsible design is approved.
- **Rainbow Serpent** and other living cultural beings require respectful review and original adaptation before commercial lock.
- **Bake Kujira-inspired slot:** final original name and cultural treatment require review.
- **"Palantír" must not be used commercially** for creature storage.
- **Fire Drake / Ember Drake** naming conflict remains unresolved.

### Duplicate consolidation

| Conflict | Canonical decision |
|---|---|
| BP_Wolf vs BP_MountainWolf | Use **BP_MountainWolf** |
| Player corpse / loot bag in multiple folders | Store under `Blueprints/World/Death` |
| BP_Hatchery in two systems | Physical structure under Building/CraftingStations; breeding logic in component |
| BP_Incubator vs BP_EggIncubator | Consolidate after function review |
| Pegasus / Fire Drake / Giant Eagle duplicates | **One canonical species Blueprint** with biome and appearance data |
| Baby / juvenile / adult actor duplicates | **One actor** with replicated growth stage and mesh/animation changes |
| Dwarven Cave Bear wild/tamed | One canonical species with state, **not** `BP_DwarvenCaveBear_Wild` |

---

# PART 6 — THE DWARVEN HIGHLANDS

## 6.1 Pilot mandate

> Build Dwarven Highlands first as a **production-shaped gameplay tester for the official game.** It is not a disposable prototype and not a separate non-canon test map. Code, data structures, save identities, networking rules, World Partition strategy, editor tooling, and modular assets must be reusable when the rest of Primal Earth is created.

## 6.2 Non-negotiable regional rules

1. No campaign, story mode, quest givers, dialogue missions, escort chains, fetch quests, mandatory lore, or mission markers
2. Multiplayer-first, server-authoritative, dedicated-server compatible, persistently saved
3. **No global per-frame scans** for structures, resources, wildlife, weather, or regional logic
4. **No dynamic rockfalls, road closures, movement-control weather, wind knockback, snow traction changes, or unavoidable environmental stunlock**
5. Ancient gates and the **Hammerfall Great Drop Bridge are static world architecture**
6. Deep Mountain, Ironvein depths, Crown Vault, Hall of the Fallen King, Drakefire Hollow, Deepforge Chasm, and boss interiors remain **sealed and deferred**
7. Dwarven architecture is **sparse relative to natural terrain** — the Highlands are not one continuous ruined city
8. Most ordinary boulders harvest Stone; landmark, route-critical, water-protecting, architecture-supporting, and silhouette-defining boulders are **permanent and non-harvestable**

## 6.3 Production envelope

| Parameter | Target |
|---|---|
| Regional envelope | ~12 km × 12 km |
| Practical playable surface | ~100–120 km² |
| Landscape plan | 3 × 3 tiles, ~4 km × 4 km each |
| Landscape sample target | ~4033 × 4033 per tile (~1 m vertex spacing) |
| Major production grid | 1 km, columns A–L, rows 1–12 |
| Subgrid | 500 m |
| Playable elevation | ~0–2,300 m |
| Protected skyline | ~2,300–2,900 m |
| Landscape Z-scale start | ~500 — validate during blockout |
| World Partition gameplay cell | ~256 m |
| Client loading radius | ~768–1,024 m, profile-driven |
| Server design target | ~80 players |

**Elevation bands:** DH-E1 0–350 m (river valleys, refuge, open settlement) · DH-E2 300–700 m (foothills, lower freight) · DH-E3 650–1,150 m (Highrock quarry, upper valleys) · DH-E4 1,100–1,750 m (Broken Crown approaches) · DH-E5 1,700–2,300 m (Crown Summit playable) · DH-E6 2,300–2,900 m (protected skyline, non-playable).

**Slope bands:** DH-S1 0–15° (primary building and freight) · DH-S2 15–30° (ordinary traversable) · DH-S3 30–50° (steep, specialized routes, limited building) · DH-S4 >50° (cliffs, skyline, Rock Lizard paths, protected geology).

## 6.4 Districts

| ID | District | Dimensions | Identity |
|---|---|---|---|
| **SWV** | Stonewater Valley | 3.5 × 3.0 km | River-fed starter — **DH-VS1 proving ground** |
| SWR | Stonewater Ruins | 2.2 × 2.0 km | Sparse reclaimed ruins ~15%, water channels, buildable terrain |
| HR | Highrock | 3.0 × 3.4 km | Granite quarry shelves, **mandatory western water corridor**, ~5–8% remnants |
| CW | Crownwall | 2.8 × 2.8 km | Defensive mountain roads, retaining walls, bypasses |
| HF | Hammerfall | 2.5 × 2.7 km | Industrial remnants, freight yards, Great Drop Bridge |
| BC | Broken Crown | 2.6 × 2.8 km | Fractured royal roads, Vaultward slopes — 2–4% remnants, 5% max per sector |
| CM | Crown Summit | 3.1 × 3.2 km | Highest surface, Deepgate, Frostveil transition, Upper Ember — 1–3% remnants, 3–5% at Deepgate |

**Sector codes:** BC1 Crownstep Junction · BC2 Broken Crown Pass · BC3 Western Crown Slopes · BC4 Crownward Basin · BC5 Drakefire Traverse · BC6 Vaultward Shelf · BC7 Summit Rim. CM1 Lower Summit Threshold · CM2 Western Crown Shoulders · CM3 Crownpeak Basin · CM4 Deepgate Approach · CM5 Frostward Crown · CM6 Drakefire Upper Scar · CM7 Royal Summit Spine.

**District prohibitions:**

| District | Do not introduce |
|---|---|
| Stonewater Valley | Heavy industry, dense ruins, royal monument density, thermal architecture |
| Stonewater Ruins | Intact fortress, continuous roofed streets, active settlement economy, broad summit snow |
| Highrock | Hammerfall-scale industry, royal architecture, dense settlement ruins, water-corridor enclosure |
| Crownwall | Continuous impassable wall, intact castle, closed operational gate, giant factory machinery |
| Hammerfall | Active machinery, modern hydraulics, royal palace language, lush moss dominance |
| Broken Crown | Dense city ruins, active industry, magical royal ornament, huge surface palace |
| Crown Summit | Summit city, glowing portal, visible interiors, active Deepgate machinery, surface Fire Drake settlement |

## 6.5 Water network

| Feature | Target |
|---|---|
| Stonewater River | 22–35 m avg width · 40–55 m at broad bends · 1.5–3 m typical depth · 5–7 m pools |
| **Highrock western corridor** | **14–24 m width · 1–2.5 m depth — MANDATORY** |
| Mountain streams | 1–3 m |
| Springs | 2–5 m source area |
| Crown Summit | Small springs, seepage, seasonal runoff, tarn, snowmelt, condensation — no major summit river |

> **MANDATORY HIGHROCK CORRECTION (DH-CR-001):** Highrock has a permanent western or northwestern water corridor. Any visual that omits or weakens it is superseded. The corridor must survive terrain blockout, roads, bridges, build-zone planning, ecology, resource placement, World Partition, and final art.

**Water rules:** freshwater is drinkable and collectible; saltwater and hazardous water are not. Springs and wells must represent valid groundwater. Rivers, lakes, and permanent springs do not respawn because they are not removed.

## 6.6 Routes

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

Major intersections every 600–900 m · landmarks every 250–500 m · passing shelves every 250–400 m · rest opportunities every 800–1,200 m.

**Routes communicate recommended suitability and logistical efficiency. They do not restrict free travel across other physically traversable terrain.** Mandatory connections must have multiple approaches or bypasses. **No operational gate or bridge may grant one clan permanent control of a district.**

> **GREAT DROP BRIDGE FINAL RULE (DH-CR-002):** permanently lowered and locked in its final deployed position. No activation, power, repair objective, timed event, moving parts, or player control. Its machinery explains its history but provides no gameplay operation.

## 6.7 Boulder classification

| Class | Behavior | Examples |
|---|---|---|
| **DH-RK-H Harvestable** | Server-authoritative resource nodes; majority of ordinary freestanding boulders yield Stone plus approved secondary | Field boulders, roadside boulders, loose Granite, quarry debris, scree clusters |
| **DH-RK-L Landmark** | Permanent, non-harvestable, no resource prompt, no depletion state | Named formations, skyline boulders, major route markers, water-protecting boulders |
| **DH-RK-C Terrain connector** | Permanent geology connecting cliffs, architecture, bridges, entrances, terrain seams | Cliff bases, entrance framing, architectural support geology |
| **DH-RK-D Decorative** | Non-interactive lightweight dressing | Pebbles, tiny scree, visual rubble |

**Size is not the only rule.** A smaller rock remains protected when essential to water, navigation, a landmark, an entrance, PvP layout, or structure support. Landmark boulders **do not fake resource hit reactions** and cannot be removed to flatten a base. **Landmark boulders never instantiate a harvest component.** Protected boulders near build zones require attack-route review so they cannot create invulnerable settlement backs.

## 6.8 Sealed entrance façades

| Entrance | Surface identity | State |
|---|---|---|
| Ironvein Mine | Extraction threshold, rails, carts, hoist remnants | Deeper tunnel sealed |
| Crown Vault | Royal security, monumental doors, ceremonial approach, inactive tribute recesses | Sealed — no boss chamber or mechanism |
| Hall of the Fallen King | Funerary architecture, statues, memorial steps, sealed arch | Sealed — no relic chamber |
| Drakefire Hollow | Geothermal dark granite, steam staining, service structures | Sealed — no Fire Drake, lava, or visible interior |
| Deepforge Chasm | Advanced industry, ruined freight lift, rails, chains, loading threshold | Sealed — no accessible shaft |
| **Deepgate** | Monumental regional gateway, broad turnaround, royal freight access | **Sealed — possible future boss entrance candidate only. No boss, tribute, arena, access event, or activation approved.** |

Every façade has a protected no-build threshold, multiple exterior approaches, readable freight/creature clearance, stable landmark identity, and future expansion sockets. **Surface release contains no accessible underground interior.** Future interiors must connect **without** moving the façade, changing major roads or water, deleting build zones, replacing landmark boulders, or invalidating save IDs.

## 6.9 Wildlife roster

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

**Official creature names are Armored Ram and Mountain Wolf (DH-CR-009).** Generated alternate labels are not authoritative.

Wildlife uses finite pursuit and home/territory anchors. **No unlimited pursuit, perfect vision, or target detection through solid terrain.** Spawns respect water, roads, player starts, settlements, protected entrances, and World Partition cell ownership. **No full-region NavMesh and no per-creature global world scans.**

## 6.10 Weather

Stonewater: rain, river mist, wet surfaces, morning fog, clear valley · Highrock: clear quarry, cloud, light rain, dust, corridor dampness · Crownwall: mountain cloud, runoff, wind presentation, changing visibility · Hammerfall: soot, industrial haze, gorge mist, overcast · Broken Crown: light snow, wind scouring, frost, alpine cloud · Crown Summit: Clear Summit, High Crown Cloud, Light Snow, Heavy Snow, Crown Storm, Frostward Front, Ridge Cloud, Clear Cold Night · Upper Ember: steam, thermal staining, condensation, localized cold relief near Warm Stone.

> **WEATHER CONTROL SAFEGUARDS:** weather **never** changes traction, pushes actors, closes roads, deflects projectiles, causes dynamic rockfalls, or removes player control. Snow and wetness are primarily presentation and exposure-state systems.

## 6.11 Correction register (binding)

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

## 6.12 Modular architecture kit

**Structural families (Volume 1):** A Foundations · B Walls · C Columns · D Arches · E Floors and paving · F Roofs and shelters · G Bridges and supports · H Retaining walls · I Road infrastructure · J Industrial components · K Royal components · L Environmental components.

**Assembly families (Volume 2):** DM Doors · GT Gates · BR Bridges · ST Stairs · RL Railings and parapets · FR Freight infrastructure · IN Industrial assemblies · RY Royal assemblies · SM Statues · MN Monuments and markers · DK Decorative trim · LA Reusable landmark assemblies.

**Base modeling snap unit 50 cm.** Preferred modules 0.5 / 1 / 2 / 4 / 8 / 16 m.
**Material families:** Pale Granite · Royal Granite · Industrial Stone · Thermal Granite.
**Standard sockets:** Road · Arch · Stair · Bridge · Wall · Banner · Brazier · Statue · Cargo · Railing · Gate · Traversal.
**Visual states:** pristine · maintained · weathered · damaged · ruined.

**Standards:** 1 UU = 1 cm, real-world scale · +X forward, +Z up · walls pivot bottom-left, columns center-base, arches ground-center, bridges connection end, props functional base · UV0 primary tile/trim, UV1 secondary/lightmap, UV2 optional masks · Nanite for carved stone, large walls, statues, rubble, monumental façades · custom simplified collision for traversal-critical architecture · **PCG deterministic, exclusion-aware, never sole author of landmarks or critical PvP routes.**

**Library scope ~400–600 assets.** Placed geometry target: **65–75% shared universal/family assets · 20–30% district-specific reusable modules · 5–10% unique hero geometry.**

**Required hero assets:** Great Drop Bridge primary span and machinery · Deepgate Main Portal · Crown Vault Main Doors · Hall of the Fallen King central façade · Drakefire Hollow threshold · Deepforge Chasm lift threshold · Ironvein main mine threshold.

**Editor tools:** `BP_DH_ModularAssemblyTool` · `BP_DH_RetainingWallBuilder` · `BP_DH_BridgeAssembler` · `BP_DH_QuarryAssemblyTool` · `BP_DH_RuinClusterBuilder` · `BP_DH_EntranceFacadeAssembler` · `EUW_DH_AssetValidator` · `EUW_DH_RegionMigration`.

**Validation levels:** `LV_DH_ModularGridTest` · `LV_DH_TraversalClearance` · `LV_DH_CollisionValidation` · `LV_DH_MaterialValidation` · `LV_DH_LandmarkAssembly` · `LV_DH_PerformanceStress` · `LV_DH_VS1_GameplayTest` · `LV_DH_DedicatedServerSoak`.

---

# PART 7 — TECHNICAL ARCHITECTURE

## 7.1 Core mandates

**Server authoritative.** Clients submit intent. The server validates damage, inventory changes, crafting, building, ownership, recruitment, taming, commands, XP, progression, transfers, and every persistent change.

**C++ core.** Security-sensitive, replicated, transaction-heavy, performance-sensitive, and persistent systems use native parent classes, components, and subsystems.

**Blueprint presentation.** Blueprints configure species and assets, drive animation and VFX, host widgets, expose designer tuning, and implement visual child behavior **without owning permanent authority.**

**Data driven.** Items, recipes, structures, creatures, races, loot, progression, traits, biomes, and spawn rules are definitions, not duplicated actor logic.

**Persistent IDs.** Stable GUIDs for players, items, creatures, structures, inventories, clans, transfers, transactions. **Raw actor references are not persistence identity.**

**Versioned saves.** Every persistent record carries a schema version and migration support.

**Performance budgets.** AI, replication, structures, inventories, VFX, and world streaming require explicit budgets before content expansion. **Avoid global per-frame scans and uncontrolled actor ticking** — prefer events, spatial relevancy, subsystems, dormancy, and scalable simulation.

### The universal authority boundary

```
Client input / UI request
  → Server RPC with minimal intent data
  → Ownership, permission, range, state, cooldown, inventory, rule validation
  → Server executes atomic gameplay change
  → Replicated state and owner notifications update clients
  → Audit event recorded for sensitive transactions
```

> **NEVER IMPLEMENT:** UI or client Blueprints directly awarding items, XP, levels, damage, ownership, recruitment progress, transfer completion, or permanent save changes.

### C++ owns
Damage validation and health changes · inventory transactions, stacking, weight, unique IDs, audits · crafting validation and resource consumption · building placement validation, support, ownership, damage, decay · creature ownership, progression, traits, commands, threat response, save identity · taming and recruitment progression · clan permissions and access checks · world persistence, transfer validation, anti-dupe, movement validation, transaction logging · server-side AI decisions where exploitation or persistence is involved.

### Blueprints own
Character and creature child configuration · meshes, animation classes, montages, effects, sounds, presentation · widgets, command wheels, HUD, menus, tooltips · designer-authored Behavior Trees and Blackboards using validated native tasks/services · build previews, markers, placement visuals, interaction prompts · cosmetic variants, biome palettes, non-authoritative level scripting · testing and developer presentation assets.

## 7.2 Modules

| Module | Type | Responsibility |
|---|---|---|
| `MRCore` | Runtime | Identifiers, tags, settings, transactions, shared utilities |
| `MRGameplay` | Runtime | Player, inventory, interaction, resources, structures, creatures, clans, environment, persistence, networking |
| `MRRegions` | Runtime | Region definitions, anchors, districts, transitions, regional directors |
| `MRDwarvenHighlands` | Runtime | DH controller, definitions, district configuration, regional gameplay |
| `MREditor` | Editor | Validators, generators, migration tools, asset automation, map assembly |
| `MRTests` | Developer | Automation, functional, network, persistence, performance tests |

**Adaptation rule:** map this target onto the **existing** repository rather than creating duplicate modules. Any changed module plan must preserve separation of authority and include a migration note.

**Folders:** `Source/MRCore` · `Source/MRGameplay` · `Source/MRRegions` · `Source/MRDwarvenHighlands` · `Source/MREditor` · `Source/MRTests` · `Content/Environment/DwarvenHighlands` · `Content/Maps/DwarvenHighlands` · `Content/Gameplay` · `Content/DataAssets` · `Content/Developer/Tests` · `Docs/DesignAuthority` · `Docs/Implementation` · `Docs/TestReports` · `Docs/AssetProvenance`.

## 7.3 Class registry

**Game framework:** `AMRSurvivalGameMode` · `AMRSurvivalGameState` · `AMRPlayerController` · `AMRPlayerState` · `AMRPlayerCharacterBase` · `UMRGameInstance`

**Components:** `UMRVitalsComponent` · `UMRInventoryComponent` · `UMRInteractionComponent` · `UMREquipmentComponent` · `UMRBuildingComponent` · `UMRSaveIdentityComponent` · `UMRStructureSupportComponent` · `UMRSnapSocketComponent` · `UMRStructurePlacementComponent` · `UMRStructurePermissionComponent` · `UMRStructureDamageComponent` · `UMRStructureUpgradeComponent` · `UMRTemperatureComponent` · `UMROceanDepthComponent` · `UMROverloadComponent` · `UMRStatusEffectComponent` · `UMRClanMemberComponent` · `UMRRaceIdentityComponent` · `UMRCreatureProgressionComponent` · `UMRSpeciesTraitComponent` · `UMRCommandableAllyComponent` · `UMRThreatResponseComponent` · `UMRGuardAssignmentComponent` · `UMRCompanionRecruitmentComponent` · `UMRTamingComponent` · `UMRBreedingComponent` · `UMRAutoFarmComponent`

**Actors:** `AMRResourceNode` · `AMRHarvestableBoulderBase` · `AMRProtectedLandmarkBoulderBase` · `AMRStructureCluster` · `AMRStructurePiece` · `AMRCreatureBase` · `AMRHumanoidCompanionBase` · `AMRRegionAnchor` · `AMRDwarvenHighlandsRegionalController` · `AMRItemPickupBase` · `AMRItemBagBase` · `AMRWeaponBase` · `AMRProjectileBase` · `AMRBuildPiece` · `AMRTurretBase`

**Subsystems:** `UMRRegionalDirectorSubsystem` · `UMRResourceManagerSubsystem` · `UMRWildlifeDirectorSubsystem` · `UMREnvironmentDirectorSubsystem` · `UMRWaterNetworkSubsystem` · `UMRNavigationLogisticsSubsystem` · `UMRStructureSupportSubsystem` · `UMRSettlementInfluenceSubsystem` · `UMRSpawnManagementSubsystem` · `UMRSavePersistenceSubsystem` · `UMRReplicationBudgetSubsystem` · `UMRRegionCoordinateSubsystem` · `UMRUniqueIDSubsystem` · `UMRTransactionSubsystem` · `UMRPowerGridSubsystem` · `UMRSpawnDirectorSubsystem` · `MRAntiDupeSubsystem` · `MRTransactionLogger` · `MRServerValidationComponent` · `MRTransferValidator` · `MRMovementValidator` · `MRInventoryAuditSubsystem`

## 7.4 Data schemas

| Struct | Fields | Rules |
|---|---|---|
| `FMRStableId` | Guid : FGuid · DefinitionId : FPrimaryAssetId | Guid valid for persistent instances; DefinitionId for authored definitions |
| `FMRRegionLocalTransform` | RegionId : FGameplayTag · Location : FVector · Rotation : FRotator · Scale : FVector | **Serialized references never depend solely on absolute world coordinates** |
| `FMRItemInstance` | InstanceId : FGuid · ItemDefinitionId : FPrimaryAssetId · Quantity : int32 · Durability : float · Quality : uint8 · SpoilAtUtc : FDateTime? · CustomPayload : FInstancedStruct | InstanceId server-generated; Quantity validated against stack limit |
| `FMRInventoryTransactionRequest` | RequestId : FGuid · SourceInventoryId : FGuid? · DestinationInventoryId : FGuid? · Operations : TArray\<FMRInventoryOperation\> · ExpectedVersions : TMap\<FGuid,int64\> | **Idempotent by RequestId. All operations atomic.** |
| `FMRTransactionReceipt` | RequestId · Result : EMRTransactionResult · NewVersions : TMap\<FGuid,int64\> · ChangedStacks · ErrorTag : FGameplayTag | Server authoritative; **safe to replay** |
| `FMRInteractionRequest` | RequestId · TargetNetId · InteractionTag · ClientViewOrigin : FVector_NetQuantize · ClientViewDirection · ToolInstanceId? · ClientTimestamp | Server retraces and validates. **Client transform is evidence, not authority.** |
| `FMRResourceNodeState` | NodeId · DefinitionId · LocalTransform · Health · Depleted · NextEligibleRespawnUtc · SuppressionState · StateVersion | **No per-node Tick.** Respawn managed by queued subsystem |
| `FMRStructurePieceState` | PieceId · ClusterId · DefinitionId · LocalTransform · Tier : FGameplayTag · Health · OwnerId · ClanId? · SupportState · Attachments · StateVersion | **Upgrade in place preserves PieceId and attachments** |
| `FMRMilestoneReport` | MilestoneId · Commit · ChangedFiles · CommandsRun · Tests · KnownLimitations · BuildArtifact · Screenshots · NextGate | Required at every playtest handoff |

**Primary Data Assets:** `UMRItemDefinition` · `UMRRecipeDefinition` · `UMRResourceDefinition` · `UMRStructureDefinition` · `UMRCreatureDefinition` · `UMRRegionDefinition` · `UMRDistrictDefinition` · `UDHModuleDefinition` · `UDHAssemblyDefinition` · `DA_MRDistrictArchitectureProfile` · `DA_DH_ClearanceProfile` · `DA_DH_ValidationRules` · `DA_DH_MaterialProfile` · `DA_RaceDefinition` · `DA_TamingProfile` · `DA_CompanionRecruitmentProfile` · `DA_TraitTreeDefinition` · `DA_ApexTraitDefinition` · `DA_LootTable` · `DA_BiomeDefinition` · `DA_BossDefinition` · `DA_LevelRules_Creatures`.

## 7.5 RPC contracts

| RPC | Owner | Server checks |
|---|---|---|
| `Server_RequestInteraction` | `AMRPlayerController` / `UMRInteractionComponent` | possession · target relevance · distance · line trace · target state · tool · permissions · request replay |
| `Server_RequestInventoryTransaction` | `UMRInventoryComponent` | inventory ownership/access · expected version · slot/weight/stack limits · item identity · atomic reservation |
| `Server_RequestBuildPlacement` | `UMRBuildingComponent` | definition · inventory · permission · collision · terrain · slope · water · support · restricted zones · enemy rules · regional budget |
| `Server_RequestStructureAction` | `UMRBuildingComponent` | target stable ID · ownership/permission · action state · cost · pickup grace · support consequences |
| `Server_RequestCreatureCommand` | `AMRPlayerController` | ownership/permission · creature state · command validity · range where required · anti-spam |

**Principles:** clients submit intent · server recreates validation · server performs atomic mutation · result includes stable request ID · **duplicate requests return prior receipt** · presentation may be predicted but corrected. All reliable, all rate-limited per action policy.

## 7.6 Persistence

**Nine save layers:** Account · Character · Creature · Structure · Resource · Wildlife · Environment · Entrance · Regional.

**Principles:** stable GUIDs · schema version per record · region-local transforms · idempotent critical transactions · **snapshot plus durable mutation log** for critical state · crash recovery test required.

**Migration:** every schema change provides migration · old save fixture included in automated test · unknown definition IDs fail safely and are logged · **region anchor relocation preserves identity and local transforms.**

**Regional records:** `ST_MRDwarvenHighlandsRegionalState` · `...ResourceState` · `...WildlifeState` · `...EnvironmentState` · `...StructureState` · `...EntranceState`.

**Restore order:** restore containers before actors that reference them. Detect duplicate persistent IDs during load and **quarantine conflicting records rather than deleting.**

**Entrance states:** Sealed · Damaged · PresentationActive · Reserved · FutureUnlocked.

## 7.7 Region anchor and migration contract

| Requirement | Implementation |
|---|---|
| Region anchor | `AMRRegionAnchor` + a Dwarven Highlands instance. District transforms and transition sockets are relative to it |
| Local coordinates | `FMRRegionLocalTransform` for all persistent region-authored references |
| No absolute assumptions | Gameplay code must not identify districts, water, routes, entrances, or no-build areas from raw world-coordinate comparisons alone |
| Stable IDs | Resource nodes, entrances, landmark boulders, structures, and authored world objects use stable GUIDs or definition IDs |
| Migration utility | `EUW_DH_RegionMigration` validates or applies a region-anchor offset before official-world integration |
| Transition sockets | Frostveil, Golden Plains, Elderwood, future underground, and broader world routes expose stable transition IDs |
| Save compatibility | Region relocation cannot change object identity, district identity, entrance state, or persisted resource state |

**Development map:** `LV_PrimalEarth_DwarvenHighlands_Dev` · **Official region ID:** `Region.PrimalEarth.DwarvenHighlands` · **Global future anchor:** Five Rivers Confluence · **Development local anchor:** `DHRegionAnchor`.

## 7.8 Networking

Standard replication plus a **Replication Graph** designed for player, clan, structure, creature, resource, and environment relevancy. Inventory contents are owner- or permission-relevant, **not globally replicated.** Dormant structures and inactive resource nodes do not continuously replicate. Regional weather uses **compact replicated state and Material Parameter Collection reconstruction**, not per-object replication. AI target decisions, damage, movement authority, ownership, and commands remain server-owned. Persistent transactions use unique IDs, idempotent processing, and audit records.

**~30 Hz ordinary server simulation is a profiling target, not a promise.**

## 7.9 World Partition data layers

`DL_DH_Terrain` · `DL_DH_Water` · `DL_DH_Routes` · `DL_DH_Architecture` · `DL_DH_Resources` · `DL_DH_Wildlife` · `DL_DH_GameplayProtection` · `DL_DH_DeferredEntrances` · `DL_DH_Validation`

**Do not bind persistent identity to a transient streamed actor instance without a stable saved ID.** HLODs preserve landmark silhouettes, snowline, dominant material identity, and major damage while baking small detail.

## 7.10 Gameplay tags

**Regions:** `Region.PrimalEarth.DwarvenHighlands`
**Districts:** `District.DH.StonewaterValley` · `.StonewaterRuins` · `.Highrock` · `.Crownwall` · `.Hammerfall` · `.BrokenCrown` · `.CrownSummit` · `Environment.DH.UpperEmber`
**Resources:** `Resource.Stone` · `.Flint` · `.MetalOre` · `.Coal` · `.Clay` · `.Salt` · `.Wood` · `.Fiber` · `.Berries` · `.MedicinalHerbs` · `.BindrootSap` · `.Seeds` · `.RawMeat` · `.Hide` · `.Bone` · `.Fur` · `.Water` · `.RefinedMetal` · `.BindingPaste` · `.Granite`
**Rock classes:** `Rock.DH.Harvestable` · `.Landmark` · `.TerrainConnector` · `.Decorative`
**Tools:** `Tool.Hands` · `.Pick` · `.Axe` · `.Sickle` · `.Knife`
**Structures:** `Building.Tier.Temporary` · `.Timber` · `.Masonry` · `.GraniteMasonry` · `.ForgedMetal` · `.Worldforged`
**Support:** `Support.Stable` · `.Braced` · `.Stressed` · `.Unsupported`
**Interactions:** `Interaction.Harvest` · `.Drink` · `.FillContainer` · `.OpenInventory` · `.Build` · `.Repair` · `.Upgrade` · `.Demolish` · `.CommandCreature`
**Protection:** `Protection.Spawn` · `.Water` · `.Route` · `.Entrance` · `.Transition` · `.Landmark` · `.FutureInterior`
**Errors:** `Error.InvalidTarget` · `.OutOfRange` · `.LineOfSight` · `.InvalidTool` · `.InventoryFull` · `.OverWeight` · `.PermissionDenied` · `.VersionConflict` · `.RestrictedZone` · `.Unsupported` · `.RateLimited`
**Entrances:** `Entrance.DH.Ironvein` · `.CrownVault` · `.FallenKingHall` · `.DrakefireHollow` · `.DeepforgeChasm` · `.Deepgate`
**Creatures/commands/stances/traits:** see Master Blueprint Appendix D and the individual companion bibles.

## 7.11 Naming standards

| Type | Pattern | Example |
|---|---|---|
| C++ class | `AMR` / `UMR` / `FMR` prefix | `AMRDwarvenHighlandsRegionalController` |
| Static mesh | `SM_DH_<Family>_<ID>_<Variant>` | `SM_DH_Wall_B01_Damaged` |
| Blueprint | `BP_DH_<Purpose>` | `BP_DH_QuarryOverlook` |
| Data Asset | `DA_DH_<Definition>` | `DA_DH_ArchitectureProfile_Highrock` |
| Material | `M_DH_` / `MI_DH_` / `MF_DH_` | `MI_DH_Granite_CrownSummit` |
| Decal | `D_DH_<Purpose>_<Variant>` | `D_DH_RustRunoff_02` |
| PCG graph | `PCG_DH_<Purpose>` | `PCG_DH_QuarryDebris` |
| Validation level | `LV_DH_<Purpose>` | `LV_DH_TraversalClearance` |
| Editor Utility | `EUW_DH_<Purpose>` | `EUW_DH_AssetValidator` |

Standard asset prefixes: `BP_` `BPC_` `WBP_` `ABP_` `AIC_` `BT_` `BB_` `BTT_` `BTS_` `BPI_` `DT_` `ST_` `E_` `DA_` `NS_` `MI_` `MAP_` `SK_` `SM_`.

> **DUPLICATE PREVENTION:** do not create a new Blueprint for a data-only variation. Separate Blueprints are justified **only** by unique movement, collision, animation, replicated state, or behavior.

## 7.12 Anti-cheat and anti-dupe

**Required primitives:** unique item IDs for non-stackable/valuable instances and transaction-aware stack identity · unique creature IDs from first server creation through storage, transfer, breeding, and death · atomic inventory and crafting transactions · server validation for movement, damage, build, command, tame, recruitment, XP, levels, traits, transfers · transaction IDs and audit records · duplicate ID detection during load, transfer, and deployment · **freeze/quarantine rather than deleting uncertain records** · admin visibility without exposing private account identifiers.

**Suspicion signals:** impossible inventory deltas · repeated conflicting item IDs · movement outside validated limits · attack timing or range violations · building requests outside legal transform · transfer retries with mismatched manifests · creature deployment while already active · client attempts to spend unavailable points.

> **EARLY REQUIREMENT:** the complete admin dashboard may wait. **Unique IDs, atomic transactions, server validation, and audit hooks may not wait** until after content expansion.

---

# PART 8 — PLAYER CALIBRATION

This part consolidates the locked movement/vitals values and the derived analysis. Full working in the companion document `PrimalEarth_Player_Calibration_Spec.md`.

## 8.1 Locked provisional values

| Parameter | Value |
|---|---|
| Walk | 400 cm/s |
| Sprint | 650 cm/s |
| Crouch | 250 cm/s |
| Jump Z velocity | 420 cm/s |
| Interaction range | 250 cm |
| Stamina max | 100 |
| Sprint drain | 12 / s |
| Stamina regen | 18 / s |
| Regen delay | 1.25 s |
| Health | 100 |
| Food | 100, drain 0.025 / s |
| Water | 100, drain 0.04 / s |

## 8.2 What those values produce

```
Sprint from full     = 8.33 s  →  54.2 m  =  18.1 building modules
Recovery to full     = 6.81 s
Sprint duty cycle    = 55%

Jump apex            = 90 cm
Air time             = 0.857 s
Gap cleared walking  = 3.43 m  (1.14 modules)
Gap cleared sprinting= 5.57 m  (1.86 modules)

Food to empty        = 66.7 minutes
Water to empty       = 41.7 minutes   (water pressure 1.6× food)
```

**Two decisions this surfaces:**

1. **Sprint is cheap.** 55% duty cycle means stamina brakes combat but not travel. Defensible for 9–12 m freight roads across 12 km, but confirm it is intended. The lever is `regen_delay_s`, not drain.
2. **A sprinting player clears 5.5 m.** Any gap under ~6 m is not a barrier — relevant to "multiple raid approaches." The 90 cm apex does correctly leave a 150 cm half-wall unjumpable; preserve that relationship in any change. For a heavier Dwarf feel, `jump_z_velocity: 340` gives 59 cm apex and a 4.5 m sprint gap.

## 8.3 Weight in practice

| Carried | Weight | % of base 100 |
|---|---|---|
| Full stack Fiber (500) | 10.0 | 10% |
| Full stack Wood (100) | 25.0 | 25% |
| Full stack Stone (100) | 40.0 | 40% |
| Full stack Coal (200) | 50.0 | 50% |
| Full stack Refined Metal (100) | 60.0 | 60% |
| **Full stack Metal Ore (100)** | **80.0** | **80%** |
| Starter kit (pick, axe, knife, clothing, full waterskin, bedroll) | 13.5 | 13.5% |
| Timber Square Foundation materials | 7.7 | 8% |
| Masonry Square Foundation materials | 29.0 | 29% |
| **Basic Forge materials** | **75.0** | **75%** |

One full stack of Metal Ore alone puts a base-capacity player into the Encumbered band. The Basic Forge haul is a genuine expedition. Both read as deliberate; confirm.

## 8.4 Proposed — movement degradation by weight band

The bibles define the five bands qualitatively but assign **no percentages.** Proposal:

| Band | Walk | Sprint | Jump | Stamina drain | Eff. walk | Eff. sprint | Sprint distance |
|---|---|---|---|---|---|---|---|
| 0–50% | 1.00× | 1.00× | full | 1.00× | 400 | 650 | 54.2 m |
| 50–70% | 0.92× | 0.90× | 0.90× | 1.15× | 368 | 585 | 42.4 m |
| 70–85% | 0.80× | 0.75× | 0.75× | 1.35× | 320 | 488 | 30.1 m |
| 85–100% | 0.60× | none | none | 1.60× | 240 | — | — |
| 100–125% | 0 | none | none | — | immobile | — | — |

At 100–125% implement as **movement-lock, not input-lock** — inventory, crafting, transfer, and dropping remain available per the Resources bible.

## 8.5 Proposed — undefined systems

| System | Proposal |
|---|---|
| **Health regen** | 0.5 HP/s while Food > 50, suppressed 5 s after damage and when Food ≤ 25 or Water ≤ 25. Full heal from 1 HP ≈ 200 s |
| **Fall damage** | `damage = max(0, (fall_cm − 300) / 10)`. Free below 3 m (one wall height); ~30 dmg at 6 m; lethal above ~13 m |
| **Melee reach** | Unarmed/Knife 120 cm · Sword/Axe/Club/Mace 180 cm · Two-handed/Halberd 220 cm · Spear/Trident 270 cm (0.9 module — threatens almost a full foundation but cannot cross one) |
| **Attack arcs** | Light 70° h / 60° v · Heavy overhead 45° / 100° · Sweep 140° · Thrust 25° |
| **Companion reach** | Minotaur 340 · Yeti 385 · Cyclops 480 · Troll 540 · **Ent capped at 600 cm** (unscaled 800 cm would exceed the 2-module span and let it hit structures no defender can contest) |
| **Swim** | Surface 220 cm/s · sprint-swim 320 cm/s · drain 16/s · swim state above 150 cm depth · ford below 120 cm. A 30 m river crossing ≈ 13.6 s |

All values must ship as `UDeveloperSettings` or Data Assets, exposed in the P1-002 debug widget so the product owner can answer the ticket's own playtest question by feel rather than rebuild cycles.

---

# PART 9 — PRODUCTION MODEL

## 9.1 Roles

| Role | Does | Does NOT |
|---|---|---|
| **Product owner** | Plays builds · describes feel and priorities · approves/rejects variants · sets product priorities · authorizes paid licenses and credentials | Write code · create Blueprints · model assets · make textures · build levels · configure collision · author navigation · package builds · run routine tests |
| **Claude Code** | Audits and modifies the repository · operates Unreal Editor, commandlets, Python, AutomationTool · creates C++, Blueprints, Data Assets, maps, PCG, materials, UI, audio/VFX, tests, packaged builds · records asset provenance · implements feedback | Delegate production to the owner · treat editor work as a handoff · stop because a specialist would be preferable · spend money or accept a license without approval |

> **Claude must not respond to ordinary production work by instructing the product owner to model an asset, author a Blueprint, sculpt terrain, configure navigation, create a material, package the build, or manually solve a technical problem that Claude can perform with the available workstation and tools.**

**Genuine blockers only:** account authentication · paid-license approval · unavailable credentials · legal acceptance · hardware limits · inaccessible third-party services · subjective approval. **Continue all unblocked work while reporting the blocker.**

**A blocker report must name:** the missing tool or credential · the exact task affected · the attempted commands · the error · the fallback path · the work continuing meanwhile.

## 9.2 Placeholder policy

A placeholder is allowed **only** when it unblocks a current test and has a **named replacement ticket.** It may not survive the production-quality gate for the milestone it represents. Debug primitives live in Developer or clearly tagged prototype content.

> **Claude must never hide an unfinished system behind a visually polished mockup without working gameplay.**

## 9.3 Asset pipeline — preference order

1. Reuse an already licensed project asset that fits the approved art direction
2. Create with Unreal native modeling, geometry scripting, PCG, materials, Niagara, Control Rig, or editor scripting
3. Create with an installed DCC through automation, importing source plus editable files
4. Use legally permitted generated assets, retaining prompts and source records
5. Acquire a paid or free third-party asset **only after license review** and paid approval where required
6. Milestone placeholder only when none of the above is available — with a replacement ticket and deadline

**Provenance registry (required for every imported, generated, or externally sourced production asset):** AssetId · SourceType · SourceUriOrTool · License · Cost · PromptOrProcedure · EditableSourcePath · ImportedPath · Modifications · Reviewer · Status.

**Generated or procedural assets must be checked for** visual quality, collision, scale, UVs/materials, LOD/HLOD/Nanite suitability, naming, and performance. **The final world must not look like an uncurated marketplace collage.**

## 9.4 Phase plan and gates

| Phase | Scope | Acceptance gate |
|---|---|---|
| **P0** Repository Audit and Bootstrap | P0-001 read-only audit · P0-002 build target verification · P0-003 editor automation verification · P0-004 authority and status files · P0-005 core identifiers and settings · P0-006 validation and test maps | Editor, client, and dedicated-server targets build · automation tests execute · Claude can launch Unreal Editor and commandlets · region definition loads · **no duplicated architecture created after audit** |
| **P1** Shared Gameplay Spine | P1-001 game framework · P1-002 vitals and weight · P1-003 item and inventory · P1-004 interaction · P1-005 resource system · P1-006 protected landmark geology · P1-007 early crafting · P1-008 death and respawn | Player can join, move, survive, interact, harvest, craft, store, die, respawn, reconnect · inventory/resource transactions atomic and replay-safe · exact global weight, stack, recipe, and respawn defaults are data-driven |
| **P2** Shared Building Spine | P2-001 definitions and previews · P2-002 server placement validation · P2-003 support graph and clusters · P2-004 permissions and persistence · P2-005 tier upgrades · P2-006 editor validators | Timber room builds through validated snaps · support graph and local collapse work after restart · permissions, repair, demolition, upgrade, pickup grace, anti-duplication pass |
| **P3** DH-VS1 Lower Stonewater Valley | P3-001 World Partition map and region anchor · P3-002 terrain blockout · P3-003 Stonewater River and water gameplay · P3-004 spawn sectors and routes · P3-005 build test shelves · P3-006 resource distribution · P3-007 wildlife and utility role · P3-008 clan and PvP proving loop · P3-009 visual production pass · P3-010 packaged playtest build | Terrain and river exist · four spawn sectors and four build tests work · ordinary vs landmark boulders readable · prey/predator/utility loop works · two hostile groups can build and raid · restart/streaming does not duplicate state · **playable build delivered** |
| **P4** Highrock | Quarry terrain · Granite loop · hauling routes · **mandatory western water corridor** · build/PvP/ecology · Ironvein sealed threshold | Quarry loop and water corridor work |
| **P5** Mid-Highlands | Stonewater Ruins · Crownwall · Hammerfall · static Great Drop Bridge · industrial remnants | Districts and bridge work |
| **P6** Upper Highlands | Broken Crown · Crown Summit · Upper Ember · Deepgate and sealed façades | Districts and façades work |
| **P7** Full Surface Beta | All districts · representative 80-player tests · save migration · official-map anchor migration · optimization · exploit and balance acceptance | Full gate set passes |

> **Never implement later-phase content before the preceding acceptance gate passes** unless the work is isolated, reversible, and does not delay the active gate.

**DH milestone map:** DH-M1 Vertical Slice Terrain · DH-M2 Vertical Slice Systems · DH-M3 Vertical Slice Multiplayer · DH-M4 Highrock · DH-M5 Mid-Highlands · DH-M6 Upper Highlands · DH-M7 Full Surface Alpha · DH-M8 Full Surface Beta.

**Expansion triggers:** DH-M3 must pass before substantial implementation starts in a second region. DH-M8 must pass before committing to parallel full-production of several new regions. The region-anchor migration test must prove DH can be positioned in the official map without save-ID or gameplay-logic breakage. **At least one non-Dwarven test biome must instantiate shared systems without Dwarven hard-coded behavior.**

## 9.5 Milestone workflow

1. Audit current state, citing exact repository paths and symbols
2. Write a minimal plan tied to ticket IDs and authority sections
3. Implement the smallest buildable vertical change
4. Run unit, functional, editor, network, persistence, and content validations
5. Operate Unreal Editor to assemble or verify required content
6. Cook or package a reviewable build when the milestone is playable
7. Produce a milestone report and focused playtest questions
8. Apply product-owner feedback and repeat until the gate passes

**Playtest handoff requires:** runnable packaged build or exact editor/server/client launch commands · build ID and source commit · save compatibility note · controls and test scenario · known limitations · screenshots or short capture · focused questions the owner can answer by playing.

**Milestone report fields:** milestone_id · build_id · git_commit · date_utc · authority_sections · changed_files · editor_actions · commands_run · tests_passed · tests_failed · performance {server_fps, game_thread_ms, server_thread_ms, replication_ms, memory_mb} · build_artifact · screenshots · asset_provenance_changes · known_limitations · user_playtest_questions · next_gate · blocking_decisions.

## 9.6 Feedback triage

| Class | Response |
|---|---|
| Defect | Reproduce, fix root cause, add regression test |
| Tuning | Expose or adjust data-driven value, provide before/after build |
| Usability | Improve feedback, controls, prompts, or flow |
| Art direction | Corrected pass or reviewable variants without breaking gameplay |
| Performance | Profile, isolate cost, optimize, prove with comparable test |
| Authority conflict | **Stop only the affected task** and request a decision with options |
| New feature | **Log separately; do not derail the active acceptance gate** |

**Issue protocol:** restate the observed problem in testable language → reproduce or explain why reproduction is pending → classify → identify affected definitions, code, assets, maps, saves, tests → make the **smallest safe change** → add or update a regression test → rebuild and rerun relevant tests → deliver a new build with before/after notes and focused questions. **Do not use feedback to silently expand scope.**

## 9.7 Testing

**Unit automation:** stable ID serialization · inventory operations · recipe validation · weight stages · support graph · schema migration · region-local transform
**Functional:** harvest · craft · build · upgrade · collapse · water · spawn · death/respawn · creature command
**Network:** latency · packet loss · duplicate RPC · hostile request · reconnect · ownership relevancy · dormancy
**Persistence:** normal save · crash recovery · transaction replay · schema migration · World Partition load/unload · anchor relocation
**Performance:** server frame · game thread · replication · AI · structures · materials · memory · streaming · save spikes
**Content validation:** Highrock water corridor · static Great Drop Bridge · sealed entrances · ruin density · boulder classes · **no quests**

**Required test contexts:** standalone local · listen server · dedicated server · one player · two allied players · two hostile players · clan permissions · high latency and packet loss · disconnect/reconnect · server restart and save restore · **invalid and malicious client requests.**

**Performance stages:** 2 → 8 → 20 → 40 → 80 clients. Real clients where possible; validated simulated load only for what it accurately represents.

> **NO FALSE PERFORMANCE CLAIMS:** do not declare the 80-player target achieved from an empty map, synthetic actor count alone, or a short editor session. Test representative structures, inventories, creatures, combat, resource interactions, streaming, saving, and network traffic.

> **QUALITY GATE:** a feature is not complete because it works for one player in the editor. It must work with two players, dedicated-server authority, reconnect, and server restart before becoming a foundation for more content.

## 9.8 Claude prohibitions

- Do not invent new prefixes or arbitrary folders
- Do not duplicate an existing class or Blueprint because its location was overlooked
- Do not create hundreds of planned child assets before the reusable base works
- Do not place permanent authority in widgets or client-only Blueprints
- Do not trust client damage, inventory, XP, build transform, ownership, recruitment, or transfer data
- Do not silently rename locked assets or change gameplay rules
- Do not implement deferred systems as hidden dependencies
- Do not copy code, assets, terminology, or presentation from another commercial game
- Do not implement underground interiors, quests, active Great Drop Bridge machinery, a Deepgate boss, or unapproved resources
- Do not declare a feature complete because code compiles

---

# PART 10 — WHAT IS NOT YET DEFINED

These gaps are real. Do not invent values for them; expose them as data and request a decision.

| # | Gap | Blocks | Severity |
|---|---|---|---|
| 1 | **Weapon damage values** — absent from every document | Combat balance, PvP tuning | **High** |
| 2 | **Wild creature base stats** — every companion bible explicitly defers "final base health, stamina, melee, movement, resistance, wild-stat distributions" | P3-007 prey/predator loop, P3-008 raid test | **High** |
| 3 | **XP curves** — exact curve level 1–120 and contribution formulas deferred everywhere | Creature progression | High |
| 4 | **Day/night cycle length** — never specified | Food/water pacing calibration | Medium |
| 5 | **Temperature and exposure thresholds** — formula exists, numbers do not | Frostveil transition, Crown Summit, Upper Ember | Medium |
| 6 | **Granite weight and stack** — unpriced in both Resources revisions | P2-005 Granite upgrade, P4 hauling | Medium |
| 7 | **Climb system** — referenced by weight band 3 but no mechanic defined anywhere | Weight band 3 partially unimplementable | Medium |
| 8 | **Attack stamina costs** — PvP rules require them; no values exist | Combat counterplay | Medium |
| 9 | **Food items, hunger rates, upkeep, rest and recovery values for companions** | Companion sustainability | Medium |
| 10 | **Companion population limits per player and clan** | PvP balance | Medium |
| 11 | **Boss group scaling** — each boss needs intended group size and scaling design | Boss framework | Low (deferred) |
| 12 | **Server rates and decay durations** — all timers require settings and playtesting | Server configuration | Low |
| 13 | **Worldforged recipe** — intentionally deferred pending cross-region economy | Endgame building | Low (intentional) |
| 14 | **Monetization and release platforms** | Not defined in any document | Low |

**Documents referenced but never supplied:**
- **Siege Weapons, Automated Defenses, Power, and Advanced Utility Design Bible** — named by the Global Building bible as the next structure-system dependency
- **Surface Production Specification Parts 1–4** — cited third in the DH bible's own authority hierarchy
- **Crown Summit Build-Zone and PvP Exposure Detail Sheet** — the DH bible flags this as its one missing approved visual (DH-CR-012); written CM rules remain authoritative until recreated
- Race bibles for Human, Elf, Orc, Goblin, Atlantean
- Full farming, cooking, armor, saddle, power, and endgame technology registries

**The largest structural unknown:** P0-001 is a read-only audit of an *existing* repository, and `modules.yaml` instructs mapping onto "the existing repository rather than creating duplicate modules." **Nothing in the document set establishes whether that repository exists or what it contains.** Everything execution-related depends on that answer.

---

# PART 11 — CONFLICT REGISTER

Report these; do not silently resolve them.

## Resolved by product owner

| ID | Conflict | Resolution |
|---|---|---|
| **C-01** | Two revisions of the Global Resources bible with 9 item and 7 recipe differences | **Rev July 29 (Copy B) is authoritative.** Metal cost-reduction pass confirmed deliberate. Cooked Meat, Preserved Meat, and Metal Hammer restored as omissions. Regenerated `resource_defaults.yaml` supersedes the pack version. |
| **C-02** | 30° rotation step present in Building bible, absent from DH §15 | **30° is legitimate.** DH §15 is an incomplete enumeration, not a narrowing. 30° serves triangle, radial, and hexagonal layouts (six 3 m triangles = hexagon, 60° steps). Add the clause to DH §15. |
| **C-14** | Two world map variants — Atlantean Isle vs Worldscar Isle | **Atlantean Isle is official. Worldscar is dead.** Replace the 710×400 JPEG in Master Vision §3 with the 1672×941 copy. |

## Open — blocking

| ID | Conflict | Needed |
|---|---|---|
| **C-03** | Master Vision §0.1 cites "Dwarven Highlands v1.2"; §13 and the entire implementation pack cite v1.1. Only v1.1 exists in the set. | **Search for a v1.2 before P1.** Until confirmed, treat the DH bible version as *unconfirmed — possible v1.2 outstanding*, and record that flag in `Docs/DesignAuthority/DwarvenHighlandsAuthority.md` at P0-004 so it is rechecked rather than assumed. |
| **C-04** | P3-007 requires "one prey, one predator, and one utility creature or companion." The DH roster assigns prey and predators but **no utility species.** | **Name the VS1 utility species.** Recommendation: **Giant Mountain Goat** — already in the approved DH roster, its ore-transport role exercises exactly what P3-007 tests, it de-risks P4's Highrock hauling loop, and a herbivore fits Passive/Trust taming with no knockout values needed. Cyclops drags the full 13-state job layer into P3; Minotaur is explicitly "not the first code task." |
| **C-19** | Granite has no weight or stack in either Resources revision | Approve a value. Proposed 0.50 / stack 100. |

## Open — structural

| ID | Conflict | Needed |
|---|---|---|
| **C-05** | Race count — Master Blueprint and Dwarf bible specify **six** (`Human, Elf, Dwarf, Orc, Goblin, Atlantean`); world map legend shows **five kingdoms** with no Atlantean; Master Vision approves only Dwarf | Are Elves/Humans/Orcs/Goblins playable races, NPC factions, or lore-only? Is Atlantean a race or a region? |
| **C-06** | The fifth river is unnamed. Map text promises five "binding the realms of stone, wood, fire, ice, and shattered magic"; only four are named | Name the "shattered magic" river and its source region before world blockout |
| **C-07** | Master Game Blueprint is routed as authority but broadly superseded — treats Primal Earth as one future region, DH as a biome, four regions as cinematic teasers, and scopes the slice as DH + Elderwood. Its Appendix A lists ~40 obsolete building assets under a replaced tier scheme | Formally strike the superseded sections so nobody builds from that list |
| **C-08** | Goblin Underways is an approved map region but underground by definition, and underground content is deferred | Acknowledge the region is gated, or approve a surface-only interpretation |
| **C-09** | Companion clearance vs. the 3 m grid. Troll is 14+ ft, Ent 18–24 ft. `DA_DH_ClearanceProfile` covers "player, mount, cart, heavy creature, Cyclops" — the Ent is absent and no gate is specified as Ent-passable | Clearance-class pass covering all five companions |
| **C-10** | Master Blueprint §22 describes Tree Ent as a "living settlement keeper" with cultivation and regrowth; the Ent bible states it **never repairs ordinary buildings** | Strike the Blueprint entry |

## Open — housekeeping

| ID | Item |
|---|---|
| **C-11** | Cyclops, Troll, Yeti, and Ent bibles all carry the stale line "Primal Earth remains reserved as a future map region" |
| **C-12** | Cyclops bible calls the binder "Bindroot Paste"; the locked name is **Binding Paste** |
| **C-13** | Map label artifacts: "Drenatter Falls" is not a word · "Storebreeze" is likely "Stonebreeze" · "Grave of Giants" appears twice · Frostveil temple label doubled ("Aurora Temple" / "Aurora's Light") |
| **C-15** | "Water" is capitalized mid-sentence throughout and means the thirst stat in some places, the water-body/UE plugin system in others |
| **C-16** | Minotaur defaults to Guardian stance, Cyclops to Self Defense — confirm this is a decision, not drift |
| **C-17** | Five Rivers Confluence — region, sub-location, or geographic feature? Listed alongside seven regions but appears as the Golden Plains subtitle |
| **C-18** | Fire Drake / Ember Drake naming conflict, flagged unresolved in Master Blueprint Appendix E |

---

# PART 12 — VISUAL ATLAS

**105 approved visual references** are shipped alongside this handoff in `visual_atlas/`, extracted from the source bibles and titled from their in-document captions. Full index in `VISUAL_ATLAS_INDEX.md`.

> **VISUAL AUTHORITY RULE:** images establish geography, mood, density, composition, and art direction. **They are not exact heightmaps, GIS data, final measurements, or code specifications.** Written rules and the correction register override image typos, generated labels, and older percentages.

| Prefix | Source | Count | Content |
|---|---|---|---|
| `VISION_` | Master Vision Bible | 2 | Official world map (incl. 1672×941 hi-res master) |
| `RES_` | Global Resources Bible | 10 | Mineable materials · wood and plant · animal resources · secondary gathered · processed materials · water sources · primitive tools · starter equipment · crafting stations · basic metal |
| `BUILD_` | Global Building Bible | 13 | Sheets 1–12 (tier progression, foundations, walls, roofs, supports, traversal, doors/gates, fences, mountain kit, bridges/shore, temporary, utilities) + DH-1 Granite Kit |
| `DH_` | DH Surface Bible | 62 | Regional maps and atlases · per-district master/gameplay/resource/ecology/build-PvP/terrain maps for all seven districts · architectural concept sheets · sealed entrance collection |
| `DWARF_` | Dwarf Race Bible | 4 | Approved male and female starting-body concepts |
| `MINO_` | Minotaur Bible | 5 | Oathforged · Bloodhorn · Labyrinth · Wildhorn |
| `CYCL_` | Cyclops Bible | 4 | Ancient monumental mason · soot-covered forge giant · wandering battlefield engineer |
| `TROLL_` | Troll Bible | 2 | Stonehide · Gloomroot |
| `YETI_` | Yeti Bible | 1 | Frostward Yeti front/back/protective stance |
| `ENT_` | Tree Ent Bible | 2 | Elderbloom · Ironroot |

**Note on DH_11:** the Dwarven Highlands Underground Map is **reference only.** Underground interiors are deferred and must not be treated as initial-release production authority.

---

# PART 13 — FIRST ACTIONS

1. **Read** this handoff, then DH Surface Bible v1.1, then the Implementation Pack.
2. **Execute P0-001 — read-only repository audit.** Do not modify any file. Report: UE version and project type · existing modules, plugins, targets, maps, C++ classes, Blueprints, Data Assets, tests, build scripts, source-control status, editor automation · which systems can be reused, which conflict, which are missing · a mapping from this handoff's target classes/modules to the existing repository · exact proposed commands for editor, client, dedicated server, commandlets, Python, tests, cook, package · risks, blockers, credentials or licenses required, with no-cost/local fallbacks · the smallest P0 implementation plan with tests and exit conditions.
3. **Record the open conflicts** from Part 11 in `Docs/DesignAuthority/DwarvenHighlandsAuthority.md` at P0-004 so they are rechecked rather than silently assumed — especially **C-03** (possible DH v1.2) and **C-04** (VS1 utility species).
4. **Use the regenerated `resource_defaults.yaml`** shipped with this handoff, not the version inside the implementation pack.
5. **Stop and wait for approval** after the P0 audit and first milestone plan.

---

*Compiled from: Master Game Vision & Production Authority Bible v1.2 · Master Game Blueprint v1.0 · Global Resources Harvesting & Early Crafting Bible (both revisions) · Global Building & Structure Design Bible v1.0 · DH Surface Gameplay & Implementation Bible v1.1 · DH Claude Code Implementation Pack v0.1 (docx + 27-file archive) · Dwarf Race Design Bible v1.0 · Minotaur, Cyclops, Troll, Frostward Yeti, and Elderroot Steward Companion Design Bibles v1.0 · Primal Earth World Map (Atlantean Isle variant) · 105 approved visual references.*

*Conflicts are reported, not resolved, per Master Vision Bible §0.2.*
