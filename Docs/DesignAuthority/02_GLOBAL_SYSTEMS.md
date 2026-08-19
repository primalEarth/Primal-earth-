# GLOBAL SYSTEMS

Numbers here are the shape of each system. Exact tuning values live in
`06_CALIBRATION_AND_TUNING.md` and `tuning/resource_defaults.yaml`.

---

## 1. Survival attributes

Health · Stamina · Food · Water · Oxygen · Temperature state · Insulation · Weight and
slot capacity · Environmental pressure · Status effects · Player level and XP.

**Temperature formula** (order of operations matters):

```
Raw = BiomeTemp + Weather + TimeOfDay + Wetness + WaterDepth + ThermalSource

if      (Raw < 10)  Effective = min(Raw + ColdInsulation + Shelter + Food, 10)
else if (Raw > 25)  Effective = max(Raw - HeatInsulation - Shelter - Food, 25)
else                Effective = Raw
```

**Insulation may never overshoot into the opposite condition.** Negative heat insulation
(metal armor) correctly raises effective temperature on the heat side.

**Ocean depth:** track current depth and pressure band; apply resistance from equipment,
race, creature, structure, or effect; scale oxygen drain, cold, visibility, audio, and
damage by validated depth. **Never trust a client-supplied depth value.**

---

## 2. Weight and encumbrance — LOCKED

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

**Rules.** Weight is abstract, not kilograms. Male and female share capacity. All races
start at 100. Equipped items count. A rider's carried inventory counts against the
mount's capacity. **Encumbrance never blocks inventory access or dropping items** —
implement 100–125% as **movement-lock, not input-lock**. A heavily Weight-invested player
reaches roughly 200–350. Carrier weight reductions run 25–75% and apply **only while
items remain in that carrier's inventory.**

**Equipment slots:** Head, Chest, Hands, Legs, Feet, Backpack, Main Hand, Off Hand.
Accessories deferred.

---

## 3. Resource registry

**Raw core (17):** Stone · Flint · Metal Ore · Coal · Clay · Salt · Wood · Fiber ·
Berries · Medicinal Herbs · Bindroot Sap · Seeds · Raw Meat · Hide · Bone · Fur · Water

**Secondary:** Hardwood · Common Mushrooms · River Reeds · Fallen Branches

**Processed:** Refined Metal (2 Metal Ore → 1 @ Basic Forge) · Binding Paste
(2 Bindroot Sap + 3 Clay → 1 @ Mortar and Pestle) · Fertilizer · **Blasting Powder**
(3 Coal + 2 Salt + 1 Bindroot Sap → 1 @ Mortar and Pestle) · Cooked Meat · Preserved Meat

**Regional:** Granite (Dwarven Highlands reinforcement) — **weight and stack unpriced in
both Resources revisions, see C-19**

### Simplification rules — do not add

No separate Thatch, Charcoal, Leather, Mortar, Cement, copper/tin/bronze chains, or many
ordinary meat types. Fiber, Coal, Hide, Binding Paste, Metal Ore, Refined Metal, and Raw
Meat cover those roles. **Binding Paste is the only construction binder** — no alternate
cement, mortar, resin, or regional substitute.

> **Approved exception:** Blasting Powder was explicitly approved as the fourth processed
> material. It is not a violation of this rule. See C-21 for the propagation work.

### Global does not mean everywhere

A global resource keeps identical item identity, icon family, crafting role, weight,
stack rules, and network ID across Primal Earth. **Biomes control natural abundance
only.**

**Ashen Reach exception:** no naturally renewable trees, shrubs, grass, vines, roots,
berries, herbs, fiber plants, or Bindroot. Wood, Fiber, Bindroot Sap or finished Binding
Paste, food, herbs, seeds, and farming supplies must be imported.

---

## 4. Node families and harvesting

**Mineable node families:** Common Rock (Stone; Flint chance) · Flint-Rich Rock ·
Metal-Bearing Rock · Coal Deposit · Clay Deposit · Salt Deposit.

**Node size tiers:** Small 0.55× health / 0.50× yield · Standard 1.00× ·
Large 1.80× / 2.00× · Rich 2.50× / 3.00×.
Also defined but absent from downstream docs: rare/secondary chance 0.75 / 1.00 / 1.20 /
1.50 and respawn 0.75 / 1.00 / 1.35 / 1.75. **These come from Copy A — see C-20.**

~80–90% of ordinary mineable nodes in each environment use global geometry and gameplay
families; biomes change material instances and dressing only.

**Tree families:** Stonepine · Crown Fir · Highland Birch · Mountain Cedar.
**Size classes:** Young 0.5× / 0.4× · Standard 1.0× · Mature 1.8× / 2.0× ·
Ancient 3.0× / 3.5×.
~95% of ordinary gameplay trees are harvestable; the remaining ~5% may be
non-harvestable scenery, landmark, cliff-integrated, or traversal-preservation.

