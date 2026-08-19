# BUILDING REGISTRY — COMPLETE REFERENCE

**Source:** Global Building & Structure Design Bible v1.0, July 2026 — complete, both parts.
Structure health and resistance from the Gameplay Systems Addendum Part G.

> **RECIPE AUTHORITY.** The written recipes in the Building bible **supersede any numbers,
> labels, measurements, or abbreviated material depictions embedded inside concept images.**
> All quantities are Version 1.0 default balance values and may be tuned through Data Assets
> or server settings **without changing the approved structure registry.**

> **AUTHORITATIVE MEASUREMENT RULE.** All dimensions printed inside concept art are
> illustrative. **Sheet 1 and Sheet 2 show 4 m labels and Sheet 6 mentions a 1 m grid; those
> embedded labels are not production specifications.** The 3 m grid below is authoritative.

*Abbreviations: W = Wood · F = Fiber · S = Stone · RM = Refined Metal · BP = Binding Paste ·
H = Hide*

---

## 1. Locked global direction

**One universal player-building system for every playable race.** There are no Elven, Human,
Orcish, Goblin, Atlantean, or general Dwarven cosmetic structure libraries. World ruins,
cultural landmarks, mines, temples, bridges, and settlements may use unique environment
art — **those are not player-buildable race skins.**

**Progression:** Temporary Survival Objects → **Timber** → **Masonry** → **Forged Metal** →
**Worldforged Reinforcement.**

Worldforged is an **endgame reinforcement layer applied to Forged Metal.** It is not a fourth
duplicate library of foundations, walls, roofs, and gates.

The **Granite Reinforcement Kit** is the only approved regional structure upgrade in this
edition. **Any player can use it after obtaining Granite.**

> **DELIBERATELY REMOVED — do not re-add.** Dedicated generic watchtowers, gatehouses, firing
> decks, archer platforms, and siege-support buildings were **intentionally removed.** Players
> construct those forms from the modular pieces already available. **Sheet 13, the defensive
> building sheet, was CANCELED as redundant.**

Actual siege weapons, automated defenses, power devices, and turrets are **separate
placeable-equipment systems** outside this document. They must attach to this framework
rather than create duplicate building pieces.

### Approved concept set

| Sheet | Status | Authority |
|---|---|---|
| 1–3 | Approved | Tier progression; foundations/floors; walls/openings |
| 4 revised | Approved | Simplified ceiling and roof set — **replaces the first Sheet 4 draft** |
| 5–12 | Approved | Supports; traversal; entries; perimeters; mountain kit; bridges/shore; temporary; utilities |
| **13** | **CANCELED** | Defensive building sheet removed as redundant |
| DH-1 | Approved | Dwarven Highlands Granite Reinforcement Kit |

---

## 2. Tier purposes

| Stage | Primary materials | Role | Default crafting location |
|---|---|---|---|
| Temporary | Wood, Fiber, Hide, Stone, Flint | First-night survival and expedition camps | Hand / Camp Crafting |
| **Timber** | Wood + Fiber | Fast early permanent building | Hand Crafting or Primitive Workbench |
| **Masonry** | Stone + Wood | Midgame fire-resistant defense | Primitive Workbench |
| **Forged Metal** | Refined Metal + Stone + Binding Paste | Endgame standard PvP construction | Smithing Bench |
| Worldforged | Forged Metal structure + future world-level reinforcement | Post-metal endgame reinforcement | Future station; **recipe intentionally deferred** |
| Granite Masonry | Eligible Masonry + Granite Reinforcement Kit | Regional upgrade between Masonry and Forged Metal | Smithing Bench + in-place application |

**Core formulas.** Timber: Wood + Fiber. Masonry: Stone + Wood. Forged Metal: Refined Metal +
Stone + Binding Paste. Specialized terrain hardware may add modest Refined Metal to early
mountain and water pieces. Utility structures may use Hide, Clay, Salt, or other resources
**only when the function clearly requires them.**

**Binding Paste remains the only construction binder** — no mortar, cement, or alternate
regional binder.

> **WORLDFORGED STATUS.** Visually approved, **not craftable** in the current production
> phase. Its recipe depends on future world-level progression and the cross-region
> rare-material economy. **No placeholder resource is invented.** Every other craftable
> structure and the Granite upgrade have complete material quantities.

---

## 3. Universal grid, placement, and snap logic

| Specification | Authoritative value | Purpose |
|---|---|---|
| Square module | **3 m × 3 m** | Foundations, floors, ceilings, room planning |
| Full wall | **3 m wide × 3 m tall** | Shared across Timber, Masonry, Forged Metal |
| Half wall | **3 m × 1.5 m** | Split levels, rail-height walls, terrain transitions |
| Triangle module | **3 m edge** | Radial, angled, hexagonal, irregular layouts |
| Rotation steps | **15° · 30° · 45° · 90°** | Precision without unrestricted exploit rotation |
| Adaptive foundation leg range | max **2.5–3 m** | Moderate uneven terrain before pillars/stilts required |
| Standard unsupported span | **2 modules** from valid support | Readable support limit |
| Pickup grace | **5 minutes** (300 s) | Correct placement mistakes without relocation abuse |

> **C-02 is now fully confirmed.** The Building bible's own grid table lists **15°, 30°, 45°,
> 90°**. DH §15 omits 30° and describes rotation per piece category. **The Building bible's
> flat list is authoritative; DH §15 is the incomplete enumeration.**

**Placement modes.**
**Smart Snap** — chooses the most likely compatible socket from camera direction, player
position, structure orientation, and surface angle.
**Cycle Snap** — manually rotates through valid nearby sockets.
**Precision Placement** — small safe offsets, fixed-angle rotation, mirroring, inside/outside
orientation.
**Terrain Fit** — extends approved foundation legs or pillars to real terrain while keeping
the upper build surface level.
**Free Placement** — reserved for stations, furniture, storage, decoration, small utilities.
**Primary structure pieces remain support-validated.**

### Socket families

