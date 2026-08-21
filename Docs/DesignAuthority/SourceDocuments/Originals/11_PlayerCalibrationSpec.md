# PRIMAL EARTH — PLAYER MOVEMENT, VITALS, AND COMBAT CALIBRATION

**Status:** Derivation and proposal. Locked values are marked LOCKED; everything else is PROPOSED and must survive playtest.
**Derived from:** Implementation Pack `provisional_gameplay_defaults.yaml`, Global Resources bible (Rev. July 29), Global Building bible, DH Surface Bible v1.1, Dwarf Race bible.
**Method:** All values below are computed from the project's own locked numbers and geometry. No third-party balance tables are used — Master Vision §0.4, Master Blueprint originality policy, DH ORIGINALITY RULE, and §6.2 all prohibit copying exact balance tables from another commercial game.

---

## 1. WHAT IS ALREADY LOCKED

These come straight from your documents and are not up for derivation.

| Parameter | Value | Source |
|---|---|---|
| Walk speed | 400 cm/s | provisional_gameplay_defaults |
| Sprint speed | 650 cm/s | provisional_gameplay_defaults |
| Crouch speed | 250 cm/s | provisional_gameplay_defaults |
| Jump Z velocity | 420 cm/s | provisional_gameplay_defaults |
| Interaction range | 250 cm | provisional_gameplay_defaults |
| Stamina max | 100 | provisional_gameplay_defaults |
| Sprint drain | 12 / s | provisional_gameplay_defaults |
| Stamina regen | 18 / s | provisional_gameplay_defaults |
| Regen delay | 1.25 s | provisional_gameplay_defaults |
| Health | 100 | provisional_gameplay_defaults |
| Food | 100, drain 0.025 / s | provisional_gameplay_defaults |
| Water | 100, drain 0.04 / s | provisional_gameplay_defaults |
| Weight base | 100, +10 per point, +20 backpack | Resources bible (LOCKED) |
| Weight stages | 50 / 70 / 85 / 100 / 125 % | Resources bible (LOCKED) |
| Building module | 3 m square, 3 m wall, 1.5 m half-wall | Building bible (AUTHORITATIVE) |
| Dwarf height | M 4'4"–5'2" (132–157 cm), F 4'2"–5'0" (127–152 cm) | Dwarf bible (LOCKED) |

**Reference scale used throughout:** 1 building module = 300 cm. Mid-range Dwarf height = 142 cm.

---

## 2. WHAT THE LOCKED NUMBERS ALREADY PRODUCE

This is the arithmetic your current values imply. Nothing here is a proposal — it is what the game will do if shipped as configured.

### 2.1 Sprint endurance

```
Sprint duration from full  = 100 / 12          = 8.33 s
Distance covered          = 8.33 × 650 cm/s   = 5,417 cm = 54.2 m
                                              = 18.1 building modules

Recovery to full          = 1.25 s + (100/18) = 6.81 s
Sprint duty cycle         = 8.33 / 15.14      = 55%
```

**Read:** a player can sprint more than half the time indefinitely, and one full sprint crosses eighteen foundations. That is a mobile, low-friction feel. It is defensible for a large region with 9–12 m freight roads, but it means **stamina is not a meaningful brake on travel** — only on combat. Decide deliberately whether that is intended.

If you want travel to cost something, the lever is `regen_delay_s`, not drain. Raising the delay to 2.5 s drops the duty cycle to ~46% without making sprint bursts feel weak.

### 2.2 Jump

Under UE default gravity (980 cm/s²):

```
Apex height        = 420² / (2 × 980)  = 90 cm
Air time           = 2 × 420 / 980     = 0.857 s
Gap cleared walking = 400 × 0.857      = 343 cm  = 1.14 modules
Gap cleared sprinting = 650 × 0.857    = 557 cm  = 1.86 modules
```

**Two consequences worth deciding on:**

