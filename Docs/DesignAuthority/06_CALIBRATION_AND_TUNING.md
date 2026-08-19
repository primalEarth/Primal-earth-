# CALIBRATION AND TUNING

**Every value on this page ships as a `UDeveloperSettings` class or a Data Asset, exposed
in the P1-002 debug widget. None may be hardcoded.**

> **No provisional value becomes final merely because it compiles.** Each gameplay milestone
> includes a calibration build and explicit playtest questions.

Status markers: **LOCKED** — ruled on, implement as written · **PROPOSED** — derived and
internally consistent, not approved, implement as data · **OPEN** — no value exists, do not
invent one.

---

## 1. Movement, stamina, vitals — LOCKED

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

### What those values produce

```
Sprint from full      = 8.33 s  →  54.2 m  =  18.1 building modules
Recovery to full      = 6.81 s
Sprint duty cycle     = 55%

Jump apex             = 90 cm    (UE default gravity 980 cm/s²)
Air time              = 0.857 s
Gap cleared walking   = 3.43 m   (1.14 modules)
Gap cleared sprinting = 5.57 m   (1.86 modules)

Food to empty         = 66.7 minutes
Water to empty        = 41.7 minutes   (water pressure 1.6× food)
```

**Two consequences to keep in mind:**

1. **Sprint is cheap.** A 55% duty cycle means stamina brakes combat but not travel.
   Defensible for 9–12 m freight roads across 12 km. If travel should cost more, the lever
   is `regen_delay_s`, not drain — raising it to 2.5 s drops the duty cycle to ~46% without
   making sprint bursts feel weak.
2. **A sprinting player clears 5.5 m.** Any gap under ~6 m is not a barrier, which matters
   for the "multiple raid approaches" requirement. The 90 cm apex does correctly leave a
   150 cm half-wall unjumpable — **preserve that relationship in any change.** For a heavier
   Dwarf feel, `jump_z_velocity: 340` gives a 59 cm apex and a 4.5 m sprint gap, still
   clearing one module and still blocked by half-walls.

## 2. Movement degradation by weight band — PROPOSED

| Band | Walk | Sprint | Jump | Stamina drain | Eff. walk | Eff. sprint | Sprint distance |
|---|---|---|---|---|---|---|---|
| 0–50% | 1.00× | 1.00× | full | 1.00× | 400 | 650 | 54.2 m |
| 50–70% | 0.92× | 0.90× | 0.90× | 1.15× | 368 | 585 | 42.4 m |
| 70–85% | 0.80× | 0.75× | 0.75× | 1.35× | 320 | 488 | 30.1 m |
| 85–100% | 0.60× | none | none | 1.60× | 240 | — | — |
| 100–125% | 0 | none | none | — | immobile | — | — |

A smooth 54 → 42 → 30 → 0 curve. Implement 100–125% as **movement-lock, not input-lock.**

> **C-30:** the source bibles describe reduced *climbing* in bands 3 and 4. No climb
> mechanic is defined anywhere and this table has no climb column. Band 3 is partly
> unimplementable.

## 3. Weight in practice

| Carried | Weight | % of base 100 |
|---|---|---|
| Full stack Fiber (500) | 10.0 | 10% |
| Full stack Wood (100) | 25.0 | 25% |
| Full stack Stone (100) | 40.0 | 40% |
| Full stack Flint (200) | 40.0 | 40% |
| Full stack Coal (200) | 50.0 | 50% |
| Full stack Refined Metal (100) | 60.0 | 60% |
| **Full stack Metal Ore (100)** | **80.0** | **80%** |
| Starter kit (pick, axe, knife, clothing, full waterskin, bedroll) | 13.5 | 13.5% |
| Timber Square Foundation materials | 7.7 | 8% |
| Masonry Square Foundation materials | 29.0 | 29% |
| Forged Metal Square Foundation materials | 31.0 | 31% |
| Smithing Bench materials | 33.5 | 34% |
| **Basic Forge materials** | **75.0** | **75%** |
| Full Metal armor set (49 RM = 98 Metal Ore) | 78.4 | 78% |
| One Siege Charge, raw materials | ~79 | 79% |

**One full stack of Metal Ore alone puts a base-capacity player into the Encumbered band.**
Metal logistics require investment, a pack animal, or multiple trips from the first ore run.
The Basic Forge is a genuine expedition.