| Family | Typical pieces | Rules |
|---|---|---|
| Edge | Walls, floors, roofs, fences | Matches module length and orientation |
| Corner | Pillars, beams, roof corners | Maintains clean intersections |
| Center | Pillars, hatches, stations | Centered load or access |
| Top / Bottom | Walls, pillars, stairs, roofs | Vertical stacking and height transitions |
| Inside / Outside face | Walls, shutters, doors | Player-controlled finished-face direction |
| Beam end | Horizontal, diagonal, cantilever, bridge members | **Transfers structural support** |
| Terrain support | Adaptive legs, stilts, retaining walls | Requires **visible valid terrain contact** |
| Cliff anchor | Ledge platforms, braces, bridge endpoints | Only validated rock materials; **anchor head remains targetable** |

---

## 4. Support graph, stability, collapse

The server recalculates support **only on a support-affecting event** — placement, removal,
destruction, upgrade, validated world-event terrain change, or cluster merge/split.
**Individual pieces do not tick every frame.**

| State | Feedback | Meaning |
|---|---|---|
| Stable | Green preview / inspection line | Fully supported inside normal span |
| Braced | Blue | Valid through beams, arches, anchors, or braces |
| Stressed | Amber + warning sound | Valid but near maximum span or load limit |
| Unsupported | Red / blocked placement | No valid path to terrain, foundation, pillar, retaining wall, or anchor |

**Valid support sources:** grounded foundation · valid adaptive/stilt legs · terrain-touching
pillar · retaining wall · cliff anchor · bridge anchor · future approved vehicle/platform
support.

**Support transfers through:** foundations · pillars · walls · beams · arches · braces ·
anchors · retaining walls · bridge members · supported floors.

**Does NOT transfer support:** decoration · storage · stations · doors · shutters · crop
plots. **Temporary structures never count as primary support for large permanent
construction.**

### Span allowances

| Member | Additional allowance | Primary role |
|---|---|---|
| Baseline floor / ceiling | 2 modules from valid support | Default |
| Timber Horizontal Beam | **+1 module** | Early halls, decks, roof spans |
| Masonry Arch Support | **+1 module** | Heavy wide openings, permanent halls |
| Forged Metal Support Beam | **+2 modules** | Large industrial rooms, bridges, advanced bases |
| Cantilever Beam | Short controlled overhang only | Balconies, cliff ledges, platforms |
| Adjustable Pillar | **No extra span by itself** | Terrain contact and clean floor leveling |

**Bridges use separate span rules** and must add anchors or pillars as distance increases —
see §11.

**Localized collapse.** On critical support loss the server recalculates only the connected
affected cluster. Unsupported pieces enter a **3–5 second** unstable state with cracking,
dust, sound, and warning feedback, then that local section collapses. **Unrelated supported
areas remain intact.** Collapse-generated resource recovery is intentionally low during enemy
destruction.

**Pickup, demolition, anti-duplication.** Recently placed owned pieces may be picked up during
the **5-minute** grace period. After it, owner demolition returns a configurable partial
amount; enemy destruction returns little or no direct material. **Resources are reserved
server-side before craft, upgrade, repair, pickup, demolition, or replacement.** Dropped bags
and collapse drops receive **unique saved identifiers** so restarts cannot duplicate contents.
Worldforged and Granite upgrades **do not guarantee full recovery** of rare reinforcement
inputs.

---

## 5. In-place upgrade rules

Direct crafting consumes the full recipe printed in the relevant table.

| Upgrade | Consumes |
|---|---|
| Timber → Masonry | **100% of the Stone + 25% of the Wood** listed in the Masonry recipe. The existing timber frame is reused |
| Masonry → Forged Metal | **100% Refined Metal + 100% Binding Paste + 50% Stone** listed in the Forged Metal recipe. The masonry shell is reused |
| Masonry → Granite Masonry | Granite Reinforcement Kit(s), applied in place |

**All fractional values round up.** Upgrade preserves position, rotation, snap links,
ownership, clan permissions, attached valid objects, and the structure's **percentage of
current health.** Severely damaged structures must be repaired before upgrading. **A failed
server validation refunds every reserved ingredient.**

Every tier preserves the same footprint, collision envelope, snap positions, doorway
clearances, and roof pitch. **Players upgrade in place instead of demolishing and rebuilding.**

### Tier visual identity

| Tier | Visual language | Gameplay identity |
|---|---|---|
| Timber | Rough-cut beams, planks, lashings, visible braces | Fast, light, fire-vulnerable, easy to repair |
| Masonry | Fitted stone blocks with timber inner supports | Heavier, fire-resistant, general PvP defense |
| Forged Metal | Dark riveted plates, heavy frame, stone lower support | High durability, expensive, advanced siege target |
| Worldforged | Additional braces, protected seams, restrained ancient detailing | Future endgame reinforcement; **not a new module library** |
| Granite Masonry | Pale-gray fitted granite, thicker corners, restrained geometric carving, dark forged brackets | Regional upgrade between Masonry and Forged Metal |

---

## 6. Sheet 2 — Foundations and floor pieces

| Piece | Timber / Basic | Masonry | Forged Metal | Notes |
|---|---|---|---|---|
| Square Foundation | 30 W + 12 F | 60 S + 20 W | 30 RM + 30 S + 10 BP | Hand/Workbench; Smithing Bench for metal |
| Triangle Foundation | 20 W + 8 F | 40 S + 12 W | 20 RM + 20 S + 6 BP | Matches square edge length |
| **Half Foundation** | 15 W + 6 F | 30 S + 10 W | 15 RM + 15 S + 5 BP | Half-width slope and gap filler |
| Square Floor / Ceiling | 20 W + 8 F | 35 S + 12 W | 18 RM + 20 S + 6 BP | **Also serves as flat roof** |
| **Triangle Floor / Ceiling** | 14 W + 6 F | 24 S + 8 W | 12 RM + 14 S + 4 BP | Angled and radial layouts |
| **Half Floor / Ceiling** | 10 W + 4 F | 18 S + 6 W | 9 RM + 10 S + 3 BP | Half-span filler |
| **Fence Foundation** | 8 W + 4 F | 18 S + 4 W | 8 RM + 10 S + 2 BP | Independent perimeter snap line |