### Tool bias — LOCKED (source: Copy A §7.2, see C-20)

| Resource group | Primary | Secondary |
|---|---|---|
| Stone / Flint | Pick 1.00× | Axe 0.45× |
| Metal Ore / Coal / Salt | Pick 1.00× | Axe 0.25× |
| Wood / Hardwood | Axe 1.00× | Pick 0.35× |
| Fiber / Reeds / Herbs / Berries | Sickle 1.00× | Hands 0.55× |
| Bindroot Sap | Sickle or Axe 1.00× | Hands 0.40× |
| Meat / Hide / Bone / Fur | Knife 1.00× | Axe 0.50× |

The wrong tool still produces a small amount so players are never hard-blocked, but never
matches the intended tool or a specialized gathering creature.

> **SEPARATION RULE:** combat damage, harvest damage, structure damage, and resource
> efficiency are **separate values.** A strong weapon is not automatically the best
> harvesting tool.

---

## 5. Respawn and suppression

```
Harvest → hide/remove instance → persist node state → wait for server timer
       → validate suppression and occupancy → restore original instance
```

Nodes remain **dormant, never deleted** from the persistent registry. Player structures
suppress nearby return; when the blocking structure is removed the node waits for its
next valid recheck rather than reappearing instantly. Nodes never respawn beneath
players, inside creatures, inside valid structures, or in obstructed space. Server
restarts preserve destroyed, suppressed, and scheduled states.

**No per-node Tick.** A subsystem schedules state changes with queued/batched validation.

**Architecture:** trees and common nodes use **instanced foliage or instanced meshes**.
A harvest proxy is created or activated **only when interaction requires** health, hit
validation, damage stages, or destruction presentation. See C-27 — `AMRResourceNode` is
that proxy, not one persistent actor per node.

**Suppression radius:** small plant/pickup 6–8 m · berry/herb/mushroom/reed cluster
8–10 m · young tree or small rock 8–10 m · standard tree or node 10–14 m · mature tree or
large node 14–18 m · ancient tree or rich node 18–24 m.

---

## 6. Crafting

**Four stages:** Hand Crafting → Camp Crafting → Primitive Workbench → Basic Metal
Crafting.

Recipes unlock through ordinary character progression and learned crafting knowledge.
**No global resource or starter recipe requires an NPC quest, campaign objective, or
dialogue chain.** Standard starter equipment is always craftable without rare blueprints.

```
Select recipe and quantity
→ Server validates unlock, station, power/fuel, inventory, permissions, queue capacity,
  recipe version
→ Reserve or consume ingredients atomically
→ Start server-timed craft job
→ Complete output into valid inventory or overflow container
→ Record transaction and XP
```

**Crafting from storage:** hand crafting uses only player inventory. Early stations use
their own inventory. Advanced stations may later access nearby authorized storage,
respecting clan permissions and reserving ingredients server-side. **Destroying connected
storage cannot duplicate reserved ingredients.**

**Forge fuel** is consumed over time, not per-craft. One Coal burns roughly **eight**
Refined Metal batches; approximately **four Wood** substitutes for one Coal-equivalent
batch. *(Source: Copy A §12.2 — see C-20.)*

**Durability:** at zero durability an item remains in inventory but is unusable until
repaired. Repair costs ~20–50% of the original recipe. Primitive gear repairs from
inventory; metal and advanced gear generally require its station.

**Binding Paste limit:** Basic Metal tools and the Smithing Bench do **not** require
Binding Paste. Binding Paste enters at metal construction, reinforced gates, advanced
stations, pipes, traps, mechanical components, advanced saddles, and siege equipment.

---

## 7. Building — the universal system

**One universal player-building system for every race.** There are no Elven, Human,
Orcish, Goblin, Atlantean, or Dwarven cosmetic structure libraries. World ruins, cultural
landmarks, mines, temples, and bridges may use unique environment art — **those are not
player-buildable race skins.**

**Progression:** Temporary Survival Objects → Timber → Masonry → Forged Metal →
Worldforged reinforcement.
**Granite Masonry** sits between Masonry and Forged Metal — the only approved regional
upgrade, available to any player who obtains Granite. **Not a Dwarf-character privilege.**
**Worldforged** is visually approved but intentionally **not craftable**; its recipe
depends on a future cross-region rare-material economy. **Do not invent a placeholder
ingredient.**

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

> **Concept-art dimensions are illustrative.** Building bible Sheets 1 and 2 print 4 m
> labels and Sheet 6 mentions a 1 m grid. Those are **not** production specifications.
> The 3 m grid above is authoritative.

**Placement modes:** Smart Snap · Cycle Snap · Precision Placement · Terrain Fit · Free
Placement (utilities, furniture, decoration only — primary structure pieces remain
support-validated).

