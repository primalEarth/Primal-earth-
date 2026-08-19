# BUILDING REGISTRY — COMPLETE REFERENCE

**Source:** Global Building & Structure Design Bible v1.0, as reproduced in the Master
Production Handoff and the Implementation Pack, plus the Gameplay Systems Addendum Part G for
structure health and resistance.

> ⚠️ **The Global Building bible itself was never supplied to this repository.** What follows
> is everything recoverable from the documents that quote it. §7 lists exactly what is
> missing. **Do not invent the missing costs** — that is a locked prohibition, and P2-001
> names pieces whose recipes do not exist anywhere in the available set.

---

## 1. One universal system

**One universal player-building system for every race.** There are no Elven, Human, Orcish,
Goblin, Atlantean, or Dwarven cosmetic structure libraries. World ruins, cultural landmarks,
mines, temples, and bridges may use unique environment art — **those are not player-buildable
race skins.**

**Tier progression:**
Temporary Survival Objects → **Timber** → **Masonry** → **Forged Metal** → Worldforged
reinforcement.

**Granite Masonry** sits between Masonry and Forged Metal. It is the **only approved regional
upgrade**, available to any player who obtains Granite. Not a Dwarf privilege.

**Worldforged** is visually approved but **intentionally not craftable.** Its recipe depends
on a future cross-region rare-material economy. **Do not invent a placeholder ingredient.**

## 2. Authoritative grid

| Spec | Value |
|---|---|
| Square module | **3 m × 3 m** |
| Full wall | 3 m wide × 3 m tall |
| Half wall | 3 m × 1.5 m |
| Triangle module | 3 m edge |
| Rotation steps | **15° · 30° · 45° · 90°** |
| Adaptive foundation leg range | max 2.5–3 m |
| Standard unsupported span | **2 modules** from valid support |
| Pickup grace | **300 seconds** |
| Base modeling snap unit | 50 cm |
| Preferred module sizes | 0.5 / 1 / 2 / 4 / 8 / 16 m |

> **Concept-art dimensions are illustrative.** Building bible Sheets 1 and 2 print **4 m**
> labels and Sheet 6 mentions a **1 m** grid. Those are **not** production specifications. The
> 3 m grid above is authoritative.

