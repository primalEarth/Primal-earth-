PRIMAL EARTH Ã GAMEPLAY SYSTEMS ADDENDUM
For:
 Claude Code 
Companion to:
 
PRIMAL_EARTH_MASTER_HANDOFF.md
 
Compiled:
 August 2026
0. WHAT THIS DOCUMENT IS
The Master Handoff consolidates what the approved bibles 
say
. This document supplies what
they 
do not contain
.
Six systems are named across the source bibles but were never given a single number: player
progression and XP, weapon damage, armor, temperature thresholds, damage resistances, and
siege. Three companion bibles define a Ãhard counterÃ that had no mechanical existence. Every
Ãdeveloped playerÃ figure was unverifiable because no XP curve existed.
All of it is derived from project-internal locked values
 Ã player health 100, stamina 100 with
12/s drain and 18/s regen, weight 100 with the locked 50/70/85/100/125% thresholds, the 3 m
building grid, the locked tool-bias table, crafting costs, item weights, and the universal creature
upgrade rates. No external balance tables were referenced, per Master Vision ÂS.0.4 and the
Master Blueprint originality policy.
0.1 Authority position
This document sits at 
rank 3
 in the Master Vision ÂS.0.1 stack Ã a global system specification. It
does not override any existing bible. Where it appears to conflict with a source bible, 
the bible
wins and the conflict must be reported
, per ÂS.0.2.
0.2 Status legend
Marker
Meaning
APPROVED
Explicitly ruled on by the product owner. Implement as written.
PROPOSED
Derived and internally consistent, but not yet approved. Implement as data,
expose in debug UI, do not treat as final.
BLOCKED
Cannot be implemented until a listed dependency is resolved.
Every 
 value must ship as 
UDeveloperSettings
 or a Data Asset. 
None may be hardcoded.
0.3 Product-owner decisions on record
Decision
Ruling
Global Resources bible
revision
July 29 (Copy B) is authoritative.
 Cooked Meat, Preserved
Meat, Metal Hammer restored as omissions
30Â deg rotation step
Legitimate.
 DH ÂS.15 is an incomplete enumeration; 30Â deg serves
triangle, radial, and hexagonal layouts
World map variant
Atlantean Isle is official. Worldscar is dead
Blasting Powder as a new
processed resource
 Approved
 Ã add to the locked registry
Offline raiding
 Permitted
 Ã structures are raidable regardless of owner
presence
Siege Charge fuse
 10 seconds
 (reduced from proposed 14)
Dwarf cold resistance
Not approved.
 Do not implement
PART A Ã PLAYER PROGRESSION 
A.1 Level cap
Player maximum level: 100
, mirroring the creature cap. Players receive no 120 path Ã that
remains a creature-specific reward for natural level-100 acquisition.
An Apex companion at 120 is individually stronger than a maxed player. This is correct: the
balance law requires that no companion 
replace a coordinated group
, not that it be weaker than
one person.
A.2 XP curve
XPToNextLevel(L) = 10 
!
 L^1.8
Level
Cumulative XP
Hours at ~4,860 XP/hr
10
1,675
0.3
25
29,250
6
50
203,570
42
75
635,710
131
100
1,386,000
285
A.3 XP sources
Action
XP
Action
XP
Standard node
8
Small creature
35
Large node
15
Medium creature
90
Rich node
25
Large creature
250
Standard tree
10
Apex creature
700
Mature / Ancient tree
18 / 30
Wild Cyclops
1,800
Small gather
3
Player kill
300
Primitive craft
5
Animal tame
1,500
Starter equipment
12
Humanoid recruit
5,000
Crafting station
35
Landmark discovered
800
Basic metal item
60
Sealed entrance
1,200
First craft of a recipe
!
3 one-time
District first entry
2,000
Timber / Masonry piece
8 / 18
Granite / Metal piece
30 / 40
Temporary piece
4
Passive survival
2 per 30 s
A.4 Stat investment
1 point per level 
"
 99 points total 
"
 hard cap of 25 points in any single stat.
Stat
Per point
At 25 cap
Base
Max
Health
+8
+200
100
300
Stamina
+8
+200
100
300
Weight
+10 (LOCKED)
+250
100
350
Melee Power
+2%
+50%
Ã
!
1.50
Crafting Speed
+3%
+75%
Ã
!
1.75
Oxygen
+10
+250
100
350
Food Efficiency
"
4% drain
floor 32%
0.025/s
min 0.008/s
Water Efficiency
"
4% drain
floor 32%
0.040/s
min 0.012/s
The 25-point cap forces every player across at least four stats. WeightÃs locked +10 stays
marginally the most efficient point.
A.5 Deliberately NOT investable
Excluded
Reason
Movement
speed
Creature speed is hard-capped at +10% so nothing is unescapable. Investable
player speed makes disengagement impossible
Temperature
insulation
Would destroy the armor tradeoff in Part D. Insulation comes from gear, shelter,
fire, food, and companions Ã never from levels
A.6 Death, respec, sharing
Rule
Value
Death
No XP or level loss
 Ã the death bag is punishment enough
