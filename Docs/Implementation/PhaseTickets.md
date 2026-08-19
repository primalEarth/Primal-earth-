# PHASE TICKETS AND ACCEPTANCE GATES

Source: DH Claude Code Implementation Pack v0.1, Book VI.

> **Never implement later-phase content before the preceding acceptance gate passes** unless
> the work is isolated, reversible, and does not delay the active gate.

Tickets marked **[EDITOR]** require direct Unreal Editor operation and are blocked in any
environment without UE5 installed. See `CurrentMilestone.md` for the current blocker report.

---

## P0 — Repository audit and autonomous bootstrap

| Ticket | Goal | Deliverables | Required tests |
|---|---|---|---|
| **P0-001** | Establish actual project state before modifying files | UE version, targets, modules, plugins, maps, C++ classes, Blueprints, Data Assets, tests, build scripts, source-control report · conflict and reuse matrix · proposed module mapping and first milestone plan | **No files changed.** Report cites exact discovered paths and symbols |
| **P0-002** | Prove the project builds in required modes | Documented editor, client/game, and dedicated-server build commands · failure log and fix commits | Editor target builds · dedicated server target builds or a precise blocker is documented |
| **P0-003** **[EDITOR]** | Prove Claude can operate Unreal Editor and automation | Editor launch command · commandlet smoke script · Unreal Python smoke script · AutomationTool smoke command · screenshot or log proof | Editor starts project · Python creates/deletes a test asset in Developer · commandlet exits successfully |
| **P0-004** | Install project-local instructions that prevent drift | `Docs/DesignAuthority/DwarvenHighlandsAuthority.md` · `Docs/Implementation/CurrentMilestone.md` · `Docs/Implementation/DecisionLog.md` · `Docs/AssetProvenance/AssetRegistry.yaml` | Files version controlled · authority links Master Bible v1.1 and pack ID |
| **P0-005** | Create minimal shared identity scaffolding | Region and district gameplay tags · stable GUID service · transaction request ID utility · developer settings classes · Data Asset base types | Automation test for stable ID serialization · tag validation test · **no Dwarven-specific hard coding in shared classes** |
| **P0-006** **[EDITOR]** | Create empty but runnable validation framework | `LV_DH_ModularGridTest` · `LV_DH_TraversalClearance` · `LV_DH_CollisionValidation` · `LV_DH_MaterialValidation` · `LV_DH_VS1_GameplayTest` · `LV_DH_DedicatedServerSoak` | Maps load without errors · dedicated-server smoke test travels to test map |

**P0 gate:** editor, client, and dedicated server targets build · automation tests execute ·
Claude can launch Unreal Editor and commandlets · region definition loads · **no duplicated
architecture created after repo audit.**

Additional P0 obligations from the DH bible §40: create a `Tools/ClaudeAutomation`
workspace · audit available DCC, image, model, audio, and animation generation tools and
define deterministic import pipelines **and fallbacks** · create the asset-provenance
registry **before** external or generated content enters the project · create a repeatable
build-and-review pipeline.

---

## P1 — Shared gameplay spine