**Placement rules.** Foundations may sink only a limited amount into terrain and **must retain
visible, damageable geometry.** Triangle foundations use a 3 m edge to match the square grid
cleanly. Foundation corners expose pillar sockets; edges expose wall, fence, floor, and
adjacent-foundation sockets. **Foundation spam isolated from a real structure receives
accelerated decay and regional clan-limit enforcement.**

## 7. Sheet 3 — Walls, openings, and arches

| Piece | Timber / Basic | Masonry | Forged Metal | Notes |
|---|---|---|---|---|
| Full Wall | 20 W + 8 F | 40 S + 12 W | 20 RM + 20 S + 6 BP | Standard 3 m wall module |
| Half Wall | 12 W + 5 F | 24 S + 8 W | 12 RM + 12 S + 4 BP | Two stack to full height |
| **Sloped Wall — Left** | 14 W + 6 F | 28 S + 8 W | 14 RM + 14 S + 4 BP | Matches roof pitch |
| **Sloped Wall — Right** | 14 W + 6 F | 28 S + 8 W | 14 RM + 14 S + 4 BP | Mirrored roof-end piece |
| Doorframe | 18 W + 8 F | 36 S + 12 W | 18 RM + 18 S + 6 BP | Standard replaceable opening |
| **Double Doorframe** | 30 W + 12 F | 60 S + 20 W | 30 RM + 30 S + 10 BP | Wide player/cart opening |
| **Windowframe** | 16 W + 6 F | 32 S + 10 W | 16 RM + 16 S + 5 BP | Accepts shutter or grate |
| **Open Archway** | 18 W + 6 F | 40 S + 10 W | 18 RM + 20 S + 5 BP | No door attachment required |
| **Large Archway** | 30 W + 10 F | 70 S + 18 W | 30 RM + 35 S + 9 BP | Cart and large-entry clearance |
| **Window Shutter** | 12 W + 4 F + 2 H | — | — | Universal wooden attachment |
| **Defensive Shutter** | 10 W + 6 RM + 2 H + 2 BP | — | — | Smithing Bench; reinforced attachment |
| **Forged Metal Wall Grate** | — | — | 12 RM + 4 S + 2 BP | Smithing Bench; secure ventilation/opening |

**Opening replacement.** A Full Wall may be replaced by a Doorframe, Windowframe, or Open
Archway **if attached objects remain valid.** Door and shutter attachments are **separate from
their frames** and can be swapped without rebuilding the wall module. The server checks
overlap, inventory reservation, lock state, and attachment ownership before replacement.
**Sloped walls automatically match the approved roof pitch and mirror left/right without
separate snap systems.** Inside/outside orientation is explicit at placement and remains
editable during the pickup grace period.

## 8. Sheet 4 — Simplified ceilings and roof system

The revised roof system **deliberately removes recipe clutter.** Floor/Ceiling pieces also
serve as flat roofs. **Roof ridges and corner caps are generated from neighboring pieces
rather than crafted as separate items.**

| Piece | Timber / Basic | Masonry | Forged Metal | Notes |
|---|---|---|---|---|
| Sloped Roof Panel | 24 W + 10 F | 28 S + 16 W | 16 RM + 16 S + 5 BP | One standard roof slope |
| **Triangle Sloped Roof Panel** | 16 W + 7 F | 20 S + 10 W | 10 RM + 10 S + 3 BP | Triangle/radial layouts |
| **Adaptive Roof Corner** | 20 W + 8 F | 24 S + 12 W | 12 RM + 12 S + 4 BP | **Auto-configures inner, outer, or end cap** |
| **Hatchframe** | 20 W + 8 F | 35 S + 12 W | 16 RM + 18 S + 5 BP | Replaces square floor/ceiling |
| **Trapdoor** | 12 W + 4 F + 2 H | — | 8 RM + 4 W + 2 BP | Attachment; timber or metal variant |

**Automatic behavior.** Opposing Sloped Roof Panels generate a clean ridge automatically. The
Adaptive Roof Corner changes among inner valley, outer corner, and end-cap states based on
neighboring roof pieces. Square, Triangle, and Half Floor/Ceiling modules create flat rooftops
and irregular interior floors. Hatchframes replace a Square Floor/Ceiling in place; Trapdoors
attach to the Hatchframe. **Unsupported roof and ceiling previews display span warnings before
placement.**

## 9. Sheet 5 — Structural supports and bracing

| Piece | Timber / Basic | Masonry | Forged Metal | Notes |
|---|---|---|---|---|
| Full Pillar | 12 W + 6 F | 30 S + 6 W | 12 RM + 15 S + 4 BP | Primary vertical support |
| **Half Pillar** | 7 W + 3 F | 16 S + 4 W | 7 RM + 8 S + 2 BP | Half-height support |
| **Adjustable Pillar** | 20 W + 8 F + 4 RM | 30 S + 8 W + 4 RM | 16 RM + 12 S + 4 BP | Smithing Bench; controlled height adjustment |
| **Vertical Beam** | 10 W + 4 F | 18 S + 6 W | 8 RM + 8 S + 2 BP | Aligns with wall/pillar sockets |
| **Horizontal Beam** | 12 W + 5 F | 20 S + 6 W | 10 RM + 10 S + 3 BP | **Transfers floor and roof support (+1 module)** |
| **Diagonal Brace** | 8 W + 4 F | 12 S + 4 W | 6 RM + 6 S + 2 BP | Resists lateral force |
| **Cross Brace** | 14 W + 6 F | 20 S + 6 W | 10 RM + 10 S + 3 BP | Two-direction bracing |
| **Masonry Arch Support** | — | **50 S + 12 W** | — | Masonry wide-span support **(+1 module)** |
| **Forged Metal Support Beam** | — | — | **16 RM + 16 S + 5 BP** | Long-span load beam **(+2 modules)** |
| **Cantilever Beam** | 18 W + 8 F | 30 S + 10 W | 16 RM + 14 S + 4 BP | Short controlled overhang |

