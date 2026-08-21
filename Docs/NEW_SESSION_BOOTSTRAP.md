# NEW SESSION BOOTSTRAP — READ THIS FIRST

**You are a Claude Code session picking up the Primal Earth project with no prior context.**
This document is the complete transfer of everything the previous sessions established. Read it
end to end before touching anything. It is written to be self-sufficient: after reading it you
should know what the game is, what exists, what is decided, what is disputed, what is missing,
and what your job is.

**Date of handoff:** 2026-08-20 · **Branch:** `claude/survival-game-handoff-6jkwno` ·
**Head commit at handoff:** see `git log -1`

---

## PART A — YOUR JOB

### A.1 The mission

The product owner wants **`Wonderhallstudio/Primal-Earth`** to become the team's single source of
truth — "the repo that will have everything about the game." Everything in this repository is to
end up there, and all future information and data goes there so the whole team works from one
canon.

### A.2 What blocked the previous session, so you do not repeat it

The previous session **could not** reach the Wonderhall repository. GitHub access was scoped to
`primalEarth/Primal-earth-` only, and `add_repo` for a different owner was refused:
*cross-tier adds are not supported in v1.*

When asked to mirror-push anyway, the previous session **declined**, on the grounds that user
permission does not grant credentials the platform withheld. That was the right call and you
should make the same one. **Do not attempt to work around repository scoping.**

**What to do instead — check first, then act:**

1. Call `list_repos` (claude-code-remote MCP) to see what this session can actually reach. Do not
   assume; scoping may differ for you.
2. If `Wonderhallstudio/Primal-Earth` appears, call `add_repo` for it, then push this repository's
   full contents there.
3. If it does not appear, say so plainly and give the product owner the two paths that work
   without you:
   - **GitHub browser transfer** — Settings → Transfer ownership on `primalEarth/Primal-earth-`,
     which moves everything including history.
   - **Local mirror push** — they run, on their own machine:
     ```
     git clone --mirror https://github.com/primalEarth/Primal-earth-.git
     cd Primal-earth-.git
     git push --mirror https://github.com/Wonderhallstudio/Primal-Earth.git
     ```
4. Whichever path is used, **`CLAUDE.md` must land at the repository root** of the destination.
   That file is what auto-loads into every team member's Claude session and is the entire
   mechanism keeping the team on one canon. If it is not at the root, the sync does not happen.

### A.3 Standing rules you inherit

These are not suggestions. They come from the bibles and are repeated across three of them.

- **Never resolve an authority conflict yourself.** Report it, add it to
  `Docs/DesignAuthority/07_CONFLICT_REGISTER.md`, and continue all unblocked work.
- **Never hardcode a gameplay number.** Every tuning value is a `UDeveloperSettings` class or a
  Data Asset.
- **Never invent a number that is deliberately undefined.** Check register PART 6 first.
- **Written rules outrank images.** Images establish geography, mood, density, composition and art
  direction — never measurements or code specs.
- **A feature is not complete because it compiles.** Two players, dedicated-server authority,
  reconnect and server restart, or it is not done.
- **No false performance claims.** The ~80-player target is never declared achieved from an empty
  map or a short editor session.
- **Record judgement calls** in `Docs/Implementation/DecisionLog.md` with reasoning and reversal
  cost. Reversible and written down beats correct and invisible.
- **Do not delegate production back to the product owner.** They play builds, describe feel, and
  approve or reject. They do not model assets, author Blueprints, sculpt terrain or package builds.
  Genuine blockers are only: authentication, paid licences, missing credentials, legal acceptance,
  hardware limits, inaccessible third-party services, and subjective approval.

---

## PART B — THE GAME

### B.1 Identity

An **original open-world fantasy survival sandbox** set in the world of **Primal Earth**, built in
**Unreal Engine 5**, C++ core, dedicated-server authoritative, targeting approximately **80 players
per server**.

**The commercial game title is not selected.** "Primal Earth" is the official world-map name, not
the product name.

**ARK: Survival Evolved is a fidelity and genre-systems reference only.** Target fidelity is
approximately ARK: Survival Evolved class, explicitly **not** Survival Ascended. Genre *patterns*
may be studied and reimplemented. **Protected expression may not be copied** — no third-party code,
assets, maps, creature designs, names, lore, UI layouts, or exact balance tables. Numbers are
derived from Primal Earth's own geometry.

### B.2 The absolute prohibitions

- **No campaign, story mode, quest givers, dialogue missions, escort chains, fetch quests,
  mandatory lore, or mission-marker progression.** The only structured objective loop permitted is
  the boss framework: **tribute → summon/activate → fight → reward**. **No specific boss is
  approved.** "No quests" is a literal pass condition in the content-validation test matrix.