**Socket families:** Edge · Corner · Center · Top/Bottom · Inside/Outside face · Beam end
· Terrain support · Cliff anchor.

### Support graph

Connected pieces form a managed **structure cluster**. The server recalculates support
**only on support-affecting events** — placement, removal, destruction, upgrade,
validated terrain change, cluster merge/split. **No per-piece Tick.**

| State | Feedback | Meaning |
|---|---|---|
| Stable | Green | Fully supported inside normal span |
| Braced | Blue | Valid through beams, arches, anchors, braces |
| Stressed | Amber + warning sound | Valid but near maximum span or load |
| Unsupported | Red | No valid path to terrain, foundation, pillar, retaining wall, or anchor |

**Valid support sources:** grounded foundation · valid adaptive/stilt legs ·
terrain-touching pillar · retaining wall · cliff anchor · bridge anchor.
**Does NOT transfer support:** decoration, storage, stations, doors, shutters, crop plots.

**Span:** baseline floors and ceilings extend 2 modules from valid support. Timber beams
+1 · Masonry arches +1 · Forged Metal support beams +2 · Cantilever beams give short
controlled overhang only.

**Localized collapse:** on critical support loss the server recalculates only the affected
connected cluster. Unsupported pieces enter a **3–5 second** unstable state with cracking,
dust, sound, and warning feedback, then that local section collapses. **Unrelated
supported areas remain intact.**

### Upgrade in place

Preserves position, rotation, snap links, ownership, clan permissions, valid attachments,
and current health **percentage**, and preserves `PieceId`.
Timber → Masonry consumes 100% of the Masonry Stone and 25% of its Wood.
Masonry → Forged Metal consumes 100% Refined Metal, 100% Binding Paste, 50% Stone.
Fractions round up. Severely damaged structures must be repaired before upgrading.
**Failed validation refunds every reserved ingredient.**

### Mountain Building Kit

The deliberate improvement over standard slope construction — replaces foundation-lowering
tricks, hidden pillar forests, and unreliable cliff snapping with explicit adjustable
pieces and visible support.

Adaptive Foundation · Stepped Foundation · Adjustable Stilt Foundation · Cliff Anchor ·
Double Cliff Anchor · Ledge Platform · Retaining Wall · Rock Brace · Cantilever Beam ·
Cliff Stair Platform · Switchback Landing · Quarry Platform · Cliffside Railing.

**Rules:** Cliff Anchors attach only to approved rock material and surface-angle ranges;
the anchor head must remain **visible and damageable.** Adaptive Foundations handle
moderate uneven ground — steeper drops require Stilts, Pillars, Retaining Walls, Rock
Braces, or Cliff Anchors. Large platforms may not place if their anchor path is
inaccessible to attackers. Retaining Walls support believable terraces but **do not deform
or permanently flatten the landscape.** Mountain construction must retain valid raid
approaches and cannot fully seal mandatory travel routes. **Terrain Fit cannot create
invisible buried structural strength.**

### Restricted zones and anti-spam

No-build volumes protect: spawns · boss caves · boss terminals · artifacts · exploration
notes · progression paths · rivers · mountain passes · travel corridors · landmarks ·
transitions · future-interior entrances.

Prevent spawn blocking and cages on spawn points. Prevent turret coverage of protected
spawn areas. Return a **specific server-authored placement failure reason** to the build
UI. Isolated fence foundations, support posts, and disconnected single walls decay faster
than connected maintained compounds. Fence pieces cannot be deeply buried, placed below
world collision, or used to hide invulnerable support geometry.

---

## 8. Combat

```
Attack input
→ Server validates equipped item, attack state, timing, stamina, range, aim tolerance,
  target, line of sight
→ Server calculates damage profile and resistances
→ Apply validated damage to stats / structure / node
→ Trigger hit reactions, status effects, threat events, durability, logs
→ Confirm death or destruction if thresholds reached
```

**Damage model:**

```
Final = BaseDamage
      × ChannelResistance          // clamped 0.25 – 2.50; nothing is ever immune
      × (1 - ArmorReduction)       // physical: full value
      × (1 - ArmorReduction * 0.5) // explosive: half value
      × RadiusFalloff              // explosives only
```

**Armor protects against physical fully, explosive at half, and nothing else.** Metal
plate does not stop a Fire Flask or a poison bite.

> **Naming warning (C-28):** a `ChannelResistance` of 2.20 means the target takes *more*
> than double damage. The field is named backwards relative to convention. Implement it
> as **`DamageTakenMultiplier`** — inverting this ships as a bug that makes Trolls
> fireproof.

**Damage channels:** creature/player physical · structure · harvest · fire · cold ·
poison · pressure · explosive · siege · kinetic · electrical/tidal/magical as original
systems are defined.