| Ticket | Goal | Required tests |
|---|---|---|
| **P1-001** | Server-authoritative player framework — GameMode, GameState, PlayerController, PlayerState, PlayerCharacter base, component init and replication rules | Two clients possess correct characters · reconnect restores identity |
| **P1-002** | Vitals and Weight — `UMRVitalsComponent`, weight calculation in inventory, movement modifiers at exact thresholds, **debug widget and console commands** | Weight thresholds at 50/70/85/100/125% · server correction under latency |
| **P1-003** | Item and inventory — `FMRItemInstance` and definitions, 60-slot inventory, 10 hotbar, equipment slots, transaction receipts and audit log, storage crate | Concurrent transfer · duplicate request idempotency · slot and weight rejection · crash/reconnect fixture |
| **P1-004** | Interaction — `UMRInteractionComponent`, interaction interface, prompt widget, server retrace and error tags | Out-of-range and LOS rejection · spoofed target rejection · rate limit |
| **P1-005** **[EDITOR]** | Resource system — `AMRResourceNode`, `AMRHarvestableBoulderBase`, node definitions, queued respawn/suppression, harvest effects | **Exact tool bias** · respawn ranges · structure suppression · **no per-node Tick** · restart persistence |
| **P1-006** **[EDITOR]** | Protected landmark geology — protected boulder actor/metadata, no-build integration, debug visualization, example landmark in VS1 test map | No harvest prompt or damage · stable collision through streaming · cannot create unraidable base geometry |
| **P1-007** | Early crafting — recipe Data Assets, Campfire, Mortar, Primitive Workbench, Basic Forge, Smithing Bench, craft reservations, cancel/refund, output overflow | Exact recipes from the Resources bible · server timers · disconnect during craft · no duplication |
| **P1-008** | Death and respawn — death state, persistent loot bag, respawn UI, spawn-sector validation, bedroll stub | Inventory atomically moves once · loot persists after restart · spawn blocking rejected |

**P1 gate:** player can join server, move, survive, interact, harvest, craft, store, die,
respawn, reconnect · inventory/resource transactions atomic and replay-safe · exact global
weight, stack, recipe, and respawn defaults are data-driven.

**Playtest questions.** P1-002: *does movement become noticeably but not annoyingly
constrained at each Weight stage?* P1-005: *do harvest hits feel responsive? are ordinary
harvestable rocks visually obvious?*

### Proposed additions — pending approval, see C-25 and DecisionLog D-011

The Gameplay Systems Addendum Part I.5 assigns Progression, Combat, Temperature, and Armor
to P1, but the pack's P1 has no ticket for any of them and its gate does not mention them.

| Proposed ticket | Scope |
|---|---|
| **P1-009** | Player progression — XP curve, level cap 100, 99 stat points with a 25-point cap, XP source table, group and companion XP attribution, `UMRProgressionSettings` |
| **P1-010** | Combat — weapon damage, reach, cadence, attack stamina costs, arcs, `DamageTakenMultiplier` channel resistances, status effects with diminishing returns, fall damage, swim, health regen |
| **P1-011** | Temperature and exposure — lapse-rate biome temperature, weather/time/wetness modifiers, shelter and fire, armor insulation, eight severity bands, 0.5 s scheduled evaluation |
| **P1-012** | Armor — five slots, three tiers, Hide and Metal recipes, Fur-Lined insulation upgrade, 75% combined reduction cap, durability |

If approved, the P1 gate extends accordingly. If not approved, these move to P2 or later and
the addendum's phase mapping is treated as aspirational.

---

## P2 — Shared building spine

| Ticket | Goal | Required tests |
|---|---|---|
| **P2-001** **[EDITOR]** | Structure definitions and previews — 3 m square and triangle definitions, Timber foundation/wall/floor/doorframe/door/stair/ramp/pillar/roof, preview colors, snap cycling | Dimensions and rotations match authority · **preview does not grant authority** |
| **P2-002** | Server placement validation — `FMRBuildPlacementRequest`/result, collision/slope/terrain/water/support/permission/restricted-zone/budget validation, atomic cost consumption | Client spoof tests · double request idempotency · blocked placement leaves inventory unchanged |
| **P2-003** | Support graph and clusters — `AMRStructureCluster`, support nodes/edges, four support states, 3–5 s local collapse warning | **No cluster-wide Tick** · remove support under latency · restart preserves valid graph · **unrelated pieces never collapse** |
| **P2-004** | Permissions and persistence — permission component, locks/access, cluster and piece save records, repair/demolish/pickup grace | 300-second pickup grace · ownership transfer · crash recovery · schema fixture |
| **P2-005** | Tier upgrades — in-place Timber→Masonry and Masonry→Forged Metal plus Granite reinforcement, visual child swap preserving ID and attachments | No duplicate structure or resource refund · save/reload retains tier · **Granite remains below Forged Metal** |
| **P2-006** **[EDITOR]** | Editor construction validators — `EUW_DH_AssetValidator`, grid/pivot/socket checks, structure Data Asset completeness report, test assembly | Validator catches a deliberately broken fixture |

