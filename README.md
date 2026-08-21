# PRIMAL EARTH

**Original open-world fantasy survival sandbox · Unreal Engine 5 · dedicated-server
authoritative · ~80 players per server**

This repository is the **single source of truth for the whole team.** Design authority,
implementation state, decisions, and (once bootstrapped) the game project itself all live
here. If two people disagree about a rule, a number, or what has been approved, the answer
is in this repository — not in a chat log or a document on someone's desktop.

> **The commercial game title is not selected.** "Primal Earth" is the official world-map
> name, not the product name.

---

## Start here

| If you are… | Read |
|---|---|
| **A human, new to the project** | This file, then [`Docs/DesignAuthority/01_GAME_CANON.md`](Docs/DesignAuthority/01_GAME_CANON.md) |
| **A Claude Code session** | [`CLAUDE.md`](CLAUDE.md) loads automatically. Then the conflict register, then the current milestone |
| **About to implement anything** | [`Docs/DesignAuthority/07_CONFLICT_REGISTER.md`](Docs/DesignAuthority/07_CONFLICT_REGISTER.md) **first.** Several numbers that look settled are not |
| **Wondering what state the work is in** | [`Docs/Implementation/CurrentMilestone.md`](Docs/Implementation/CurrentMilestone.md) |
| **Wondering why something was decided** | [`Docs/Implementation/DecisionLog.md`](Docs/Implementation/DecisionLog.md) |
| **A Claude session picking this up cold** | [`Docs/NEW_SESSION_BOOTSTRAP.md`](Docs/NEW_SESSION_BOOTSTRAP.md) **first** — the complete transfer: the game, the locked numbers, the 75 conflicts, what blocks what, and what to do in order |
| **Wanting the session narrative** | [`Docs/HANDOFF_MASTER.md`](Docs/HANDOFF_MASTER.md) — what was analysed, what was decided, what is still unruled |
| **Looking for a specific number or recipe** | `06` calibration · `08` resources · `09` recipes · `10` building · `11` DH map-only data · `12` sheet-only data. If it is in none of them, it may be deliberately undefined — check `07` §6 and **do not invent it** |

### Why `CLAUDE.md` matters

Claude Code reads `CLAUDE.md` automatically at the start of every session in this
repository. That is the mechanism that keeps every team member's Claude working from the
same canon without anyone pasting documents into a chat. **If a rule needs to reach every
Claude on the team, it belongs in `CLAUDE.md` or in a file that `CLAUDE.md` points to.**

Keep `CLAUDE.md` short. Everything in it costs context in every session for every person.
Detail belongs in `Docs/DesignAuthority/`, which is read on demand.

---

## What is being built

An original open-world fantasy survival sandbox. Players begin vulnerable, survive by
gathering and crafting, build persistent settlements, explore large connected regions,
recruit specialized allies, cooperate through clans, and optionally fight each other.

**ARK: Survival Evolved is a fidelity and genre-systems reference only** — target fidelity
is approximately ARK: Survival Evolved class, explicitly **not** Survival Ascended. Genre
*patterns* may be studied and reimplemented; **protected expression and exact balance tables
may not be copied.** Numbers are derived from Primal Earth's own geometry.

**There is no campaign, story mode, quest giver, dialogue mission, or mission-marker
progression.** This is a locked design rule repeated across three bibles, and "no quests" is
a literal pass condition in the content-validation test matrix.

### The active production target

**Dwarven Highlands** — the first official region, built first as a production-shaped
proving ground for the whole game. ~12 × 12 km envelope, ~100–120 km² playable, seven
districts, 0–2,300 m playable elevation.

**DH-VS1 Lower Stonewater Valley** is the first playable slice: ~3.5 × 3.0 km macro
boundary with a **6–8 km² high-fidelity playable focus.**

No other region enters full production until the Dwarven Highlands acceptance gates pass.

---

## Repository layout