## 4. Player progression — PROPOSED

**Level cap 100**, mirroring the creature cap. Players receive **no 120 path** — that
remains a creature-specific reward for natural level-100 acquisition.

```
XPToNextLevel(L) = 10 × L^1.8
```

| Level | Cumulative XP | Hours at ~4,860 XP/hr |
|---|---|---|
| 10 | 1,675 | 0.3 |
| 25 | 29,250 | 6 |
| 50 | 203,570 | 42 |
| 75 | 635,710 | 131 |
| 100 | 1,386,000 | 285 |

> **Worth confirming:** 285 hours to max follows from the curve base rather than a stated
> target. **Tune pacing by changing the curve base, never by adjusting individual XP source
> values** — sources are tuned relative to each other.

### XP sources

| Action | XP | Action | XP |
|---|---|---|---|
| Standard node | 8 | Small creature | 35 |
| Large node | 15 | Medium creature | 90 |
| Rich node | 25 | Large creature | 250 |
| Standard tree | 10 | Apex creature | 700 |
| Mature / Ancient tree | 18 / 30 | Wild Cyclops | 1,800 |
| Small gather | 3 | Player kill | 300 |
| Primitive craft | 5 | Animal tame | 1,500 |
| Starter equipment | 12 | Humanoid recruit | 5,000 |
| Crafting station | 35 | Landmark discovered | 800 |
| Basic metal item | 60 | Sealed entrance | 1,200 |
| First craft of a recipe | ×3 one-time | District first entry | 2,000 |
| Timber / Masonry piece | 8 / 18 | Granite / Metal piece | 30 / 40 |
| Temporary piece | 4 | Passive survival | 2 per 30 s |

### Stat investment

**1 point per level → 99 points total → hard cap of 25 points in any single stat.**

| Stat | Per point | At 25 cap | Base | Max |
|---|---|---|---|---|
| Health | +8 | +200 | 100 | 300 |
| Stamina | +8 | +200 | 100 | 300 |
| Weight | **+10 (LOCKED)** | +250 | 100 | **350** |
| Melee Power | +2% | +50% | — | ×1.50 |
| Crafting Speed | +3% | +75% | — | ×1.75 |
| Oxygen | +10 | +250 | 100 | 350 |
| Food Efficiency | −4% drain | floor 32% | 0.025/s | min 0.008/s |
| Water Efficiency | −4% drain | floor 32% | 0.040/s | min 0.012/s |

The 25-point cap forces every player across at least four stats. Weight's locked +10 stays
marginally the most efficient point. **Note the Weight max of 350 independently reproduces
the "roughly 200–350" figure the Resources bible states — good cross-check.**

### Deliberately NOT investable

| Excluded | Reason |
|---|---|
| **Movement speed** | Creature speed is hard-capped at +10% so nothing is unescapable. Investable player speed makes disengagement impossible |
| **Temperature insulation** | Would destroy the armor tradeoff. Insulation comes from gear, shelter, fire, food, and companions — **never from levels** |

### Death, respec, sharing

| Rule | Value |
|---|---|
| Death | **No XP or level loss** — the death bag is punishment enough *(needs formal ruling)* |
| Respec | Full redistribution at a Smithing Bench; material cost, real-time cooldown, server-configurable *(values unassigned)* |
| Group XP | Allies within 50 m each receive **100%** of kill XP, no split |
| Companion kill, player dealt damage | Owner receives **100%** |
| Companion solo kill, owner within 50 m | Owner receives **60%** |
| Companion solo kill, owner beyond 50 m | Owner receives **0%** |

## 5. Combat — PROPOSED

### Attack cadence and stamina

| Attack | Wind-up | Active | Recovery | Cycle | Stamina |
|---|---|---|---|---|---|
| Light | 0.25 s | 0.15 s | 0.50 s | 0.90 s | 6 |
| Heavy | 0.60 s | 0.20 s | 1.00 s | 1.80 s | 14 |
| Thrust | 0.35 s | 0.15 s | 0.60 s | 1.10 s | 8 |
| Sweep | 0.50 s | 0.25 s | 0.85 s | 1.60 s | 12 |
| Bow | 0.90 s | — | 0.50 s | 1.40 s | 5 |
| Shield bash | 0.30 s | 0.15 s | 0.75 s | 1.20 s | 10 |

