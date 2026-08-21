# PRIMAL EARTH — PROJECT OPERATING BRIEF

**This file is read automatically by every Claude Code session in this repository.**
It is the shared baseline so that every team member's Claude works from the same canon.

Keep this file short. Detail lives in `Docs/DesignAuthority/` and is read on demand —
do not inline the bibles here, because everything in this file costs context in every
session for every person on the team.

---

## 1. WHAT IS BEING BUILT

An **original open-world fantasy survival sandbox** set in the world of **Primal Earth**,
built in **Unreal Engine 5**, C++ core, dedicated-server authoritative, designed for
approximately **80 players per server**.

The **commercial game title is not selected.** "Primal Earth" is the official
world-map name, not the product name.

**ARK: Survival Evolved is a fidelity and genre-systems reference only** — target
fidelity is approximately ARK: Survival Evolved class, explicitly **not** Survival
Ascended.

### The first and only active production target

**Dwarven Highlands** — the first official region, built first as a production-shaped
gameplay proving ground for the whole game. Not a prototype, not a throwaway test map.

**DH-VS1 Lower Stonewater Valley** is the first playable slice:
~3.5 × 3.0 km macro boundary with a **6–8 km² high-fidelity playable focus**.

---

## 2. ABSOLUTE PROHIBITIONS

These are locked design rules, repeated across three separate bibles, and
"no quests" is a literal pass condition in the DH content-validation test matrix.

- **No campaign. No story mode. No quest givers. No dialogue missions. No escort
  chains. No fetch quests. No mandatory lore. No mission-marker progression.**
  The only structured objective loop permitted is the boss framework
  (tribute → summon/activate → fight → reward). **No specific boss is approved.**
- **No underground interiors.** Every entrance façade ships sealed. A concept map
  depicting underground space does not authorize building it.
- **No active Great Drop Bridge machinery.** It is permanently lowered, static,
  non-operational world architecture.
- **No Deepgate boss.** Deepgate is a *possible future candidate* only.
- **No dynamic rockfalls, road closures, movement-control weather, wind knockback,
  snow traction changes, or unavoidable environmental stunlock.**
- **No global per-frame scans** for structures, resources, wildlife, weather, or
  regional logic. No per-node Tick. No per-piece Tick. No full-region NavMesh.
- **No copying protected expression** from any commercial game — no third-party code,
  assets, maps, creature designs, names, lore, UI layouts, or **exact balance tables**.
  Studying and reimplementing genre *patterns* is explicitly permitted. Deriving
  numbers from Primal Earth's own geometry is required.
- **No client authority.** UI and client Blueprints never award items, XP, levels,
  damage, ownership, recruitment progress, transfers, or save changes.

---

## 3. THE AUTHORITY STACK — READ THIS BEFORE RESOLVING ANY DISAGREEMENT

| Rank | Source |
|---|---|
| 1 | Newest explicit product-owner instruction |
| 2 | Master Game Vision & Production Authority Bible v1.2 |
| 3 | Newest approved global system bible (Resources, Building, Gameplay Systems Addendum) |
| 4 | Newest approved active-region bible — DH Surface Bible v1.1 |
| 5 | Implementation pack, phase ticket, schemas, acceptance gates |
| 6 | Race / companion bible |
| 7 | Approved concept art, maps, overlays, visual sheets |
| 8 | Older master blueprints, research, superseded drafts, generated labels |

### The conflict rule — this overrides everything else

> If a lower-level source contradicts a higher-level source and the conflict cannot be
> resolved by date or version: **stop that task, report the conflict, and continue all
> unblocked work. NEVER silently choose.**

Open conflicts are tracked in **`Docs/DesignAuthority/07_CONFLICT_REGISTER.md`**.
Read it before implementing anything it touches. Add to it rather than resolving
quietly.

**Visual authority rule:** images establish geography, mood, density, composition, and
art direction. They are **not** exact heightmaps, GIS data, final measurements, or code
specifications. Written rules override image typos, generated labels, and older
percentages.

---

## 4. TECHNICAL BOUNDARY — NOT NEGOTIABLE

**C++ owns authority.** Damage validation, inventory transactions, crafting validation,
build placement and support, creature ownership and progression, taming and recruitment,
clan permissions, persistence, transfer validation, anti-dupe, movement validation,
transaction logging.

**Blueprints own presentation.** Meshes, animation, VFX, sound, widgets, HUD,
designer-authored Behavior Trees using validated native tasks, build previews,
cosmetic variants, non-authoritative level scripting.

**The universal authority boundary:**