1. **A sprinting player clears a 5.5 m gap.** Any moat, ravine, or missing-foundation gap narrower than roughly 6 m is not a barrier. This matters for raid design and for the "multiple raid approaches" requirement — it means gaps cannot be used as approach control at typical base scale.

2. **90 cm apex vs. a 142 cm Dwarf is proportionally very high** — equivalent to a 1.8 m human jumping 114 cm. It reads as springy for a race whose identity is "dense, low center of gravity, steady under labor."

A 90 cm apex does correctly mean a Dwarf **cannot** clear a 150 cm half-wall, so half-walls still function as cover and containment. That relationship is worth preserving in any change.

**If you want a heavier Dwarf feel:** `jump_z_velocity: 340` gives a 59 cm apex and a 4.5 m sprint gap — still clears one module, still blocked by half-walls.

### 2.3 Survival pressure

```
Food:  100 / 0.025 = 4,000 s = 66.7 minutes to empty
Water: 100 / 0.04  = 2,500 s = 41.7 minutes to empty
Ratio: water pressure is 1.6× food pressure
```

**Read:** water empties 25 minutes before food. That correctly makes the Stonewater River the orientation anchor DH §7 wants ("the river must dominate orientation and resource access"), and it makes the Waterskin an early priority.

**Open dependency:** no day/night cycle length is specified anywhere in the document set. Until it is, we cannot state whether 41.7 minutes is "most of a day" or "three days." Survival pacing cannot be finalized without it.

### 2.4 Weight in practice

Base capacity 100. Working examples using the Rev-B item table:

| Carried | Weight | % of base |
|---|---|---|
| Full stack Fiber (500) | 10.0 | 10% |
| Full stack Wood (100) | 25.0 | 25% |
| Full stack Stone (100) | 40.0 | 40% |
| Full stack Flint (200) | 40.0 | 40% |
| Full stack Coal (200) | 50.0 | 50% |
| Full stack Refined Metal (100) | 60.0 | 60% |
| **Full stack Metal Ore (100)** | **80.0** | **80%** |

**One full stack of Metal Ore puts a base-capacity player into the Encumbered band by itself.** That is a strong statement — metal logistics require investment, a pack animal, or multiple trips from the first ore run. It aligns with "players are not intended to be the best bulk transporter," but confirm it is deliberate.

**Construction hauls (raw material weight, not placed-item weight):**

| Build | Raw weight | % of base |
|---|---|---|
| Timber Square Foundation | 7.7 | 8% |
| Masonry Square Foundation | 29.0 | 29% |
| Forged Metal Square Foundation | 31.0 | 31% |
| Smithing Bench | 33.5 | 34% |
| **Basic Forge** | **75.0** | **75%** |

The Basic Forge is a genuine expedition — 75% of base capacity in raw materials lands you in the Encumbered band on the walk home. Good tension; worth keeping.

**Starter loadout** (Stone Pick, Stone Axe, Flint Knife, Fiber Clothing, full Waterskin, Bedroll) = **13.5 weight**, 13.5% of base. Leaves 36.5 units of gathering before the first slowdown at 50%.

---

## 3. PROPOSED — MOVEMENT DEGRADATION BY WEIGHT

Your bibles define the five weight bands qualitatively ("slight reduction," "noticeable slowdown," "no sprinting or jumping") but assign **no percentages**. This is the largest undefined block in the movement system. Proposal:

| Band | Walk | Sprint | Jump | Stamina drain | Effective walk | Effective sprint |
|---|---|---|---|---|---|---|
| 0–50% | 1.00× | 1.00× | full | 1.00× | 400 cm/s | 650 cm/s |
| 50–70% | 0.92× | 0.90× | 0.90× | 1.15× | 368 | 585 |
| 70–85% | 0.80× | 0.75× | 0.75× | 1.35× | 320 | 488 |
| 85–100% | 0.60× | none | none | 1.60× | 240 | — |
| 100–125% | 0 | none | none | — | immobile | — |

**Resulting sprint endurance by band:**

