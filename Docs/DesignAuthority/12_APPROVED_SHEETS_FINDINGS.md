# APPROVED SHEET FINDINGS — GLOBAL BUILDING, GLOBAL RESOURCES, WORLD MAP

**What this document is.** Spec content extracted from the **27 approved images embedded in the
global bibles** — thirteen Global Building sheets, eleven Global Resources figures, and three
Master Vision world maps. These are *not* part of the Dwarven Highlands visual atlas
(`11_VISUAL_ATLAS_FINDINGS.md` covers those 60 sheets separately).

**Why it exists.** The first two atlas passes covered only the DH Surface Bible's embedded
images. The other five documents also carry images, and none had been extracted or read. They
turned out to hold the approved visual reference for the **entire building system** — including
piece-by-piece registries and dimensioned scale references — plus the authoritative world map.

Images now committed to:

```
VisualAtlas/GlobalBuilding/    GB_Sheet01 … GB_Sheet12, GB_DH1        13 sheets
VisualAtlas/GlobalResources/   GR_Fig01 … GR_Fig11                    11 figures
VisualAtlas/World/             WORLD_MasterVision_v1.2_Variant A/B    3 maps
```

> **Authority note.** These images sit at rank 7 (approved concept art). The written tables in
> the same bibles are rank 3. Where they disagree, **the written rule governs** — but a
> disagreement still matters, because these sheets are what an artist or level designer will
> build to. Every conflict below is recorded in `07_CONFLICT_REGISTER.md`, not resolved here.

---

## 1. THE HEADLINE — THE BUILDING GRID DISAGREES WITH ITSELF

`GlobalBuilding_v1.0_Part1` §3 "Universal Grid, Placement, and Snap Logic" states the
authoritative value:

| Specification | Authoritative written value |
|---|---|
| Square module | **3 m × 3 m** |
| Full wall | 3 m wide × 3 m tall |
| Half wall | 3 m wide × 1.5 m tall |
| Triangle module | 3 m edge length |

The **approved sheets inside the same document** state something else:

| Sheet | Printed dimension |
|---|---|
| Sheet 1 — Structural Tier Progression | "Footprint (all tiers): **4 m × 4 m**" |
| Sheet 2 — Foundations and Floor Pieces | Square Foundation **4 m × 4 m**; Half Foundation **2 m × 4 m**; Square Floor Platform 4 m × 4 m |
| Sheet 4 — Ceilings and Roof System | Square Floor/Ceiling **4 m × 4 m**; Half Floor/Ceiling 2 m × 4 m |
| Sheet 6 — Stairs, Ramps, and Traversal | "All pieces are modular and snap on **1 m grid**" |

**Three independent confirmations of 3 m exist** — the §3 table, the Gameplay Systems Addendum
("derived from … the **3 m building grid**"), and the Player Calibration Spec, whose companion
reach table is internally consistent only at a 300 cm module (600 cm = "2 modules", 340 cm =
"1.1 modules", 480 cm = "1.6 modules"). The written 3 m therefore governs.

**Why it is worth a ruling anyway:** a 4 m module is 33% larger in every linear dimension and
~78% larger in area. If any mesh, blockout, or build-zone footprint is authored to the sheets,
the entire modular kit is wrong and nothing snaps. Sheet 6's 1 m snap grid is compatible with a
3 m module as a sub-grid, but is not in the written spec either. Logged as **C-53**.

---

## 2. GLOBAL BUILDING SHEETS 1–12 AND DH-1

### Sheet 1 — Structural Tier Progression
Four tiers depicted: **Timber → Masonry → Forged Metal → Worldforged Reinforcement**, same
footprint, upgrade in place.

**Tier-count conflict:** Sheets 2, 3 and 8 print only **three** tiers (Timber → Masonry →
Forged Metal) and Sheet 2 labels Forged Metal the "**End tier**", which contradicts Worldforged
sitting above it. Logged as **C-54**.

### Sheet 2 — Foundations and Floor Pieces
Square Foundation, Triangle Foundation, Half Foundation, Square Floor Platform, Triangle Floor
Platform, Fence Foundation, plus Pillar Snap Point, Wall-Edge Snap Socket, Corner Snap Socket.
Snap logic sequence printed as **Align → Snap → Locked → Extend**.