- **No underground interiors.** Every entrance façade ships sealed. A concept map depicting
  underground space does not authorize building it.
- **No active Great Drop Bridge machinery.** Permanently lowered, static, non-operational world
  architecture.
- **No Deepgate boss.** Deepgate is a possible future candidate only.
- **No dynamic rockfalls, road closures, movement-control weather, wind knockback, snow traction
  changes, or unavoidable environmental stunlock.**
- **No global per-frame scans** for structures, resources, wildlife, weather or regional logic. No
  per-node Tick, no per-piece Tick, no full-region NavMesh.
- **No client authority.** UI and client Blueprints never award items, XP, levels, damage,
  ownership, recruitment progress, transfers or save changes.

### B.3 The authority stack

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

**The conflict rule:** if a lower source contradicts a higher one and date or version cannot
resolve it — **stop that task, report the conflict, continue all unblocked work. Never silently
choose.**

### B.4 The world

**Primal Earth — The Five Rivers Confluence.** "Five great rivers carved by ancient kingdoms
converge in the Golden Plains, binding the realms of stone, wood, fire, ice, and shattered magic."

| Region | Identity |
|---|---|
| **Dwarven Highlands** | Kingdom of Stonewater — the active production region |
| Frostveil | The Frozen North |
| Elderwood | Kingdom of Elderflow |
| Golden Plains | The Confluence / The Heartland |
| Ashen Reach | Dominion of Emberwash |
| Goblin Underways | The Hidden Kingdoms |
| Atlantean Isle *(or Worldscar Isle — see C-59)* | The Sunken Ruins |

**Rivers:** Crown River (Glacial Source) · Stonewater River (Dwarven Lifeline) · Elderflow River
(Life of the Forest) · Emberwash River (Geothermal Flow). **The title says five; only four are
labelled** (C-60).

**Five Kingdoms legend:** Dwarves — Masters of Stone and Metal · Elves — Guardians of Life and
Balance · Humans — Builders of Roads and Empires · Orcs — Lords of Fire and War · Goblins —
Keepers of Secrets and Trade.

**Playable races — six.** The Global Building bible §1 states it plainly: "there are no Elven,
Human, Orcish, Goblin, **Atlantean**, or general Dwarven cosmetic structure libraries." So: Dwarf
(locked, specified) plus Elf, Human, Orc, Goblin, Atlantean. **Only the Dwarf race bible exists**
(C-05). One universal player-building system is used by every race — **race never changes the
structure library**.

### B.5 The active production target

**Dwarven Highlands** — first official region, built first as a production-shaped proving ground
for the whole game. Not a prototype. ~12 × 12 km envelope, ~100–120 km² playable, seven districts,
0–2,300 m playable elevation.

**DH-VS1 Lower Stonewater Valley** is the first playable slice: ~3.5 × 3.0 km macro boundary with a
**6–8 km² high-fidelity playable focus**.

Seven districts: **Lower Stonewater Valley · Highrock · Stonewater Ruins · Crownwall · Hammerfall ·
Broken Crown · Crown Summit**, plus Upper Ember / Drakefire as a transition zone.

### B.6 Phase gates — do not work ahead

| Phase | Scope |
|---|---|
| **P0** | Repository audit and bootstrap ← **you are here** |
| P1 | Shared gameplay spine — player, vitals, weight, items, inventory, interaction, resources, landmark geology, early crafting, death/respawn |
| P2 | Shared building spine — definitions, placement validation, support graph, permissions, tier upgrades, editor validators |
| P3 | DH-VS1 Lower Stonewater Valley — first playable build |
| P4 | Highrock |
| P5 | Mid-Highlands — Stonewater Ruins, Crownwall, Hammerfall |
| P6 | Upper Highlands — Broken Crown, Crown Summit, Upper Ember |
| P7 | Full Surface Beta |

---

## PART C — WHAT EXISTS IN THIS REPOSITORY

**No code has been written. There is no Unreal project yet.** What exists is the consolidated
design authority. The repository was empty at bootstrap — verified three ways — so P0 is
**greenfield bootstrap**, not audit-and-reconcile. See `DecisionLog.md` D-012.