100 stamina ÷ 6 = ~16 light swings before empty. Heavy attack = **1.85× damage** at 1.8 s
and 14 stamina.

### Weapon damage

| Weapon | Damage | Reach | Cycle | Stamina |
|---|---|---|---|---|
| Unarmed | 5 | 120 cm | 0.75 s | 4 |
| Primitive Sickle | 9 | 150 cm | 0.85 s | 5 |
| Stone Pick | 11 | 150 cm | 1.00 s | 7 |
| Flint Knife | 12 | 120 cm | 0.70 s | 4 |
| Stone Axe | 14 | 165 cm | 1.00 s | 7 |
| Wooden Club | 16 | 165 cm | 1.05 s | 8 |
| Stone Spear | 18 | 270 cm | 1.10 s | 8 |
| Primitive Bow | 20 | ranged | 1.40 s | 5 |
| Metal Sickle | 14 | 150 cm | 0.85 s | 5 |
| Metal Pick | 18 | 150 cm | 1.00 s | 7 |
| Metal Knife | 20 | 120 cm | 0.70 s | 4 |
| Metal Axe | 24 | 165 cm | 1.00 s | 7 |
| Metal Hammer | 26 | 165 cm | 1.20 s | 9 |
| Metal Sword | 32 | 180 cm | 0.90 s | 6 |
| Metal Shield bash | 8 | 120 cm | 1.20 s | 10 |

**Tool-versus-weapon separation preserved:** the Metal Axe fights at 75% of a sword, the
Metal Pick at 56%. **No tool is the best weapon; no weapon is the best tool.**

### Attack arcs

| Attack | Horizontal | Vertical |
|---|---|---|
| Light | 70° | 60° |
| Heavy overhead | 45° | 100° |
| Sweep | 140° | 45° |
| Thrust (spear) | 25° | 50° |

Wide arcs get slower recovery; narrow arcs get speed and precision.

> **Note on the spear:** at 270 cm it out-reaches `interaction_range_cm: 250`. That is
> probably desirable — you can strike something you cannot yet interact with — but it means
> the interaction prompt is not a reliable indicator of melee threat.

### Companion melee reach — scaled, then capped

| Companion | Height (mid) | Ratio vs 142 cm Dwarf | Cap |
|---|---|---|---|
| Minotaur | 267 cm | 1.88× | 340 cm (1.1 modules) |
| Frostward Yeti | 305 cm | 2.15× | 385 cm (1.3 modules) |
| Cyclops | 381 cm | 2.68× | 480 cm (1.6 modules) |
| Troll | 427 cm+ | 3.01× | 540 cm (1.8 modules) |
| **Tree Ent** | 640 cm | 4.51× | **capped at 600 cm (2 modules)** |

### Harvest damage and node health

| Tool | Harvest damage | Node | Health |
|---|---|---|---|
| Hands | 8 | Common / Flint Rock | 150 |
| Stone / Flint tools | 25 | Metal-Bearing Rock | 220 |
| Metal tools | 40 | Coal Deposit | 200 |
| | | Clay / Salt Deposit | 120 / 140 |
| | | Standard tree | 200 |
| | | Fiber / berry / herb | 40 |
| | | Bone pile | 90 |

Multiplied by the **tool-bias table**, not replacing it. Node size multipliers apply.
**The Dwarf mining bonus applies to yield only, never node damage.**

### Fall damage and swim — PROPOSED

```
FallDamage = max(0, (fall_cm − 300) / 10)
```

Free below 3 m (one wall height) → ~30 at 6 m → lethal above ~13 m. Falling one full wall
height is free, which keeps ordinary base traversal frictionless; two stories hurts; four
stories kills. This makes the Mountain Building Kit's railings gameplay-relevant and the
DH-S3/S4 slope bands genuinely dangerous **without any prohibited dynamic-rockfall
mechanic.**

Swim: surface **220 cm/s**, sprint **320 cm/s**, drain **16/s**, swim state above **150 cm**
depth, ford below **120 cm**. A 30 m river crossing ≈ 13.6 s — long enough to be a real
exposure window during a raid, short enough not to be tedious.

### Health regeneration — PROPOSED

