PRIMAL EARTH

# Global Building and Structure
Design Bible
Modular progression • Snap logic • Mountain construction • Crafting recipes • Multiplayer architecture
TEMPORARY  →  TIMBER  →  MASONRY  →  FORGED METAL  →  WORLDFORGED REINFORCEMENT
Design Authority
Global player-buildable structures use one universal visual and mechanical system.
The only approved regional structural upgrade in this edition is the Dwarven Highlands Granite Reinforcement Kit.
Version 1.0  •  July 2026

# 0. Document Scope and Contents

| AUTHORITATIVE MEASUREMENT RULE All dimensions printed inside concept art are illustrative. The final technical building grid in this document is authoritative: 3 m × 3 m square module, 3 m wall width, 3 m wall height, and 1.5 m half-height. Sheet 1 and Sheet 2 show 4 m labels, and Sheet 6 mentions a 1 m grid; those embedded labels are not production specifications. |
|---|

This document converts the approved visual concepts into a production-ready global building framework for Unreal Engine 5. It defines the build tiers, structure registry, default material recipes, snapping, support, collapse, upgrades, mountain construction, access control, PvP restrictions, replication strategy, and the Dwarven Highlands Granite Reinforcement Kit.

## Contents
1. Global Design Decisions and Exclusions
2. Structure Progression and Crafting Rules
3. Universal Grid, Placement, and Snap Logic
4. Support Graph, Stability, Collapse, and Demolition
5. Sheet 1 — Structural Tier Progression
6. Sheet 2 — Foundations and Floor Pieces
7. Sheet 3 — Walls, Openings, and Arches
8. Sheet 4 — Simplified Ceilings and Roof System
9. Sheet 5 — Structural Supports and Bracing
10. Sheet 6 — Stairs, Ramps, and Traversal
11. Sheet 7 — Doors, Gates, and Entry Systems
12. Sheet 8 — Fences and Perimeter Defenses
13. Sheet 9 — Mountain Building Kit
14. Sheet 10 — Bridges, Elevated Paths, and Shoreline Construction
15. Sheet 11 — Temporary Survival Structures
16. Sheet 12 — Settlement Utility Structures
17. DH-1 — Granite Reinforcement Kit
18. Inventory, Storage, Permissions, and Decay
19. UE5 Multiplayer Technical Architecture
20. Production Order and Validation Checklist
Appendix A — Master Recipe Index and Tuning Notes

# 1. Global Design Decisions and Exclusions

## Locked global direction
One universal player-building system is used by every playable race. There are no Elven, Human, Orcish, Goblin, Atlantean, or general Dwarven cosmetic structure libraries.
World ruins, cultural landmarks, mines, temples, bridges, and settlements may use unique environment art. Those are not player-buildable race skins.
The complete structural progression is Temporary Survival Objects → Timber → Masonry → Forged Metal → Worldforged Reinforcement.
Worldforged is an endgame reinforcement layer applied to Forged Metal. It is not a fourth duplicate library of foundations, walls, roofs, and gates.
The Dwarven Highlands Granite Reinforcement Kit is the only approved regional structure upgrade in this edition. Any player can use it after obtaining Granite.
Dedicated generic watchtowers, gatehouses, firing decks, archer platforms, and siege-support buildings were intentionally removed. Players construct those forms from the modular pieces already available.
Actual siege weapons, automated defenses, power devices, and turrets are separate placeable-equipment systems and are outside this document.

## Approved concept set

| Sheet | Status | Authority |
|---|---|---|
| 1–3 | Approved | Tier progression; foundations/floors; walls/openings |
| 4 revised | Approved | Simplified ceiling and roof set; replaces the first Sheet 4 draft |
| 5–12 | Approved | Supports; traversal; entries; perimeters; mountain kit; bridges/shore; temporary; utilities |
| 13 | Canceled | Defensive building sheet removed as redundant |
| DH-1 | Approved | Dwarven Highlands Granite Reinforcement Kit |

# 2. Structure Progression and Crafting Rules

## Tier purposes