Respec
Full redistribution at a Smithing Bench, material cost, real-time
cooldown, server-configurable
Group XP
Allies within 50 m each receive 
100%
 of kill XP, no split
Companion kill, player dealt
damage
Owner receives 
100%
Companion solo kill, owner
within 50 m
Owner receives 
60%
Companion solo kill, owner
beyond 50 m
Owner receives 
0%
PART B Ã COMBAT 
B.1 Attack cadence and stamina
Attack
Wind-up
Active
Recovery
Cycle
Stamina
Light
0.25 s
0.15 s
0.50 s
0.90 s
6
Heavy
0.60 s
0.20 s
1.00 s
1.80 s
14
Thrust
0.35 s
0.15 s
0.60 s
1.10 s
8
Sweep
0.50 s
0.25 s
0.85 s
1.60 s
12
Bow
0.90 s
Ã
0.50 s
1.40 s
5
Shield bash
0.30 s
0.15 s
0.75 s
1.20 s
10
100 stamina Ã 6 = ~16 light swings before empty. 
Heavy attack = 1.85
!
 damage
 at 1.8 s and
14 stamina.
B.2 Weapon damage
Weapon
Damage
Reach
Cycle
Stamina
Unarmed
5
120 cm
0.75 s
4
Primitive Sickle
9
150 cm
0.85 s
5
Stone Pick
11
150 cm
1.00 s
7
Flint Knife
12
120 cm
0.70 s
4
Stone Axe
14
165 cm
1.00 s
7
Wooden Club
16
165 cm
1.05 s
8
Stone Spear
18
270 cm
1.10 s
8
Primitive Bow
20
ranged
1.40 s
5
Metal Sickle
14
150 cm
0.85 s
5
Metal Pick
18
150 cm
1.00 s
7
Metal Knife
20
120 cm
0.70 s
4
Metal Axe
24
165 cm
1.00 s
7
Metal Hammer
26
165 cm
1.20 s
9
Metal Sword
32
180 cm
0.90 s
6
Metal Shield bash
8
120 cm
1.20 s
10
Tool-versus-weapon separation preserved:
 Metal Axe fights at 75% of a sword, Metal Pick at
56%. No tool is the best weapon; no weapon is the best tool.
B.3 Harvest damage and node health
Tool
Harvest damage
Node
Health
Hands
8
Common / Flint Rock
150
Stone / Flint tools
25
Metal-Bearing Rock
220
Metal tools
40
Coal Deposit
200
Clay / Salt Deposit
120 / 140
Standard tree
200
Fiber / berry / herb
40
Bone pile
90
Multiplied by the 
locked tool-bias table
, not replacing it. Node size multipliers (0.55 / 1.00 /
1.80 / 2.50) are already locked. The Dwarf mining bonus applies to 
yield only
, never node
damage.
B.4 Fall damage and swim
FallDamage = max(0, (fall_cm 
"
 300) / 10)
Free below 3 m (one wall height) 
#
 ~30 at 6 m 
#
 lethal above ~13 m.
Swim 220 cm/s surface, 320 sprint, 16/s stamina, swim state above 150 cm depth, ford below
120 cm.
B.5 Movement degradation by weight band
Band
Walk
Sprint
Jump
Stamina drain
Eff. sprint
Sprint distance
0Ã50%
1.00
!
1.00
!
full
1.00
!
650
54.2 m
50Ã70%
0.92
!
0.90
!
0.90
!
1.15
!
585
42.4 m
70Ã85%
0.80
!
0.75
!
0.75
!
1.35
!
488
30.1 m
85Ã100%
0.60
!
none
none
1.60
!
Ã
Ã
100Ã125%
0
none
none
Ã
Ã
Ã
At 100Ã125% implement as 
movement-lock, not input-lock
 Ã inventory, crafting, transfer, and
dropping remain available.
B.6 Health regeneration
0.5 HP/s while Food > 50, suppressed 5 s after damage and when Food 
$
 25 or Water 
$
 25.
PART C Ã ARMOR 
C.1 Slots and reduction
Five slots. Fiber Clothing Set is retained unchanged as a one-piece starter garment occupying
Chest and Legs.
Tier
Head
Chest
Legs
Hands
Feet
Set
Fiber Clothing
Ã
5%
3%
Ã
Ã
8%
Hide
5%
9%
6%
3%
2%
25%
Metal
9%
16%
11%
5%
4%
45%
Hard cap on all combined sources: 75%.
 No separate movement penalty Ã the weight