**0.5 HP/s while Food > 50**, suppressed for 5 s after damage and when Food ≤ 25 or
Water ≤ 25. Full heal from 1 HP ≈ 200 s. Slow enough that Medicinal Herbs and the Clay
Cooking Pot healing line have a reason to exist; tying regen to Food makes food a combat
resource rather than a timer.

## 6. Armor — PROPOSED

Five slots. The Fiber Clothing Set is retained unchanged as a one-piece starter garment
occupying Chest and Legs.

| Tier | Head | Chest | Legs | Hands | Feet | Set |
|---|---|---|---|---|---|---|
| Fiber Clothing | — | 5% | 3% | — | — | 8% |
| Hide | 5% | 9% | 6% | 3% | 2% | 25% |
| Metal | 9% | 16% | 11% | 5% | 4% | 45% |

**Hard cap on all combined sources: 75%.** No separate movement penalty — the weight system
already charges for heavy armor.

**Hide — Primitive Workbench**

| Piece | Recipe | Weight |
|---|---|---|
| Hide Cap | 12 Hide + 8 Fiber + 2 Bone | 1.5 |
| Hide Chestpiece | 25 Hide + 15 Fiber + 4 Bone | 3.5 |
| Hide Leggings | 18 Hide + 12 Fiber + 3 Bone | 2.5 |
| Hide Gloves | 8 Hide + 6 Fiber | 1.0 |
| Hide Boots | 10 Hide + 8 Fiber + 2 Bone | 1.5 |
| **Set** | **73 Hide + 49 Fiber + 11 Bone** | **10.0** |

**Fur-Lined upgrade** — applied in place, insulation only, no reduction change:
Cap 8 Fur → Chest 16 → Legs 12 → Gloves 5 → Boots 6 = **47 Fur**, +1.5 weight total.

**Metal — Smithing Bench, no Binding Paste**

| Piece | Recipe | Weight |
|---|---|---|
| Metal Helm | 8 RM + 4 Hide + 3 Fiber | 3.5 |
| Metal Chestplate | 16 RM + 8 Hide + 5 Fiber | 8.0 |
| Metal Greaves | 12 RM + 6 Hide + 4 Fiber | 5.5 |
| Metal Gauntlets | 6 RM + 3 Hide + 2 Fiber | 2.5 |
| Metal Boots | 7 RM + 4 Hide + 3 Fiber | 3.5 |
| **Set** | **49 RM + 25 Hide + 17 Fiber** | **23.0** |

**Durability:** Hide 250, Metal 500 per piece. Hide repairs from inventory; Metal requires
the Smithing Bench. 49 Refined Metal = 98 Metal Ore = ~78 weight of raw ore — a full metal
set is a genuine mid-game project, roughly six swords' worth of metal.

> **Bone and Fur were dead resources.** Both are in the locked raw registry and appeared in
> **zero recipes** anywhere in the source documents. Bone now reinforces Hide armor; Fur
> drives the insulation line.

## 7. Temperature and exposure — PROPOSED

```
Raw = BiomeTemp + Weather + TimeOfDay + Wetness + WaterDepth + ThermalSource

if      (Raw < 10)  Effective = min(Raw + ColdInsulation + Shelter + Food, 10)
else if (Raw > 25)  Effective = max(Raw - HeatInsulation - Shelter - Food, 25)
else                Effective = Raw
```

**Comfort band: 10 °C to 25 °C.** Insulation may never overshoot into the opposite
condition.

### Biome temperature

```
BiomeTemperatureC = SeaLevelBaseC − (AltitudeMeters / 1000) × LapseRateC
Dwarven Highlands: SeaLevelBaseC = 16.0, LapseRateC = 9.0
```

| Band | Altitude | Base temp |
|---|---|---|
| DH-E1 | 0–350 m | 16.0 → 12.9 °C |
| DH-E2 | 300–700 m | 13.3 → 9.7 |
| DH-E3 | 650–1,150 m | 10.2 → 5.6 |
| DH-E4 | 1,100–1,750 m | 6.1 → 0.3 |
| DH-E5 | 1,700–2,300 m | 0.7 → −4.7 |
| DH-E6 | 2,300–2,900 m | −4.7 → −10.1 |

> **V-02:** the Highrock master map places Highrock at 900–2,100 m against the bible's
> DH-E3 650–1,150 m. Under this model that is the difference between a mild quarry and a
> near-freezing one. **This spec uses the bible's bands**, which the Visual Authority Rule
> already supports.

