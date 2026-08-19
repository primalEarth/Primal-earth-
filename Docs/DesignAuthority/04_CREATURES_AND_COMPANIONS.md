# CREATURES, COMPANIONS, AND RACES

## 1. Base hierarchy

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

## 2. Universal level model — LOCKED

```
MaximumLevel = (LevelAtAcquisition == 100) ? 120 : 100;
```

Wild range 1–100. **`LevelAtAcquisition` is immutable** and permanently recorded at
acquisition. A creature acquired at 99 and trained to 100 **never** becomes eligible for
120. Only natural level-100 acquisition unlocks the 120 cap and one Apex heritage.

| Acquired at | Earnable | Final cap | Apex |
|---|---|---|---|
| 1–99 | Until 100 | 100 | No |
| 100 | +20 | 120 | Yes — one heritage |

**Growth.** Natural pre-acquisition allocations are server-generated from species curves,
individual tendencies, visual heritage, and spawn seed, and stored **separately** from
player-directed training so each creature retains a unique identity.

- **1 Training Point** per post-acquisition level
- **1 Species Trait Point** per ten total levels — 10 at level 100, 12 at 120
- **Apex ranks** at 100 (Rank 1) / 105 / 110 / 115 / 120 (Rank 5)

### Universal upgrade rates

| Upgrade | Rate | Cap |
|---|---|---|
| Health | +1.5% max health / rank | Soft cap 30 ranks, then +0.75% |
| Stamina | +2% max stamina / rank | Soft cap 25 ranks |
| Melee Power | +1.25% base physical damage / rank | Soft cap 30 ranks |
| Movement Speed | +0.5% / rank | **Hard cap 20 ranks / +10% max** |

**Universal creature stats:** Health · Stamina · Melee · Weight · Speed.

**Build restriction:** the full standard trait tree requires more points than any one
creature can obtain. **Specialization is intentional.**

**Wild level scaling.** Wild creatures receive `(Level − 1)` server-generated allocations
using the locked universal rates — no separate formula. Practical multipliers at level 100:
health-focused ~1.68× · balanced ~1.35× · combat-focused ~1.20× health / ~1.45× melee.
**The +10% movement speed hard cap is what keeps this sane** — no creature ever becomes
unescapable.

> **Undefined:** creature XP required per level. The upgrade rates are locked; the XP
> curve for creatures is not.

## 3. Global balance law — LOCKED

> **No single creature, tame, or humanoid companion — including a level-120 Apex — may
> feel unbeatable, replace a coordinated group, or erase meaningful counterplay.**

Every creature requires clear counters, weaknesses, telegraphs, cooldowns, stamina costs,
and recovery windows. **Auras and structure-protection effects do not stack** — the
strongest valid effect applies. No creature receives every answer: flyers, ranged pressure,
flanks, terrain, stamina drain, slows, siege, heat, cold, and depth must remain relevant.
Rare and Apex creatures gain **specialization and flexibility, not invulnerability.**

Note that an Apex companion at 120 *is* individually stronger than a maxed player. That is
correct — the law requires that no companion **replace a coordinated group**, not that it
be weaker than one person.

## 4. Acquisition framework

**Do not force every species through the same taming or recruitment interaction.**

**Animal taming methods:** Knockout · Passive · Trust · Egg Theft · Tribute Bond ·
Abyssal Implantation/Birth · Temple Trial · Ritual.

**Humanoid recruitment types:** Submission · Offering · PassiveFeed · Restoration ·
Rescue · QuestReward.

> **Humanoid recruitment must remain simple, readable, and easier than long multi-stage
> taming.** Difficulty should come from reaching the companion, surviving its biome,
> handling its level, and obtaining the correct offering — **never from a complicated
> minigame.**

**Difficulty targets:** Common — 1–3 offerings or one short interaction · Uncommon — 3–5
offerings or a modestly dangerous location · Rare — 5–8 offerings or one valuable
requirement plus biome danger · **Apex/level 100 — one understandable requirement and a
short bond period; combat or environment provides the challenge.**

**Shared recruitment data:** RecruitmentType · RequiredItem · RequiredQuantity ·
RecruitmentThreshold · RecruitmentDuration · HealthSubmissionPercent · FeedingCooldown ·
CanLoseProgress · PreferredFoodTags · RecruitmentAnimation.

> **Note:** no tranquillisers, torpor, or knockout items are defined anywhere in the
> supplied document set. Knockout taming is listed as a method but has no mechanical
> backing yet. This is why the VS1 utility species uses Trust taming.