system already charges for heavy armor.
C.2 Recipes
Hide Ã Primitive Workbench
Piece
Recipe
Weight
Hide Cap
12 Hide + 8 Fiber + 2 Bone
1.5
Hide Chestpiece
25 Hide + 15 Fiber + 4 Bone
3.5
Hide Leggings
18 Hide + 12 Fiber + 3 Bone
2.5
Hide Gloves
8 Hide + 6 Fiber
1.0
Hide Boots
10 Hide + 8 Fiber + 2 Bone
1.5
Set
73 Hide + 49 Fiber + 11 Bone
10.0
Fur-Lined upgrade Ã applied in place, insulation only, no reduction change
 Cap 8 Fur 
#
Chest 16 
#
 Legs 12 
#
 Gloves 5 
#
 Boots 6 = 
47 Fur
, +1.5 weight total.
Metal Ã Smithing Bench, no Binding Paste
Piece
Recipe
Weight
Metal Helm
8 RM + 4 Hide + 3 Fiber
3.5
Metal Chestplate
16 RM + 8 Hide + 5 Fiber
8.0
Metal Greaves
12 RM + 6 Hide + 4 Fiber
5.5
Metal Gauntlets
6 RM + 3 Hide + 2 Fiber
2.5
Metal Boots
7 RM + 4 Hide + 3 Fiber
3.5
Set
49 RM + 25 Hide + 17 Fiber
23.0
Durability: Hide 250, Metal 500 per piece. Hide repairs from inventory; Metal requires the
Smithing Bench.
49 Refined Metal = 98 Metal Ore = ~78 weight of raw ore.
 A full metal set is a genuine mid-
game project, roughly six swordsÃ worth of metal.
C.3 Two dead resources rescued
Bone
 and 
Fur
 are both in the locked raw registry and appeared in 
zero recipes
 anywhere in the
source documents. Bone now reinforces Hide armor; Fur drives the insulation line.
PART D Ã TEMPERATURE AND EXPOSURE 
D.1 Formula and order of operations
Raw = BiomeTemp + Weather + TimeOfDay + Wetness + WaterDepth + ThermalSource
if (Raw < 10)        Effective = min(Raw + ColdInsulation + Shelter + Food, 10)
else if (Raw > 25)   Effective = max(Raw - HeatInsulation - Shelter - Food, 25)
else                 Effective = Raw
Insulation may never overshoot into the opposite condition. Negative heat insulation (metal)
correctly raises effective temperature on the heat side.
D.2 Biome temperature
BiomeTemperatureC = SeaLevelBaseC 
"
 (AltitudeMeters / 1000) 
!
 LapseRateC
Dwarven Highlands: SeaLevelBaseC = 16.0, LapseRateC = 9.0
Band
Altitude
Base temp
DH-E1
0Ã350 m
16.0 
%
 12.9 Â degC
DH-E2
300Ã700 m
13.3 
%
 9.7
DH-E3
650Ã1,150 m
10.2 
%
 5.6
DH-E4
1,100Ã1,750 m
6.1 
%
 0.3
DH-E5
1,700Ã2,300 m
0.7 
%
 
"
4.7
DH-E6
2,300Ã2,900 m
"
4.7 
%
 
"
10.1
 
Blocked by conflict V-02.
 The Highrock master map places Highrock at 900Ã2,100 m
against the bibleÃs 650Ã1,150 m. Under this model that is the difference between a mild quarry
and a near-freezing one. 
This spec uses the bibleÃs bands.
D.3 Modifiers
Day cycle: 60 real minutes Ã 40 day, 20 night.
 
 Proposed; no document specifies it.
Phase
Mod
Weather
Mod
Wetness / Water
Mod
Midday
+4
Clear
0
Dry
0
Day
+2
Overcast / cloud
"
2
Damp
"
3
Dusk
0
Mist / fog / dampness
"
3
Soaked
"
7
Dawn
"
3
Light rain
"
4
Surface water
"
4
Night
"
6
Frost
"
5
Deep water
"
8
Deep
night
"
9
Heavy rain / light snow
"
6
Cold tributaries,
falls
#
12
Wind scouring / ridge
cloud
"
4
Heavy snow
"
9
Frostward Front
"
11
Crown Storm
"
13
Thermal venting
+8
Wetness decays Soaked 
%
 Damp 
%
 Dry over ~90 s; ~25 s near fire.
Shelter and fire:
 enclosed structure +6 
#
 roof only +3 
#
 campfire +12 (6 m) 
#
 Basic Forge +10 (6
m) 
#
 Clay Cooking Pot +7 (4 m) 
#
 torch +3 (self) 
#
 
combined cap +18
 
#
 Cooked Meat +3 for 5
min 
#
 hot meal +6 for 8 min 
#
 