### Modifiers

**Day cycle: 60 real minutes → 40 day, 20 night. PROPOSED; no document specifies it.**

| Phase | Mod | Weather | Mod | Wetness / Water | Mod |
|---|---|---|---|---|---|
| Midday | +4 | Clear | 0 | Dry | 0 |
| Day | +2 | Overcast / cloud | −2 | Damp | −3 |
| Dusk | 0 | Mist / fog / dampness | −3 | Soaked | −7 |
| Dawn | −3 | Light rain | −4 | Surface water | −4 |
| Night | −6 | Frost | −5 | Deep water | −8 |
| Deep night | −9 | Heavy rain / light snow | −6 | Cold tributaries, falls | −12 |
| | | Wind scouring / ridge cloud | −4 | | |
| | | Heavy snow | −9 | | |
| | | Frostward Front | −11 | | |
| | | Crown Storm | −13 | | |
| | | Thermal venting | +8 | | |

Wetness decays Soaked → Damp → Dry over ~90 s; ~25 s near fire.

**Shelter and fire:** enclosed structure +6 · roof only +3 · campfire +12 (6 m) ·
Basic Forge +10 (6 m) · Clay Cooking Pot +7 (4 m) · torch +3 (self) ·
**combined cap +18** · Cooked Meat +3 for 5 min · hot meal +6 for 8 min ·
**Yeti Sheltering Fur +14, non-stacking, may lift at most 2 stages.**

### Insulation by armor

| Tier | Cold | Heat |
|---|---|---|
| Fiber Clothing | 4 | 2 |
| Hide | 12 | 3 |
| Fur-Lined Hide | 22 | −2 |
| Metal | 6 | −4 |

### Severity bands

| Effective | Stage | Stamina regen | Food/Water drain | Max stamina | Health |
|---|---|---|---|---|---|
| 4 → 10 | Chilled | −10% | Food +10% | — | — |
| −2 → 4 | Cold | −25% | Food +20% | — | — |
| −10 → −2 | Severe Cold | −45% | Food +40% | −15% | −0.15/s |
| below −10 | Freezing | −65% | Food +60% | −30% | −0.40/s |
| 25 → 32 | Warm | — | Water +25% | — | — |
| 32 → 40 | Hot | −20% | Water +60% | — | — |
| 40 → 50 | Severe Heat | −40% | Water +100% | −15% | −0.20/s |
| above 50 | Scorching | −60% | Water +150% | −30% | −0.50/s |

**Time to death:** Severe Cold 11.1 min · Freezing 4.2 min · Severe Heat 8.3 min ·
Scorching 3.3 min.

**Response rate:** body state approaches effective temperature at 2.0 °C/s. Stage entry
requires 5 s sustained. Stages step one at a time. Recovering from Freezing in a fire-warmed
shelter takes ~12–15 s. **No stage removes player control.**

### The core tension — Crown Summit, night, heavy snow, 1,900 m (Raw = −20.1 °C)

| Loadout | Effective | Stage |
|---|---|---|
| Naked | −20.1 | Freezing — dead in 4.2 min |
| Hide | −8.1 | Severe Cold |
| Fur-Lined Hide | 1.9 | Cold — survivable |
| **Metal armor** | **−14.1** | **Freezing — dead in 4.2 min** |
| Fur-Lined + Yeti aura | 10.0 | Comfortable |

> **The best combat armor in the game is a death sentence on the summit.** A metal-armored
> raiding party attacking Crown Summit brings a Yeti, builds fires along the route, or dies
> to the mountain. **This is why temperature insulation is not an investable stat.**

## 8. Damage channels and resistances — PROPOSED

Resistance is a **multiplier**. Ceiling 2.50 → floor 0.25 — **nothing is ever immune.**

```
Final = BaseDamage
      × ChannelResistance              // clamped 0.25 – 2.50
      × (1 - ArmorReduction)           // physical: full value
      × (1 - ArmorReduction * 0.5)     // explosive: half value
      × RadiusFalloff                  // explosives only
```

> **C-28: implement the field as `DamageTakenMultiplier`.** A value of 2.20 means *more*
> damage taken. The document's "resistance" wording is inverted relative to convention and
> will otherwise ship as a bug.