| Stage | Primary materials | Role | Default crafting location |
|---|---|---|---|
| Temporary | Wood, Fiber, Hide, Stone, Flint | First-night survival and expedition camps | Hand Crafting / Camp Crafting |
| Timber | Wood + Fiber | Fast early permanent building | Hand Crafting or Primitive Workbench |
| Masonry | Stone + Wood | Midgame fire-resistant defense | Primitive Workbench |
| Forged Metal | Refined Metal + Stone + Binding Paste | Endgame standard PvP construction | Smithing Bench |
| Worldforged | Forged Metal structure + future world-level reinforcement component | Post-metal endgame reinforcement | Future advanced station; recipe intentionally deferred |
| Granite Masonry | Eligible Masonry structure + Granite Reinforcement Kit | Regional upgrade between Masonry and Forged Metal | Smithing Bench + in-place application |

| WORLDFORGED RECIPE STATUS Worldforged is visually approved but is not yet craftable in the current production phase. Its final recipe depends on the future world-level progression and cross-region rare-material economy. No placeholder resource is invented here. All currently craftable structures and the Granite upgrade have complete material quantities. |
|---|

## In-place upgrade material rule
Direct crafting consumes the full recipe printed in the relevant table.
Timber → Masonry consumes 100% of the Stone and 25% of the Wood listed in the Masonry recipe. The existing timber frame is reused.
Masonry → Forged Metal consumes 100% of the Refined Metal, 100% of the Binding Paste, and 50% of the Stone listed in the Forged Metal recipe. The masonry shell is reused.
All fractional values round up to the next whole item.
Upgrade preserves position, rotation, snap links, ownership, clan permissions, attached valid objects, and the structure’s percentage of current health.
Severely damaged structures must be repaired before upgrading. A failed server validation refunds every reserved ingredient.

## Resource simplicity
Base building intentionally uses a small material vocabulary. Timber relies on Wood and Fiber. Masonry relies on Stone and Wood. Forged Metal relies on Refined Metal, Stone, and the single universal binder, Binding Paste. Specialized terrain hardware may add modest Refined Metal to early mountain and water pieces, while utility structures may use Hide, Clay, Salt, or other resources only when the function clearly requires them.

# 3. Universal Grid, Placement, and Snap Logic

| Specification | Authoritative value | Purpose |
|---|---|---|
| Square module | 3 m × 3 m | Foundations, floors, ceilings, and standard room planning |
| Full wall | 3 m wide × 3 m tall | Shared dimensions across Timber, Masonry, and Forged Metal |
| Half wall | 3 m wide × 1.5 m tall | Split levels, rail-height walls, terrain transitions |
| Triangle module | 3 m edge length | Radial, angled, hexagonal, and irregular layouts |
| Rotation steps | 15°, 30°, 45°, 90° | Precision placement without unrestricted exploit rotation |
| Adaptive foundation leg range | Maximum 2.5–3 m | Moderate uneven terrain before pillars/stilts are required |
| Standard unsupported span | 2 modules from valid support | Readable ARK-inspired support limit |
| Pickup grace period | 5 minutes by default | Correct placement mistakes without permanent relocation abuse |

## Placement modes
Smart Snap chooses the most likely compatible socket using camera direction, player position, structure orientation, and surface angle.
Cycle Snap manually rotates through valid nearby sockets.
Precision Placement permits small safe offsets, fixed-angle rotation, mirroring, and inside/outside orientation.
Terrain Fit extends approved foundation legs or pillars to real terrain while keeping the upper build surface level.
Free Placement is reserved for stations, furniture, storage, decoration, and small utilities. Primary structure pieces remain support-validated.

## Socket families

| Socket family | Typical pieces | Rules |
|---|---|---|
| Edge | Walls, floors, roofs, fences | Matches module length and orientation |
| Corner | Pillars, beams, roof corners | Maintains clean intersections |
| Center | Pillars, hatches, stations | Used for centered load or access |
| Top / Bottom | Walls, pillars, stairs, roofs | Vertical stacking and height transitions |
| Inside / Outside face | Walls, shutters, doors | Player-controlled finished-face direction |
| Beam end | Horizontal, diagonal, cantilever, bridge members | Transfers structural support |
| Terrain support | Adaptive legs, stilts, retaining walls | Requires visible valid terrain contact |
| Cliff anchor | Ledge platforms, braces, bridge endpoints | Only validated rock materials; anchor head remains targetable |