Yeti Sheltering Fur +14, non-stacking, may lift at most 2
stages.
D.4 Insulation by armor
Tier
Cold
Heat
Fiber Clothing
4
2
Hide
12
3
Fur-Lined Hide
22
"
2
Metal
6
#
4
D.5 Severity bands
Comfort: 10 Â degC to 25 Â degC.
Effective
Stage
Stamina regen
Food/Water drain
Max stamina
Health
4 
%
 10
Chilled
"
10%
Food +10%
Ã
Ã
"
2 
%
 4
Cold
"
25%
Food +20%
Ã
Ã
"
10 
%
 
"
2
Severe Cold
"
45%
Food +40%
"
15%
"
0.15/s
below 
"
10
Freezing
"
65%
Food +60%
"
30%
#
0.40/s
25 
%
 32
Warm
Ã
Water +25%
Ã
Ã
32 
%
 40
Hot
"
20%
Water +60%
Ã
Ã
40 
%
 50
Severe Heat
"
40%
Water +100%
"
15%
"
0.20/s
above 50
Scorching
"
60%
Water +150%
"
30%
#
0.50/s
Time to death: Severe Cold 11.1 min 
#
 Freezing 4.2 min 
#
 Severe Heat 8.3 min 
#
 Scorching 3.3
min.
Response rate:
 body state approaches effective temperature at 2.0 Â degC/s. Stage entry requires
5 s sustained. Stages step one at a time. Recovering from Freezing in a fire-warmed shelter
takes ~12Ã15 s. 
No stage removes player control.
D.6 The core tension Ã Crown Summit at night, heavy snow, 1,900
m
Raw = 
"
20.1 Â degC
Loadout
Effective
Stage
Naked
"
20.1
Freezing Ã dead in 4.2 min
Hide
"
8.1
Severe Cold
Fur-Lined Hide
1.9
Cold Ã survivable
Metal armor
#
14.1
Freezing Ã dead in 4.2 min
Fur-Lined + Yeti aura
10.0
Comfortable
The best combat armor in the game is a death sentence on the summit.
 A metal-armored
raiding party attacking Crown Summit brings a Yeti, builds fires along the route, or dies to the
mountain. This is why temperature insulation is not an investable stat.
PART E Ã DAMAGE CHANNELS AND RESISTANCES 
E.1 Model
Resistance is a 
multiplier
. Ceiling 2.50
!
 
#
 floor 
0.25
!
 Ã nothing is ever immune.
Final = BaseDamage
      
!
 ChannelResistance              // clamped 0.25 Ã 2.50
      
!
 (1 - ArmorReduction)           // physical: full value
      
!
 (1 - ArmorReduction * 0.5)     // explosive: half value
      
!
 RadiusFalloff                  // explosives only
Armor protects against physical fully, explosive at half, and nothing else.
 Metal plate does
not stop a Fire Flask or a poison bite. 
Full Metal set: fire resistance 
!
1.15
 (partial 
!
1.08) Ã
metal conducts, consistent with its negative heat insulation.
E.2 Status effects
Effect
Channel
Rate
Duration
Removed by
Burn
Fire
4/s
8 s
Water 
#
 Soaked 
#
 expiry
Chill
Cold
2/s
6 s
Fire within 6 m 
#
 shelter 
#
 expiry
Poison
Poison
3/s
12 s
Medicinal Herbs 
#
 expiry
Bleed
Physical
5/s
5 s
Any healing 
#
 expiry
Diminishing returns:
 reapplying the same effect within 30 s grants 70% of the previous
duration, compounding. This implements the locked CC rule without a separate immunity
system.
E.3 Creature resistances
Species
Physical
Fire
Cold
Poison
Explosive
Mountain Hare
1.00
1.00
0.90
1.20
1.00
Highland Deer
1.00
1.00
0.90
1.10
1.00
Mountain Wolf
1.00
1.10
0.80
1.00
1.00
Regular Boar
1.00
1.00
0.95
0.90
1.00
Rock Lizard
0.85
0.80
1.20
0.90
1.00
Giant Mountain Goat
0.95
1.00
0.70
1.00
1.00
Giant Eagle
1.10
1.00
0.85
1.00
1.20
Forge Boar
0.90
0.60
1.00
0.90
1.00
Armored Ram
0.75
1.00
0.85
1.00
1.10
Dwarven Cave Bear
0.85
1.00
0.75
0.95
1.00
Cyclops (wild)
0.80
0.85
1.00
1.00
1.00
Minotaur
0.80
1.00
1.00
1.00
1.10
Cyclops (companion)
0.75
0.85
1.00
1.00
1.00
Troll
0.85
2.20
0.90
0.70
1.00
Frostward Yeti
0.85
1.60
0.30
1.00
1.00
Tree Ent
0.70
2.40
1.00
0.60
1.20
The Dwarven Cave Bear intentionally has no exploitable weakness.
 The answer is