**P2 gate:** Timber room builds through validated snaps · support graph and local collapse
work after restart · permissions, repair, demolition, upgrade, pickup grace, and
anti-duplication tests pass.

> **P2 is now fully specified.** The Global Building bible arrived 2026-08-19 complete — all
> twelve sheets, ~138 recipes — and is transcribed in `10_BUILDING_REGISTRY.md`. The door leaf,
> the roof family, all four span-extending support members, fences, bridges, temporary and
> utility structures, and all 13 Mountain Building Kit pieces now have costs. The bible's own
> §20 production order maps cleanly onto P2-001 through P2-005.

> **Two small recipe conflicts to settle before P2-005:** **C-33** Spike Barricade (Building
> bible 20 W + 8 F vs Addendum 30 W + 12 F) and **C-35** the Reinforced Gate, which exists only
> in the Addendum. Neither blocks P2-001 through P2-004.

---

## P3 — DH-VS1 Lower Stonewater Valley

| Ticket | Goal | Required tests |
|---|---|---|
| **P3-001** **[EDITOR]** | World Partition map and region anchor — `LV_PrimalEarth_DwarvenHighlands_Dev`, `AMRRegionAnchor` instance, WP settings, Data Layers, region/district definitions | Region-local transform round trip · anchor relocation · cells stream without duplicate actors |
| **P3-002** **[EDITOR]** | VS1 terrain blockout — 3.5 × 3 km macro boundary, 6–8 km² polished focus, lower valley, Lower Granite Rise, Highrock transition, Crownwall approach, Elderwood-facing edge, distant Crown silhouette | Slope bands and build shelves validate · multiple routes remain open |
| **P3-003** **[EDITOR]** | Stonewater River and water gameplay — 22–35 m river, broad bend, ford/normal/pool depth classes, drink/fill/swim, protected banks, wildlife access | Drinkability · container fill · depth transitions · streaming · no blocked access |
| **P3-004** **[EDITOR]** | Spawn sectors and routes — VS-SP1–4, VS-R1–5, spawn protection, route markers, direction readability, anti-turret and anti-cage protection | Spawn obstruction tests · multiple valid exits from each sector |
| **P3-005** **[EDITOR]** | Build test shelves — VS-B1–4 flat, stepped, retaining-wall, river-adjacent, raid approach lanes | All building modes pass · **landmark boulders do not create invulnerable backs** |
| **P3-006** **[EDITOR]** | VS1 resource distribution — Stone, Flint, Wood, Fiber, Clay, Bindroot, Berries, Herbs, Water, ordinary and landmark rock sets, respawn and suppression zones | No spawn lacks a viable early loop · **no single shelf controls every required resource** |
| **P3-007** **[EDITOR]** | Wildlife and utility role — Mountain Hare, Mountain Wolf, Giant Mountain Goat through shared architecture; habitats, finite pursuit, water access, settlement suppression, persistent utility role, commands/UI | World Partition safe spawning · no endless pursuit · restart and ownership persistence |
| **P3-008** | Clan and PvP proving loop — clan creation/invite/ranks, structure permissions, PvP damage, multiple raid approaches, death recovery, test admin commands | Two hostile groups · spawn protection · route denial limits · restart during raid state |
| **P3-009** **[EDITOR]** | Stonewater visual production pass — terrain and river materials, harvestable rock families, landmark rocks, starter vegetation, Highland Freight Bridge assembly, roadside shelter, small sealed maintenance entrance, lighting/fog/audio baseline, asset provenance | **No critical placeholder remains** · performance budget met · approved identity preserved |
| **P3-010** | VS1 packaged playtest build — packaged build or exact launch target, save wipe/migration instructions, control guide, known issues, screenshots/video, playtest questionnaire | Clean-machine launch · server start and client connect · 30-minute smoke playtest · save/restart |