**PvP combat rules:** powerful attacks require wind-up, telegraph, stamina, cooldown,
range, and recovery. Crowd control requires immunity windows and diminishing returns —
implemented as reapplication within 30 s granting 70% of previous duration, compounding.
**No permanent stun, unavoidable dismount loop, infinite knockback chain, or wall-vision
targeting.** Server validates hit results; client visuals may predict but never decide
authority.

**Weapon families:** Melee (Dagger, Sword, Curved Blade, Spear, War Axe, War Hammer,
Halberd, Trident, Shield) · Ranged (Shortbow, Longbow, Crossbow, Pistol, Rifle, Shotgun,
Sniper, Harpoon Rifle, Hand Cannon) · Atlantean (Tidal Spear, Deepcurrent Blade, Echo Bow,
Pressure Harpoon, Longsword, Glaive, Warhammer) · Explosives (Grenade, Fire Flask, Smoke
Flask, Satchel, Demolition Charge, Siege Charge, Rocket) · Tools (Picks, Hatchets, Mining
Hammer, Repair Hammer, Sickle, Fishing Spear).

**Exposure interaction:** a target in Severe Cold or Freezing takes ×1.25 cold-channel
damage; in Severe Heat or Scorching, ×1.25 fire-channel damage. **One direction only** —
damage never pushes a target into an exposure stage, or a single attack would override a
carefully built insulation loadout. Temperature exposure and cold damage are **separate
systems**.

---

## 9. Siege and explosives — P4+, NOT required for P3-008

**P3-008 passes on Timber bases with a Metal Hammer.** Explosives are deliberately wasted
on Timber, so no explosive economy is needed for the VS1 raid gate.

**Protection — non-negotiable.** Explosives and siege may **never** damage terrain,
protected landmark boulders, terrain connectors, the six sealed entrance façades, any
structure inside a `Protection.*` volume, or water bodies.

Placement is rejected when inside a protected no-build volume, when the blast radius
overlaps a protected spawn corridor, when targeting own-clan structures without
`CanDemolish`, or when the placer is inside a spawn or transition corridor.

**Blast damage does not propagate through the support graph.** A breach triggers normal
support recalculation and the existing 3–5 s localized collapse warning. Explosives are
another damage source into that system, **never a bypass.**

**Automated turrets remain deferred.** Defense is manual-only. Intended loop: companion
defends → ballista counters companion → infantry escorts ballista.

---

## 10. Clans and ownership

The individual who tames, bonds with, recruits, raises, or otherwise acquires an ally
becomes the **primary owner**. The ally also stores the owner's clan ID for defense and
access. **Clan permission grants access but never silently rewrites the primary owner.**
Ownership transfer must be an explicit server transaction.

**Permission categories:** CanBuild · CanDemolish · CanUseStorage · CanUseTames ·
CanCommandCompanions · CanAccessInventory · CanInvite · CanManageRanks · CanUseTransfers ·
CanSummonBosses.

Structures separately control: use/open · deposit · withdraw · configure · repair ·
upgrade · demolish · manage access.

**Clan log events:** player killed · tame killed · companion killed or downed · tame
claimed · companion recruited · creature born · structure destroyed · turret destroyed ·
item transferred · boss summoned · boss defeated · member joined · member left · ownership
transferred · permission or rank changed.

Ownership transfer cannot occur while a structure is contested, inside the recent-combat
window, or reserved by another operation.

---

## 11. PvP and territory fairness

PvP terrain uses settlement cores, perimeters, resource territories, route-control
terrain, landmarks, and wilderness — **not invulnerable ownership volumes.**

- Every major settlement shelf requires **multiple viable attack directions** or
  destructible/contestable logistics dependencies
- No mandatory bridge, water source, entrance approach, or district connection may be
  permanently sealed by one clan
- No stunlock, aura stacking, unavoidable knockback chains, perfect information, or
  permanent pursuit loops
- Protected spawn and transition corridors prohibit cages, turret coverage, foundation
  spam, and resource denial
- World design must avoid unnecessary single-route monopolies and invulnerable settlement
  geometry
- **Offline raiding is permitted** — structures are raidable regardless of owner presence

---

## 12. Death, dropped items, and ownership

On death, carried and equipped inventory moves into a server-authoritative body inventory
or death bag according to server rules. The death bag **inherits full item Weight but
remains stationary.** PvP looting permissions follow server mode and temporary ownership
settings. Ordinary dropped bags use shorter decay timers than death bags.

Harvesting-creature overflow, structure demolition, and crafting refunds may temporarily
exceed normal Weight but **cannot duplicate items.** Reconnects and server restarts never
recreate claimed, transferred, or decayed inventory.

**Death costs no XP or levels** — the death bag is punishment enough. *(Recommendation
pending formal ruling.)*