preparation, terrain, ranged pressure, or a group Ã not a damage type.
E.4 Troll fire rules Ã implementing the bible verbatim
Rule
Value
Fire resistance
2.20
!
Burn duration cap
10 s max
, regardless of reapplication
Repeat application
70% of previous duration within 30 s
Post-extinguish window
8 s at 0.50
!
 fire resistance
Regeneration
Fully suppressed while burning
A Fire Flask deals 45 + 32 burn = 77 base 
%
 
169 against a Troll.
 Level-1 Troll (800 HP) falls to
~5 flasks; level-100 (~1,080) to ~7. The post-extinguish window means continuous flask-
dumping wastes half of them Ã spaced application beats spam.
Tree Ent, Rooted Stand:
 grants 
!
0.75 fire resistance while active (net 1.80
!
), so rooting is a
defensive choice rather than a death sentence.
E.5 ExposureÃdamage interaction
A target in 
Severe Cold or Freezing takes 
!
1.25 cold-channel damage
. A target in 
Severe
Heat or Scorching takes 
!
1.25 fire-channel damage.
One direction only.
 Damage never pushes a target into an exposure stage, or a single attack
would override a carefully built insulation loadout. Temperature exposure
(
UMRTemperatureComponent
) and cold damage (
UMRStatusEffectComponent
) are separate
systems.
PART F Ã CREATURE AND COMPANION STATS 
F.1 Wild creatures Ã level 1
Species
Health
!
Player
Melee
Cadence
Stamina
Speed
Mountain Hare
30
0.3
!
2
1.5 s
120
1.30
!
Highland Deer
90
0.9
!
6
2.0 s
140
1.20
!
Rock Lizard
110
1.1
!
14
1.8 s
130
0.90
!
Mountain Wolf
130
1.3
!
18
1.8 s
150
1.25
!
Regular Boar
140
1.4
!
18
2.0 s
100
1.00
!
Giant Eagle
160
1.6
!
28
2.0 s
140
flight
Giant Mountain
Goat
180
1.8
!
12
2.2 s
160
0.95
!
Forge Boar
220
2.2
!
26
2.0 s
110
1.00
!
Armored Ram
260
2.6
!
30 / 
55
charge
2.2 s
120
1.05
!
Dwarven Cave Bear
400
4.0
!
45
2.4 s
120
1.10
!
Cyclops (wild)
900
9.0
!
80
2.8 s
150
0.85
!
F.2 Companions Ã level 1
Companion
Health
!
Player
Melee
Cadence
Stamina
Speed
Frostward Yeti
600
6
!
50
2.4 s
200
1.00
!
Minotaur
650
6.5
!
55
2.2 s
180
1.05
!
Troll
800
8
!
60
2.6 s
160
0.95
!
Cyclops
900
9
!
70
2.8 s
170
0.85
!
Tree Ent
1,200
12
!
45
3.0 s
140
0.70
!
F.3 Wild level scaling
Wild creatures receive 
(Level 
"
 1)
 server-generated allocations using the 
locked universal
upgrade rates
 Ã no separate formula. Practical multipliers at level 100: health-focused ~1.68
!
#
 balanced ~1.35
!
 
#
 combat-focused ~1.20
!
 health / ~1.45
!
 melee.
The movement speed hard cap of +10% is what keeps this sane
 Ã no creature ever
becomes unescapable.
F.4 Balance-law audit Ã Minotaur at level 100 (~1,090 HP)
Attacker
Time
One player, Metal Sword (~35 DPS)
~31 s
Three players
~10 s
Solo is possible with preparation and terrain; a group is comfortable. 
Submission Bond
requires reducing it to ~20% health Ã ~872 damage over ~25 s while it returns 55 per swing.
Difficulty comes from surviving the encounter, exactly as the bible specifies.
PART G Ã STRUCTURES, SIEGE, AND EXPLOSIVES
G.1 Structure health and resistance 
Tier
Health
Fire
Concussive
Kinetic
Temporary
200
2.00
!
1.00
!
1.50
!
Timber
800
1.80
!
1.00
!
1.20
!
Masonry
2,400
0.40
!
1.00
!
1.10
!
Granite Masonry
3,000
0.30
!
0.85
!
1.00
!
Forged Metal
6,000
0.50
!
1.00
!
0.70
!
Burn wood, blast stone, batter metal.
G.2 Structure damage 
Unarmed 1 
#
 Stone tools 8 
#
 Metal weapons 12 
#
 
Metal Hammer 40
G.3 Blasting Powder 
 APPROVED
Field
Value
Recipe
3 Coal + 2 Salt + 1 Bindroot Sap 
$
 1
Station
Mortar and Pestle
Weight / Stack
0.15 / 100
Add to the locked registry as the fourth processed item alongside Refined Metal, Binding Paste,
and Fertilizer. The July 29 Salt upgrade in the Dwarven Highlands (Limited 
%
 Common) is what