> All four span-extending members now have costs. **P2-003 can exercise its own +1/+1/+2
> span rules.**

## 10. Sheet 6 — Stairs, ramps, and traversal

The standard Ramp is **one recipe with multiple placement angles.** Players do not craft
separate gentle, standard, and steep ramps.

| Piece | Timber / Basic | Masonry | Forged Metal | Notes |
|---|---|---|---|---|
| Full Staircase | 25 W + 10 F | 45 S + 15 W | 22 RM + 20 S + 6 BP | Floor-to-floor run |
| **Half Staircase** | 14 W + 6 F | 24 S + 8 W | 12 RM + 10 S + 3 BP | Half-height run |
| **Narrow Staircase** | 18 W + 8 F | 32 S + 10 W | 16 RM + 14 S + 4 BP | Compact player access |
| **Wide Creature Staircase** | 45 W + 18 F | 85 S + 30 W | 40 RM + 40 S + 12 BP | Large mounts and carts |
| **Switchback Staircase** | 60 W + 25 F | 110 S + 35 W | 52 RM + 50 S + 15 BP | Two runs plus internal turn |
| **Switchback Landing** | 20 W + 8 F | 35 S + 12 W | 18 RM + 16 S + 5 BP | Connects stair runs |
| Ramp (selectable angle) | 25 W + 10 F | 45 S + 15 W | 22 RM + 20 S + 6 BP | Gentle, standard, or steep placement |
| **Wide Creature Ramp** | 45 W + 18 F | 85 S + 30 W | 40 RM + 40 S + 12 BP | Low incline for mounts/carts |
| **Ladder** | 10 W + 6 F | — | 6 RM + 2 BP | Timber or metal variant |
| **Rope Ladder** | 4 W + 12 F + 6 H | — | — | Flexible ledge/hatch access |
| **Catwalk** | 18 W + 8 F | 30 S + 10 W | 16 RM + 14 S + 4 BP | Elevated narrow walkway |
| **Railing** | 8 W + 3 F | 12 S + 4 W | 6 RM + 6 S + 2 BP | Snaps to floors, stairs, ramps, catwalks |

**Usability.** Player stairs prioritize compact interior movement. Wide Creature stairs and
ramps use lower rise and greater width. Catwalks stay narrow but **must expose valid support
paths.** Railings snap to floors, stairs, ramps, catwalks, ledges, and bridge decks. Ladders
attach to floor edges, hatchframes, ceilings, and validated ledges; Rope Ladders are
lightweight but less durable. **Creature clearance is validated against the creature-size
registry, not visual guesswork.**

## 11. Sheet 7 — Doors, gates, and entry systems

| Piece | Timber / Basic | Masonry | Forged Metal | Notes |
|---|---|---|---|---|
| **Simple Door** | 16 W + 6 F + 2 H | — | — | Hand / Primitive Workbench |
| **Reinforced Door** | 18 W + 4 RM + 4 F + 2 H | — | — | Primitive Workbench |
| **Double Door** | 28 W + 10 F + 4 H | — | — | Wide timber door attachment |
| **Heavy Double Door** | 35 W + 10 RM + 8 F + 4 H | — | — | Reinforced wide attachment |
| **Sliding Forged Metal Door** | — | — | 24 RM + 8 S + 6 BP | Smithing Bench |
| **Small Yard Gate** | 20 W + 8 F + 10 S | — | — | Players and small creatures |
| **Standard Gate** | 35 W + 12 F + 10 S | — | — | Mounts and small carts |
| **Creature Gate** | 70 W + 20 F + 20 S + 6 RM | — | — | Medium/large creatures |
| **Large Creature Gate** | 120 W + 35 F + 50 S + 15 RM | — | — | Giants, siege creatures, large wagons |
| **Heavy Fortress Gate** | 80 W + 40 RM + 100 S + 15 BP | — | — | Smithing Bench; heavy gatehouse entry |
| **Portcullis** | — | — | 50 RM + 40 S + 12 BP | Smithing Bench; winch-ready |
| **Drawbridge Gate** | 100 W + 30 RM + 20 F + 10 BP | — | — | Smithing Bench; chain-operated |

> **The door leaf is a separate attachment from the doorframe.** That was the specific gap
> blocking P2-001. Doors, gate leaves, portcullises, and drawbridges are attachments or
> complete entry assemblies **repairable or replaceable without destroying surrounding walls.**

### Access and operation

| Mode | Behavior | Authority |
|---|---|---|
| Manual | Player physically opens or closes | Owner or permitted clan member |
| Locked | Bar, lock, or secured mechanism blocks unauthorized use | **Server-authoritative lock state** |
| Clan-authorized | Rank or permission list controls access | Clan permission component |
| Powered | Winch, motor, or future power network operates heavy entry | Authorized interaction plus power validation |

**Damageable mechanisms** — hinges, bars, chains, tracks, rollers, winches, gears, planks,
bands, bolts, rivets — may show targeted damage **while authoritative health remains on the
structure component.**

## 12. Sheet 8 — Fences and perimeter defenses

Fence foundations follow uneven land **independently of full building foundations.** Corners,
height transitions, and gates snap directly into the perimeter line, allowing practical
creature pens and defensive compounds **without flattening terrain.**

| Piece | Timber / Basic | Masonry | Forged Metal | Notes |
|---|---|---|---|---|
| **Fence Support Post** | 8 W + 3 F | 12 S + 3 W | 5 RM + 6 S + 1 BP | Vertical fence support |
| **Timber Fence** | 12 W + 5 F | — | — | Basic perimeter |
| **Stable Fence** | 16 W + 6 F | — | — | Mount and livestock enclosure |
| **Creature Pen Wall** | 24 W + 8 F | — | — | Tall containment wall |
| **Palisade Wall** | 35 W + 12 F | — | — | Early defensive perimeter |
| **Masonry Perimeter Wall** | — | 50 S + 15 W | — | Midgame perimeter |
| **Forged Metal Perimeter Wall** | — | — | 25 RM + 20 S + 8 BP | Endgame perimeter |
| **Low Defensive Wall** | — | 30 S + 8 W | — | Low cover |
| **Battlement Wall** | — | 50 S + 12 W | — | Walkable crenellated wall |
| **Spike Barricade** | 20 W + 8 F | — | — | Temporary obstacle — **see C-33** |
| **Reinforced Barricade** | 25 W + 8 RM + 8 F | — | — | Heavy temporary obstacle |

