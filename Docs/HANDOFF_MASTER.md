# PRIMAL EARTH — MASTER SESSION HANDOFF

**Compiled:** 2026-08-19
**Session repo:** `primalEarth/Primal-earth-`, branch `claude/survival-game-handoff-6jkwno`
**Head commit:** `dbadd9c`
**Destination:** `Wonderhallstudio/Primal-Earth` (team repo — transfer instructions in Part 9)

---

## PART 0 — WHAT THIS IS AND HOW TO USE IT

This document is the complete record of one Claude Code session that consolidated the Primal
Earth design authority into a version-controlled repository. It contains every finding, every
conflict, every judgement call, and the full state of the work.

**It is a summary and an index, not a replacement.** The authoritative detail lives in the
twelve design-authority documents it points to. Where this file and those files differ, **those
files win** — they are maintained; this one is a snapshot.

### Read in this order

| If you are… | Read |
|---|---|
| A human picking this up cold | Part 1, then Part 3, then Part 8 |
| About to implement anything | **Part 5 (conflicts) first.** Several numbers that look settled are not |
| A Claude session in the repo | `CLAUDE.md` loads automatically. Then `07_CONFLICT_REGISTER.md`, then `CurrentMilestone.md` |
| Looking for a specific number | `06` calibration · `08` resources · `09` recipes · `10` building · `11` map-only data |
| Moving the repo | Part 9 |

### The one rule that overrides everything

> If a lower-level source contradicts a higher-level source and the conflict cannot be resolved
> by date or version: **stop that task, report the conflict, and continue all unblocked work.
> Never silently choose.** — Master Vision §0.2

---

## PART 1 — WHAT HAPPENED IN THIS SESSION

### Starting state

The repository `primalEarth/Primal-earth-` was **completely empty** — zero branches, zero
commits, zero files. Verified three ways: `git ls-remote origin` returning no refs with exit 0,
the GitHub API `list_branches` returning `[]` rather than a 403 or 404, and a local clone
containing only `.git`.

That is the answer to ticket **P0-001** (read-only repository audit), not a failure of it. It
means P0 is **greenfield bootstrap** rather than audit-and-reconcile — the favourable case: no
legacy conflicts, no duplicate-module risk, no reuse matrix to negotiate.

### What was delivered

Five commits, 96 files, 22 MB:

| Commit | Content |
|---|---|
| `14c2d74` | Design authority foundation — `CLAUDE.md`, `README.md`, docs `00`–`07`, source documents, tuning, phase tickets, decision log |
| `5cc1fba` | Complete resource, crafting, and building registries — docs `08`, `09`, `10` |
| `5ad452b` | Complete Global Building bible integrated — ~138 recipes across 12 sheets |
| `193691a` | All 62 DH atlas maps committed + doc `11` extracted findings |
| `dbadd9c` | Second atlas pass — T/D/E/P decoded, eight more conflicts |

### The single most important mechanism

**`CLAUDE.md` at the repo root is read automatically by every Claude Code session in that
repository.** That is what makes the canon reach every teammate's Claude without anyone pasting
documents into a chat. It is deliberately kept short — everything in it costs context in every
session for every person — with detail in `Docs/DesignAuthority/`, read on demand.

If a rule needs to reach every Claude on the team, it belongs in `CLAUDE.md` or in a file
`CLAUDE.md` points to.

---

## PART 2 — DOCUMENT INVENTORY

### Received and integrated (10 documents + 62 images)

| Document | Version | Where the full text lives |
|---|---|---|
| Master Game Vision & Production Authority Bible | v1.2 · Aug 2026 | `SourceDocuments/MasterVision_v1.2.extracted.md` |
| DH Surface Gameplay & Implementation Bible | v1.1 · Aug 2026 | `..._SurfaceBible_v1.1_Part1/Part2.extracted.md` |
| DH Claude Code Implementation Pack | v0.1 · Aug 2026 | `ClaudeCodeImplementationPack_v0.1.extracted.md` |
| Global Resources, Harvesting & Early Crafting | **Rev July 29 (Copy B)** | `GlobalResources_Rev-July29_CopyB_AUTHORITATIVE.extracted.md` |
| Global Resources, Harvesting & Early Crafting | July (Copy A) | `GlobalResources_July_CopyA_SUPERSEDED.extracted.md` |
| Global Building & Structure Design Bible | v1.0 · July 2026 | `GlobalBuilding_v1.0_Part1/Part2.extracted.md` |
| Primal Earth Gameplay Systems Addendum | Aug 2026 | `GameplaySystemsAddendum.extracted.md` |
| Master Production Handoff | Aug 2026 | `MasterProductionHandoff.md` |
| Player Movement, Vitals & Combat Calibration Spec | Aug 2026 | `PlayerCalibrationSpec.md` |
| Visual Atlas Index | — | `VisualAtlasIndex.md` |
| **62 Dwarven Highlands maps** | Approved | `VisualAtlas/DwarvenHighlands/DH_01…DH_62.jpg` |
| Primal Earth World Map (Atlantean Isle) | Approved | Received in-session; not committed (see Part 10) |