# 4. Support Graph, Stability, Collapse, and Demolition

## Server-authoritative support graph
Connected pieces are grouped into a managed structure cluster. The server recalculates support only when a support-affecting event occurs: placement, removal, destruction, upgrade, validated world-event terrain change, or cluster merge/split. Individual pieces do not tick every frame.

| Support state | Player feedback | Meaning |
|---|---|---|
| Stable | Green preview / inspection line | Fully supported inside normal span |
| Braced | Blue preview / inspection line | Valid through beams, arches, anchors, or braces |
| Stressed | Amber preview / warning sound | Valid but near maximum span or load limit |
| Unsupported | Red preview / blocked placement | No valid path to terrain, foundation, pillar, retaining wall, or anchor |

## Support transfer and span
Valid support sources: grounded foundation, valid adaptive/stilt legs, terrain-touching pillar, retaining wall, cliff anchor, bridge anchor, and future approved vehicle/platform support.
Support transfers through foundations, pillars, walls, beams, arches, braces, anchors, retaining walls, bridge members, and supported floors.
Decoration, storage, stations, doors, shutters, and crop plots do not transfer structural support.
Baseline floors and ceilings extend two modules from a valid support. Timber beams add one module, Masonry arches add one module, and Forged Metal support beams add two modules.
Bridges use separate span rules and must add anchors or pillars as distance increases.

## Localized collapse
When a critical support is destroyed, the server recalculates only the connected affected cluster. Unsupported pieces enter a 3–5 second unstable state with cracking, dust, sound, and warning feedback, then the unsupported local section collapses. Unrelated supported areas remain intact. Collapse-generated resource recovery is intentionally low during enemy destruction.

## Pickup, demolition, and anti-duplication
Recently placed owned pieces may be picked up during the default 5-minute grace period.
After the grace period, owner demolition returns a configurable partial amount. Enemy destruction returns little or no direct material.
Resources are reserved server-side before craft, upgrade, repair, pickup, demolition, or replacement operations.
Dropped bags and collapse drops receive unique saved identifiers so restarts cannot duplicate contents.
Worldforged and Granite upgrades do not guarantee full recovery of rare reinforcement inputs.

Approved Sheet 1 — Structural Tier Progression.

# 5. Sheet 1 — Structural Tier Progression
The same compact shelter demonstrates the global progression. Every tier preserves the same footprint, collision envelope, snap positions, doorway clearances, and roof pitch. Players upgrade in place instead of demolishing and rebuilding.

| Tier | Visual language | Gameplay identity |
|---|---|---|
| Timber | Rough-cut beams, planks, lashings, visible braces | Fast, light, fire-vulnerable, easy to repair |
| Masonry | Fitted stone blocks with timber inner supports | Heavier, fire-resistant, general PvP defense |
| Forged Metal | Dark riveted plates, heavy frame, stone lower support | High durability, expensive, advanced siege target |
| Worldforged | Additional braces, protected seams, restrained ancient detailing | Future endgame reinforcement of Forged Metal; not a new module library |

| NO RACE-SPECIFIC PLAYER STRUCTURE SKINS The visual progression above is universal. Race choice never changes the player’s base structure library. Regional ruins may remain culturally distinct as environment art. |
|---|

Approved Sheet 2 — Foundations and Floor Pieces.

# 6. Sheet 2 — Foundations and Floor Pieces
Foundations establish the module grid, terrain relationship, support source, and future upgrade path. Square and triangle modules allow straight, diagonal, radial, hexagonal, courtyard, and irregular layouts without an excessive number of recipes.

## Foundation and floor recipe registry