**Territory-spam controls.** Isolated fence foundations, support posts, and disconnected single
walls **decay faster** than connected maintained compounds. Critical resources, spawn pockets,
boss entrances, rivers, mountain passes, and travel corridors use no-build or
minimum-clearance volumes. **Fence pieces cannot be deeply buried, placed below world
collision, or used to hide invulnerable support geometry.** Regional per-clan piece budgets and
abandonment cleanup remain server configurable.

## 13. Sheet 9 — Mountain Building Kit

**The primary improvement over standard slope construction.** It replaces foundation-lowering
tricks, hidden pillar forests, and unreliable cliff snapping with **explicit adjustable pieces
and visible support.**

| Piece | Timber / Basic | Masonry | Forged Metal | Notes |
|---|---|---|---|---|
| **Adaptive Foundation** | 40 W + 16 F + 4 RM | 70 S + 25 W + 4 RM | 35 RM + 35 S + 12 BP | Adjustable legs; Smithing Bench hardware |
| **Stepped Foundation** | 36 W + 14 F | 75 S + 25 W | 36 RM + 36 S + 12 BP | Fixed vertical offsets |
| **Adjustable Stilt Foundation** | 45 W + 18 F + 6 RM | 65 S + 25 W + 6 RM | 35 RM + 30 S + 10 BP | Steep terrain and water edges |
| **Cliff Anchor** | 8 RM + 10 S + 2 BP | — | — | Smithing Bench; visible rock anchor |
| **Double Cliff Anchor** | 16 RM + 18 S + 4 BP | — | — | Heavy/long-span anchor |
| **Ledge Platform** | 30 W + 12 F + 6 RM | 50 S + 18 W + 8 RM | 28 RM + 24 S + 8 BP | Requires cliff anchor or valid support |
| **Retaining Wall** | — | 50 S + 12 W | 25 RM + 30 S + 8 BP | Terrain terrace support |
| **Rock Brace** | 20 W + 8 F + 4 RM | 20 S + 8 W + 4 RM | 12 RM + 8 S + 3 BP | Locks framing to mountain surface |
| **Cantilever Beam** | 18 W + 8 F | 30 S + 10 W | 16 RM + 14 S + 4 BP | Same global cantilever module |
| **Cliff Stair Platform** | 30 W + 12 F + 6 RM | 50 S + 18 W + 8 RM | 28 RM + 24 S + 8 BP | Anchored mountain landing |
| **Switchback Landing** | 20 W + 8 F | 35 S + 12 W | 18 RM + 16 S + 5 BP | Shared traversal module |
| **Quarry Platform** | 80 W + 60 S + 15 RM + 10 F | — | — | Heavy hybrid mining platform |
| **Cliffside Railing** | 10 W + 4 F + 2 RM | 14 S + 4 W + 2 RM | 8 RM + 6 S + 2 BP | Extra-secure edge railing |

**All 13 pieces now priced. VS-B2 stepped and VS-B3 retaining build tests are unblocked.**

**Mountain placement rules.** Cliff Anchors attach only to approved rock material and
surface-angle ranges; **the anchor head must remain visible and damageable.** Adaptive
Foundations handle moderate uneven ground — steeper drops require Stilts, Pillars, Retaining
Walls, Rock Braces, or Cliff Anchors. **Large Ledge and Quarry platforms require multiple
supports and may not place if their anchor path is inaccessible to attackers.** Retaining Walls
support believable terraces but **do not deform or permanently flatten the landscape.**
Mountain construction must retain valid raid approaches and **cannot fully seal mandatory
creature or player travel routes.**

## 14. Sheet 10 — Bridges, elevated paths, shoreline

| Piece | Timber / Basic | Masonry | Forged Metal | Notes |
|---|---|---|---|---|
| **Short Bridge Deck** | 30 W + 12 F | 45 S + 15 W | 22 RM + 20 S + 6 BP | Small-gap deck |
| **Modular Bridge Deck** | 45 W + 18 F | 70 S + 25 W | 35 RM + 35 S + 10 BP | **Standard repeatable span** |
| **Triangle Bridge Junction** | 30 W + 12 F | 50 S + 16 W | 24 RM + 24 S + 7 BP | Three-way angled junction |
| **Bridge Pillar** | 20 W + 8 F | 50 S + 10 W | 20 RM + 25 S + 6 BP | Intermediate vertical support |
| **Bridge Anchor** | 12 RM + 20 S + 4 BP | — | — | Secure bridge endpoint |
| **Suspension Support** | 35 W + 12 F + 8 RM | — | — | Rope-bridge tower/support |
| **Hanging Rope Bridge** | 40 W + 40 F + 20 H + 4 RM | — | — | **Players only; no carts/wagons** |
| **Reinforced Timber Bridge** | 90 W + 30 F + 12 RM | — | — | Heavy timber prefab span |
| **Masonry Arch Bridge** | — | 100 S + 25 W + 8 RM | — | High-load permanent arch module |
| **Forged Metal Span Bridge** | — | — | 45 RM + 35 S + 12 BP | Long, durable truss span |
| **Catwalk Junction** | 20 W + 8 F | 35 S + 12 W | 18 RM + 16 S + 5 BP | Multi-direction catwalk node |
| **Shore Foundation** | 40 W + 15 F + 10 S | 50 S + 18 W | 28 RM + 25 S + 8 BP | Land or very shallow water |
| **Water Stilt Foundation** | 50 W + 20 F + 6 RM | 70 S + 20 W + 6 RM | 32 RM + 30 S + 10 BP | Requires valid water depth |
| **Pier Segment** | 45 W + 16 F + 4 RM | 60 S + 20 W + 6 RM | 30 RM + 25 S + 8 BP | End-to-end dock extension |
| **Dock Platform** | 70 W + 25 F + 8 RM | 90 S + 30 W + 8 RM | 40 RM + 35 S + 12 BP | Large loading/mooring platform |