Files marked `.extracted.md` were converted from `.docx` or `.pdf`. **The originals remain
authoritative for embedded images**, which the extractions do not carry. The `.pdf` required a
hand-written parser, so if any Addendum table looks garbled, check the original.

### Referenced as authority but never supplied

| Document | Consequence |
|---|---|
| **Surface Production Specification Parts 1–4** | Cited at **rank 3** of the DH bible's own hierarchy. **Partly located** — several atlas overlays are labeled "Phase 2A" / "Phase 2D" and are pieces of it. A written version may still exist |
| Siege Weapons, Automated Defenses, Power & Advanced Utility Bible | Largely superseded by Addendum Part G. Affects P4+ |
| Crown Summit Build-Zone and PvP Exposure Detail Sheet | DH-CR-012. **The format exists** — DH_28 is the Highrock equivalent and can serve as the template |
| Implementation Pack's 26 companion YAML files | Content reproduced in the pack's docx. Friction, not a blocker |
| Dwarf Race bible; Minotaur / Cyclops / Troll / Yeti / Tree Ent bibles | Content captured indirectly via the handoff and DH §16.1 |
| Race bibles for Human, Elf, Orc, Goblin, Atlantean | C-05 — only the Dwarf is specified |

---

## PART 3 — THE GAME, IN BRIEF

Full detail: `01_GAME_CANON.md`, `02_GLOBAL_SYSTEMS.md`, `03_DWARVEN_HIGHLANDS.md`,
`04_CREATURES_AND_COMPANIONS.md`.

### Identity

An **original open-world fantasy survival sandbox** in the world of **Primal Earth**, built in
**Unreal Engine 5**, C++ core, dedicated-server authoritative, targeting **~80 players per
server**. The commercial title is **not selected** — "Primal Earth" is the world-map name.

**ARK: Survival Evolved is a fidelity and genre-systems reference only** — approximately ARK
class, explicitly **not** Survival Ascended. Genre *patterns* may be studied and reimplemented;
**protected expression and exact balance tables may not be copied.** Numbers derive from Primal
Earth's own geometry.

### Absolute prohibitions

- **No campaign, story mode, quest givers, dialogue missions, escort chains, fetch quests,
  mandatory lore, or mission-marker progression.** The only structured objective loop is the boss
  framework (tribute → summon → fight → reward). **No boss is approved.** "No quests" is a
  literal pass condition in the content-validation test matrix
- **No underground interiors.** All six entrance façades ship sealed
- **No active Great Drop Bridge machinery** — permanently lowered, static, non-operational
- **No Deepgate boss** — a possible future candidate only
- **No dynamic rockfalls, road closures, movement-control weather, wind knockback, snow traction
  changes, or unavoidable environmental stunlock**
- **No global per-frame scans.** No per-node Tick, no per-piece Tick, no full-region NavMesh
- **No client authority** over items, XP, damage, ownership, recruitment, transfers, or saves

### Authority stack

1 Product-owner instruction · 2 Master Vision v1.2 · 3 Global system bibles (Resources,
Building, Gameplay Systems Addendum) · 4 DH Surface Bible v1.1 · 5 Implementation pack and phase
tickets · 6 Race/companion bibles · 7 Approved art and maps · 8 Superseded material.

> **Note:** the Implementation Pack states its own hierarchy differently — it omits Master Vision
> entirely and ranks product-owner corrections *below* the pack. The global stack above governs;
> read the pack's list as scoped to "pack versus DH bible" only.

### Technical boundary

**C++ owns authority** — damage, inventory transactions, crafting, build placement and support,
creature ownership and progression, taming, clan permissions, persistence, anti-dupe, movement
validation, transaction logging.