| Structure / Piece | Timber or Basic | Masonry | Forged Metal | Notes / Station |
|---|---|---|---|---|
| Square Foundation | 30 Wood + 12 Fiber | 60 Stone + 20 Wood | 30 Refined Metal + 30 Stone + 10 Binding Paste | Hand/Workbench; Smithing Bench for metal |
| Triangle Foundation | 20 Wood + 8 Fiber | 40 Stone + 12 Wood | 20 Refined Metal + 20 Stone + 6 Binding Paste | Matches square edge length |
| Half Foundation | 15 Wood + 6 Fiber | 30 Stone + 10 Wood | 15 Refined Metal + 15 Stone + 5 Binding Paste | Half-width slope and gap filler |
| Square Floor/Ceiling | 20 Wood + 8 Fiber | 35 Stone + 12 Wood | 18 Refined Metal + 20 Stone + 6 Binding Paste | Also serves as flat roof |
| Triangle Floor/Ceiling | 14 Wood + 6 Fiber | 24 Stone + 8 Wood | 12 Refined Metal + 14 Stone + 4 Binding Paste | Angled and radial layouts |
| Half Floor/Ceiling | 10 Wood + 4 Fiber | 18 Stone + 6 Wood | 9 Refined Metal + 10 Stone + 3 Binding Paste | Half-span filler |
| Fence Foundation | 8 Wood + 4 Fiber | 18 Stone + 4 Wood | 8 Refined Metal + 10 Stone + 2 Binding Paste | Independent perimeter snap line |

## Placement rules
Foundations may sink only a limited amount into terrain and must retain visible, damageable geometry.
Triangle foundations use a 3 m edge to match the square grid cleanly.
Foundation corners expose pillar sockets; edges expose wall, fence, floor, and adjacent-foundation sockets.
Foundation spam that is isolated from a real structure receives accelerated decay and regional clan-limit enforcement.

Approved Sheet 3 — Walls, Openings, and Arches.

# 7. Sheet 3 — Walls, Openings, and Arches
Walls share one footprint and can be replaced by frames, windows, arches, shutters, or grates without removing adjacent pieces. Inside/outside orientation is explicit at placement and remains editable during the pickup grace period.

## Wall and opening recipe registry

| Structure / Piece | Timber or Basic | Masonry | Forged Metal | Notes / Station |
|---|---|---|---|---|
| Full Wall | 20 Wood + 8 Fiber | 40 Stone + 12 Wood | 20 Refined Metal + 20 Stone + 6 Binding Paste | Standard 3 m wall module |
| Half Wall | 12 Wood + 5 Fiber | 24 Stone + 8 Wood | 12 Refined Metal + 12 Stone + 4 Binding Paste | Two stack to full height |
| Sloped Wall — Left | 14 Wood + 6 Fiber | 28 Stone + 8 Wood | 14 Refined Metal + 14 Stone + 4 Binding Paste | Matches roof pitch |
| Sloped Wall — Right | 14 Wood + 6 Fiber | 28 Stone + 8 Wood | 14 Refined Metal + 14 Stone + 4 Binding Paste | Mirrored roof-end piece |
| Doorframe | 18 Wood + 8 Fiber | 36 Stone + 12 Wood | 18 Refined Metal + 18 Stone + 6 Binding Paste | Standard replaceable opening |
| Double Doorframe | 30 Wood + 12 Fiber | 60 Stone + 20 Wood | 30 Refined Metal + 30 Stone + 10 Binding Paste | Wide player/cart opening |
| Windowframe | 16 Wood + 6 Fiber | 32 Stone + 10 Wood | 16 Refined Metal + 16 Stone + 5 Binding Paste | Accepts shutter or grate |
| Open Archway | 18 Wood + 6 Fiber | 40 Stone + 10 Wood | 18 Refined Metal + 20 Stone + 5 Binding Paste | No door attachment required |
| Large Archway | 30 Wood + 10 Fiber | 70 Stone + 18 Wood | 30 Refined Metal + 35 Stone + 9 Binding Paste | Cart and large-entry clearance |
| Window Shutter | 12 Wood + 4 Fiber + 2 Hide | — | — | Universal wooden attachment |
| Defensive Shutter | 10 Wood + 6 Refined Metal + 2 Hide + 2 Binding Paste | — | — | Smithing Bench; reinforced attachment |
| Forged Metal Wall Grate | — | — | 12 Refined Metal + 4 Stone + 2 Binding Paste | Smithing Bench; secure ventilation/opening |