*Sheet error:* the Triangle Foundation is annotated "Equilateral 45°/90°/45°" — equilateral is
60/60/60; 45/90/45 is a right isosceles. The two cannot both be true. Minor, but it is the
dimension an artist would model to. Logged with C-53.

### Sheet 3 — Walls, Openings, and Arches
Full Wall, Half Wall, Sloped Wall Left/Right, Doorframe, Double Doorframe, Windowframe, Open
Archway, **Large Archway** ("wide arch for carts and large entrances"), Window Shutter,
Defensive Shutter, Forged Metal Wall Grate.

**Inside/outside orientation is a designed read:** the inside face is clean and smooth, the
outside face carries bracing and decorative reinforcement — you can tell which side of a wall
you are on. Two half walls stack to full wall height. Openings replace wall sections in place.

### Sheet 4 — Ceilings and Roof System
Square/Triangle/Half Floor-Ceiling, Sloped Roof Panel, Triangle Sloped Roof Panel, **Adaptive
Roof Corner** ("one piece, many jobs: inner corner, outer corner, or end cap"), Hatchframe,
Trapdoor.

Implementation requirements printed on the sheet: **automatic ridge generation**, **automatic
corner generation**, sloped roof auto-matches wall pitch, and a **support warning** for spans
too long without support. Assembled examples: gabled cabin, L-shaped building, **hex tower**
(triangle system), flat rooftop platform.

### Sheet 5 — Structural Supports and Bracing
Full Pillar, Half Pillar, **Adjustable Pillar** (height-adjustable for uneven terrain), Vertical
Beam, Horizontal Beam, Diagonal Brace, Cross Brace, Masonry Arch Support, Forged Metal Support
Beam, Cantilever Beam.

**Support states — four, matching the written §4 table exactly:**

| State | Sheet 5 meaning |
|---|---|
| Stable | Fully supported, no issues |
| Braced | Lateral support present, resists shifting |
| Stressed | Overextended or uneven, at risk |
| Unsupported | No support, will fail |

Printed rule: "Every structure relies on a **continuous load path**. Supports must reach the
foundation. Brace against lateral force." Collapse is **local** — "remove or destroy a critical
support … and connected pieces may collapse."

> **Sheet 9 contradicts this** with a *three*-state model — Stable / Stressed / **Invalid**.
> The written §4 table and Sheet 5 agree on four states, so Sheet 9 is the outlier. This is the
> state machine the P2 support graph implements, so the discrepancy is not cosmetic.
> Logged as **C-55**.

### Sheet 6 — Stairs, Ramps, and Traversal — *the hardest numbers in the set*
Full/Half/Narrow Staircase, **Wide Creature Staircase**, Switchback Staircase (turns 180°),
Switchback Landing, Ramp, **Wide Creature Ramp**, Ladder, Rope Ladder, Catwalk, Railing.

| Ramp angle option | Value |
|---|---|
| Gentle | **18°** |
| Standard | **26°** |
| Steep | **34°** |

"One ramp piece. Three placement angles. Snaps the same."

| Scale reference | Sheet 6 value |
|---|---|
| Player (average) | **1.8 m** |
| Large Mount / Cart | **~3.5 m at shoulder** |

**Traversal usability:** players move at **full speed** on stairs, ramps and catwalks; mounts
"use wide stairs and ramps for best comfort"; carts "use wide ramps for smooth transport."
Snap types: Corner Snap, Edge Snap, Height Snap, **Angle Flex**.

### Sheet 7 — Doors, Gates, and Entry Systems
Simple/Reinforced/Double/Heavy Double Door, Sliding Forged Metal Door, Small Yard Gate, Standard
Gate, Creature Gate, Large Creature Gate, Heavy Fortress Gate, **Portcullis**, **Drawbridge
Gate**.

| Gate size comparison | Clearance |
|---|---|
| Player | ~1.8 m |
| Mounted Rider | ~2.5 m |
| Cart / Wagon | ~3 m+ |
| Giant Creature | ~6 m+ |

**Operation methods:** Manual · Locked (bar or bolt, both sides) · **Clan-Authorized** (clan lock
or key) · **Powered** (levers, winches, cranks for heavy systems).