makes this economy viable in the first region.
G.4 Explosives 
Device
Structure
dmg
Creature
dmg
Type
Radius
Station
Recipe
Weight
Fire Flask
150 +
burn
45 +
Burn
Fire
3 m
Camp
2 Clay +
3 Coal +
4 Fiber
0.8
Blasting
Charge
900
120
Concussive
4 m
Workbench
6
BPowder
+ 4
Fiber + 2
Clay
2.5
Demolition
Charge
2,600
220
Concussive
5 m
Smithing
18
BPowder
+ 6 RM
+ 4
BPaste
6.0
Siege
Charge
6,500
400
Concussive
6 m
Smithing
45
BPowder
+ 15 RM
+ 10
BPaste
14.0
Smoke
Flask
Ã
Ã
Ã
8 m,
20 s
Camp
2 Clay +
2 Coal +
6 Fiber
0.6
Fire Flask burn: 8/s for 12 s to structures 
%
 
322 effective against Timber.
 Radius falloff linear
to 40% at edge.
G.5 Fuse and counterplay 
 APPROVED (Siege Charge)
Device
Placement
Fuse
Device HP
Blasting Charge
2.0 s
8 s
60
Demolition Charge
3.0 s
9 s
120
Siege Charge
4.5 s
10 s
140
Device health was reduced from 200 to 140 alongside the shortened fuse. At 200 HP a
defender needs 6.3 s of uninterrupted attacking inside a 10 s window Ã effectively
uncontestable. At 140 it is 4.5 s attacking, leaving 5.5 s for reaction and travel.
If raids feel uncontestable in playtest, lower device health further rather than extending
the fuse.
During the fuse the device is visible with a distinct silhouette, audible within 20 m, highlighted
to the targeted structureÃs owning clan, and destructible by any damage source.
G.6 Tier-matched breaching 
Timber 800
Masonry 2,400
Granite 3,000
Forged Metal 6,000
Fire Flask
3
25
42
30
Blasting Charge
1
3
4
7
Demolition Charge
1
1
2
3
Siege Charge
1
1
1
1
Granite forces a second Demolition Charge
 Ã 2,600 
!
 0.85 = 2,210 against 3,000 health. A
25% health increase doubles the raid cost. That is where the Granite Reinforcement Kit earns
its price.
Explosives are deliberately wasted on Timber.
 A Metal Hammer breaches it in ~24 s for free.
P3-008 can therefore pass on Timber bases with no explosive economy implemented.
One Siege Charge = ~79 weight of raw materials
 (135 Coal, 90 Salt, 65 Bindroot, 30 Clay, 30
Metal Ore) for a single wall. Raiding a metal base is an expedition.
G.7 Siege engines 
Engine
Damage
Range
Reload
Crew
Cost
Ballista
400 structure /
180 creature
80 m
flat
8 s
1
60 Wood + 20 RM + 8
BPaste
Catapult
600 in 4 m
40Ã120
m arc
12 s
1
120 Wood + 40 RM +
15 BPaste + 30 Stone
Battering
Ram
800
adjacent
6 s
2 players or 1
large
creature
90 Hardwood + 35
RM + 12 BPaste
Ballista is anti-creature first Ã 6 bolts kill a level-100 Minotaur. Catapult cannot defend itself
below 40 m and needs escorts. Battering Ram requires two players or a companion, making
solo metal-tier raiding impractical.
Cyclops Boulder Cast:
 350 structure / 65 creature, kinetic, 35 m, 12 s cooldown, 1.8 s
telegraphed wind-up, finite boulder ammunition. Seven casts to breach Masonry Ã a
supporting asset, never a replacement for engines.
G.8 Defense 
Reinforced Gate (tier health 
!
1.5, + 8 Binding Paste) 
#
 Arrow Slit (15 Stone + 4 BPaste) 
#
 Spike
Barricade (30 Wood + 12 Fiber, 25 damage + 40% slow for 2 s) 
#
 Ballista Emplacement.
Automated turrets remain deferred to the Titan tier.
 Defense is manual-only.
Intended loop: 
companion defends 
$
 ballista counters companion 
$
 infantry escorts
ballista.
G.9 Protection Ã non-negotiable
Explosives and siege may 
never
 damage terrain, protected landmark boulders, terrain
connectors, the six sealed entrance faÂades, any structure inside a 
Protection.*
 volume, or
water bodies.
Placement is rejected when inside a protected no-build volume, when the blast radius overlaps
a protected spawn corridor, when targeting own-clan structures without 
CanDemolish
, or when
the placer is inside a spawn or transition corridor.
Blast damage does not propagate through the support graph.
 A breach triggers normal
support recalculation and the existing 3Ã5 s localized collapse warning. Explosives are another
damage source into that system, never a bypass.
PART H Ã DH-VS1 UTILITY SPECIES 
Resolves conflict C-04.
 Full spec in 