### Bridge span and water rules

| Span | Required support | Typical use |
|---|---|---|
| One deck / short gap | Two valid endpoints; no center pillar | Streams and small ravines |
| Two to three decks | Anchors plus one center pillar or equivalent arch | Carts, mounts, settlement paths |
| Four or more decks | Multiple pillars, suspension supports, or metal truss validation | Major ravines and clan infrastructure |
| Hanging Rope Bridge | Suspension supports at both ends | Players and light companions only |
| Shore Foundation | Land or very shallow water contact | Dock transitions, shoreline buildings |
| Water Stilt Foundation | Valid water depth **and terrain contact below** | Piers, fishing platforms, waterfront bases |

**Water structures cannot block entire navigable rivers, coastlines, or required channels.**
Deep-ocean placement requires later specialized systems and is **not** supported by the basic
Water Stilt Foundation. Wide bridges validate clearance for carts, mounts, and hauling
creatures before placement.

## 15. Sheet 11 — Temporary survival structures

Temporary structures support **survival and travel, not domination.** They place quickly, use
basic materials, have low durability, and decay faster when abandoned or outside an active
upkeep area.

| Structure | Recipe | Crafting | Role / restriction |
|---|---|---|---|
| **Lean-To Shelter** | 20 W + 15 F + 6 H | Hand | Very weak; quick pickup, fast abandonment decay |
| **Primitive Tent** | 15 W + 30 F + 12 H | Hand | Portable weather shelter |
| Bedroll | 25 F + 12 H | Hand | Temporary respawn point |
| Campfire | 15 S + 8 W + 4 Flint | Hand | Cooking, warmth, light |
| Small Storage Crate | 25 W + 10 F | Hand | Early personal storage |
| Drying Rack | 30 W + 15 F | Hand | Preservation station |
| Primitive Rain Collector | 35 W + 20 F + 10 H | Primitive Workbench | Limited rainwater storage |
| **Temporary Spike Barricade** | 20 W + 8 F | Hand | Low durability; **cannot replace permanent walls** |
| **Creature Tether Post** | 12 W + 8 F + 4 H | Hand | One compatible creature |
| **Field Repair Station** | 35 W + 20 S + 10 F + 4 H | Primitive Workbench | Basic field repairs only |

**Rules.** Eligible structures can be packed up during their pickup grace period **or while
undamaged and outside combat.** Temporary Spike Barricades **cannot snap into long permanent
fortress lines** and receive strict local placement caps. Bedrolls provide limited or
cooldown-governed respawn rather than permanent base ownership. **Out-of-upkeep temporary
structures decay 50–70% faster** than maintained permanent structures by default.

> The five shared entries — Bedroll, Campfire, Small Storage Crate, Drying Rack, Primitive
> Rain Collector — are **identical** to their Resources bible recipes. Verified, no conflict.

## 16. Sheet 12 — Settlement utility structures

Utilities remain **placeable objects rather than structural support members.** Heavy items
require a foundation or sufficiently supported floor.

| Structure | Recipe | Crafting | Function |
|---|---|---|---|
| **Feeding Trough** | 30 W + 15 S + 6 F | Primitive Workbench | Area feeding for compatible creatures |
| **Hitching Rail** | 25 W + 10 F + 4 H | Hand / Workbench | Secures multiple small/medium creatures |
| **Stable Wall** | 20 W + 8 F | Hand / Workbench | Stable enclosure module |
| **Stable Gate** | 20 W + 8 F + 4 H | Primitive Workbench | Stable access |
| **Nesting Platform** | 35 W + 25 F + 10 H | Primitive Workbench | Breeding/nesting surface |
| **Saddle Rack** | 25 W + 10 F + 4 H | Primitive Workbench | Saddle storage/display |
| **Creature Ramp** | 45 W + 18 F | Primitive Workbench | Wide stable access |
| **Small Crop Plot** | 20 W + 30 F + 20 Clay | Primitive Workbench | Small crops |
| **Medium Crop Plot** | 35 W + 50 F + 40 Clay | Primitive Workbench | Medium crops |
| **Large Crop Plot** | 60 W + 80 F + 70 Clay | Primitive Workbench | Large/high-yield farming |
| **Mushroom Bed** | 30 W + 40 F + 20 Clay + 10 Common Mushrooms | Primitive Workbench | Requires compatible humidity/temperature |
| **Player-Built Well** | 60 S + 40 W + 15 RM + 8 BP | Smithing Bench | **Only in valid groundwater areas** |
| **Large Rain Collector** | 70 W + 35 F + 20 H + 10 Clay | Primitive Workbench | Settlement-scale rain storage |
| **Water Tank** | 50 W + 30 Clay + 10 RM + 4 BP | Smithing Bench | Large stored Water capacity |
| **Water Intake and Tap** | 20 RM + 30 S + 8 BP | Smithing Bench | River/lake intake plus outlet tap |
| **Large Wooden Storage** | 60 W + 20 F | Primitive Workbench | General storage — 40 slots / 600 weight |
| **Reinforced Storage** | 50 W + 12 RM + 15 F | Smithing Bench | Stronger storage — 60 slots / 1,200 weight |
| **Mineral Storage Bin** | 50 S + 20 W + 6 RM | Primitive Workbench | Up to **25%** Stone/ore/mineral weight reduction |
| **Wood and Hardwood Rack** | 35 W + 10 F | Hand / Workbench | Up to **25%** Wood/Hardwood weight reduction |
| **Preserving Container** | 40 Clay + 20 W + 8 Salt + 4 RM | Primitive Workbench | Slows food/herb spoilage |
| **Resource Vault** | 80 RM + 120 S + 20 BP | Smithing Bench | High-capacity, high-security — 100 slots / 3,000 weight |

### Specialized storage defaults