**Full Metal set: fire resistance ×1.15** (partial ×1.08) — metal conducts, consistent with
its negative heat insulation.

### Status effects

| Effect | Channel | Rate | Duration | Removed by |
|---|---|---|---|---|
| Burn | Fire | 4/s | 8 s | Water → Soaked → expiry |
| Chill | Cold | 2/s | 6 s | Fire within 6 m → shelter → expiry |
| Poison | Poison | 3/s | 12 s | Medicinal Herbs → expiry |
| Bleed | Physical | 5/s | 5 s | Any healing → expiry |

**Diminishing returns:** reapplying the same effect within 30 s grants 70% of the previous
duration, compounding. This implements the locked CC rule without a separate immunity
system.

### Creature resistances

| Species | Physical | Fire | Cold | Poison | Explosive |
|---|---|---|---|---|---|
| Mountain Hare | 1.00 | 1.00 | 0.90 | 1.20 | 1.00 |
| Highland Deer *(see C-23)* | 1.00 | 1.00 | 0.90 | 1.10 | 1.00 |
| Mountain Wolf | 1.00 | 1.10 | 0.80 | 1.00 | 1.00 |
| Regular Boar | 1.00 | 1.00 | 0.95 | 0.90 | 1.00 |
| Rock Lizard | 0.85 | 0.80 | 1.20 | 0.90 | 1.00 |
| Giant Mountain Goat | 0.95 | 1.00 | 0.70 | 1.00 | 1.00 |
| Giant Eagle | 1.10 | 1.00 | 0.85 | 1.00 | 1.20 |
| Forge Boar | 0.90 | 0.60 | 1.00 | 0.90 | 1.00 |
| Armored Ram | 0.75 | 1.00 | 0.85 | 1.00 | 1.10 |
| Dwarven Cave Bear | 0.85 | 1.00 | 0.75 | 0.95 | 1.00 |
| Cyclops (wild) | 0.80 | 0.85 | 1.00 | 1.00 | 1.00 |
| Minotaur | 0.80 | 1.00 | 1.00 | 1.00 | 1.10 |
| Cyclops (companion) | 0.75 | 0.85 | 1.00 | 1.00 | 1.00 |
| Troll | 0.85 | **2.20** | 0.90 | 0.70 | 1.00 |
| Frostward Yeti | 0.85 | **1.60** | 0.30 | 1.00 | 1.00 |
| Tree Ent | 0.70 | **2.40** | 1.00 | 0.60 | 1.20 |

**The Dwarven Cave Bear intentionally has no exploitable weakness.** The answer is
preparation, terrain, ranged pressure, or a group — not a damage type.

**Troll fire rules** (the bible implemented verbatim): fire resistance 2.20× · burn duration
capped at **10 s max** regardless of reapplication · repeat application 70% of previous
duration within 30 s · **8 s post-extinguish window at 0.50×** · regeneration fully
suppressed while burning. A Fire Flask deals 45 + 32 burn = 77 base → **169 against a
Troll.** A level-1 Troll (800 HP) falls to ~5 flasks; level-100 (~1,080) to ~7. The
post-extinguish window means continuous flask-dumping wastes half of them — **spaced
application beats spam.**

**Tree Ent, Rooted Stand:** grants ×0.75 fire resistance while active (net 1.80×), so
rooting is a defensive choice rather than a death sentence.

## 9. Creature and companion stats — PROPOSED

### Wild creatures, level 1

| Species | Health | ×Player | Melee | Cadence | Stamina | Speed |
|---|---|---|---|---|---|---|
| Mountain Hare | 30 | 0.3× | 2 | 1.5 s | 120 | 1.30× |
| Highland Deer *(C-23)* | 90 | 0.9× | 6 | 2.0 s | 140 | 1.20× |
| Rock Lizard | 110 | 1.1× | 14 | 1.8 s | 130 | 0.90× |
| Mountain Wolf | 130 | 1.3× | 18 | 1.8 s | 150 | 1.25× |
| Regular Boar | 140 | 1.4× | 18 | 2.0 s | 100 | 1.00× |
| Giant Eagle | 160 | 1.6× | 28 | 2.0 s | 140 | flight |
| Giant Mountain Goat | 180 | 1.8× | 12 | 2.2 s | 160 | 0.95× |
| Forge Boar | 220 | 2.2× | 26 | 2.0 s | 110 | 1.00× |
| Armored Ram | 260 | 2.6× | 30 / **55 charge** | 2.2 s | 120 | 1.05× |
| Dwarven Cave Bear | 400 | 4.0× | 45 | 2.4 s | 120 | 1.10× |
| Cyclops (wild) | 900 | 9.0× | 80 | 2.8 s | 150 | 0.85× |