**Blueprints own presentation** — meshes, animation, VFX, sound, widgets, designer-authored
Behavior Trees using validated native tasks, build previews, cosmetic variants.

```
Client input → Server RPC with minimal intent
             → validate ownership, permission, range, state, cooldown, inventory, rules
             → atomic server mutation
             → replicated state + owner notification
             → audit event for sensitive transactions
```

**Non-negotiable and may not wait:** unique item and creature IDs, atomic transactions, server
validation, audit hooks. The admin dashboard may wait; these may not.

**Data-driven or it doesn't ship.** Every tuning value is a `UDeveloperSettings` class or Data
Asset, exposed in the P1-002 debug widget. **Never hardcode a gameplay number.**

### Active target

**Dwarven Highlands** — first official region, built as a production-shaped proving ground.
~12 × 12 km envelope, ~100–120 km² playable, seven districts, 0–2,300 m playable elevation,
2,300–2,900 m protected skyline.

**DH-VS1 Lower Stonewater Valley** — first playable slice. ~3.5 × 3.0 km macro boundary with a
**6–8 km² high-fidelity playable focus.** *(The atlas says 4–5 × 1.5–2.5 km — see C-39.)*

### Phase gates

P0 bootstrap · P1 gameplay spine · P2 building spine · P3 DH-VS1 · P4 Highrock · P5
Mid-Highlands · P6 Upper Highlands · P7 Full Surface Beta.

> **A feature is not complete because it compiles**, and not because it works for one player in
> the editor. It must work with **two players, dedicated-server authority, reconnect, and server
> restart.**

> **No false performance claims.** The ~80-player target is never declared achieved from an empty
> map, a synthetic actor count, or a short editor session.

---

## PART 4 — WHAT THE ATLAS TURNED OUT TO CONTAIN

Full detail: `11_VISUAL_ATLAS_FINDINGS.md`. **29 of 62 maps read in detail** — every distinct
sheet type, all seven district masters, all three regional atlases, both resource concept sheets,
six architectural concept sheets, the façade collection, the underground map. The 33 unread are
per-district variants of characterised types plus three atmosphere pieces; §9 of that document
lists them exactly.

### The headline

**These maps are not illustrations.** Several overlays are explicitly labeled **"Phase 2A"** and
**"Phase 2D"**, making them pieces of the **Surface Production Specification** the DH bible cites
at rank 3 and which the register listed as never supplied. They carry production data found in no
written document.

### The route codes are now readable

The written Crown Summit table reads `CM-R1 Summit Threshold Road — T4 / D2-3 / E4 / P3` and no
document defines the axes. All four now have identified taxonomies:

**T — Travel & Slope Capability** (DH_05), five classes with degree ranges:

| Class | Slope | T |
|---|---|---|
| Cart-Capable | 0°–8° | T5 |
| Walkable | 8°–15° | T4 |
| Steep | 15°–25° | T3 |
| Large-Creature | 25°–35° | T2 |
| Player-Only | 35°+ | T1 |

The mapping is testable and holds on every route: CM-R2 Deepgate **Freight** Road is T5 →
cart-capable; CM-R8 **Rock Lizard** Crownwall Route is T1 → player-only 35°+; CM-R1 Summit
Threshold Road is T4 → walkable.

**D — Danger Bands** (DH_06), four tiers: SAFE (starter wildlife) · STANDARD (predators present)
· HIGH RISK (group advised) · APEX RISK (avoid unprepared). *Route codes run to D5, so either
SAFE splits or D1 is unmapped — one line of confirmation needed.*

**E — local elevation band.** Each district master prints its own five-band key. Entangled with
the datum problem in C-40.

**P — PvP Exposure** (DH_28), three tiers: High / Moderate / Low → P3 / P2 / P1.

### Production data recovered

**`DA_DH_ClearanceProfile`** (DH_60) — Player ~2 m · Pack Beast ~2.5 m · Freight Cart ~4 m wide ·
Cyclops Scale Freight ~10 m+ long · **Large Creature ~6 m+ tall.** This likely resolves C-09: the
Ent class isn't missing, a 5.5–7.3 m Ent sits inside Large Creature.