**Component-level damage model — eight named components with failure modes:** Hinges (wear and
break) · Locking Bars (can be forced open) · Chains (cut or break) · Tracks & Rollers (jammed or
destroyed) · Winches & Gears (jam or seize) · Wooden Planks (splinter and rot) · Metal Bands
(bend and weaken) · Bolts & Rivets (shear and loosen).

### Sheet 8 — Fences and Perimeter Defenses
Fence Foundation, Fence Support Post, Timber Fence, Stable Fence, Creature Pen Wall, Palisade
Wall, Masonry Perimeter Wall ("resistant to fire and rams"), Forged Metal Perimeter Wall,
Low Defensive Wall, Battlement Wall (walkable, crenellated), **Spike Barricade**, **Reinforced
Barricade**.

Fence foundations place **without** full building foundations. Foundations auto-follow the ground;
posts and panels adjust to slope. Design tips: layer defenses · high ground + battlements =
control · add flanks and **traps** near entrances · plan for upgrades.

> **"Place archers, crossbowmen, or MAGES on battlements for superior range."** A caster role
> appears nowhere in the written combat spec, and the world map's own strapline names "shattered
> magic." Whether player magic exists is a top-level identity question, not a sheet detail.
> Logged as **C-56**.

### Sheet 9 — Mountain Building Kit
Adaptive Foundation ("conforms to uneven rock, auto-levels and locks"), Stepped Foundation,
Adjustable Stilt Foundation, **Cliff Anchor**, **Double Cliff Anchor**, Ledge Platform,
Retaining Wall, Rock Brace, Cantilever Beam, Cliff Stair Platform, Switchback Landing,
**Quarry Platform** ("heavy-duty platform for mining, cranes, and storage"), Cliffside Railing.

Principles: **Anchor Deep · Build Up & Around · Adapt & Expand.** Scenes: Cliffside Outpost,
Terraced Mountain Settlement, Mining/Quarry Outpost. (Support-state conflict noted above.)

### Sheet 10 — Bridges, Elevated Paths, and Shoreline Construction
Short/Modular Bridge Deck, Triangle Bridge Junction, Bridge Pillar, Bridge Anchor, Suspension
Support, Hanging Rope Bridge, Reinforced Timber Bridge, Masonry Arch Bridge, Forged Metal Span
Bridge, Catwalk Junction, Shore Foundation, Water Stilt Foundation, Pier Segment, Dock Platform.

| Span recommendation | Support | Gap |
|---|---|---|
| 1 deck | No pillar needed | up to **4 m** |
| 2–3 decks | 1 centre pillar | up to **10 m** |
| 4+ decks | Multiple pillars | **10 m+** |

**Not a conflict with the 2-module span rule** — the written §4 says explicitly "Bridges use
separate span rules," so this sheet supplies them. Rope bridges are **player-only**: "not for
wagons or mounts." Water Stilt Foundation is expressly **not for deep ocean**.

### Sheet 11 — Temporary Survival Structures
Lean-to Shelter, Primitive Tent, Bedroll, Campfire, Small Storage Crate, Drying Rack, Primitive
Rain Collector, Temporary Spike Barricade, **Creature Tether Post**, Field Repair Station.

Rules match the written text: place in **under 2 minutes** · light materials · decay **50–70%
faster** when abandoned · **not fortifications** ("will not block siege, heavy damage, or rams").
Footer: "These structures support survival, not dominion."

*Ambiguity:* Bedroll "restores **energy** when used near a fire." The vitals model has health,
stamina, food, water and temperature — no energy stat. Presumed stamina; flagged rather than
assumed.

### Sheet 12 — Settlement Utility Structures
**Creature Management:** Feeding Trough, Hitching Rail, Stable Wall, Stable Gate, **Nesting
Platform** ("elevated platform for birds and small tames"), Saddle Rack.
**Farming and Water:** Small/Medium/Large Crop Plot, **Mushroom Bed**, Player-Built Well
("requires water table"), Large Rain Collector, Water Tank, Water Intake and Tap.
**Organized Storage:** Large Wooden Storage, Reinforced Storage, Mineral Storage Bin, Wood and
Hardwood Rack, Preserving Container, Resource Vault.