DH_VS1_Utility_Role_GiantMountainGoat.md
.
VS1 roster:
 Mountain Hare (prey) 
#
 Mountain Wolf (predator) 
#
 
Giant Mountain Goat (utility)
Element
Value
Acquisition
Trust taming
 Ã no tranquillisers exist in any document
Preferred food
Berries 
#
 Medicinal Herbs 
#
 Fiber 
#
 Seeds
Offerings
3 at level 1Ã24, rising to 6 at level 100
Alert radius
12 m 
#
 Feeding cooldown 8 s 
#
 Bond 4 s
Carrier
reduction
Stone, Metal Ore, Coal, Granite 
40%
 
#
 Clay, Salt 
25%
 
#
 everything else 
0%
Traversal
Authored links only 
#
 DH-S3 at reduced speed 
#
 
cannot traverse DH-S4
Fall resistance
Threshold raised 300 
%
 700 cm, 50% reduced scaling above
Default stance
Flee
 Ã the only VS1 creature testing that stance
Commands
enabled
Follow, Hold, Move to Marker, Return Home, Wander 
#
 
not
 Guard Structure
or Patrol
Trait points
Accrue and persist; 
no VS1 trait tree authored
Apex
Not authored; natural-100 Goat must report 
MaximumLevel = 120
 after
restart
No species-specific component.
 If implementation requires a
UMRGiantMountainGoatComponent
, the role has outgrown VS1 Ã stop and report.
PART I Ã IMPLEMENTATION MAP
I.1 Settings classes
Class
Contents
UMRProgressionSettings
XP curve, level cap, per-stat values, 25-point cap, XP sources
UMRCombatSettings
Weapon damage, reach, cadence, stamina costs, arcs
UMRMovementSettings
Speeds, jump, weight band multipliers
UMRVitalsSettings
Health/food/water/stamina rates, regen rules
UMRTemperatureSettings
Every value in Part D
UMRFallDamageSettings
Threshold and curve
UMRSwimSettings
Swim speeds, depth thresholds
I.2 Data assets
DA_MRRegionThermalProfile
 
#
 
DA_MRWeatherThermalProfile
 
#
 
DA_MRShelterProfile
 
#
DA_MRArmorInsulation
 
#
 
DA_MRArmorDefinition
 
#
 
DA_MRResistanceProfile
 
#
DA_MRExplosiveDefinition
 
#
 
DA_MRSiegeEngineDefinition
 
#
DA_MRStructureResistanceProfile
 
#
 
DA_MRXPSourceTable
 
#
DA_MRCreature_GiantMountainGoat
 
#
 
DA_TamingProfile_GiantMountainGoat
I.3 Gameplay tags
XP.Source.Harvest 
#
 .Craft 
#
 .Build 
#
 .Kill 
#
 .Tame 
#
 .Explore 
#
 .Passive
Progression.Stat.Health 
#
 .Stamina 
#
 .Weight 
#
 .MeleePower 
#
 .CraftingSpeed
              
#
 .Oxygen 
#
 .FoodEfficiency 
#
 .WaterEfficiency
I.4 Performance discipline
No per-frame evaluation for any system in this document.
System
Schedule
Temperature
0.5 s timer per player + immediate re-eval on water, weather, shelter, armor,
food events
Status effects
(DoT)
Subsystem-scheduled 1 s ticks, batched across all affected actors
Explosive fuses
Subsystem-scheduled, 
not per-device Tick
Shelter
detection
Overlap events, never distance polling
Altitude
Player Z against region anchor, never a landscape trace
Explosive radius
Single overlap query against structure pieces only, never a scene sweep
I.5 Phase mapping
Part
Phase
A Progression 
#
 B Combat 
#
 D
Temperature
P1
C Armor
P1 recipes, P2 tuning
G.1ÃG.2 Structure health and damage
P2
E Resistances
P2ÃP3
F Creature stats 
#
 H Goat
P3
Damage.Channel.Physical 
#
 .Fire 
#
 .Cold 
#
 .Poison 
#
 .Explosive 
#
 .Kinetic 
#
 .Pressure
Damage.Structure.Fire 
#
 .Concussive 
#
 .Kinetic
Status.Burn 
#
 .Chill 
#
 .Poison 
#
 .Bleed 
#
 Status.Troll.PostExtinguish
Exposure.Cold.Chilled 
#
 .Cold 
#
 .Severe 
#
 .Freezing
Exposure.Heat.Warm 
#
 .Hot 
#
 .Severe 
#
 .Scorching
Exposure.Wetness.Dry 
#
 .Damp 
#
 .Soaked
Exposure.Shelter.None 
#
 .Partial 
#
 .Enclosed 
#
 .Fire
Siege.Device.FireFlask 
#
 .BlastingCharge 
#
 .DemolitionCharge 
#
 .SiegeCharge 
#
 .SmokeFlask