**Entrance clearances and thresholds** (DH_62) — Ironvein ~8–10 × ~6–7 m / 15 m · Crown Vault
~14–16 × ~10–12 m / 20 m · Hall of the Fallen King ~12–14 × ~9–10 m / 18 m · Drakefire Hollow
~10–12 × ~7–8 m / 18 m · Deepforge Chasm ~13–15 × ~10–11 m / 20 m · **Deepgate ~20–22 × ~15–18 m
/ 25 m.**

**The complete VS1 layout** (DH_13, DH_14) — four terrain levels A–D with Level C as best
building ground · three river depth classes (shallow walkable / medium swim-and-mount / deep swim
only) · seven sub-districts with resource identity · eight build zones with tactical notes · six
named crossings graded Shallow → Difficult → Dangerous · five routes matching VS-R1…R5.

**Full structure for three districts the bible covers in prose only** — Stonewater Ruins R1–R7
with routes R-R1…R-R9 and zones R-A…R-F · Crownwall C1–C7 with zones C-A…C-F · Hammerfall H1–H7.

**Systems with no written basis** — rotating salvage caches (5 eligible / 1 active) · seven
logistics circuits CSL-1…CSL-7 · rooftop traversal classes RT-1…RT-4 · nine migration routes
RM-1…RM-9 · alpha creature variants with rotating eligibility · creature movement patterns
(Grazing Circuit, Territory Chain, Mineral Route, Rotating Patrol) · weather-driven creature
behaviour · a five-tier activity-intensity scale.

**Hard dimensions** — Cart Road 6–8 m · Pack Path 2–3 m · Vertical Change 5–20 m · Highland
Freight Bridge 10–12 m usable · Great Drop Bridge deck ~10–15 m · Royal Freight Gate ~6 m+ wide.

**Engine direction** — Nanite for rock detail, **Lumen for lighting** (specified nowhere in the
written technical standards — see C-52).

### Corrections verified against the register

| Correction | Status |
|---|---|
| **DH-CR-001** Highrock water corridor | ✅ Triple-verified. DH_31's Water Connection note, DH_25's corridor linework, DH_32's dedicated crossing panel |
| **DH-CR-002** Great Drop Bridge static | ✅ Verified as hard as possible. DH_47 reads *"purely decorative—no gameplay function"*, *"machinery explains functionality but is not interactive"*, **"no activation, no power, no repair objectives"** |
| **DH-CR-009** creature labels | ✅ Artifacts located — DH_03 prints **"Bighorn Ram"** (→ Armored Ram) and **"Gray Wolf"** (→ Mountain Wolf) |
| **DH-CR-011** no N9 node | ✅ Verified. DH_56 prints exactly CM-N1…CM-N8 and CG1…CG4 |
| **DH-CR-005** Broken Crown density | ✅ Working as designed. DH_54 carries a stale 10–15%; the register's 2–4% overrides it |
| All sector, route, build-zone names | ✅ BC1–BC7, CM1–CM7, CM-R1…R9, HQ1–HQ7, HQ-R1…R8, and all build zones match the written spec exactly |

---

## PART 5 — COMPLETE CONFLICT REGISTER

Authoritative version: `07_CONFLICT_REGISTER.md`. **52 entries.** Summarised here by urgency.

### Resolved by product owner

Copy B authoritative (metal cost pass deliberate; Cooked Meat, Preserved Meat, Metal Hammer
restored) · 30° rotation legitimate · Atlantean Isle official, Worldscar dead · Giant Mountain
Goat as VS1 utility species · **Blasting Powder approved** as the fourth processed material ·
**offline raiding permitted** · Siege Charge fuse 10 s with device HP cut 200 → 140 · **Dwarf cold
resistance NOT approved.**

### Blocking work right now