| Specialized storage | Printed benefit |
|---|---|
| Mineral Storage Bin | up to **25% weight reduction** for stone, ore, **gems** |
| Wood and Hardwood Rack | up to **25% weight reduction** for all wood types |
| Preserving Container | up to **50% slower spoilage** for perishables |
| Resource Vault | additional **15% weight capacity**, highest security tier |

**Placement validation rules:** wells and intakes need a valid water table or water source plus
flat ground within foundation snap range; crop plots require Dirt, Grass or Farm Soil and
non-overlapping space; heavy structures (tanks, vaults, large storage) require foundations or
strong pillar support and even ground.

> **Terminology conflict.** The access panel reads "Default Access: **Tribe** Members" and
> "Settings: All / **Tribe** / Allies / Private". Every written bible says **clan**. "Tribe" is
> the term of art in the reference game, which makes this an originality-policy issue as well as
> a consistency one. Logged as **C-57**.

Permissions otherwise match canon: authorize specific players, per-action permissions
(View / Deposit / Withdraw), and an **audit log** tracking last access and changes.

### DH-1 — Granite Reinforcement Kit
Granite Reinforcement Kit, Reinforced Masonry Foundation, Reinforced Masonry Wall, Reinforced
Pillar, Reinforced Archway, Reinforced Battlement Wall, Reinforced Retaining Wall, Granite
Bridge Anchor, Granite Quarry Platform.

**Recipe: 20 Granite + 5 Refined Metal + 4 Binding Paste = 1 Granite Reinforcement Kit.**

Rules: available to all players · granite concentrated in the Dwarven Highlands · **stronger than
ordinary Masonry, weaker than Forged Metal** · Masonry structures only. Upgrade flow: ordinary
Masonry → apply kit → Reinforced Granite Masonry.

So the ladder is **Timber < Masonry < Granite-Reinforced Masonry < Forged Metal < Worldforged**.

---

## 3. UNROSTERED CREATURES IN APPROVED BUILDING ART

Sheets 6, 7, 8, 11 and 12 depict two mount/pack species that appear on **no** creature roster:

- a **horse** — ridden under "Mounted Rider" (Sheet 7), stabled (Sheets 8, 12), and in the
  Mountain Expedition Camp (Sheet 11);
- a large **armoured rhinoceros-type beast** drawing a cart (Sheets 6, 8) — the plausible
  referent for Sheet 6's "Large Mount / Cart ~3.5 m at shoulder".

The DH roster (DH_41, "approved roster only — no unapproved species") is goat, hare, wolf, boar,
Forge Boar, ram, Rock Lizard, cave bear, eagle, Cyclops, and the two alphas. Neither a horse nor
a rhinoceros appears in it, nor in the companion list (Minotaur, Frostward Yeti, Cyclops, Troll,
Tree Ent).

These are **global** building sheets, so a global mount roster may simply be unwritten rather
than contradicted — but Sheet 6's clearance number depends on which animal it is. Logged as
**C-58**.

---

## 4. GLOBAL RESOURCES FIGURES 1–11

Figures 1–7 are **art-direction plates** whose contents already match `08_RESOURCE_REGISTRY.md`:
harvestable trees (Stonepine, Crown Fir, Highland Birch, Mountain Cedar) · six mineable node
types (Common Rock, Flint-Rich Rock, Metal-Bearing Rock, Coal, Clay, **Salt**) · wood, fiber,
berries, medicinal herbs, Bindroot sap, seeds · raw meat, hide, bone, fur · hardwood, mushrooms,
river reeds, fallen branches · refined metal and binding paste · ten water and environmental
sources. They add reference imagery, not rules.

Two things in them do carry data:

**Figure 6 prints a recipe: Binding Paste = 2 Bindroot Sap + 3 Clay.**

**Figure 1 carries a human scale reference of 1.8 m** — the same figure as Sheet 6, and the same
disagreement with the Player Calibration Spec's **142 cm Dwarf** (see §6).

### Figures 9 and 10 — costs, and they match the written text

| Starter equipment (Fig 9) | Cost |
|---|---|
| Fiber Clothing Set | 40 Fiber |
| Waterskin | 12 Hide, 8 Fiber |
| Bedroll | 25 Fiber, 12 Hide |
| Primitive Backpack | 18 Hide, 20 Fiber |
| Small Storage Crate | 25 Wood, 10 Fiber |
| Repair Bundle | 8 Wood, 8 Fiber, 4 Hide |