> **Rotation (C-02):** the product owner ruled **30° is legitimate** — it serves triangle,
> radial, and hexagonal layouts (six 3 m triangles form a hexagon at 60° steps). DH §15 omits
> it and describes rotation per piece category ("90° standard, 45° selected modules, 15°
> terrain-fit infrastructure, free rotation for props"). DH §15 is an **incomplete
> enumeration, not a narrowing.** The flat list wins. **The clause has still not been added to
> the DH bible text.**

**Placement modes:** Smart Snap · Cycle Snap · Precision Placement · Terrain Fit · Free
Placement (utilities, furniture, decoration only — primary structure pieces remain
support-validated).

**Socket families:** Edge · Corner · Center · Top/Bottom · Inside/Outside face · Beam end ·
Terrain support · Cliff anchor.

## 3. Core piece recipes

*W = Wood · F = Fiber · S = Stone · RM = Refined Metal · BP = Binding Paste*

| Piece | Timber | Masonry | Forged Metal |
|---|---|---|---|
| Square Foundation | 30 W + 12 F | 60 S + 20 W | 30 RM + 30 S + 10 BP |
| Triangle Foundation | 20 W + 8 F | 40 S + 12 W | 20 RM + 20 S + 6 BP |
| Full Wall | 20 W + 8 F | 40 S + 12 W | 20 RM + 20 S + 6 BP |
| Half Wall | 12 W + 5 F | 24 S + 8 W | 12 RM + 12 S + 4 BP |
| Square Floor / Ceiling | 20 W + 8 F | 35 S + 12 W | 18 RM + 20 S + 6 BP |
| Doorframe | 18 W + 8 F | 36 S + 12 W | 18 RM + 18 S + 6 BP |
| Full Pillar | 12 W + 6 F | 30 S + 6 W | 12 RM + 15 S + 4 BP |
| Sloped Roof Panel | 24 W + 10 F | 28 S + 16 W | 16 RM + 16 S + 5 BP |
| Full Staircase | 25 W + 10 F | 45 S + 15 W | 22 RM + 20 S + 6 BP |
| Ramp (selectable angle) | 25 W + 10 F | 45 S + 15 W | 22 RM + 20 S + 6 BP |

**Ten pieces. That is the entire available registry.** The Global Building bible's Sheets 2–12
hold the rest.

**Haul weights for reference:** Timber Square Foundation 7.7 · Masonry Square Foundation 29.0
· Forged Metal Square Foundation 31.0.

## 4. Support graph

Connected pieces form a managed **structure cluster.** The server recalculates support **only
on support-affecting events** — placement, removal, destruction, upgrade, validated terrain
change, cluster merge/split. **No per-piece Tick.**

| State | Feedback | Meaning |
|---|---|---|
| Stable | Green | Fully supported inside normal span |
| Braced | Blue | Valid through beams, arches, anchors, braces |
| Stressed | Amber + warning sound | Valid but near maximum span or load |
| Unsupported | Red | No valid path to terrain, foundation, pillar, retaining wall, or anchor |

**Valid support sources:** grounded foundation · valid adaptive/stilt legs · terrain-touching
pillar · retaining wall · cliff anchor · bridge anchor.

**Does NOT transfer support:** decoration · storage · stations · doors · shutters · crop plots.

**Span extensions:** baseline 2 modules from valid support. Timber beams **+1** · Masonry
arches **+1** · Forged Metal support beams **+2** · Cantilever beams give short controlled
overhang only.

**Localized collapse.** On critical support loss the server recalculates only the affected
connected cluster. Unsupported pieces enter a **3–5 second** unstable state with cracking,
dust, sound, and warning feedback, then that local section collapses. **Unrelated supported
areas remain intact.** Collapse recovery during enemy destruction is intentionally low.

**Blast damage does not propagate through the support graph.** A breach triggers normal
support recalculation and the same 3–5 s warning. Explosives are another damage source into
the system, **never a bypass.**

## 5. Upgrade in place

Preserves position, rotation, snap links, ownership, clan permissions, valid attachments,
current health **percentage**, and **`PieceId`**.

| Upgrade | Consumes |
|---|---|
| Timber → Masonry | 100% of the Masonry Stone + **25%** of its Wood |
| Masonry → Forged Metal | 100% Refined Metal + 100% Binding Paste + **50%** Stone |
| Masonry → Granite Masonry | Granite Reinforcement Kit, applied in place |

**Fractions round up.** Severely damaged structures must be repaired before upgrading.
**Failed validation refunds every reserved ingredient.**

## 6. Structure health and damage resistance — PROPOSED (Addendum Part G)

| Tier | Health | Fire | Concussive | Kinetic |
|---|---|---|---|---|
| Temporary | 200 | 2.00× | 1.00× | 1.50× |
| Timber | 800 | 1.80× | 1.00× | 1.20× |
| Masonry | 2,400 | 0.40× | 1.00× | 1.10× |
| **Granite Masonry** | **3,000** | 0.30× | **0.85×** | 1.00× |
| Forged Metal | 6,000 | 0.50× | 1.00× | 0.70× |

**Burn wood, blast stone, batter metal.** Worldforged has no row — it is not craftable.

> **Values are damage-taken multipliers.** 2.00× means double damage. Implement the field as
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

**Granite forces a second Demolition Charge** — 2,600 × 0.85 = 2,210 against 3,000 health. A
25% health increase **doubles** the raid cost. That is where the Granite Reinforcement Kit
earns its price.

**Explosives are deliberately wasted on Timber.** A Metal Hammer breaches it in ~24 s for
free (40 damage × 20 hits × 1.2 s). **P3-008 therefore passes on Timber bases with no
explosive economy implemented.**

## 7. ⚠️ MISSING — Global Building bible Sheets 2–12

**The following pieces are named across the source documents but have NO recipe, health value,
or socket definition in anything supplied.** P2-001's deliverables explicitly name several of
them.

### Named with no recipe

| Sheet | Family | Pieces named, unpriced |
|---|---|---|
| 3 | Walls, openings, arches | Window wall · slit wall · **arch variants** · damaged and collapsed variants |
| 4 | Ceilings and roof system | **Full roof family** beyond one sloped panel · sloped walls that auto-match roof pitch and mirror L/R |
| 5 | Structural supports and bracing | **Timber beam · masonry arch · forged metal support beam · cantilever beam** — all four are referenced by the span-extension rules above and none has a cost |
| 6 | Stairs, ramps, traversal | Stair and ramp variants beyond the two generic entries |
| 7 | Doors, gates, entry systems | **The door leaf itself, as distinct from the doorframe** · gates · reinforced gate base · shutters |
| 8 | Fences and perimeter defenses | All fence pieces · fence foundations · perimeter defenses |
| 9 | **Mountain Building Kit** | **All 13 pieces** — see below |
| 10 | Bridges, elevated paths, shoreline | Bridge decks · piers · elevated paths · shoreline construction |
| 11 | Temporary survival structures | Every temporary-tier object |
| 12 | Settlement utility structures | All utility structures |

### The Mountain Building Kit — 13 pieces, no costs

Adaptive Foundation · Stepped Foundation · Adjustable Stilt Foundation · Cliff Anchor · Double
Cliff Anchor · Ledge Platform · Retaining Wall · Rock Brace · Cantilever Beam · Cliff Stair
Platform · Switchback Landing · Quarry Platform · Cliffside Railing.

This kit is the **deliberate improvement over standard slope construction** — it replaces
foundation-lowering tricks, hidden pillar forests, and unreliable cliff snapping with explicit
adjustable pieces and visible support. It is central to DH-VS1's VS-B2 stepped and VS-B3
retaining build tests, and to every mountain district after.

**Rules that are defined:**
- Cliff Anchors attach only to approved rock material and surface-angle ranges. **The anchor
  head must remain visible and damageable**
- Adaptive Foundations handle moderate uneven ground; steeper drops require Stilts, Pillars,
  Retaining Walls, Rock Braces, or Cliff Anchors
- **Large platforms may not place if their anchor path is inaccessible to attackers**
- Retaining Walls support believable terraces but **do not deform or permanently flatten the
  landscape**
- Foundations and anchors validate real terrain contact and legal slope
- **Terrain Fit cannot create invisible buried structural strength**
- Mountain settlement must preserve multiple raid approaches and **cannot rely on permanent
  landmark boulders as an invulnerable back wall**
- Mountain construction cannot fully seal mandatory travel routes

### Impact

| Ticket | Blocked how |
|---|---|
| **P2-001** | Deliverables name "doorframe, **door**, stair, ramp, pillar, **roof** essentials." The door leaf and the roof family have no costs |
| **P2-003** | Span extensions depend on Timber beams, Masonry arches, and Forged Metal support beams. None is priced, so the +1/+1/+2 rules cannot be exercised |
| **P3-005** | VS-B2 stepped and VS-B3 retaining shelves need the Mountain Building Kit |

**Getting Sheets 2–12 into this repository is the single highest-value document action
remaining.**

## 8. Build categories and restricted zones

**Build categories:** DH-B1 major settlement shelf · DH-B2 regional settlement shelf ·
DH-B3 outpost shelf · DH-B4 expedition/temporary shelf · DH-B5 non-build/protected terrain.

**No-build volumes protect:** spawns · boss caves · boss terminals · artifacts · exploration
notes · progression paths · rivers · mountain passes · travel corridors · landmarks ·
transitions · future-interior entrances.

**Anti-spam and fairness:**
- Prevent spawn blocking and cages on spawn points
- Prevent turret coverage of protected spawn areas
- Return a **specific server-authored placement failure reason** to the build UI
- Isolated fence foundations, support posts, and disconnected single walls **decay faster**
  than connected maintained compounds
- Fence pieces cannot be deeply buried, placed below world collision, or used to hide
  invulnerable support geometry

**Explosives and siege may never damage** terrain, protected landmark boulders, terrain
connectors, the six sealed entrance façades, any structure inside a `Protection.*` volume, or
water bodies. Placement is rejected inside a protected no-build volume, when the blast radius
overlaps a protected spawn corridor, when targeting own-clan structures without
`CanDemolish`, or when the placer is inside a spawn or transition corridor.

> **C-22:** structure **decay rates and timers are undefined**, and this became critical when
> offline raiding was approved. With raiding permitted regardless of owner presence and no
> decay system, abandoned bases accumulate permanently. The qualitative rule above — isolated
> pieces decay faster than maintained compounds — is the only guidance that exists.

## 9. Placement validation flow

```
Client enters build mode and presents a local preview
Client selects definition, transform, orientation, candidate snap socket
→ Server recreates traces and validates inventory, clan permission, collision,
  terrain, support, slope, water, restricted zones, enemy rules, regional limits
→ Server reserves and consumes resources atomically
→ Server spawns or instances the authoritative piece with a stable persistent ID
  and cluster membership
→ Support graph recalculates only for affected cluster events
→ Placement, upgrade, demolition, damage, repair, ownership, and decay are
  logged and saved
```

**The preview never grants authority.** Player structures and ancient world landmarks use
**separate** damage and persistence systems.

## 10. Modular architecture kit — asset families

**Structural (Volume 1):** A Foundations (2 m, 4 m, cliff, stepped, bridge pier, monument
base) · B Walls (plain, window, slit, retaining, damaged, collapsed, industrial, royal,
thermal) · C Columns (square, carved, industrial, royal, broken, cliff-embedded) · D Arches
(freight, road, royal, mine, collapsed, bridge) · E Floors and paving (quarry, hall, freight,
thermal, rough mountain, ceremonial) · F Roofs and shelters (slab, freight, industrial, cliff
canopy, maintenance) · G Bridges and supports · H Retaining walls · I Road infrastructure ·
J Industrial components · K Royal components · L Environmental components.

**Assemblies (Volume 2):** DM Doors (utility, freight, mine, royal, monumental portal) ·
GT Gates (freight checkpoint, mountain pass, industrial yard, processional, monument) ·
BR Bridges (foot, river freight, quarry, industrial, retaining, royal, monument, Great Drop) ·
ST Stairs (settlement, quarry, cliff, royal, monument, service) · RL Railings and parapets ·
FR Freight infrastructure · IN Industrial assemblies · RY Royal assemblies · SM Statues ·
MN Monuments and markers · DK Decorative trim · LA Reusable landmark assemblies.

**Standard sockets:** Road · Arch · Stair · Bridge · Wall · Banner · Brazier · Statue · Cargo ·
Railing · Gate · Traversal.
**Visual states:** pristine · maintained · weathered · damaged · ruined.
**Damage levels:** intact · worn · damaged · ruined. Silhouette-changing ruin damage requires
mesh or assembly variants.

### Library scope targets

| Category | Target |
|---|---|
| Universal structural modules | 65–85 |
| Roads and retaining infrastructure | 28–40 |
| Doors, gates, stairs, railings | 32–46 |
| Bridge modules | 18–26 |
| Freight and quarry components | 35–50 |
| Industrial components | 28–42 |
| Royal and ceremonial components | 24–36 |
| Statues and monuments | 14–22 |
| Environmental ruin pieces | 40–60 |
| Small architectural props | 55–80 |
| Reusable landmark assemblies | 30–45 |
| Unique hero assets/assemblies | 8–14 |
| District material instances | 25–40 |
| Primary decals | 45–70 |
| PCG dressing collections | 8–14 |

Sums to ~455–670 entries; geometry-only ~377–546, consistent with the "~400–600 assets"
figure quoted elsewhere.

**Placed geometry target: 65–75% shared universal/family assets · 20–30% district-specific
reusable modules · 5–10% unique hero geometry.**

### Production standards

1 UU = 1 cm, real-world scale · +X forward, +Z up · pivots: walls bottom-left, columns
center-base, arches ground-center, bridges connection end, props functional base · UV0 primary
tile/trim, UV1 secondary/lightmap, UV2 optional masks · Nanite for carved stone, large walls,
statues, rubble, monumental façades · **custom simplified collision for traversal-critical
architecture** (complex-as-simple only when profiled and approved) · **PCG deterministic,
exclusion-aware, never sole author of landmarks or critical PvP routes.**

**Five-gate asset approval:** design · technical · visual · gameplay · performance.

## 11. Editor tools and validation levels

`BP_DH_ModularAssemblyTool` — grid/socket placement, compatible filtering, district
materials, damage state, validation warnings
`BP_DH_RetainingWallBuilder` — spline walls, stepped height, buttresses, caps, slope and
foundation validation
`BP_DH_BridgeAssembler` — span, deck class, pier spacing, parapet, clearance, supports,
alternate-route checks
`BP_DH_QuarryAssemblyTool` — cut faces, loading platforms, hoists, haul roads, **water-corridor
protection**
`BP_DH_RuinClusterBuilder` — sparse density, courtyards, flooded foundations, traversal
modules, open-space reservation
`BP_DH_EntranceFacadeAssembler` — entrance type, sealed state, forecourt, no-build threshold,
future interior sockets
`EUW_DH_AssetValidator` — naming, scale, pivot, UV, material slots, collision, Nanite,
sockets, metadata
`EUW_DH_RegionMigration` — validate or apply the development-anchor offset

**Validation levels:** `LV_DH_ModularGridTest` · `LV_DH_TraversalClearance` ·
`LV_DH_CollisionValidation` · `LV_DH_MaterialValidation` · `LV_DH_LandmarkAssembly` ·
`LV_DH_PerformanceStress` · `LV_DH_VS1_GameplayTest` · `LV_DH_DedicatedServerSoak`.