## 5. Command framework

**8 movement orders:** Follow Owner · Follow Selected Ally · Hold Position · Move to
Marker · Return Home · Guard Structure · Patrol Route · Wander in Assigned Area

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

**5 command scopes:** one selected ally · one command group · all allies following · all
commandable allies in range · all defenders assigned to a structure or area.
`IgnoreGroupCommands` protects a critical assignment from broad group calls.

**Stored command identity:** UniqueAllyID · OwnerAccountID (server-only) ·
OwnerPlayerState · OwnerClanID · AssignedCommandGroup · MovementOrder · CombatStance ·
HomeAnchor · GuardRadius · MaximumPursuitRadius · FollowDistance · CurrentCommandTarget ·
IgnoreGroupCommands.

**Defense flow:**

```
Hostile damages allied player / tame / companion / structure
→ Server validates hostile damage
→ Damaged actor emits local threat event
→ Nearby allies receive event by relevance and stance
→ Validate clan/alliance, owner permissions, guard assignment, path, distance,
  target category, pursuit rules
→ Select target by role priority
→ Attack while inside leash
→ Break pursuit when threat ends, becomes unreachable, or leaves boundary
→ Return to exact home anchor and resume job/guard state
```

**Anti-luring toolkit (required):** home anchor · guard radius · warning radius · maximum
pursuit radius · return delay · unreachable-target timeout · target-switch cooldown · path
validation · ignore-target list · return-to-post crowd-control protection where species
traits allow.

## 6. The five approved companions

All use `AMRHumanoidCompanionBase` plus nine shared components —
`UMRCommandableAllyComponent`, `UMRCompanionRecruitmentComponent`,
`UMRCreatureProgressionComponent`, `UMRSpeciesTraitComponent`,
`UMRThreatResponseComponent`, `UMRGuardAssignmentComponent`, `UMRStatsComponent`,
`UMRInventoryComponent`, `UMRSaveIdentityComponent` — then add **only** species-specific
components.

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
| **Hard counters** | Ranged, flyers, flanking, stamina drain, elevation, siege outside pursuit radius | Weak peripheral awareness, slow turning, material dependency, poor pursuit and swimming | **Fire**, sustained damage, healing suppression, range, open terrain, daylight | **Heat**, fire, hydration pressure, warm terrain, flanking, ranged | **Fire**, barren ground, siege pressure, Root Reserve depletion, immobile while Rooted |

**Species components.**
Minotaur: `UMRMinotaurCombatComponent`.
Cyclops: `UMRCyclopsWorkComponent` `UMRCyclopsForgeComponent` `UMRCyclopsRepairComponent`
`UMRCyclopsSiegeComponent` `UMRHaulingRouteComponent`.
Troll: `UMRTrollCombatComponent` `UMRTrollRegenerationComponent`
`UMRTrollEnvironmentComponent` `UMRTrollRescueComponent`.
Yeti: `UMRYetiCombatComponent` `UMRYetiEnvironmentComponent` `UMRYetiRescueComponent`
`UMRYetiShelterComponent` `UMRYetiTrackingComponent`.
Ent: `UMREntRootingComponent` `UMREntRestorationComponent` `UMREntGroveAssignmentComponent`
`UMREntFireResponseComponent` `UMREntBlightComponent` `UMREntDormantFormComponent`
`UMREntSpawnRarityComponent` `UMREntCombatComponent`.

### Signature systems worth preserving exactly

**Minotaur:** Horn Charge (straight-line, high stamina, vulnerability window on miss, AI
must not charge through allied structures) · Ground Lock (movement disabled, strong frontal
blocking) · Guardian Roar (non-stacking defensive rally, **not** a damage buff) · Labyrinth
Sense (approximate direction and threat level, **never perfect wall vision**) · Horn Sweep
· Shoulder Intercept.
Guard defaults: 30 m guard · 40 m warning · 55 m pursuit · 6 s return delay · 4 s
unreachable timeout. Submission threshold ~20% (tunable 15–25%).

**Cyclops:** Boulder Cast is an **innate species ability, not an equipped ranged weapon**
(350 structure / 65 creature, kinetic, 35 m, 12 s cooldown, 1.8 s telegraphed wind-up,
finite ammunition — seven casts to breach Masonry, a supporting asset never a replacement
for engines). Mason's Lift governs oversized work objects and is **distinct from universal
Weight.** Seven jobs: Construction Assistant · Repair Master · Heavy Hauler · Forge
Assistant · Siege Engineer · Base Guardian · Mining Worker. 13-state work machine with
atomic resume. **Creature weight never breaks floors, ceilings, bridges, platforms, or
foundations** — structures fail only from validated damage, decay, demolition, or support
loss.