| Early station (Fig 10) | Cost |
|---|---|
| Campfire | 15 Stone, 8 Wood, 4 Flint |
| Mortar and Pestle | 40 Stone, 10 Wood |
| Clay Cooking Pot | 20 Clay, 15 Stone, 5 Wood |
| Drying Rack | 30 Wood, 15 Fiber |
| Primitive Rain Collector | 35 Wood, 20 Fiber, 10 Hide |
| **Compost Bin** | 25 Wood, 15 Fiber, 10 Clay |
| Primitive Workbench | 60 Wood, 25 Stone, 20 Fiber |

### Figures 8 and 11 are placeholders that should not ship

Both are rendered in a flat cartoon UI style unlike every other plate, and both have **literal
generation artifacts baked into the image** — item captions reading "`[cite: 1]`" and
"`[cite: 13]`" — plus an empty slot in Figure 11. The bible itself concedes the point next to
Figure 11: "Written recipes above supersede any placeholder image text."

Item lists remain useful: Stone Pick, Stone Axe, Flint Knife, Primitive Sickle, Wooden Club,
Stone Spear, Primitive Bow, Stone Arrows, Torch (Fig 8); Basic Forge, Smithing Bench, Metal Pick,
Metal Axe, Metal Knife, Metal Sickle, Metal Sword, Metal Shield (Fig 11).

Filenames carry `_PLACEHOLDER`. They need replacement tickets before any art gate.

### The superseded copy holds an approved plate the authoritative one dropped

The two Global Resources revisions differ by exactly one image. **CopyA (superseded)** contains
the "Dwarven Highlands — Harvestable Tree Species" plate; **CopyB (authoritative)** does not.
Committed as `GR_Fig01_DH_Harvestable_Tree_Species_COPYA_ONLY.png`.

This is a **second instance of the C-20 pattern** — content that exists only in the revision the
register marks superseded. C-20 is about eight numeric provisions; this adds an approved visual.

---

## 5. THE WORLD MAP — TWO APPROVED VARIANTS, ONE APPROVAL STATEMENT

The Master Vision Bible §3 embeds **two full-resolution world maps plus one low-resolution
copy**. The text beside them reads:

> "OFFICIAL PRIMAL EARTH WORLD MAP — APPROVED GLOBAL LAYOUT AUTHORITY. **This exact map** is the
> approved global visual reference for Primal Earth."

There are two "exact maps." They are identical label-for-label except the north-east island:

| Variant | North-east island | Depiction |
|---|---|---|
| A (`image1`) | **Worldscar Isle — The Shattered Isle** | violet shattered crystal spire |
| B (`image2`) | **Atlantean Isle — The Sunken Ruins** | green island with a white tower |

**This is not cosmetic.** `GlobalBuilding_v1.0_Part1` §1 enumerates the playable races: "there
are no Elven, Human, Orcish, Goblin, **Atlantean**, or general Dwarven cosmetic structure
libraries." **Atlantean is a playable race** — so Variant B names its homeland and Variant A
removes it. Choosing A leaves a playable race with no place on the map; choosing B keeps a
real-world mythological name (Atlantis) in a project whose originality policy is explicit.
Logged as **C-59**, and it materially narrows **C-05** (see §6).

### What the authoritative map settles

Variant A/B agree on everything else, and **DH_30 reproduces them faithfully**, which resolves
the three-way disagreement among the DH locator sheets by authority rather than by vote:

| Landmark | Authoritative (MV + DH_30) | Drifted variants |
|---|---|---|
| Crown Mesa | **High Command Keep** | "The Converged Stronghold" (DH_23) · "The Central Spire" (DH_53) |
| The Broken Arena | **Minotaur Labyrinth Below** | "Warlord Legacies Below" (DH_23) · "Ancient Battlefield Ruin" (DH_53) |
| Titan's Road | **Ancient Trade Way** | "Titans' Rowl (Ancient Battlefield)" (DH_23) · "Titans' Roost (Ancient Pillars)" (DH_53) |
| Aurora Temple | **Aurora's Light** | "Dwarven Stronghold" (DH_23) · "Aurora Terrace Observatory" (DH_53) · "Aurora Temples (Buried)" (DH_59) |
| The Frozen Throne | **The Frozen Throne** | "The Frosted Three" (DH_59) |