```
CLAUDE.md                        Auto-loads into every Claude session. Keep it short.
README.md                        Human entry point
Docs/
  NEW_SESSION_BOOTSTRAP.md       You are here
  HANDOFF_MASTER.md              Full session narrative, 12 parts
  DesignAuthority/
    00_AUTHORITY_STACK.md        Ranks, conflict rule, document register, originality policy
    01_GAME_CANON.md             Identity, pillars, prohibitions, the world
    02_GLOBAL_SYSTEMS.md         Survival, weight, resources, crafting, building, combat, clans
    03_DWARVEN_HIGHLANDS.md      Envelope, districts, water, routes, boulders, entrances
    04_CREATURES_AND_COMPANIONS.md  Level model, balance law, companions, races, roster
    05_TECHNICAL_ARCHITECTURE.md Modules, classes, schemas, RPC, persistence, tags
    06_CALIBRATION_AND_TUNING.md EVERY locked and proposed number
    07_CONFLICT_REGISTER.md      75 conflicts — READ BEFORE IMPLEMENTING ANYTHING
    08_RESOURCE_REGISTRY.md      Every item, node, respawn, storage, biome, server setting
    09_CRAFTING_REGISTRY.md      Every recipe — tools, stations, metal, armor, explosives, siege
    10_BUILDING_REGISTRY.md      Grid, ~138 piece recipes, support graph, upgrades, health
    11_VISUAL_ATLAS_FINDINGS.md  Spec content from the 60 unique DH maps
    12_APPROVED_SHEETS_FINDINGS.md  The 13 Building sheets, 11 Resource figures, world map
    DwarvenHighlandsAuthority.md Regional authority record (P0-004)
    SourceDocuments/             Full searchable text of every bible
      Originals/                 THE ORIGINAL .docx / .pdf / .md FILES — 14 items
    VisualAtlas/
      DwarvenHighlands/          62 files, 60 unique sheets, DH_01 … DH_62
      GlobalBuilding/            Approved Building Sheets 1–12 and DH-1
      GlobalResources/           Approved Resource Figures 1–11
      World/                     The world map, both approved variants
  Implementation/
    CurrentMilestone.md          Active phase, ticket, blockers, ordered next steps
    DecisionLog.md               15 judgement calls with reasoning and reversal cost
    PhaseTickets.md              P0–P7 tickets and acceptance gates
  TestReports/                   Milestone reports and test evidence
  AssetProvenance/
    AssetRegistry.yaml           Licence and source record for every production asset
tuning/
  resource_defaults.yaml         Authoritative resource weights, stacks, recipes, respawn
```

**`SourceDocuments/Originals/` matters.** The previous session had the product owner's original
uploads available in its container; a new container will not. All 14 are now committed, so the
authoritative source of record travels with the repository:

| File | Notes |
|---|---|
| `01_MasterVision_v1.2.docx` | rank 2 authority; contains the two world-map variants |
| `02` / `03_DwarvenHighlands_SurfaceBible_v1.1_Part1/2.docx` | rank 4; holds the 61 DH atlas images |
| `04` / `05_GlobalBuilding_v1.0_Part1/2.docx` | rank 3; holds the 13 approved Building sheets |
| `06_GlobalResources_CopyA_SUPERSEDED.docx` | **still the only source of 8 numeric provisions and 1 approved plate** — see C-20, C-74 |
| `07_GlobalResources_CopyB_AUTHORITATIVE.docx` | rank 3 |
| `08_ClaudeCodeImplementationPack_v0.1.docx` | rank 5; no images |
| `09_GameplaySystemsAddendum.pdf` | rank 3; the only source for 6 systems |
| `10_MasterProductionHandoff.md` | consolidation of the approved bibles |
| `11_PlayerCalibrationSpec.md` | movement, vitals, combat calibration |
| `12_VisualAtlasIndex.md` | index of the 62 DH maps |
| `13_resource_defaults.yaml` | authoritative resource values |
| `14_ProductOwner_WorldMap_OFFICIAL_Atlantean.png` | **product-owner-supplied, rank 1 — see C-59** |

---

## PART D — THE LOCKED NUMBERS

Full detail in `06_CALIBRATION_AND_TUNING.md`. These are the values everything else is derived
from; **do not re-derive or "improve" them.**

| Parameter | Locked value |
|---|---|
| Walk speed | 400 cm/s |
| Sprint speed | 650 cm/s |
| Crouch speed | 250 cm/s |
| Jump Z velocity | 420 |
| Interaction range | 250 cm |
| Health | 100 |
| Stamina | 100, drain 12/s, regen 18/s |
| Weight | 100 base, thresholds **50 / 70 / 85 / 100 / 125 %** |
| Building module | **3 m × 3 m** (full wall 3 × 3, half wall 3 × 1.5, triangle 3 m edge) |
| Standard unsupported span | **2 modules** from valid support |
| Pickup grace period | **5 minutes / 300 s** |
| Rotation steps | 15°, 30°, 45°, 90° |
| Adaptive foundation leg range | max 2.5–3 m |
| Localized collapse warning | 3–5 s unstable state |
| XP curve | `XPToNextLevel(L) = 10 × L^1.8` |
| Creature max level | `MaximumLevel = (LevelAtAcquisition == 100) ? 120 : 100` |
| Dwarf reference height | **142 cm** (basis of all reach/clearance math — but see C-61) |