| Container | Benefit | Restriction |
|---|---|---|
| Mineral Storage Bin | Up to **25%** weight reduction for Stone, Metal Ore, Coal, Granite, approved minerals | Only while items remain inside |
| Wood and Hardwood Rack | Up to **25%** weight reduction for Wood and Hardwood | No reduction for unrelated items |
| Preserving Container | Up to **50%** slower spoilage for meat, fish, herbs, berries, prepared foods | Requires Salt or later preservation fuel |
| Resource Vault | High weight capacity and structure health; **no universal item-weight reduction** | Requires heavy floor/foundation support |

**Placement validation.** Wells require a valid groundwater area — **they cannot be placed
everywhere.** Water Intakes require approved river or lake water and maintain a valid
connection to the water surface. Crop plots require Dirt, Grass, Farm Soil, or an approved
supported floor; **Fertilizer and Water are operational inputs, not structure ingredients.**
Heavy Water Tanks, Reinforced Storage, Mineral Bins, and Resource Vaults require valid floor
support and **cannot rest on unsupported catwalk ends.** Clan permissions may separately
control viewing, depositing, withdrawing, configuring, and demolishing.

## 17. DH-1 — Granite Reinforcement Kit

**A Dwarven Highlands regional opportunity, not a Dwarf-character privilege and not a separate
global cosmetic tier.** Granite is concentrated in the Highlands, encouraging mining, trade,
conflict, and logistics.

| Upgrade | Requirement | Method | Notes |
|---|---|---|---|
| **Granite Reinforcement Kit** | **20 Granite + 5 RM + 4 BP** | Smithing Bench | Upgrades one standard eligible Masonry module |
| Reinforced Masonry Foundation | 1 kit | Applied in place | Preserves position, ownership, snaps |
| Reinforced Masonry Wall | 1 kit | Applied in place | Moderate durability increase |
| Reinforced Pillar | 1 kit | Applied in place | Improved load-bearing durability |
| Reinforced Archway | 1 kit | Applied in place | **Large Archway requires 2 kits** |
| Reinforced Battlement Wall | **2 kits** | Applied in place | Thickened crenellations and corners |
| Reinforced Retaining Wall | **2 kits** | Applied in place | Stronger mountain terrace support |
| Granite Bridge Anchor | **2 kits** | Applied in place | **Masonry Bridge Anchor only** |
| Granite Quarry Platform | **4 kits** | Applied in place | Heavy regional platform upgrade |

**Balance identity.** Stronger than ordinary Masonry, weaker than Forged Metal. Default target
**~20–30% more maximum health** than the equivalent Masonry piece, with improved resistance to
primitive attacks but **no special immunity to siege damage.** Reinforcement preserves the
original position, snap graph, permissions, attachments, and health percentage.

**Not eligible:** Timber · Forged Metal · Worldforged · temporary structures · furniture ·
stations · pipes · crop plots.

**Visual language:** pale-gray fitted granite, thicker corners, restrained geometric carving,
dark forged brackets.

> **Cross-check passes.** Masonry 2,400 health × 1.25 = **3,000**, exactly the Addendum's
> Granite Masonry value. And the "forces a second Demolition Charge" conclusion is robust to
> the concussive-resistance question: at 0.85× a charge deals 2,210 and at 1.00× it deals
> 2,600 — **both below 3,000, so two charges either way.** See C-34.

---

## 18. Structure health and damage resistance — Addendum Part G

| Tier | Health | Fire | Concussive | Kinetic |
|---|---|---|---|---|
| Temporary | 200 | 2.00× | 1.00× | 1.50× |
| Timber | 800 | 1.80× | 1.00× | 1.20× |
| Masonry | 2,400 | 0.40× | 1.00× | 1.10× |
| **Granite Masonry** | **3,000** | 0.30× | **0.85×** | 1.00× |
| Forged Metal | 6,000 | 0.50× | 1.00× | 0.70× |

**Burn wood, blast stone, batter metal.** Worldforged has no row — it is not craftable.

> Values are **damage-taken multipliers.** 2.00× means double damage. Implement the field as
> `DamageTakenMultiplier`, not "resistance" — see C-28.

**Structure damage from weapons:** Unarmed 1 → Stone tools 8 → Metal weapons 12 →
**Metal Hammer 40.**

### Tier-matched breaching

| | Timber 800 | Masonry 2,400 | Granite 3,000 | Forged Metal 6,000 |
|---|---|---|---|---|
| Fire Flask | 3 | 25 | 42 | 30 |
| Blasting Charge | 1 | 3 | 4 | 7 |
| Demolition Charge | 1 | 1 | **2** | 3 |
| Siege Charge | 1 | 1 | 1 | 1 |

**Explosives are deliberately wasted on Timber.** A Metal Hammer breaches it in ~24 s for free
(40 damage × 20 hits × 1.2 s). **P3-008 therefore passes on Timber bases with no explosive
economy implemented.**

---

## 19. Placed-item weights

**Carried weight is a balance value, not the exact sum of every ingredient.** Small attachments
stay light; full modules are moderate; gates, stations, vaults, quarry platforms, and major
bridge pieces are heavy and **encourage carts, creatures, or clan logistics.**

| Class | Examples | Placed-item weight |
|---|---|---|
| Small attachment | Shutter, railing, ladder, brace | **2–6** |
| Standard module | Wall, floor, ceiling, roof, pillar | **8–15** |
| Heavy module | Foundation, large stair, perimeter wall, anchor | **18–30** |
| Large assembly | Creature gate, bridge span, quarry platform, water tank | **35–60** |
| Major assembly | Fortress gate, portcullis, drawbridge, resource vault | **60–100** |

Crafted structures exist as **inventory items until placed.**

---

## 20. Ownership, permissions, decay

Every placed object stores **owner · clan · rank requirement · personal-lock option · access
list · placement timestamp · last-maintained timestamp.**

**Permission actions are separated:** use/open · deposit · withdraw · configure · repair ·
upgrade · demolish · manage access.

Doors and storage record access changes and selected interactions in a **bounded server audit
log.** Ownership transfer is server-authoritative and **cannot occur while the structure is
contested, damaged inside the recent-combat window, or reserved by another operation.**