| ID | Issue | Why it blocks |
|---|---|---|
| **C-20** | "Copy A superseded" is materially wrong. Eight provisions treated as LOCKED exist numerically **only** in the superseded revision — including **the tool-bias table P1-005 explicitly tests** and the **spoil durations `FMRItemInstance.SpoilAtUtc` needs** | P1 would ship a tested-as-locked value whose authoritative source doesn't contain it |
| **C-36** | **Eight resources appear on approved maps but not in the locked registry** — Riverstone, Quarry Rubble, Silver Ore, Runestone, Storm Crystal, Sulfur, Dwarven Salvage, Dwarven Alloy Scrap. DH_07 is a dedicated sheet rendering seven of them **in full production art**; Silver appears on four maps with its own eligibility mechanic | P3-006 resource distribution cannot be placed |
| **C-40** | **A datum mismatch, not a typo.** Every district master uses a local five-band absolute elevation key with a **900 m valley floor** (Highrock 900–2,100 m+, Crown Summit 900–2,600 m+) against the written 0–2,300 m region-relative bands. **This supersedes the earlier advice to downgrade V-02** | Blocks all Part D thermal calibration — the lapse-rate model consumes altitude directly |
| **C-24** | Upper Ember tag namespace — `Environment.DH.UpperEmber` (bible, handoff) vs `District.DH.UpperEmber` (pack) | Blocks P0-005 tag creation. Cheap now, expensive after saves reference it |
| **C-19** | Granite has no weight or stack in either Resources revision **or** the Addendum | P2-005 and all P4 hauling balance |
| **C-03** | Master Vision **§0.1** says DH bible "v1.2"; **§13** of the same document says v1.1. Only v1.1 exists | Any spec a v1.2 changed may already be implemented before it surfaces |
| **C-22** | **Structure decay timers undefined** — escalated to critical by the offline-raiding approval. With raiding allowed regardless of presence and no decay, abandoned bases accumulate permanently | The only remaining pressure valve on abandoned bases |

### Structural

**C-05** race count — six in the Blueprint and Dwarf bible, five kingdoms on the map, only Dwarf
approved · **C-06** the fifth river is unnamed · **C-07** Master Game Blueprint routed as
authority but broadly superseded · **C-08** Goblin Underways is approved but underground by
definition · **C-23** Highland Deer — *partly vindicated, it's on DH_14 and DH_06, but still
absent from the written roster* · **C-25** the Addendum assigns Progression, Combat, Temperature
and Armor to P1 but the pack's P1 has no ticket for any of them · **C-26** the Resources bible
names classes the pack omits, including `UMRCraftingComponent` — **the pack has no crafting
component at all** · **C-27** harvest proxy vs persistent node actor · **C-28**
`ChannelResistance` is named backwards — 2.20 means *more* damage taken; ship it as
`DamageTakenMultiplier` or Trolls become fireproof · **C-29** "Titan tier" is undefined ·
**C-30** climb went from undefined to hidden · **C-33** Spike Barricade 20 W + 8 F (Building
bible, twice) vs 30 W + 12 F (Addendum) · **C-35** Reinforced Gate exists only in the Addendum ·
**C-37** creatures on maps but not in the roster, now including **five species with full authored
behaviour** from DH_39 (War Boar, River Stalker, Grove Stalker, Stone Hound, Gore Mauler) and
**undead guardians / dwarven constructs** from DH_06 · **C-38** district lettering A–L versus the
seven written districts · **C-39** VS1 dimensions · **C-41** dynamic events (seasonal flooding
that closes crossings) against the ban on dynamic road closures · **C-42** river transport ·
**C-43** rotating cache eligibility · **C-44** Fire Drake surface territory · **C-45** ruin
density — Broken Crown's sheet says 10–15% against the register's 2–4%; **Hammerfall's says 30%
with no written figure** · **C-46** rooftop traversal and migration route systems · **C-47** alpha
creature variants · **C-48** the underground map contains a **Crown Vault Boss Activation
Chamber** against the surface spec's "no boss chamber" (deferred, but never authorization) ·
**C-49** "Emberwash Reach" vs "Ashen Reach" · **C-51** written DH-B5 collapses two distinct build
classes · **C-52** Lumen specified only on a concept sheet.

### Resolved during this session

**C-02** confirmed — the Building bible's grid table lists 15°/30°/45°/90°, so DH §15 is the
incomplete enumeration · **C-31** Stonewind Arch is real and drawn on DH_25 · **C-09** likely
resolved by C-50's clearance profile · **Storm Roc struck from C-37** — DH_20 says "External
Presence Only, periodic overflight," matching the written Sky/Mythical placement · Global Building
Sheets 2–12 supplied and integrated.

### Known undefined — do not invent

Structure decay timers **(high)** · fire spread between connected Timber **(high, recommend no
spread in the first pass)** · creature XP per level **(high)** · spoil durations from an
authoritative source **(high)** · Granite weight · healing items and rates · hot meal recipes ·
fire fuel burn duration · weather state machine · **day/night cycle length (proposed 60 min, never
approved, and load-bearing)** · companion food and upkeep · companion population limits · death XP
policy · climb system · respec cost · Hardwood abundance · trait and Apex resistance modifiers ·
boss group scaling · **Worldforged recipe (intentionally deferred — do not invent a placeholder
ingredient)** · per-piece structure health · monetization.