### Companions, level 1

| Companion | Health | ×Player | Melee | Cadence | Stamina | Speed |
|---|---|---|---|---|---|---|
| Frostward Yeti | 600 | 6× | 50 | 2.4 s | 200 | 1.00× |
| Minotaur | 650 | 6.5× | 55 | 2.2 s | 180 | 1.05× |
| Troll | 800 | 8× | 60 | 2.6 s | 160 | 0.95× |
| Cyclops | 900 | 9× | 70 | 2.8 s | 170 | 0.85× |
| Tree Ent | 1,200 | 12× | 45 | 3.0 s | 140 | 0.70× |

**Balance-law audit — Minotaur at level 100 (~1,090 HP):** one player with a Metal Sword
(~35 DPS) takes ~31 s; three players ~10 s. Solo is possible with preparation and terrain;
a group is comfortable. The Submission Bond requires reducing it to ~20% health — ~872
damage over ~25 s while it returns 55 per swing. **Difficulty comes from surviving the
encounter, exactly as the bible specifies.**

## 10. Structures, siege, and explosives — PROPOSED, P4+

### Structure health and resistance

| Tier | Health | Fire | Concussive | Kinetic |
|---|---|---|---|---|
| Temporary | 200 | 2.00× | 1.00× | 1.50× |
| Timber | 800 | 1.80× | 1.00× | 1.20× |
| Masonry | 2,400 | 0.40× | 1.00× | 1.10× |
| Granite Masonry | 3,000 | 0.30× | 0.85× | 1.00× |
| Forged Metal | 6,000 | 0.50× | 1.00× | 0.70× |

**Burn wood, blast stone, batter metal.** Worldforged has no row — it is not craftable.

**Structure damage from weapons:** Unarmed 1 → Stone tools 8 → Metal weapons 12 →
**Metal Hammer 40.**

### Blasting Powder — APPROVED

| Field | Value |
|---|---|
| Recipe | 3 Coal + 2 Salt + 1 Bindroot Sap → 1 |
| Station | Mortar and Pestle |
| Weight / Stack | 0.15 / 100 |

The July 29 Salt upgrade in the Dwarven Highlands (Limited → Common) is what makes this
economy viable in the first region.

### Explosives

| Device | Structure dmg | Creature dmg | Type | Radius | Station | Recipe | Weight |
|---|---|---|---|---|---|---|---|
| Fire Flask | 150 + burn | 45 + Burn | Fire | 3 m | Camp | 2 Clay + 3 Coal + 4 Fiber | 0.8 |
| Blasting Charge | 900 | 120 | Concussive | 4 m | Workbench | 6 BPowder + 4 Fiber + 2 Clay | 2.5 |
| Demolition Charge | 2,600 | 220 | Concussive | 5 m | Smithing | 18 BPowder + 6 RM + 4 BPaste | 6.0 |
| Siege Charge | 6,500 | 400 | Concussive | 6 m | Smithing | 45 BPowder + 15 RM + 10 BPaste | 14.0 |
| Smoke Flask | — | — | — | 8 m, 20 s | Camp | 2 Clay + 2 Coal + 6 Fiber | 0.6 |

Fire Flask burn: 8/s for 12 s to structures → **322 effective against Timber.** Radius
falloff linear to 40% at edge.

### Fuse and counterplay — Siege Charge fuse APPROVED

| Device | Placement | Fuse | Device HP |
|---|---|---|---|
| Blasting Charge | 2.0 s | 8 s | 60 |
| Demolition Charge | 3.0 s | 9 s | 120 |
| Siege Charge | 4.5 s | **10 s** | **140** |

Device health was reduced from 200 to 140 alongside the shortened fuse. At 200 HP a defender
needs 6.3 s of uninterrupted attacking inside a 10 s window — effectively uncontestable. At
140 it is 4.5 s attacking, leaving 5.5 s for reaction and travel. **If raids feel
uncontestable in playtest, lower device health further rather than extending the fuse.**