**Decay.** Connected maintained compounds use the normal schedule; temporary and isolated spam
pieces decay faster. **Abandoned pieces enter warning, damaged, and removal phases rather than
disappearing without feedback.** No-build protection and structure suppression around
resources are enforced before placement **and revalidated when structures load from saves.**

> **C-22 remains open.** The qualitative decay rules above are complete, but **no numeric decay
> timers exist anywhere.** This is critical because offline raiding is permitted.

---

## 21. Placement transaction

```
Client selects definition and previews local candidate sockets for responsiveness
Client sends desired transform, selected socket IDs, inventory source, definition ID
→ Server validates recipe ownership, range, collision, terrain, no-build volumes,
  support, clan budget, resource suppression, and anti-mesh rules
→ Server reserves materials, creates the authoritative structure, updates the cluster
  graph, commits inventory removal, and replicates the result
→ Any failure cancels the transaction and releases reserved materials
```

**The client never decides successful placement.** Player structures and ancient world
landmarks use **separate** damage and persistence systems.

### Performance for ~80 players

- **No per-piece Tick** for support, permissions, decay, or upgrade logic
- Connected structures replicated and saved **by cluster** with relevance, dormancy, and
  change-based updates
- Identical static pieces use **instancing or batched representation** where interaction and
  damage requirements allow
- Support recalculation is **event-driven and limited to the affected connected component**
- Large bases use spatial partitions and **bounded replication payloads** so distant interior
  changes do not broadcast to the full server
- **All save records are versioned** to support future recipe, socket, and tier migrations

### Authoritative classes

`AMRStructureCluster` · `AMRStructurePiece` · `UMRStructureSupportComponent` ·
`UMRSnapSocketComponent` · `UMRStructurePlacementComponent` ·
`UMRStructurePermissionComponent` · `UMRStructureDamageComponent` ·
`UMRStructureUpgradeComponent` · `DA_MRStructureDefinition` · `ST_MRStructureNodeState`.

---

## 22. Server tuning controls

| Setting | Default design intent |
|---|---|
| `StructureCraftCostMultiplier` | Scales all structure ingredient quantities |
| `StructureHealthMultiplierByTier` | Adjusts Timber, Masonry, Granite, Metal, Worldforged durability |
| `StructureItemWeightMultiplier` | Adjusts carried placeable weight |
| `StructurePickupGraceSeconds` | **Default 300** |
| `StructureDemolitionRecoveryMultiplier` | Owner recovery after grace period |
| `StructureDecayMultiplier` | Global decay speed |
| `TemporaryStructureDecayMultiplier` | Faster temporary abandonment decay |
| `IsolatedPieceDecayMultiplier` | Accelerated spam-piece cleanup |
| `MaxStructuresPerClanRegion` | Regional structure budget |
| `SupportSpanMultiplier` | Adjusts legal unsupported span |
| `MountainAnchorRequirementMultiplier` | Required anchors for platform size |
| `BridgeSpanMultiplier` | Decks permitted between supports |
| `GraniteReinforcementHealthBonus` | **Default target 20–30% above Masonry** |

---

## 23. Production order — maps onto P2

| Milestone | Scope | Exit condition |
|---|---|---|
| 1 | Core grid — square/triangle foundations, walls, floors, ceilings, doorframes, basic snapping | Build a stable one-room Timber base and **upgrade it in place** |
| 2 | Support graph — pillars, beams, span validation, local collapse | Server correctly handles removal and reconnects |
| 3 | Core tiers — Masonry and Forged Metal definitions, upgrade transactions | **Same footprint and attachments survive tier changes** |
| 4 | Roof and traversal — simplified roof set, stairs, ramp modes, ladders, railings | Multiple creative layouts without extra recipe clutter |
| 5 | Perimeter and entry — fences, gates, permissions, locks | Creature compounds and clan access work in multiplayer |
| 6 | Mountain kit — adaptive/stepped/stilt foundations, anchors, retaining walls | **Reliable steep-terrain construction without anti-mesh exploits** |
| 7 | Bridges and shore — spans, water foundations, docks | Validated river/ravine crossings and shoreline bases |
| 8 | Utilities — creature, farming, water, storage | Settlement loop works with permissions and weight limits |
| 9 | Granite upgrade — regional kit, visuals, balance, repair | Eligible Masonry upgrades correctly and **remains below Metal** |
| 10 | Worldforged | Added **after** world-level progression is finalized |

## 24. Validation checklist

- [ ] Every piece has a unique data definition, recipe, item weight, tier, health class, snap
      tags, support tags, and save version
- [ ] All Timber, Masonry, and Forged Metal core modules share **identical authoritative
      dimensions and compatible sockets**
- [ ] Concept-art measurements are **never** imported as production values without checking the
      3 m global grid
- [ ] Every placement path is server validated and rejects buried, unreachable, below-world, or
      excessive terrain intersection
- [ ] No-build volumes protect spawns, bosses, caves, rivers, landmarks, and required routes
- [ ] Cluster support, collapse, pickup, upgrade, repair, demolition, and inventory reservation
      pass **duplication and restart tests**
- [ ] Player, mount, cart, companion, and giant-creature clearances tested with representative
      collision capsules
- [ ] World Partition streaming **does not unload supports while dependent visible structures
      remain relevant**
- [ ] Obsolete Sheet 4 and canceled Sheet 13 are excluded

---

## 25. What remains undefined

| Gap | Status |
|---|---|
| **Worldforged recipe** | **Intentionally deferred.** Do not invent a placeholder ingredient |
| **Numeric decay timers** | Undefined — C-22, critical given offline raiding |
| **Per-piece health values** | Only tier-level health exists. "Health class" per piece is referenced by the validation checklist but never enumerated |
| **Exact per-piece placed weights** | Only the five class ranges in §19 exist |
| **Siege Weapons, Automated Defenses, Power, and Advanced Utility Design Bible** | Named as the next structure-system dependency. Partly superseded by Addendum Part G |