**Troll:** darkness regeneration gated by four-stage **Regeneration Fatigue**
(Fresh → Strained → Fatigued → Exhausted) to prevent disengage-and-heal loops.
**Sunlight Stress** in four stages. Fire is the primary counter: **burn duration capped at
10 s** regardless of reapplication, repeat application within 30 s gives 70% of previous
duration, and an **8 s post-extinguish window at 0.50× fire resistance.** Regeneration
fully suppressed while burning. Heavy Drag carries downed allies, bodies, bags.
**Grab and Throw is deferred** pending network attachment, PvP movement immunity, size
validation, anti-exploit rules, and boss exclusions.

**Frostward Yeti:** Sheltering Fur — non-stacking 4–6 m insulation aura, **+14
temperature, may lift at most 2 severity stages**; **no healing, no fire protection, no
full cold immunity.** Cold Reserve with a hard cap, cannot be refreshed by rapid shelter
toggling. Blizzard Sense may reveal direction to owner, home anchor, shelter, safe route,
downed ally, or known hazard — **must never** reveal hidden enemy bases, exact enemies
through terrain, unexplored locations, distant loot, or global coordinates. Deep-snow
trails are **visible to enemies** as deliberate counterplay. Avalanche Sense warns but
never cancels a boss attack.

**Tree Ent:** **Dormant Tree Form** — wild Ents root completely and appear as ancient
trees. No nameplate, level display, outline, or tame prompt at ordinary distance. **Not a
resource node; grants no wood.** First harvest strike produces an unusual sound and bark
reaction, then begins a **5–8 second** awakening. Elderbloom and Ironroot use **separate
dormant meshes** mirroring their awakened designs so players learn to spot them without a
UI label. Rooted Stand (4–6 s channel, 3–5 s uproot, both interruptible with
repeated-interruption resistance) grants **×0.75 fire resistance while active**, making
rooting a defensive choice rather than a death sentence. Root Reserve · Grove Influence
(12–20 m, non-stacking). **Never** creates free resources, instantly respawns forests,
repairs normal buildings, or creates permanent crowd-control loops.

> **Melee reach is capped, not scaled.** Minotaur 340 cm · Yeti 385 · Cyclops 480 ·
> Troll 540 · **Tree Ent capped at 600 cm.** Unscaled, an Ent would reach 800 cm — beyond
> the 2-module unsupported span, letting it strike structure pieces from outside any
> defender's ability to contest it. Branch Sweep delivers wide group control through its
> **arc**, not its reach.

> **Open (C-09):** `DA_DH_ClearanceProfile` covers player, mount, cart, heavy creature, and
> Cyclops. **The Ent is absent** and no gate is specified as Ent-passable.

## 7. Playable races

**Framework supports six:** `E_PlayableRace = Human · Elf · Dwarf · Orc · Goblin ·
Atlantean`. **Only the Dwarf is specified.** See conflict C-05.

### Dwarf — LOCKED

| Field | Value |
|---|---|
| Identity | Resilience — short, dense, broad, mountain-born, mining-focused |
| Confirmed bonus | **+10% Mining** |
| Male/female | Full gameplay parity — no differences in movement, damage, stamina, health, weight, mining, or crafting |
| Height | M ~4'4"–5'2" (132–157 cm) · F ~4'2"–5'0" (127–152 cm) |
| Starting kit | Survival-appropriate underwear only — no default armor or profession gear |
| Homeland | Dwarven Highlands / Kingdom of Stonewater |

```
FinalYield = BaseNodeYield × ToolModifier × RegionModifier × (1.00 + DwarfMiningBonus)
Round only after all approved multipliers. The server owns the final result.
```

**Valid targets:** Stone, Flint, Metal Ore, Coal, Salt, Granite, approved regional
mineables. **Applies to yield only, never node damage.**

**Explicit exclusions:** no combat damage bonus · no structure damage bonus · no
tool-durability bonus · no exclusive resource access · no hidden-node discovery · no
duplication through tool quality, party aura, respawn, transfer, or character recreation.
**The bonus must not convert a low-tier tool into a high-tier tool** — a Stone Pick remains
less efficient than a Metal Pick.