---

## PART 6 — DECISIONS TAKEN, AND HOW TO REVERSE THEM

Authoritative version: `Docs/Implementation/DecisionLog.md`. **All twelve are reversible.**

| ID | Decision | Reversal cost |
|---|---|---|
| **D-001** | DH bible **v1.1** authoritative; Vision §0.1 recorded as erratum | Low now, high after P1 begins |
| **D-002** | Giant Mountain Goat as VS1 utility species | Superseded — the Addendum approved it independently |
| **D-003** | Granite **0.50 / stack 100**, carried as `NOT APPROVED` in the Data Asset | Trivial — one field |
| **D-004** | **`Environment.DH.UpperEmber`** — the district registry lists exactly seven districts and Upper Ember isn't one; it's a thermal sub-environment in Crown Summit (sector CM6) | **Rises sharply once saves reference the tag** |
| **D-005** | **Copy A authoritative wherever Copy B is silent.** Highest priority | None — documentation correction |
| **D-006** | **Seeds do not spoil.** Copy B flipped them to spoiling *while raising the stack 100 → 300*; stockpiling more of something that now rots is incoherent, and no seed shelf life exists anywhere | One boolean |
| **D-007** | `AMRResourceNode` is an **on-demand proxy over instanced representation**, not one actor per node — the only reading satisfying "no per-node Tick" and VS1 streaming together | **High after P1-005** — foundational |
| **D-008** | Ship the field as **`DamageTakenMultiplier`**, not `ChannelResistance` | None — semantics unchanged |
| **D-009** | Highrock uses the bible's DH-E3 band | Moderate — changes thermal calibration |
| **D-010** | The **global** authority stack governs, not the pack's local list | None |
| **D-011** | *Proposed:* add **P1-009 progression, P1-010 combat, P1-011 temperature, P1-012 armor** and extend the P1 gate | Needs approval |
| **D-012** | P0-001's finding **is** "greenfield"; read P0 as bootstrap | — |

---

## PART 7 — CURRENT STATE AND BLOCKERS

**No code has been written. No Unreal project exists.** What exists is the consolidated design
authority under version control.

### Environment blocker — reported in the pack's §3 format

| Field | Detail |
|---|---|
| **Missing capability** | Unreal Engine 5, Blender, GPU |
| **Tasks affected** | P0-002 build verification · P0-003 editor automation · P0-006 validation maps · every ticket marked "Unreal Editor operation required" · all cooking, packaging, playable-build delivery |
| **Result** | This session ran in a remote cloud container with no Unreal installation, no DCC tooling, no GPU |
| **Fallback** | All C++ source, module definitions, Data Asset schemas, gameplay tag registries, tuning files, automation test scaffolding, editor utility scripts, and documentation are authorable and gate-relevant. Editor-dependent verification requires a workstation with UE5 |
| **Continued meanwhile** | The entire design-authority consolidation in this handoff |

Per Master Vision §7.3 this is a genuine hardware/tooling blocker, **not** a delegation of
production work.

### Repository access blocker

The session was pinned to the `primalearth` owner. `add_repo` for `Wonderhallstudio/Primal-Earth`
returned *"cross-tier adds are not supported in v1."* **There is no way to switch owners within a
session** — a new session must start with the target repo as its initial source. Part 9 covers the
transfer.

### Open question never answered

Every bible assumes an **existing UE5 C++ project** with modules, plugins, and build targets. If
that project exists somewhere unreachable — another repo, a workstation, Perforce — **it must be
identified before structure is created**, or what gets built here will need reconciling with it.

---

## PART 8 — WHAT TO DO NEXT

### Rulings needed, in priority order

1. **C-20** — amend the Resources bible register to *"Superseded for values Copy B restates;
   authoritative for numeric detail Copy B omits."* One sentence. Prevents P1 shipping a
   tested-as-locked number with no authoritative source. **Highest value ruling available.**
2. **C-24** — the Upper Ember tag namespace, **before P0-005 creates tags.**
3. **C-36** — approve or strike the eight map-only resources, **before P3-006.**
4. **C-40** — one elevation-datum ruling covering all districts, **before any thermal
   calibration.**