```
CLAUDE.md                          Auto-loaded operating brief for every Claude session
README.md                          You are here

Docs/DesignAuthority/
  00_AUTHORITY_STACK.md            Authority ranks, the conflict rule, document register
  01_GAME_CANON.md                 Identity, pillars, prohibitions, the world
  02_GLOBAL_SYSTEMS.md             Resources, weight, crafting, building, combat, clans
  03_DWARVEN_HIGHLANDS.md          Envelope, districts, water, routes, boulders, entrances
  04_CREATURES_AND_COMPANIONS.md   Level model, balance law, five companions, races, roster
  05_TECHNICAL_ARCHITECTURE.md     Modules, classes, schemas, RPC, persistence, tags
  06_CALIBRATION_AND_TUNING.md     Movement, combat, temperature, progression, creature stats
  07_CONFLICT_REGISTER.md          Open conflicts — READ BEFORE IMPLEMENTING
  08_RESOURCE_REGISTRY.md          Every item, node, respawn, storage, biome, server setting
  09_CRAFTING_REGISTRY.md          Every recipe — tools, stations, metal, armor, explosives, siege
  10_BUILDING_REGISTRY.md          Grid, piece recipes, support graph, upgrades, structure health
  11_VISUAL_ATLAS_FINDINGS.md      Spec content from the 62 approved DH maps
  12_APPROVED_SHEETS_FINDINGS.md   The 13 Building sheets, 11 Resource figures, the world map
  DwarvenHighlandsAuthority.md     Regional authority record (P0-004)
  SourceDocuments/                 Full text of every source bible, searchable
  VisualAtlas/DwarvenHighlands/    All 62 approved DH maps, DH_01 … DH_62
  VisualAtlas/GlobalBuilding/      Approved Building Sheets 1–12 and DH-1
  VisualAtlas/GlobalResources/     Approved Resource Figures 1–11
  VisualAtlas/World/               The authoritative world map, both approved variants

Docs/
  NEW_SESSION_BOOTSTRAP.md         Complete cold-start handoff — read this first
  HANDOFF_MASTER.md                Session narrative, 12 parts

Docs/Implementation/
  CurrentMilestone.md              Active phase, ticket, blockers, next steps
  DecisionLog.md                   Every judgement call, why, and how to reverse it
  PhaseTickets.md                  P0 through P7 tickets and acceptance gates

Docs/TestReports/                  Milestone reports and test evidence
Docs/AssetProvenance/
  AssetRegistry.yaml               License and source record for every production asset

tuning/
  resource_defaults.yaml           Authoritative resource weights, stacks, recipes, respawn
```

Once the Unreal project is bootstrapped, `Source/` and `Content/` join this tree following
the module layout in `05_TECHNICAL_ARCHITECTURE.md`.

---

## Current state — read this before assuming anything exists

**No code has been written yet. There is no Unreal project in this repository.**

What exists is the consolidated design authority. The repository was empty at bootstrap, so
P0 is **greenfield bootstrap** rather than audit-and-reconcile — which is the favourable
case: no legacy conflicts and no duplicate-module risk.

See [`Docs/Implementation/CurrentMilestone.md`](Docs/Implementation/CurrentMilestone.md)
for the active ticket, the environment blocker, and the decisions currently waiting on the
product owner.

### Open questions for the product owner

These are listed in priority order in `CurrentMilestone.md`. The two most consequential:

1. **C-20** — the Resources bible's superseded revision is still the only source for the
   tool-bias table that P1-005 explicitly tests. The register needs amending or P1 ships a
   number whose authoritative source does not contain it.
2. **C-24** — the Upper Ember gameplay tag namespace. Cheap to settle now, expensive after
   save data references it.

---

## How to work in this repository

**The authority stack decides disputes.** Product-owner instruction outranks the Master
Vision Bible, which outranks the global system bibles, which outrank the regional bible,
which outranks the implementation pack. Full table in
[`00_AUTHORITY_STACK.md`](Docs/DesignAuthority/00_AUTHORITY_STACK.md).

**When sources conflict and date or version cannot resolve it: stop that task, report the
conflict, continue all unblocked work. Never silently choose.** Add it to the conflict
register.

**Record judgement calls.** If you decided something in the absence of a ruling, it goes in
`DecisionLog.md` with the reasoning and the reversal cost. Reversible and written down beats
correct and invisible.

**Never hardcode a gameplay number.** Every tuning value is a `UDeveloperSettings` class or
a Data Asset. No provisional value becomes final merely because it compiles.

**C++ owns authority; Blueprints own presentation.** Clients submit intent, the server
validates and mutates, audit events record sensitive transactions. UI and client Blueprints
never award items, XP, damage, ownership, or save changes.

**A feature is not complete because it compiles.** It must work with two players,
dedicated-server authority, reconnect, and server restart before becoming a foundation for
anything else.

---

## Source documents

`Docs/DesignAuthority/SourceDocuments/` holds the full text of every source bible, so the
canon is greppable by both people and tools. Files marked `.extracted.md` were converted
from `.docx` or `.pdf` — **the originals remain authoritative for embedded images**, which
the extractions do not carry. The Dwarven Highlands visual atlas (61 images) is embedded in
the two DH Surface Bible `.docx` files and can be extracted when a ticket needs it.

**Note the two Resources bible files.** Both revisions are committed deliberately, with
`AUTHORITATIVE` and `SUPERSEDED` in the filenames. The superseded one is **still the only
source for eight numeric provisions the newer revision dropped.** See conflict C-20 — this
is the most important thing in the register.