Siege.Engine.Ballista 
#
 .Catapult 
#
 .BatteringRam
Error.ProtectedZone 
#
 .NoDemolishPermission 
#
 .BlastRadiusProtected
G.3ÃG.9 Siege
P4+
 Ã 
&
 
not required for P3-008
, which passes on
Timber
PART J Ã CROSS-SYSTEM VERIFICATION
These are the checks confirming the specs agree with each other. Re-run them after any tuning
change.
Check
Result
25 points Health = 300 HP
Matches Combat Baseline ÃDeveloped (300 HP),
Metal armor = 18 hits, 16.2 sÃ 
'
Metal Sword 32 through 45% armor =
17.6
300 Ã 17.6 = 17.0 hits 
'
Full Metal set 23 weight + sword +
shield + pick = 36
Player hits 50% weight threshold after ~35 Stone 
'
49 RM metal set = 98 Metal Ore = 78.4
weight
~1 Goat haul or 2 player trips 
'
Siege Charge 79 weight raw for one wall
Under base capacity 100 
'
Metal Hammer 40 vs Timber 800 = 20
hits @ 1.2 s = 24 s
P3-008 raid loop viable without explosives 
'
Fire Flask 77 base 
!
 Troll 2.20 = 169
800 HP Troll Ã 169 = 4.7 flasks 
'
Minotaur L100 1,090 HP Ã 35 DPS = 31
s solo, 10 s for three
Balance law satisfied 
'
Fur-Lined Hide 22 insulation at Crown
Summit raw 
"
20.1 = 1.9
Cold stage, survivable 
'
Metal 6 insulation at same location =
"
14.1
Freezing, 4.2 min 
'
Water 41.7 min vs 60 min day
~1.4 drinks per day 
'
Food 66.7 min vs 60 min day
~0.9 meals per day 
'
PART K Ã OPEN DEPENDENCIES
#
Item
Blocks
Severity
1
Structure decay
rates and timers
Now critical Ã offline raiding is permitted, so decay is
the only pressure on abandoned bases
High
2
Fire spread
between
connected
Timber
Undecided. 
Recommendation: no spread in the first
pass
 Ã spread could make Timber non-viable in PvP
entirely
High
3
Creature XP
requirements per
level
Creature progression. Universal upgrade rates are
locked; XP-per-creature-level is not
High
4
Healing items and
rates
Bleed is cancelled by healing and Medicinal Herbs
removes Poison; neither has an authored value
Medium
5
Hot prepared
meal recipes
The +6 temperature bonus has no dish behind it; Clay
Cooking Pot outputs are unauthored
Medium
6
Fire fuel burn
duration
Campfire +12 assumes a lit fire; burn time and fuel
cost unspecified
Medium
7
Weather state
machine
Frequency, duration, transitions per district. Without it
the Part D weather modifiers never fire
Medium
8
Death XP policy
Recommendation is no loss; needs a ruling
Medium
9
Respec cost and
cooldown
Proposed as a Smithing Bench interaction; values
unassigned
Low
10
Hardwood
regional
abundance
Battering Ram needs 90 Hardwood; no abundance
listed in either Resources revision
Low
11
Trait and Apex
resistance
modifiers
No companion bible specifies them
Low
12
Oxygen has no
use in VS1
Investable but near-worthless on the surface; consider
hiding until diving exists
Low
13
No poison source
in VS1
Values authored for readiness; Arachnid Hive is
deferred
Low
14
V-02 Highrock
elevation conflict
Blocks Part D calibration for Highrock and all of P4
Blocking
P4
PART L Ã WHAT NOT TO DO
Do not hardcode any 
 value.
 All must be 
UDeveloperSettings
 or Data Assets, exposed
in the P1-002 debug widget.
Do not treat this document as overriding a source bible.
 It sits at rank 3 and yields to any
conflict Ã report instead.
Do not implement Part G siege for P3-008.
 That gate passes on Timber bases with a
Metal Hammer.
Do not add temperature insulation as an investable stat.
 It would collapse the Crown
Summit design.
Do not add investable movement speed.
 Creature speed is hard-capped at +10% for a
reason that applies more strongly to players.
Do not create a parallel damage or resistance pipeline.
 Resistance is a lookup inside the
existing damage calculation.
Do not award XP from UI or client Blueprints.
 Server-authoritative through the existing
transaction path, per the locked rule.
Do not tune individual XP source values to change pacing.
 Change the curve base;
sources are tuned relative to each other.
Do not treat Ãfresh spawn 100 HPÃ as the typical player.
 It describes roughly the first
twenty minutes.
All values derived from project-internal locked values and geometry. No external balance tables
referenced. Genre-standard mechanical patterns were used as structural reference, which the
Master Game Blueprint explicitly permits; no protected expression was reproduced.
Conflicts are reported, not resolved, per Master Vision Bible ÂS.0.2.