5. **C-03** — confirm whether a DH v1.2 exists.
6. **The UE5 project question** — greenfield, or an existing project elsewhere?
7. **C-25 / D-011** — approve or reject P1-009 through P1-012.
8. **C-22** — structure decay timers, now critical.
9. **C-33, C-35, C-45** — Spike Barricade recipe, Reinforced Gate, Hammerfall ruin density,
   before P2-005.

### Work ready to execute once P0 is approved

- `Docs/DesignAuthority/DwarvenHighlandsAuthority.md` expansion
- `Source/MRCore` … `Source/MRTests` module skeletons with `Build.cs`
- Gameplay tag registry (`Config/DefaultGameplayTags.ini`)
- `FMRStableId`, `FMRRegionLocalTransform`, `FMRItemInstance`, transaction structs
- `UMRProgressionSettings`, `UMRCombatSettings`, `UMRMovementSettings`, `UMRVitalsSettings`,
  `UMRTemperatureSettings`, `UMRFallDamageSettings`, `UMRSwimSettings`
- Automation tests for stable-ID serialization and region-local transform round trip
- `Tools/ClaudeAutomation` workspace
- `DA_DH_ClearanceProfile` populated from DH_60's measured table

### Atlas reading still outstanding

**33 maps**, all per-district variants of characterised types. Read **Highrock's four before
P4**, the **Stonewater Ruins and Hammerfall sets before P5**, **Broken Crown and Crown Summit
before P6**. Exact list in `11_VISUAL_ATLAS_FINDINGS.md` §9.

---

## PART 9 — MOVING THIS TO THE TEAM REPO

Everything is committed to `primalEarth/Primal-earth-` at `dbadd9c`. The destination is
`Wonderhallstudio/Primal-Earth`.

### Recommended — all browser, no git needed

1. **Delete the empty `Wonderhallstudio/Primal-Earth`** (Settings → General → Delete). Empty, so
   nothing is lost; this frees the name.
2. On **`primalEarth/Primal-earth-`** → Settings → General → **Transfer ownership** →
   `Wonderhallstudio`. Full history transfers.
3. **Rename** the repo to `Primal-Earth`.
4. **Rename the default branch to `main`** (Settings → Branches). It is currently
   `claude/survival-game-handoff-6jkwno`, because the first push to an empty repo became its
   default.
5. **Start a new Claude session** on `Wonderhallstudio/Primal-Earth`.

### Alternative — mirror push, needs git

```bash
git clone --bare https://github.com/primalEarth/Primal-earth-.git pe-transfer
cd pe-transfer
git branch -m claude/survival-game-handoff-6jkwno main
git push --mirror https://github.com/Wonderhallstudio/Primal-Earth.git
```

⚠️ `--mirror` **overwrites the destination.** Only for an empty or expendable target.

### Verify

```bash
git ls-remote https://github.com/Wonderhallstudio/Primal-Earth.git
```

Expect one `refs/heads/main` at `dbadd9c`. On the web you should see `CLAUDE.md`, `README.md`,
`Docs/DesignAuthority/` with `00`–`11`, and `VisualAtlas/DwarvenHighlands/` holding 62 images.

Then **archive or delete `primalEarth/Primal-earth-`** so nobody commits to the dead copy, and
consider branch protection on `main`.

### Prompt for the new session

> Read `CLAUDE.md`, then `Docs/DesignAuthority/07_CONFLICT_REGISTER.md`, then
> `Docs/Implementation/CurrentMilestone.md`, then `Docs/HANDOFF_MASTER.md`. Continue from where
> the previous session left off.

---

## PART 10 — FILE MANIFEST