**P3 gate:** DH-VS1 terrain and river exist · four spawn sectors and four build tests work ·
ordinary vs landmark boulders are readable · prey/predator/utility loop works · two hostile
groups can build and raid · restart/streaming does not duplicate state · **playable build
delivered.**

**P3-008 note:** this gate **passes on Timber bases with a Metal Hammer** — 40 damage × 20
hits × 1.2 s ≈ 24 s per wall. **No explosive economy is required for P3.**

**Playtest questions.** P3-003: *is river navigation clear? do crossings feel useful without
being mandatory choke points?* P3-006: *can you craft starter tools without wandering too
long? do resource locations encourage movement?* P3-007: *does wildlife make the valley feel
alive without overwhelming new players?* P3-009: *does the region feel like the intended
natural, hidden Dwarven frontier?* P3-010: *what feels slow, confusing, unfair, empty, or
visually wrong? which part is most fun?*

---

## P4 through P7

| Phase | Scope | Gate |
|---|---|---|
| **P4 — Highrock** | Quarry terrain · Granite loop · hauling routes · **mandatory western water corridor** · build/PvP/ecology · Ironvein sealed threshold | Quarry loop and water corridor work |
| **P5 — Mid-Highlands** | Stonewater Ruins · Crownwall · Hammerfall · static Great Drop Bridge · industrial remnants | Districts and bridge work |
| **P6 — Upper Highlands** | Broken Crown · Crown Summit · Upper Ember · Deepgate and sealed façades | Districts and façades work |
| **P7 — Full Surface Beta** | All districts · representative 80-player tests · save migration · official-map anchor migration · optimization · exploit and balance acceptance | Full gate set passes |

Siege and explosives (Addendum Part G.3–G.9) enter at **P4+**, not P3.

---

## DH milestone map

DH-M1 Vertical Slice Terrain · DH-M2 Vertical Slice Systems · DH-M3 Vertical Slice
Multiplayer · DH-M4 Highrock · DH-M5 Mid-Highlands · DH-M6 Upper Highlands · DH-M7 Full
Surface Alpha · DH-M8 Full Surface Beta.

**Expansion triggers:** DH-M3 must pass before substantial implementation starts in a second
region. DH-M8 must pass before committing to parallel full-production of several regions.

---

## Milestone report — required at every playtest handoff

`milestone_id` · `build_id` · `git_commit` · `date_utc` · `authority_sections` ·
`changed_files` · `editor_actions` · `commands_run` · `tests_passed` · `tests_failed` ·
`performance {server_fps, game_thread_ms, server_thread_ms, replication_ms, memory_mb}` ·
`build_artifact` · `screenshots` · `asset_provenance_changes` · `known_limitations` ·
`user_playtest_questions` · `next_gate` · `blocking_decisions`

**A playtest handoff requires:** a runnable packaged build or exact editor/server/client
launch commands · build ID and source commit · save compatibility note · controls and test
scenario · known limitations · screenshots or short capture · focused questions the product
owner can answer **by playing.**

---

## Feedback triage

| Class | Response |
|---|---|
| Defect | Reproduce, fix root cause, add regression test |
| Tuning | Expose or adjust the data-driven value, provide before/after build |
| Usability | Improve feedback, controls, prompts, or flow |
| Art direction | Corrected pass or reviewable variants without breaking gameplay |
| Performance | Profile, isolate cost, optimize, prove with a comparable test |
| Authority conflict | **Stop only the affected task** and request a decision with options |
| New feature | **Log separately; do not derail the active acceptance gate** |