| Band | Sprint time | Distance | Modules |
|---|---|---|---|
| 0–50% | 8.33 s | 54.2 m | 18.1 |
| 50–70% | 7.25 s | 42.4 m | 14.1 |
| 70–85% | 6.17 s | 30.1 m | 10.0 |
| 85–100% | — | 0 | 0 |

A smooth 54 → 42 → 30 → 0 curve. The player feels each threshold without any band becoming useless.

**At 100–125%** the Resources bible is explicit: the player may still rotate, defend with limited stationary actions, open inventory, craft, transfer, and drop items. Encumbrance never blocks inventory access. Implement as movement-lock, not input-lock.

---

## 4. PROPOSED — HEALTH REGENERATION

**Undefined in every document.** Health max is 100; nothing states whether or how it returns.

Proposed structure, consistent with the survival pillars:

| Rule | Value |
|---|---|
| Passive regen rate | 0.5 HP/s |
| Requires | Food > 50 |
| Suppressed by | Any damage in the last 5 s |
| Suppressed by | Food ≤ 25 or Water ≤ 25 |
| Full heal from 1 HP | ~200 s (3.3 min) |

**Why 0.5/s:** slow enough that Medicinal Herbs and the Clay Cooking Pot healing line have a reason to exist, fast enough that a survivable fight does not end the session. Tying regen to Food above 50 makes food a combat resource rather than a timer, which supports "progress through preparation."

---

## 5. PROPOSED — FALL DAMAGE

**Undefined.** This is a gap with real consequences in a region whose slope bands reach >50° and whose elevation range is 0–2,300 m, and which includes Ledge Platforms, Cliff Anchors, catwalks, and switchback stairs.

| Fall height | Result |
|---|---|
| < 300 cm (1 module) | No damage |
| 300–600 cm | 0–30 damage, linear |
| 600–1,000 cm | 30–70 damage |
| > 1,300 cm | Lethal from full health |

```
damage = max(0, (fall_cm - 300) / 10)
```

**Design intent:** falling one full wall height is free, which keeps ordinary base traversal frictionless. Two stories hurts. Four stories kills. This makes the Mountain Building Kit's railings and Cliffside Railings gameplay-relevant rather than decorative, and it makes the DH-S3/S4 slope bands genuinely dangerous without any of the prohibited "dynamic rockfall / traction change" mechanics.

---

## 6. PROPOSED — MELEE REACH AND ARC

**Undefined.** Anchored to the 3 m module so reach reads against architecture rather than arbitrary numbers.

| Weapon class | Reach | In modules | Identity |
|---|---|---|---|
| Unarmed / Flint Knife | 120 cm | 0.40 | Harvest tool; punishing in a fight |
| Sword / Axe / Club / Mace | 180 cm | 0.60 | Standard engagement |
| Two-handed / Halberd | 220 cm | 0.73 | Reach traded for recovery |
| Spear / Trident | 270 cm | 0.90 | Threatens almost a full module |

**Why the spear stops at 0.90 modules:** it can control a doorway and threaten across most of one foundation, but it can never strike an enemy standing on the far edge of an adjacent module. Reach becomes a readable spatial rule instead of a stat.

**Note on interaction range:** at 270 cm the spear out-reaches `interaction_range_cm: 250`. That is fine and probably desirable — you can strike something you cannot yet interact with — but it should be a conscious decision, since it means the interaction prompt is not a reliable indicator of melee threat.

### Attack arcs

| Attack | Horizontal | Vertical |
|---|---|---|
| Light | 70° | 60° |
| Heavy overhead | 45° | 100° |
| Sweep | 140° | 45° |
| Thrust (spear) | 25° | 50° |

Wide arcs get slower recovery; narrow arcs get speed and precision. This satisfies the PvP rule that "powerful attacks require wind-up, telegraph, stamina, cooldown, range, and recovery."

### Companion reach — scaled, then capped

Scaling melee reach by height ratio against a 142 cm Dwarf:

| Companion | Height (mid) | Ratio | Scaled reach | Recommended cap |
|---|---|---|---|---|
| Minotaur | 267 cm | 1.88× | 340 cm | 340 cm (1.1 modules) |
| Frostward Yeti | 305 cm | 2.15× | 385 cm | 385 cm (1.3 modules) |
| Cyclops | 381 cm | 2.68× | 480 cm | 480 cm (1.6 modules) |
| Troll | 427 cm+ | 3.01× | 540 cm | 540 cm (1.8 modules) |
| **Tree Ent** | 640 cm | **4.51×** | **800 cm** | **cap at 600 cm** |

**Flag on the Ent:** unscaled, an 18–24 ft Ent reaches 8 m — beyond the 2-module unsupported span, meaning it could strike structure pieces from outside any defender's ability to contest it. Recommend capping Ent melee at 600 cm (2 modules) and letting Branch Sweep's *arc*, not its reach, deliver the "wide group control" the bible calls for.

---

## 7. PROPOSED — SWIM AND WATER

**Undefined**, despite the Stonewater River being a central VS1 system (22–35 m wide, 1.5–3 m deep, 5–7 m pools) with explicit drink / fill / swim / cross requirements.

| Parameter | Proposed |
|---|---|
| Surface swim speed | 220 cm/s (0.55× walk) |
| Sprint swim | 320 cm/s |
| Sprint-swim stamina drain | 16 / s |
| Crossing time, 30 m river | 13.6 s at surface swim |
| Depth for swim state | > 150 cm |
| Ford depth (walkable) | < 120 cm |

A 30 m crossing at ~14 seconds is long enough to be a real exposure window during a raid, short enough not to be tedious — which is what P3-003's playtest question ("do crossings feel useful without being mandatory choke points?") is testing.

---

## 8. UNRESOLVED DEPENDENCIES

| # | Gap | Blocks |
|---|---|---|
| 1 | **Day/night cycle length undefined** | Cannot calibrate food/water pacing against a "day" |
| 2 | **Climb system undefined** — Resources bible says the 70–85% band reduces "climbing efficiency," but no climb mechanic exists in any document | Weight band 3 is partially unimplementable |
| 3 | **Granite weight unpriced** | Highrock hauling loop (P4) |
| 4 | **Temperature/exposure thresholds undefined** — the formula exists, the numbers do not | Frostveil transition, Crown Summit, Upper Ember |
| 5 | **Player melee damage values undefined** | Combat pacing; no weapon damage anywhere in the set |
| 6 | **Wild creature stat baselines undefined** — every companion bible explicitly defers "final base health, stamina, melee" | P3-007 prey/predator loop |
| 7 | **Stamina cost of attacks undefined** | PvP counterplay rules require stamina costs on powerful actions |

Items 5 and 6 together mean **combat cannot be balanced yet** — only movement, traversal, and logistics can. That is fine for P1 and P2, which do not require combat balance, but P3-007 and P3-008 do.

---

## 9. RECOMMENDED EXPOSURE

Per the pack's rule that "no provisional value becomes final merely because it compiles," every value in this document should ship as a `UDeveloperSettings` class or Data Asset, not a hardcoded constant. Suggested grouping:

- `UMRMovementSettings` — speeds, jump, weight multipliers per band
- `UMRVitalsSettings` — health/food/water/stamina rates, regen rules
- `UMRCombatSettings` — reach, arcs, attack stamina costs
- `UMRFallDamageSettings` — thresholds and curve
- `UMRSwimSettings` — swim speeds, depth thresholds

Each should appear in the P1-002 debug widget so the product owner can answer the ticket's own playtest question — *"does movement become noticeably but not annoyingly constrained at each Weight stage?"* — by feeling the difference live rather than through rebuild cycles.

---

*All proposed values derived from project-internal locked numbers and geometry. Genre-standard structural patterns are referenced; no external balance tables are reproduced, per Master Vision §0.4 and the Master Blueprint originality policy.*