```
CLAUDE.md                        Auto-loaded operating brief — the mechanism that syncs every Claude
README.md                        Human entry point
.gitignore                       UE5-aware, with a deliberately-tracked note

Docs/
  HANDOFF_MASTER.md              This document

  DesignAuthority/
    00_AUTHORITY_STACK.md        Ranks, conflict rule, document register, originality policy
    01_GAME_CANON.md             Identity, pillars, prohibitions, the world, asset pipeline
    02_GLOBAL_SYSTEMS.md         Survival, weight, resources, crafting, building, combat, clans, PvP
    03_DWARVEN_HIGHLANDS.md      Envelope, districts, water, routes, boulders, entrances, kit
    04_CREATURES_AND_COMPANIONS  Level model, balance law, five companions, races, roster, the Goat
    05_TECHNICAL_ARCHITECTURE.md Modules, classes, schemas, RPC, persistence, tags, anti-dupe, tests
    06_CALIBRATION_AND_TUNING.md Movement, progression, combat, armor, temperature, resistances, siege
    07_CONFLICT_REGISTER.md      All 52 conflicts — READ BEFORE IMPLEMENTING
    08_RESOURCE_REGISTRY.md      Items, nodes, trees, respawn, water, storage, biome matrix, server settings
    09_CRAFTING_REGISTRY.md      Every recipe in the project
    10_BUILDING_REGISTRY.md      Grid, ~138 piece recipes, support, upgrades, structure health
    11_VISUAL_ATLAS_FINDINGS.md  Spec content extracted from the maps, plus coverage accounting
    DwarvenHighlandsAuthority.md Regional authority record (P0-004)

    SourceDocuments/             Full searchable text of all 10 supplied documents
    VisualAtlas/DwarvenHighlands/ All 62 approved maps, DH_01 … DH_62

  Implementation/
    CurrentMilestone.md          Active phase, ticket, blockers, next steps
    DecisionLog.md               All 12 judgement calls with reasoning and reversal cost
    PhaseTickets.md              P0–P7 tickets, acceptance gates, milestone report format

  TestReports/README.md          Report format and the two rules it enforces
  AssetProvenance/AssetRegistry.yaml  Licensing registry — required before any external asset

tuning/resource_defaults.yaml    Authoritative resource weights, stacks, recipes, respawn
```

### Not in the repo

- **Original `.docx` / `.pdf` source files** — you hold these. The repo has full text
  extractions; the originals remain authoritative for embedded images
- **The Primal Earth world map** (Atlantean Isle, 1672 × 941) — supplied in-session, not
  committed. Worth adding to `VisualAtlas/` as the global layout authority
- **Non-DH visual references** — the atlas index catalogues 105 across all bibles; only the 62 DH
  images were embedded in documents I received

### Filename caveat

Atlas filenames follow the **atlas index order**, which does not perfectly match the embedded
order. Two known mismatches: **DH_03** is actually the *Broken Crown Master Layout* and **DH_39**
is actually *Hammerfall's Creature/Territory/Bridge Activity Overlay*, not their index titles.
Content is correct; two labels are not. `11_VISUAL_ATLAS_FINDINGS.md` records actual titles.

---

## PART 11 — THINGS MOST LIKELY TO BITE

1. **Do not trust "Copy A is superseded."** The tool-bias table P1-005 tests lives only there.
   C-20.
2. **`ChannelResistance` 2.20 means *more* damage.** Name it `DamageTakenMultiplier` or Trolls
   ship fireproof. C-28.
3. **The maps and the bible use different elevation datums.** Don't feed map altitudes into the
   lapse-rate model. C-40.
4. **`SpoilAtUtc` has no authoritative durations.** Only the superseded revision has them.
5. **The pack has no crafting component** despite P1-007 implementing crafting. Use
   `UMRCraftingComponent` from the Resources bible. C-26.
6. **`AMRResourceNode` cannot be one actor per node** at VS1 densities. D-007.
7. **Eight resources on approved maps aren't in the locked registry** — and six have production
   art. Don't place them, don't delete them, get a ruling. C-36.
8. **The underground map shows a Crown Vault boss chamber.** Reference-only. Never authorization.
   C-48.
9. **Concept sheets carry stale ruin percentages.** Broken Crown's says 10–15%; the register says
   2–4%. Written figures win. C-45.
10. **P3-008 does not need explosives.** It passes on Timber with a Metal Hammer — 40 damage × 20
    hits × 1.2 s ≈ 24 s per wall. Don't build the explosive economy for it.
11. **Worldforged is deliberately not craftable.** Do not invent a placeholder ingredient.
12. **"No quests" is a test-matrix pass condition**, not a preference. Watch for objective
    language creeping in via the maps — "restore aqueduct flow to unlock water systems" is the
    closest existing case. C-41.

---

*Compiled from ten source documents and 62 approved visual references. All conflicts reported,
not resolved, per Master Vision §0.2. Every judgement call is logged in `DecisionLog.md` with its
reversal cost. No gameplay number was invented; no written rule was overridden.*