**Span extension math:** baseline floors and ceilings extend **two modules** from valid support;
Timber beam **+1**, Masonry arch **+1**, Forged Metal support beam **+2**. Bridges use separate
span rules.

**Support states — four:** Stable (green) · Braced (blue, valid via beams/arches/anchors/braces) ·
Stressed (amber, near max span or load) · Unsupported (red, blocked placement).

**Placement modes:** Smart Snap · Cycle Snap · Precision Placement · Terrain Fit · Free Placement
(stations, furniture, storage, decoration only — primary structure stays support-validated).

**Socket families — eight:** Edge · Corner · Centre · Top/Bottom · Inside/Outside face · Beam end ·
Terrain support · Cliff anchor.

**Structural tier ladder:** Timber < Masonry < **Granite-Reinforced Masonry** < Forged Metal <
Worldforged. Granite kit recipe: **20 Granite + 5 Refined Metal + 4 Binding Paste = 1 kit**;
stronger than Masonry, weaker than Forged Metal, Masonry structures only.

**Companion reach** (scaled from the 142 cm Dwarf, then capped): Minotaur 267 cm → 340 cm ·
Frostward Yeti 305 → 385 · Cyclops 381 → 480 · Troll 427+ → 540 · Tree Ent 640 → **capped at 600**
(the Ent's unscaled 800 cm would out-reach the 2-module span and hit structures uncontested).

**Attack arcs** (horizontal / vertical): Light 70°/60° · Heavy overhead 45°/100° · Sweep 140°/45° ·
Thrust 25°/50°. Wide arcs get slower recovery; narrow arcs get speed and precision.

**Slope classes (region-wide, 4 of 5 sheets agree):** Easy 0–15° · Moderate 15–30° · Hard 30–50° ·
Near-Vertical 50°+. Slope affects **build viability, traversal speed and logistics cost**.

**Ramp angles:** Gentle 18° · Standard 26° · Steep 34°.

**Bridge spans:** 1 deck no pillar up to 4 m · 2–3 decks one centre pillar up to 10 m · 4+ decks
multiple pillars 10 m+.

**Specialized storage:** Mineral Bin −25% weight (stone/ore/gems) · Wood Rack −25% weight (all
wood) · Preserving Container −50% spoilage · Resource Vault +15% capacity, highest security.

**Temporary structures:** placeable in under 2 minutes; decay **50–70% faster** when abandoned;
never count as primary support; will not block siege, heavy damage or rams.

**Swim (proposed, not locked):** surface 220 cm/s, sprint 320 cm/s, drain 16/s, swim state >150 cm
depth, ford <120 cm, 30 m crossing ≈ 13.6 s. Stonewater River is 22–35 m wide, 1.5–3 m deep, with
5–7 m pools.

---

## PART E — THE TECHNICAL BOUNDARY

**C++ owns authority:** damage validation, inventory transactions, crafting validation, build
placement and support, creature ownership and progression, taming and recruitment, clan
permissions, persistence, transfer validation, anti-dupe, movement validation, transaction logging.

**Blueprints own presentation:** meshes, animation, VFX, sound, widgets, HUD, designer-authored
Behavior Trees using validated native tasks, build previews, cosmetic variants, non-authoritative
level scripting.

**The universal authority boundary:**

```
Client input / UI request
  → Server RPC with minimal intent data
  → Ownership, permission, range, state, cooldown, inventory, rule validation
  → Server executes atomic gameplay change
  → Replicated state and owner notifications update clients
  → Audit event recorded for sensitive transactions
```

**Non-negotiable primitives that may not wait for a later phase:** unique item and creature IDs,
atomic transactions, server validation, audit hooks. The admin dashboard may wait; these may not.

**Persistence:** stable GUIDs · schema version on every record · **region-local transforms, never
raw absolute world coordinates** · idempotent critical transactions keyed by RequestId · snapshot
plus durable mutation log. **Duplicate persistent IDs found at load are quarantined, never
deleted.**

**Support graph:** connected pieces form a managed cluster. The server recalculates support **only**
on a support-affecting event — placement, removal, destruction, upgrade, validated terrain change,
cluster merge/split. **Individual pieces never tick.**

**Module layout:** `MRCore` · `MRGameplay` · `MRRegions` · `MRDwarvenHighlands` · `MREditor` ·
`MRTests`. Map onto what exists rather than creating duplicates.

**Naming — do not invent new prefixes:**

| Type | Pattern | Example |
|---|---|---|
| C++ class | `AMR` / `UMR` / `FMR` | `AMRDwarvenHighlandsRegionalController` |
| Static mesh | `SM_DH_<Family>_<ID>_<Variant>` | `SM_DH_Wall_B01_Damaged` |
| Blueprint | `BP_DH_<Purpose>` | `BP_DH_QuarryOverlook` |
| Data Asset | `DA_DH_<Definition>` | `DA_DH_ArchitectureProfile_Highrock` |
| Material | `M_DH_` / `MI_DH_` / `MF_DH_` | `MI_DH_Granite_CrownSummit` |
| PCG graph | `PCG_DH_<Purpose>` | `PCG_DH_QuarryDebris` |
| Validation level | `LV_DH_<Purpose>` | `LV_DH_TraversalClearance` |
| Editor Utility | `EUW_DH_<Purpose>` | `EUW_DH_AssetValidator` |

A separate Blueprint is justified **only** by unique movement, collision, animation, replicated
state or behavior — never by a data-only variation.

---

## PART F — CREATURES

**The approved DH surface roster** (DH_41, printed under "approved roster only — no unapproved
species"): Giant Mountain Goat · Mountain Hare · Mountain Wolf · Regular Boar · Forge Boar ·
Armored Ram · Rock Lizard · Dwarven Cave Bear · Giant Eagle · Cyclops · Alpha Mountain Wolf ·
Alpha Cave Bear. Plus **Storm Roc (External Only)** — a weather-linked sky event, *not* a resident
spawn.

**Deliberately absent, and that is correct:** **Fire Drake** — "surface population: ZERO, no
emergence," subterranean only. **Yeti** — "signs only, beyond CM5."

**Spawn frequency taxonomy** (DH_35): Common (abundant across habitat) · Uncommon (regular but
limited) · Scarce (infrequent, localized) · Rare (very rare, unique spawns) · External (not native).
**Rarity assignments disagree across three sheets — see C-68 before using any of them.**

**Movement classes CSM-1…CSM-6** (effectively AI states): Inert/Minimal (roosting) ·
Slow/Grazing/Foraging · Moderate/Patrol/Roam · Fast/Hunting/Pursuit · Traversal/Migration ·
Airspace/Aerial.

**Behaviour rules with mechanical shape:** Wolf Pursuit Corridor (**finite range** — a leash rule
bound to geography) · Cyclops route rotates on a **timed regional loop** · Drakefire-Edge React Zone
**responds to interior sounds** · Storm Roc airspace is an inaccessible no-fly zone that eagles
avoid · no creatures camp at the Crown Vault gate or plaza.

**Cyclops is working labour** — "Cyclops (Freight)", with freight routes and protected turnarounds,
matching the `DA_DH_ClearanceProfile` class "Cyclops Scale Freight ~10 m+ long."

**The five companions** (from the calibration spec): Minotaur, Frostward Yeti, Cyclops, Troll,
Tree Ent.

**Clearance profiles** — two ladders exist and need reconciling (C-61). `DA_DH_ClearanceProfile`:
Player ~2 m · Pack Beast ~2.5 m · Freight Cart ~4 m wide · Cyclops Scale Freight ~10 m+ long ·
Large Creature ~6 m+ tall. Building Sheet 7: Player ~1.8 m · Mounted Rider ~2.5 m · Cart/Wagon
~3 m+ · Giant Creature ~6 m+.

---

## PART G — WHAT WAS DONE, AND WHAT IT COST

### G.1 The three reading passes

**Pass 1** read 11 of the 62 DH atlas files. **Pass 2** read 18 more, reaching 29, and decoded all
four route-code axes (T from DH_05's slope ranges, D from DH_06's danger bands, E from per-district
keys, P from DH_28's exposure tiers). **Pass 3** read everything remaining.

**Two corrections you should know about, because they show the failure modes:**

1. **Pass 2 wrote that the unread sheets contained "nothing structural."** That was wrong. They
   held a five-category salvage system, terrain-grade and access-class scales, four incompatible
   elevation schemes, a six-event dynamic-environment panel, turret buffer distances, creature
   movement classes, footprints in metres and hectares, and the corpus's only region-scale bar. The
   faulty reasoning: *assuming a per-district variant of a characterised sheet type contains only
   variant data.* Two sheets of the same type routinely disagree — which is how four conflicts were
   found. `11 §9` states the error rather than hiding it.

2. **"The images" was read as meaning the DH bible's images.** Five other documents carried 27 more
   that had never been extracted — including the **13 approved Global Building sheets**, which are
   the visual piece-registry for the entire building system. They had been sitting unopened inside
   `.docx` files for the whole project.

**Coverage now:** 60 unique DH atlas sheets + 27 global-bible images = **87 approved images, all
read.** Every source document's text is extracted. Nothing is outstanding on the reading side.

### G.2 Extraction technique, in case more documents arrive

This environment had **no** pandoc, python-docx, PyPDF, PIL or ImageMagick, and `pip install`
failed with a `pyo3_runtime.PanicException`. Everything was done with the standard library:

- **`.docx` text:** `zipfile` + `xml.etree.ElementTree` over `word/document.xml`, mapping
  `w:pStyle` `Heading{n}` to markdown headings and walking `w:tbl` for tables.
- **`.docx` images:** unzip `word/media/*`, then map each image to its caption by resolving
  `r:embed` relationship IDs against `word/_rels/document.xml.rels` and walking body order to pick
  up the surrounding paragraphs.
- **`.pdf` text:** locate `stream`/`endstream` pairs, `zlib.decompress`, then regex the `Tj`/`TJ`
  operators, unescaping PDF string literals (including octal escapes) and segmenting lines on
  `Td`/`TD`/`T*`/`Tm`/`ET`.
- **Encoding — the trap.** The Addendum PDF declares `/Encoding /MacRomanEncoding` on every font.
  Decoding as Latin-1 silently corrupted 129 characters: `§` became `ÂS.`, `°C` became `Â degC`, em
  dashes and curly quotes became `Ã`, `façades` became `faÂades`. **Every temperature threshold in
  the only document that defines the thermal model was mangled, and a grep for `°C` returned
  nothing.** Fixed by decoding as `mac_roman`. **Always check `/Encoding` before trusting extracted
  text**, and verify by token-comparing old against new — the repair was accepted only after
  confirming all 1,111 numbers were preserved.
- **LibreOffice is installed but has no PDF import filter** — `--convert-to txt` fails on PDFs.

### G.3 Decisions on record

Fifteen entries in `DecisionLog.md`, each with reasoning and reversal cost. The ones that shape
what you see: **D-012** repository bootstrap rather than audit (the repo was genuinely empty).
**D-013** re-extract the Addendum with MacRoman. **D-014** commit the global bibles' images at full
resolution — no image tooling existed to recompress, the repo grows to ~200 MB, and the reversal
cost is nil because the originals are also committed. **D-015** state the pass-2 error explicitly
rather than quietly rewriting it.

---

## PART H — THE 75 CONFLICTS, AND WHICH ONES BLOCK YOU

Full text in `07_CONFLICT_REGISTER.md`. **Read it before implementing anything it touches.** Do not
resolve any of them yourself.

### H.1 Rulings that gate work, in priority order

| # | Conflict | Gates | Why it cannot wait |
|---|---|---|---|
| 1 | **C-53** building grid: written **3 m** vs approved Sheets 1/2/4 at **4 m** | any building asset, mesh or blockout | three sources confirm 3 m so the written value governs, but the sheets are what an artist builds to; a kit authored at 4 m is 33% oversized and snaps to nothing |
| 2 | **C-20** tool-bias table exists only in the *superseded* Resources revision | P1-005, which explicitly tests it | otherwise P1 ships a number whose authoritative source does not contain it |
| 3 | **C-73** district and build-zone identifiers disagree across approved sheets | **P0-005 gameplay tags** | these become Data Asset names and save-data keys; cheap now, expensive after saves exist |
| 4 | **C-24** Upper Ember tag namespace | **P0-005 gameplay tags** | same reason — settle with C-73 |
| 5 | **C-36 / C-64** unregistered resources (Silver, Storm Crystal, Copper, dwarven alloy, granite grades) | P3-006 | resource distribution cannot be placed correctly |
| 6 | **C-62** elevation ceiling — sheets reach 2,600 m and 4,400 m vs a written 0–2,300 m | thermal calibration, terrain sculpt | DH_52 supplies the datum convention; the ceiling still needs a decision |
| 7 | **C-59** which world map variant is approved | world canon, race roster | **has a probable resolution — see H.2** |
| 8 | **C-56** does player magic exist at all | combat, progression, crafting, armour | identity-level, and one sentence answers it |
| 9 | **C-55** support states: four or three | P2 support graph and preview feedback | it is the state machine |
| 10 | **C-33 / C-35** Spike Barricade recipe, Addendum-only Reinforced Gate | P2-005 | neither blocks earlier P2 tickets |

### H.2 Two conflicts that arrived with their own answers

**C-59 — the world map.** The Master Vision embeds *two* full-resolution maps beside the words
"this exact map is the approved global visual reference," differing only in whether the north-east
island is **Worldscar Isle** or **Atlantean Isle**. This matters because **Atlantean is a playable
race**, so one variant deletes a race's homeland.

**The product owner's own supplied file settles it, pending one word of confirmation.** The map they
sent at the start of the design handoff is byte-identical (md5 `401b184b…`) to Variant B, and their
filename for it was `PrimalEarth_WorldMap_OFFICIAL_Atlantean_1672x941.png`. A file the product owner
supplies, names "OFFICIAL", and presents as the world map is a **rank-1** act and outranks
ambiguity inside a rank-2 document. Preserved as
`SourceDocuments/Originals/14_ProductOwner_WorldMap_OFFICIAL_Atlantean.png`.
**Recommendation: Variant B, and the sixth race is Atlantean. Ask for confirmation; do not assume.**

**C-44 — Fire Drake surface territory.** DH_50 states the written position twice — "surface
population: ZERO … no emergence" — so DH_06's territory band should be read as the Drakefire-edge
react zone, not a surface population. Recommended for closure with the written rule intact.

**Useful by-product:** the authoritative world map settles the label disagreements among the four DH
locator sheets **by authority rather than by vote**. DH_30 reproduces it faithfully; DH_23, DH_53
and DH_59 have drifted. Crown Mesa is **High Command Keep**, the Broken Arena is **Minotaur
Labyrinth Below**, Titan's Road is the **Ancient Trade Way**, Aurora Temple is **Aurora's Light**,
and it is **The Frozen Throne**, not "The Frosted Three."

### H.3 Systems that exist only on approved images

Each of these is a real mechanic with persistence or validation implications, present in **no**
written document. They are conflicts because approving them means designing them, and striking them
means amending approved sheets.

- **A five-category salvage system** — Civic / Industrial / Crafting / Freight / Rooftop, tiers
  T1–T4, where T4 yields "rare silver scrap, **dwarven alloy scrap**" (an unregistered material).
  Broken Crown splits T3 into Vaultward-eligible and Drakefire-eligible, 5 sites each.
- **Rotating caches and seasonal resets** (C-65) — "resources, salvage sites, and routes reset on
  seasonal cycles; active-cache locations rotate," across six sheets. Plus a build constraint:
  "**build terraces above maximum seasonal rise**." DH_57 refers the reader to design docs that do
  not exist.
- **Six named dynamic environmental events** (C-66) with affected districts — River Rise, Gorge
  Washdown, Industrial Stormwash, Foundry Venting, Cache Rotation, Gorge Thermal Mist — plus "watch
  for flash floods." Squarely against the ban on dynamic road closures.
- **Turrets and structure suppression** (C-67) — the only numbers in existence are **25 m and 15 m
  route buffers**, for a system whose bible was never supplied. Plus "structure-suppression areas"
  that reduce deployable effectiveness, and named siege equipment: **catapults, trebuchets, rams,
  cavalry**.
- **Boss-framework geography for two unapproved sites** (C-69) — **Crown Vault** has a tribute
  staging terrace, an activation plaza, a no-build activation perimeter, and six numbered
  approaches; **Deepgate** has a main portal, an approach district and a spawn-free buffer. Canon
  says no specific boss is approved and Deepgate is "a possible future candidate only."
- **Traversal systems with no written basis** — "parkour, ladders, **zip**" (ziplines), Rock Lizard
  climbing links, a "Lift / Pack Elevator" route icon against "abandoned liftworks" elsewhere, and
  "Summit Wall (No Access)" as the only stated method of closing off the playable area.
- **River transport** (C-42) — "River Transport is fastest for stone & ore," plus a rowboat and
  "sails" in approved art, with no vessel anywhere in the building bible.

### H.4 Things printed on approved sheets that collide with locked rules

- **The word "questing"** appears on DH_27: "safer pockets — lower activity zones ideal for travel,
  gathering, and questing." "No quests" is locked *and* a literal pass condition (C-70).
- **"Tribe"** appears on Building Sheet 12's access panel where every written bible says **clan** —
  and "tribe" is the term of art in the named fidelity reference, making it an originality issue too
  (C-57).
- **"Mages"** on Building Sheet 8: "place archers, crossbowmen, or mages on battlements" (C-56).
- **Restoration unlocks** on DH_18: "restore aqueduct flow to unlock water systems," "reopen roads
  to reestablish trade connectivity" (C-70).
- **Region scale off by ~16×** — DH_59 is the only sheet with a region scale bar and puts the
  Dwarven Highlands at **0–200 km** against a written ~12 × 12 km envelope (C-72).
- **Unrostered mounts** — a horse and a large armoured rhinoceros-type cart beast appear across five
  approved building sheets and on no creature roster (C-58).
- **Two approved Resource figures are placeholders** with generation artifacts baked into the
  pixels — captions reading `[cite: 1]` and `[cite: 13]`, plus an empty slot. Filenames carry
  `_PLACEHOLDER`; they need replacement tickets and may not pass an art gate (C-75).

### H.5 Never supplied, still referenced as authority

A *written* Surface Production Specification Parts 1–4 (the overlays cover much of it) · the Siege
and Automated Defenses bible (largely superseded by Addendum Part G, P4+) · the Crown Summit
Build-Zone and PvP visual (DH-CR-012; written rules govern) · the Implementation Pack's 26 companion
YAML files (content reproduced in its docx) · **race bibles for the five non-Dwarf races** (C-05) ·
the seasonal-variation design docs DH_57 points to (C-65).

---

## PART I — THE ENVIRONMENT BLOCKER

Reported in the pack's required format, and it is genuine — not a delegation of production.

| Field | Detail |
|---|---|
| **Missing capability** | Unreal Engine 5, Blender, GPU |
| **Tasks affected** | P0-002 build target verification · P0-003 editor automation · P0-006 validation map creation · every "Unreal Editor operation required" ticket · all cooking, packaging and playable-build delivery |
| **Attempted** | Environment inspection of the session container |
| **Result** | Remote cloud container, no Unreal install, no DCC tooling, no GPU |
| **Fallback** | All C++ source, module definitions, Data Asset schemas, gameplay tag registries, tuning files, automation test scaffolding, editor utility scripts and documentation can be authored here and are gate-relevant work |
| **Continuing meanwhile** | Design authority consolidation, authority and status files, conflict and decision registers, the P0 plan |

**Open question that gates full commitment to bootstrap:** every bible assumes an existing UE5 C++
project with modules, plugins and build targets. **If that project exists somewhere unreachable —
another repo, a workstation, Perforce — it must be identified before structure is created here**,
or what you build will later need reconciling with it. Ask.

---

## PART J — WHAT TO DO, IN ORDER

1. **Read** `07_CONFLICT_REGISTER.md` in full, then `CurrentMilestone.md`.
2. **Attempt the Wonderhall migration** per PART A.2 — `list_repos` first, then either push or hand
   the product owner the two working paths. Confirm `CLAUDE.md` lands at the destination root.
3. **Ask the product owner for the H.1 rulings**, leading with **C-53**, and for confirmation of the
   two probable resolutions in H.2. These are cheap to answer and expensive to defer.
4. **Confirm the UE5 project situation** — greenfield here, or an existing project elsewhere.
5. **Continue all unblocked work.** Ready to write, pending approval of the P0 plan:
   `DwarvenHighlandsAuthority.md` expansion · `Source/MRCore` … `Source/MRTests` module skeletons
   with `Build.cs` · the gameplay tag registry in `Config/DefaultGameplayTags.ini` (**after C-73 and
   C-24**) · `FMRStableId`, `FMRRegionLocalTransform`, `FMRItemInstance` and the transaction structs
   · `UMRProgressionSettings`, `UMRCombatSettings`, `UMRMovementSettings`, `UMRVitalsSettings`,
   `UMRTemperatureSettings`, `UMRFallDamageSettings`, `UMRSwimSettings` · automation tests for
   stable-ID serialization and region-local transform round-trip · a `Tools/ClaudeAutomation`
   workspace for editor launch, asset import, validation, screenshots, cooking and packaging.
6. **Log every judgement call** in `DecisionLog.md`.

---

## PART K — TWELVE THINGS MOST LIKELY TO BITE

1. **The building grid is 3 m, not the 4 m on the approved sheets.** Build anything to the sheets
   and the whole kit is wrong (C-53).
2. **Two Resources revisions are both committed on purpose.** The *superseded* one is still the only
   source for eight numeric provisions and one approved plate (C-20, C-74).
3. **Atlas filenames do not always match their index titles.** `DH_03` is the Broken Crown master;
   `DH_39` is Hammerfall's creature overlay. They were not renamed because locked assets are not
   silently renamed.
4. **62 atlas files, 60 unique images.** `DH_01`≡`DH_02` and `DH_03`≡`DH_48`.
5. **Every district uses its own elevation datum.** DH_52 states it; the others leave it implicit.
   Do not compare metre values across district sheets.
6. **One slope sheet disagrees with four others** (45° vs 50° unbuildable threshold). DH_43 is the
   outlier (C-63).
7. **Creature rarity is assigned three different ways** across DH_35, DH_41 and DH_44 (C-68). Do not
   average them into spawn weights.
8. **Storm Roc is not a missing species** — it is an external flyover event by design. Fire Drake
   and Yeti are deliberately off the surface roster too.
9. **`°C` values in the Addendum were corrupted** until this handoff. If you see mojibake in any
   extracted text, check the PDF's `/Encoding` before trusting a single number.
10. **The word "clan" is canon; "tribe" is not.** One approved sheet uses "tribe" (C-57).
11. **Concept maps depicting underground space authorize nothing.** Crown Vault, Deepgate, Drakefire
    Hollow and the Hall of the Fallen King are all drawn with interiors. Every façade ships sealed.
12. **`CLAUDE.md` must stay short.** Everything in it costs context in every session for every
    person on the team. Detail belongs in `Docs/DesignAuthority/`, read on demand.

---

*Nothing in this handoff resolves a conflict on its own authority. Where a resolution is
recommended — C-59 and C-44 — the evidence is stated and confirmation is requested. Everything else
is reported and left open, per the conflict rule.*