**"Resilience" is a thematic label, not permission to add unapproved passives.** Each
future numeric effect requires individual approval. **Dwarf cold resistance was explicitly
NOT approved — do not implement it.**

**Anatomy (locked):** broad ribcage and thick upper torso · shorter limbs relative to torso
than Humans and Elves · large shoulder girdle · thick forearms, wrists, hands, thighs,
calves, ankles · large stable feet · thick neck · low center of mass **without** hunched or
clumsy default posture. Both sexes must read as the same race; neither may look like a
scaled Human. **Collision must not grant an unadvertised PvP advantage** from shorter
stature; cosmetic sliders must not shrink collision below approved minimums.

## 8. Wider roster and hostile faction

**Dwarven Highlands:** Mountain Wolf · Dwarven Cave Bear · Giant Mountain Goat · Forge Boar
· Giant Eagle · Fire Drake *(interior-only)* · Mountain Hare · Regular Boar · Armored Ram ·
Rock Lizard.
**Elderwood:** Great Elk · Giant Stag · Forest Panther · Pegasus · Tree Ent.
**Ocean Depths:** Razorfin · Thalor · Tidefang · Bone Squid · Myrrin · Kraken · Alpha
Kraken · Rainbow Serpent · Abyssal Maw · Dreadborn.
**Sky/Mythical:** Storm Roc · Frost Wyrm · Ancient Dragon · European Basilisk ·
La Guita Xica.
**Cave:** Cave Spider · Giant Cave Bat · Cave Horror · Deep Crawler.

**Arachnid Hive — locked roster:** Arachnid Warrior (melee swarm) · Arachnid Hopper (flying
assault, anti-flyer) · Arachnid Plasma (artillery trajectory, stationary deployment,
long-range structure damage) · Arachnid Tunneler (underground movement, warning tremor,
eruption, rider knockoff) · Arachnid Brain (command aura, buffs, psychic effects) · Synapse
Leech (wall/ceiling hiding, face pounce, temporary movement disruption, removal
interaction).
**The Tanker Bug is removed. Do not reintroduce without a formal design revision.**
Parasite control effects **must preserve player counterplay and never create long
unavoidable loss of control.**

**Bosses:** Kraken · Siren Queen · Ancient Dragon · Cyclops · Rainbow Serpent *(pending
cultural review)* · Abysmal Maw · Elderroot Titan · Brain Bug.
**Difficulty names:** Initiate · Ascendant · Tyrant.

### Cultural and naming review — binding

- **Wendigo:** do **not** use as a tameable commercial monster. Replace with an original
  winter-hunger creature such as "The Hollowed" unless a culturally responsible design is
  approved.
- **Rainbow Serpent** and other living cultural beings require respectful review and
  original adaptation before commercial lock.
- **Bake Kujira-inspired slot:** final original name and cultural treatment require review.
- **"Palantír" must not be used commercially** for creature storage.
- **Fire Drake / Ember Drake** naming conflict remains unresolved (C-18).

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

## 9. DH-VS1 utility species — Giant Mountain Goat

Resolves conflict C-04. VS1 roster: Mountain Hare (prey) · Mountain Wolf (predator) ·
**Giant Mountain Goat (utility)**.

| Element | Value |
|---|---|
| Acquisition | **Trust taming** — no tranquillisers exist in any document |
| Preferred food | Berries · Medicinal Herbs · Fiber · Seeds |
| Offerings | 3 at level 1–24, rising to 6 at level 100 |
| Alert radius | 12 m · Feeding cooldown 8 s · Bond 4 s |
| Carrier reduction | Stone, Metal Ore, Coal, Granite **40%** · Clay, Salt **25%** · everything else **0%** |
| Traversal | Authored links only · DH-S3 at reduced speed · **cannot traverse DH-S4** |
| Fall resistance | Threshold raised 300 → 700 cm, 50% reduced scaling above |
| Default stance | **Flee** — the only VS1 creature testing that stance |
| Commands enabled | Follow, Hold, Move to Marker, Return Home, Wander — **not** Guard Structure or Patrol |
| Trait points | Accrue and persist; **no VS1 trait tree authored** |
| Apex | Not authored; a natural-100 Goat must still report `MaximumLevel = 120` after restart |

> **No species-specific component.** If implementation requires a
> `UMRGiantMountainGoatComponent`, the role has outgrown VS1 — **stop and report.**
