# AUTHORITY STACK AND DOCUMENT REGISTER

## 1. The stack

| Rank | Source | Governs |
|---|---|---|
| 1 | Newest explicit product-owner instruction | Everything |
| 2 | **Master Game Vision & Production Authority Bible v1.2** (Aug 2026) | Identity, world, production ownership, top-level locks |
| 3 | **Newest approved global system bible** | The system it covers |
| 4 | **Newest approved active-region bible** — DH Surface Bible v1.1 | The active region |
| 5 | **Implementation pack, phase ticket, schemas, acceptance gates** | Execution |
| 6 | **Race / companion bible** | Species-specific detail |
| 7 | Approved concept art, maps, overlays, visual sheets | Composition and art direction |
| 8 | Older master blueprints, research, superseded drafts, generated labels | Reference only |

## 2. The conflict rule

> If a lower-level source contradicts a higher-level source and the conflict cannot be
> resolved by date or version: **stop that task, report the conflict, and continue all
> unblocked work. Never silently choose.** — Master Vision §0.2

Log everything in `07_CONFLICT_REGISTER.md`.

### A note on the Implementation Pack's own authority list

The pack states its own hierarchy as: DH Bible v1.1 → the pack → newest approved user
correction → regional specs → visuals → older drafts.

That list **omits the Master Vision Bible entirely** and ranks **product-owner
corrections below the pack**. Master Vision §0.1 and the Master Production Handoff both
put product-owner instruction at rank 1 and Vision at rank 2.

**The global stack above governs.** Read the pack's list as scoped narrowly to "pack
versus DH bible" and nothing wider. Under the pack's literal ordering, a direct
instruction from the product owner would be outranked by the pack, which is plainly not
the intent. Logged as part of C-25's family of pack/bible mismatches.

## 3. Document register

| Document | Version | Standing |
|---|---|---|
| Master Game Vision & Production Authority Bible | v1.2 · Aug 2026 | **Active — umbrella authority** |
| Global Resources, Harvesting & Early Crafting | **Rev 1.0 · July 29 2026** (Copy B) | **Active** — confirmed by product owner. But see **C-20**: authoritative only where it speaks |
| Global Resources, Harvesting & Early Crafting | v1.0 · July 2026 (Copy A) | **Superseded for restated values; authoritative for numeric detail Copy B omits.** See **C-20** — this is a correction to the original "retain only for 3 items" classification |
| Global Building & Structure Design Bible | v1.0 · July 2026 | **Active — complete.** All 12 sheets supplied 2026-08-19. Sheet 13 was canceled by the bible itself |
| Primal Earth Gameplay Systems Addendum | Aug 2026 | **Active** — rank 3 global system spec. Does not override any bible |
| DH Surface Gameplay & Implementation Bible | v1.1 · Aug 2026 | **Active** — see conflict **C-03** |
| DH Claude Code Implementation Pack | v0.1 · Aug 2026 | **Active** — operational contract |
| Master Production Handoff | Aug 2026 | **Active** for inter-document relationships and the conflict register |
| Player Movement, Vitals & Combat Calibration Spec | Aug 2026 | **Active** — derivation, largely superseded by the Addendum |
| Dwarf Race Design Bible | v1.0 | **Active** — not supplied to this repo; content captured via handoff and DH §16.1 |
| Minotaur / Cyclops / Troll / Yeti / Tree Ent bibles | v1.0 each | **Active** for species detail — not supplied to this repo |
| Master Game Blueprint (Untitled Fantasy Survival) | v1.0 | **Reference only — broadly superseded.** See **C-07** |
| Primal Earth World Map — Atlantean Isle variant | Approved | **Active** global layout authority |
| Primal Earth World Map — Worldscar Isle variant | — | **DEAD. Do not use.** |

## 4. Originality policy — the exact line

**PERMITTED — study and reimplement genre patterns.** Survival loops, taming, building,
inventory, multiplayer, boss progression, creature commands, movement feel,
stamina-on-sprint, weight tiers, snap-grid construction with support graphs, and
comparable mechanical structures may be referenced as genre systems.

**PROHIBITED — copying protected expression.** No third-party code, proprietary data,
maps, creature designs, names, lore, art, UI layouts, sounds, animations, **exact balance
tables**, or distinctive presentation.

**The practical test:** implementing a stamina-drains-while-sprinting system is a
*pattern* — permitted. Setting sprint drain to another game's exact per-second figure is
a *balance table* — prohibited. Derive numbers from Primal Earth's own geometry and
locked values.

ARK: Survival Evolved is a **fidelity and genre-systems reference only.** Target
fidelity is approximately ARK: Survival Evolved class, explicitly **not** Survival
Ascended.

## 5. Visual authority rule

> Images establish geography, mood, density, composition, and art direction. They are
> **not** exact heightmaps, GIS data, final measurements, or code specifications.
> Written rules and the correction register override image typos, generated labels, and
> older percentages.

105 approved visual references exist across the source bibles. The index is in
`SourceDocuments/VisualAtlasIndex.md`.

**All 62 Dwarven Highlands images are now committed** to
`VisualAtlas/DwarvenHighlands/`, named `DH_01` … `DH_62` to match the index.

> **These maps are not decoration.** Several overlays are labeled **"Phase 2A"** and
> **"Phase 2D"** — they are pieces of the **Surface Production Specification** this bible cites
> at rank 3, and they carry production data found in no written document: slope-degree travel
> classes, danger bands, entrance clearance dimensions, salvage tiers, logistics circuits, and
> the whole VS1 build-zone and crossing layout. Extracted findings and the conflicts they raise
> are in `11_VISUAL_ATLAS_FINDINGS.md`. The Visual Authority Rule still governs: where a written
> spec speaks, it wins; where it is silent, these are the source; where they disagree, report it.

**Reference only, not production authority:** the Dwarven Highlands Underground Map.
Underground interiors are deferred.

## 6. Naming status

The commercial title is **not selected.** "Primal Earth" is the official world-map name,
not the product name. Temporary internal names are permitted when clearly marked as
development identifiers.