During the fuse the device is visible with a distinct silhouette, audible within 20 m,
highlighted to the targeted structure's owning clan, and destructible by any damage source.

### Tier-matched breaching

| | Timber 800 | Masonry 2,400 | Granite 3,000 | Forged Metal 6,000 |
|---|---|---|---|---|
| Fire Flask | 3 | 25 | 42 | 30 |
| Blasting Charge | 1 | 3 | 4 | 7 |
| Demolition Charge | 1 | 1 | **2** | 3 |
| Siege Charge | 1 | 1 | 1 | 1 |

**Granite forces a second Demolition Charge** — 2,600 × 0.85 = 2,210 against 3,000 health.
A 25% health increase doubles the raid cost. **That is where the Granite Reinforcement Kit
earns its price.**

**Explosives are deliberately wasted on Timber.** A Metal Hammer breaches it in ~24 s for
free — 40 damage × 20 hits × 1.2 s. **P3-008 can therefore pass on Timber bases with no
explosive economy implemented.**

One Siege Charge = ~79 weight of raw materials (135 Coal, 90 Salt, 65 Bindroot, 30 Clay,
30 Metal Ore) for a single wall. **Raiding a metal base is an expedition.**

### Siege engines

| Engine | Damage | Range | Reload | Crew | Cost |
|---|---|---|---|---|---|
| Ballista | 400 structure / 180 creature | 80 m flat | 8 s | 1 | 60 Wood + 20 RM + 8 BPaste |
| Catapult | 600 in 4 m | 40–120 m arc | 12 s | 1 | 120 Wood + 40 RM + 15 BPaste + 30 Stone |
| Battering Ram | 800 | adjacent | 6 s | 2 players or 1 large creature | 90 Hardwood + 35 RM + 12 BPaste |

The Ballista is anti-creature first — 6 bolts kill a level-100 Minotaur. The Catapult cannot
defend itself below 40 m and needs escorts. The Battering Ram requires two players or a
companion, making solo metal-tier raiding impractical.

### Defense

Reinforced Gate (tier health ×1.5, + 8 Binding Paste) · Arrow Slit (15 Stone + 4 BPaste) ·
Spike Barricade (30 Wood + 12 Fiber, 25 damage + 40% slow for 2 s) · Ballista Emplacement.

**Automated turrets remain deferred. Defense is manual-only.** Intended loop: companion
defends → ballista counters companion → infantry escorts ballista.

## 11. Cross-system verification

Re-run these after any tuning change.

| Check | Result |
|---|---|
| 25 points Health = 300 HP | Matches the "developed player" figure |
| Metal Sword 32 through 45% armor = 17.6 | 300 ÷ 17.6 = 17.0 hits |
| Full Metal set 23 weight + sword + shield + pick = 36 | Player hits the 50% weight threshold after ~35 Stone |
| 49 RM metal set = 98 Metal Ore = 78.4 weight | ~1 Goat haul or 2 player trips |
| Siege Charge 79 weight raw for one wall | Under base capacity 100 |
| Metal Hammer 40 vs Timber 800 = 20 hits @ 1.2 s = 24 s | P3-008 raid loop viable without explosives |
| Fire Flask 77 base × Troll 2.20 = 169 | 800 HP Troll ÷ 169 = 4.7 flasks |
| Minotaur L100 1,090 HP ÷ 35 DPS = 31 s solo, 10 s for three | Balance law satisfied |
| Fur-Lined Hide 22 insulation at Crown Summit raw −20.1 = 1.9 | Cold stage, survivable |
| Metal 6 insulation at the same location = −14.1 | Freezing, 4.2 min |
| Water 41.7 min vs 60 min day | ~1.4 drinks per day |
| Food 66.7 min vs 60 min day | ~0.9 meals per day |

## 12. Combat baseline

| Parameter | Starting value |
|---|---|
| Friendly fire | Server setting; off during initial systems tests unless a PvP test requires it |
| Death inventory | Drop eligible inventory into a persistent loot bag |
| Respawn | Protected sectors and valid owned bedrolls |

> **Do not treat "fresh spawn 100 HP" as the typical player.** It describes roughly the
> first twenty minutes.