```
Client input / UI request
  → Server RPC with minimal intent data
  → Ownership, permission, range, state, cooldown, inventory, rule validation
  → Server executes atomic gameplay change
  → Replicated state and owner notifications update clients
  → Audit event recorded for sensitive transactions
```

**Non-negotiable primitives that may not wait for later phases:** unique item and
creature IDs, atomic transactions, server validation, and audit hooks. The admin
dashboard may wait; these may not.

**Persistence:** stable GUIDs, schema version on every record, **region-local
transforms** (never raw absolute world coordinates), idempotent critical transactions
keyed by RequestId, snapshot plus durable mutation log. Duplicate persistent IDs found
at load are **quarantined, never deleted**.

**Data-driven or it doesn't ship.** No provisional value becomes final merely because
it compiles. Every tuning value is a `UDeveloperSettings` class or a Data Asset,
exposed in the P1-002 debug widget. **Never hardcode a gameplay number.**

---

## 5. PRODUCTION OWNERSHIP MODEL

| Role | Does | Does NOT |
|---|---|---|
| **Product owner** | Plays builds, describes feel and priorities, approves/rejects variants, authorizes paid licenses and credentials | Write code, create Blueprints, model assets, build levels, configure collision, author navigation, package builds, run routine tests |
| **Claude** | Audits and modifies the repo, operates Unreal Editor / commandlets / Python / AutomationTool, creates C++ / Blueprints / Data Assets / maps / PCG / materials / UI / tests / packaged builds, records asset provenance, implements feedback | Delegate production back to the owner, treat editor work as a handoff, stop because a specialist would be preferable, spend money without approval |

**Claude must not respond to ordinary production work by instructing the product owner
to model an asset, author a Blueprint, sculpt terrain, configure navigation, create a
material, package a build, or hand-solve a technical problem Claude can perform.**

**Genuine blockers only:** account authentication, paid-license approval, unavailable
credentials, legal acceptance, hardware limits, inaccessible third-party services,
subjective approval. A blocker report must name the missing tool or credential, the
exact task affected, the commands attempted, the error, the fallback path, and the work
continuing meanwhile. **Continue all unblocked work.**

**Placeholders** are allowed only when they unblock a current test and have a named
replacement ticket. They may not survive the production gate for the milestone they
represent. **Never hide an unfinished system behind a polished mockup.**

---

## 6. PHASE GATES — DO NOT WORK AHEAD

| Phase | Scope |
|---|---|
| **P0** | Repository audit and bootstrap |
| **P1** | Shared gameplay spine — player, vitals, weight, items, inventory, interaction, resources, landmark geology, early crafting, death/respawn |
| **P2** | Shared building spine — definitions, placement validation, support graph, permissions, tier upgrades, editor validators |
| **P3** | DH-VS1 Lower Stonewater Valley — the first playable build |
| **P4** | Highrock |
| **P5** | Mid-Highlands — Stonewater Ruins, Crownwall, Hammerfall |
| **P6** | Upper Highlands — Broken Crown, Crown Summit, Upper Ember |
| **P7** | Full Surface Beta |

> **Never implement later-phase content before the preceding acceptance gate passes**
> unless the work is isolated, reversible, and does not delay the active gate.

**A feature is not complete because it compiles, and not complete because it works for
one player in the editor.** It must work with two players, dedicated-server authority,
reconnect, and server restart before becoming a foundation for more content.

**No false performance claims.** The ~80-player target is never declared achieved from
an empty map, a synthetic actor count, or a short editor session.

Current status: **`Docs/Implementation/CurrentMilestone.md`**

---

## 7. WHERE TO FIND THINGS