Regions and rivers on the authoritative map: **Dwarven Highlands** (Kingdom of Stonewater) ·
**Frostveil** (The Frozen North) · **Elderwood** (Kingdom of Elderflow) · **Golden Plains** (The
Confluence / The Heartland) · **Ashen Reach** (Dominion of Emberwash) · **Goblin Underways** (The
Hidden Kingdoms) · the north-east isle. Rivers: **Crown River** (Glacial Source) · **Stonewater
River** (Dwarven Lifeline) · **Elderflow River** (Life of the Forest) · **Emberwash River**
(Geothermal Flow).

> **The title says five rivers. Both variants label four.** "The Five Rivers Confluence" is the
> map's own subtitle and the strapline says "five great rivers … converge in the Golden Plains."
> The fifth is unnamed on every version. Logged as **C-60**.

**Five Kingdoms legend** (identical on both variants): Dwarves — Masters of Stone and Metal ·
Elves — Guardians of Life and Balance · Humans — Builders of Roads and Empires · Orcs — Lords of
Fire and War · Goblins — Keepers of Secrets and Trade.

*Low-confidence labels* (generated text, partly illegible even at full resolution, and not to be
treated as names until written down): "Stonewater Ruins (Drenatter Falls)", "Storebreeze",
"Sunken Markete", "Collapsed Draven Tunnels", "Collapsing Watchtower". "Grave of Giants" is
printed **twice** in different places on both variants.

---

## 6. WHAT THESE SHEETS DO TO EXISTING REGISTER ENTRIES

**C-05 (race bibles for five unspecified races) is substantially narrowed.** The races are now
named from two independent sources: the Global Building exclusion list (Elven, Human, Orcish,
Goblin, **Atlantean**, Dwarven) and the world map's Five Kingdoms legend (Dwarves, Elves, Humans,
Orcs, Goblins). Together these give **six playable races** — Dwarf plus five — with Atlantean
appearing only in the building bible and absent from the Five Kingdoms legend. The bibles are
still missing, but the roster is no longer unknown.

**A new player-scale conflict.** Three approved sheets print a **1.8 m** human scale reference
(Building Sheet 6, Building Sheet 7, Resources Figure 1). The Player Calibration Spec derives
every reach and clearance figure from a **142 cm Dwarf**. A 27% difference in the reference body
propagates into melee reach, gate clearance, stair rise, and camera height. Logged as **C-61**.

The Player Calibration Spec's companion table — worth restating because it names the five
companions with dimensions:

| Companion | Height (mid) | Ratio vs 142 cm Dwarf | Scaled reach | Cap |
|---|---|---|---|---|
| Minotaur | 267 cm | 1.88× | 340 cm | 340 cm (1.1 modules) |
| Frostward Yeti | 305 cm | 2.15× | 385 cm | 385 cm (1.3 modules) |
| Cyclops | 381 cm | 2.68× | 480 cm | 480 cm (1.6 modules) |
| Troll | 427 cm+ | 3.01× | 540 cm | 540 cm (1.8 modules) |
| Tree Ent | 640 cm | 4.51× | 800 cm | **cap at 600 cm** (2 modules) |

The module arithmetic in this table is the third confirmation of the **3 m** grid.

---

## 7. COVERAGE

| Source document | Images | Read | Notes |
|---|---|---|---|
| Global Building Part 1 | 6 | 6 | Sheets 1–6 |
| Global Building Part 2 | 7 | 7 | Sheets 7–12, DH-1 |
| Global Resources CopyA (superseded) | 11 | 11 | Figures 1–11; Fig 1 exists only here |
| Global Resources CopyB (authoritative) | 10 | 10 | subset of CopyA — no unique images |
| Master Vision v1.2 | 3 | 3 | 2 hi-res world map variants + 1 low-res |
| Gameplay Systems Addendum (PDF) | 6 | 6 | all 40 × 40 px decorative icons — **no content** |
| Implementation Pack | 0 | — | contains no images |

**27 unique images. All read.** With the DH atlas's 60 unique sheets, every image in every
document supplied to date has now been examined.