## Opening replacement rules
A Full Wall may be replaced by a Doorframe, Windowframe, or Open Archway if attached objects remain valid.
Door and shutter attachments are separate from their frames and can be swapped without rebuilding the wall module.
The server checks overlap, inventory reservation, lock state, and attachment ownership before replacement.
Sloped walls automatically match the approved roof pitch and mirror left/right without separate snap systems.

Approved revised Sheet 4 — Ceilings and Roof System.

# 8. Sheet 4 — Simplified Ceilings and Roof System
The revised roof system intentionally removes unnecessary recipe clutter. Floor/Ceiling pieces also serve as flat roofs. Roof ridges and corner caps are generated from neighboring pieces rather than crafted as separate items.

## Roof and access recipe registry

| Structure / Piece | Timber or Basic | Masonry | Forged Metal | Notes / Station |
|---|---|---|---|---|
| Sloped Roof Panel | 24 Wood + 10 Fiber | 28 Stone + 16 Wood | 16 Refined Metal + 16 Stone + 5 Binding Paste | One standard roof slope |
| Triangle Sloped Roof Panel | 16 Wood + 7 Fiber | 20 Stone + 10 Wood | 10 Refined Metal + 10 Stone + 3 Binding Paste | For triangle/radial layouts |
| Adaptive Roof Corner | 20 Wood + 8 Fiber | 24 Stone + 12 Wood | 12 Refined Metal + 12 Stone + 4 Binding Paste | Auto-configures inner, outer, or end cap |
| Hatchframe | 20 Wood + 8 Fiber | 35 Stone + 12 Wood | 16 Refined Metal + 18 Stone + 5 Binding Paste | Replaces square floor/ceiling |
| Trapdoor | 12 Wood + 4 Fiber + 2 Hide | — | 8 Refined Metal + 4 Wood + 2 Binding Paste | Attachment; timber or metal variant |

## Automatic roof behavior
Opposing Sloped Roof Panels generate a clean ridge automatically.
The Adaptive Roof Corner changes among inner valley, outer corner, and end-cap states based on neighboring roof pieces.
Square, Triangle, and Half Floor/Ceiling modules create flat rooftops and irregular interior floors.
Hatchframes replace a Square Floor/Ceiling in place; Trapdoors attach to the Hatchframe.
Unsupported roof and ceiling previews display span warnings before placement.

Approved Sheet 5 — Structural Supports and Bracing.

# 9. Sheet 5 — Structural Supports and Bracing
Supports make structural logic visible and give players direct tools for building across slopes, ledges, tall rooms, and wide interiors without excessive hidden pillar spam.

## Support and bracing recipe registry

| Structure / Piece | Timber or Basic | Masonry | Forged Metal | Notes / Station |
|---|---|---|---|---|
| Full Pillar | 12 Wood + 6 Fiber | 30 Stone + 6 Wood | 12 Refined Metal + 15 Stone + 4 Binding Paste | Primary vertical support |
| Half Pillar | 7 Wood + 3 Fiber | 16 Stone + 4 Wood | 7 Refined Metal + 8 Stone + 2 Binding Paste | Half-height support |
| Adjustable Pillar | 20 Wood + 8 Fiber + 4 Refined Metal | 30 Stone + 8 Wood + 4 Refined Metal | 16 Refined Metal + 12 Stone + 4 Binding Paste | Smithing Bench; controlled height adjustment |
| Vertical Beam | 10 Wood + 4 Fiber | 18 Stone + 6 Wood | 8 Refined Metal + 8 Stone + 2 Binding Paste | Aligns with wall/pillar sockets |
| Horizontal Beam | 12 Wood + 5 Fiber | 20 Stone + 6 Wood | 10 Refined Metal + 10 Stone + 3 Binding Paste | Transfers floor and roof support |
| Diagonal Brace | 8 Wood + 4 Fiber | 12 Stone + 4 Wood | 6 Refined Metal + 6 Stone + 2 Binding Paste | Resists lateral force |
| Cross Brace | 14 Wood + 6 Fiber | 20 Stone + 6 Wood | 10 Refined Metal + 10 Stone + 3 Binding Paste | Two-direction bracing |
| Masonry Arch Support | — | 50 Stone + 12 Wood | — | Masonry wide-span support |
| Forged Metal Support Beam | — | — | 16 Refined Metal + 16 Stone + 5 Binding Paste | Long-span load beam |
| Cantilever Beam | 18 Wood + 8 Fiber | 30 Stone + 10 Wood | 16 Refined Metal + 14 Stone + 4 Binding Paste | Short controlled overhang |