```
CLAUDE.md                                    ← you are here
README.md                                    ← human entry point
Docs/NEW_SESSION_BOOTSTRAP.md                ← COLD-START HANDOFF, read first
Docs/HANDOFF_MASTER.md                       session narrative
Docs/DesignAuthority/
  00_AUTHORITY_STACK.md                      authority ranks, conflict rule, doc register
  01_GAME_CANON.md                           identity, pillars, prohibitions, the world
  02_GLOBAL_SYSTEMS.md                       resources, weight, crafting, building, combat
  03_DWARVEN_HIGHLANDS.md                    envelope, districts, water, routes, entrances
  04_CREATURES_AND_COMPANIONS.md             level model, balance law, companions, roster
  05_TECHNICAL_ARCHITECTURE.md               modules, classes, schemas, RPC, persistence
  06_CALIBRATION_AND_TUNING.md               every locked and proposed number
  07_CONFLICT_REGISTER.md                    open conflicts — READ BEFORE IMPLEMENTING
  08_RESOURCE_REGISTRY.md                    every item, node, respawn, storage, biome value
  09_CRAFTING_REGISTRY.md                    every recipe: tools, stations, metal, armor, siege
  10_BUILDING_REGISTRY.md                    grid, piece recipes, support, upgrades, health
  11_VISUAL_ATLAS_FINDINGS.md                spec content from the 62 approved DH maps
  12_APPROVED_SHEETS_FINDINGS.md             the 13 Building sheets, 11 Resource figures, world map
  DwarvenHighlandsAuthority.md               regional authority record (P0-004)
  SourceDocuments/                           full text of every source bible
  VisualAtlas/DwarvenHighlands/              all 62 approved DH maps, DH_01 … DH_62
  VisualAtlas/GlobalBuilding/                approved Building Sheets 1–12 and DH-1
  VisualAtlas/GlobalResources/               approved Resource Figures 1–11
  VisualAtlas/World/                         the authoritative world map, two variants
Docs/Implementation/
  CurrentMilestone.md                        active ticket and state
  DecisionLog.md                             every judgement call and why
  PhaseTickets.md                            P0–P7 tickets and acceptance gates
Docs/TestReports/                            milestone reports and test evidence
Docs/AssetProvenance/AssetRegistry.yaml      license and source record for every asset
tuning/resource_defaults.yaml                authoritative resource values
```

**Looking for a specific number?** `06` has movement, combat, temperature, and creature
stats. `08` has items, nodes, respawn, storage, and biome abundance. `09` has every recipe.
`10` has building pieces and structure health. **`11` and `12` have what only the images know** — travel
slope classes, danger bands, entrance clearances, VS1 build zones and crossings. If a number is
in none of them, check `07_CONFLICT_REGISTER.md` §6 — it may be deliberately undefined, in which
case **do not invent it.**

---

## 8. NAMING — DO NOT INVENT NEW PREFIXES

| Type | Pattern | Example |
|---|---|---|
| C++ class | `AMR` / `UMR` / `FMR` prefix | `AMRDwarvenHighlandsRegionalController` |
| Static mesh | `SM_DH_<Family>_<ID>_<Variant>` | `SM_DH_Wall_B01_Damaged` |
| Blueprint | `BP_DH_<Purpose>` | `BP_DH_QuarryOverlook` |
| Data Asset | `DA_DH_<Definition>` | `DA_DH_ArchitectureProfile_Highrock` |
| Material | `M_DH_` / `MI_DH_` / `MF_DH_` | `MI_DH_Granite_CrownSummit` |
| PCG graph | `PCG_DH_<Purpose>` | `PCG_DH_QuarryDebris` |
| Validation level | `LV_DH_<Purpose>` | `LV_DH_TraversalClearance` |
| Editor Utility | `EUW_DH_<Purpose>` | `EUW_DH_AssetValidator` |

**Duplicate prevention:** do not create a new Blueprint for a data-only variation.
A separate Blueprint is justified **only** by unique movement, collision, animation,
replicated state, or behavior.

Target module layout: `MRCore` · `MRGameplay` · `MRRegions` · `MRDwarvenHighlands` ·
`MREditor` · `MRTests`. Map onto what exists rather than creating duplicates.

---

## 9. STANDING PROHIBITIONS FOR ANY CLAUDE WORKING HERE

- Do not invent new prefixes or arbitrary folders.
- Do not duplicate an existing class or Blueprint because its location was overlooked.
- Do not create hundreds of planned child assets before the reusable base works.
- Do not place permanent authority in widgets or client-only Blueprints.
- Do not trust client damage, inventory, XP, build transform, ownership, recruitment,
  or transfer data.
- Do not silently rename locked assets or change gameplay rules.
- Do not implement deferred systems as hidden dependencies.
- Do not hardcode a tuning value.
- Do not declare a feature complete because code compiles.
- Do not resolve an authority conflict on your own — report it.

---

## 10. IF YOU ARE A CLAUDE STARTING FRESH IN THIS REPO

0. **Read `Docs/NEW_SESSION_BOOTSTRAP.md`.** It is the complete transfer of everything the
   previous sessions established — the game, the locked numbers, the 75 conflicts, which rulings
   block which phase, the extraction techniques, and what to do in order. Everything below is a
   summary of it.
1. Read this file (already done — it loads automatically).
2. Read `Docs/DesignAuthority/07_CONFLICT_REGISTER.md`. Several numbers that look
   settled are not.
3. Read `Docs/Implementation/CurrentMilestone.md` for where the work actually is.
4. Read the specific `Docs/DesignAuthority/0X_*.md` for your subject area, then the
   underlying source document in `SourceDocuments/` before implementing.
5. Record any judgement call in `Docs/Implementation/DecisionLog.md`. Reversible and
   written down beats correct and invisible.