## Support performance targets

| Member | Additional support allowance | Primary role |
|---|---|---|
| Timber Horizontal Beam | +1 module | Early halls, decks, and roof spans |
| Masonry Arch Support | +1 module | Heavy wide openings and permanent halls |
| Forged Metal Support Beam | +2 modules | Large industrial rooms, bridges, and advanced bases |
| Cantilever Beam | Short controlled overhang only | Balconies, cliff ledges, and platforms |
| Adjustable Pillar | No extra span by itself | Terrain contact and clean floor leveling |

Approved Sheet 6 — Stairs, Ramps, and Traversal.

# 10. Sheet 6 — Stairs, Ramps, and Traversal
Traversal pieces support players, creatures, carts, and mountain construction. The standard Ramp is one recipe with multiple placement angles; players do not craft separate gentle, standard, and steep ramps.

## Traversal recipe registry

| Structure / Piece | Timber or Basic | Masonry | Forged Metal | Notes / Station |
|---|---|---|---|---|
| Full Staircase | 25 Wood + 10 Fiber | 45 Stone + 15 Wood | 22 Refined Metal + 20 Stone + 6 Binding Paste | Floor-to-floor run |
| Half Staircase | 14 Wood + 6 Fiber | 24 Stone + 8 Wood | 12 Refined Metal + 10 Stone + 3 Binding Paste | Half-height run |
| Narrow Staircase | 18 Wood + 8 Fiber | 32 Stone + 10 Wood | 16 Refined Metal + 14 Stone + 4 Binding Paste | Compact player access |
| Wide Creature Staircase | 45 Wood + 18 Fiber | 85 Stone + 30 Wood | 40 Refined Metal + 40 Stone + 12 Binding Paste | Large mounts and carts |
| Switchback Staircase | 60 Wood + 25 Fiber | 110 Stone + 35 Wood | 52 Refined Metal + 50 Stone + 15 Binding Paste | Two runs plus internal turn |
| Switchback Landing | 20 Wood + 8 Fiber | 35 Stone + 12 Wood | 18 Refined Metal + 16 Stone + 5 Binding Paste | Connects stair runs |
| Ramp (selectable angle) | 25 Wood + 10 Fiber | 45 Stone + 15 Wood | 22 Refined Metal + 20 Stone + 6 Binding Paste | Gentle, standard, or steep placement |
| Wide Creature Ramp | 45 Wood + 18 Fiber | 85 Stone + 30 Wood | 40 Refined Metal + 40 Stone + 12 Binding Paste | Low incline for mounts/carts |
| Ladder | 10 Wood + 6 Fiber | — | 6 Refined Metal + 2 Binding Paste | Timber or metal variant |
| Rope Ladder | 4 Wood + 12 Fiber + 6 Hide | — | — | Flexible ledge/hatch access |
| Catwalk | 18 Wood + 8 Fiber | 30 Stone + 10 Wood | 16 Refined Metal + 14 Stone + 4 Binding Paste | Elevated narrow walkway |
| Railing | 8 Wood + 3 Fiber | 12 Stone + 4 Wood | 6 Refined Metal + 6 Stone + 2 Binding Paste | Snaps to floors, stairs, ramps, catwalks |

## Traversal usability
Player stairs prioritize compact interior movement. Wide Creature stairs and ramps use lower rise and greater width.
Catwalks remain narrow enough for efficient elevated connections but must expose valid support paths.
Railings snap to floors, stairs, ramps, catwalks, ledges, and bridge decks.
Ladders attach to floor edges, hatchframes, ceilings, and validated ledges. Rope Ladders are lightweight but less durable.
Creature clearance is validated against the creature-size registry rather than visual guesswork.
Continued in Part 2 — Sections 11–20, Appendix A, and Final Approved Design Foundation.