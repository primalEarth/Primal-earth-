# GAME CANON — IDENTITY, PILLARS, AND THE WORLD

## 1. What the game is

An **original open-world fantasy survival sandbox** set across Primal Earth. Players
enter a dangerous living world, survive by gathering and crafting, construct persistent
settlements, explore large connected regions, interact with wild ecosystems, recruit or
bond with specialized allies, develop character and possessions, cooperate through clans,
defend territory, and optionally engage in PvP.

The world supports **long-term player stories rather than a linear campaign.**

## 2. Absolute content prohibition

**No campaign. No story mode. No quest givers. No dialogue missions. No escort chains.
No fetch quests. No mandatory lore. No mission-marker progression.**

The only structured objective loop permitted is the **boss framework**:
tribute → summon or activate → fight → reward. **No specific boss is approved yet.**

This is not a stylistic preference. It is a locked design rule repeated across the Master
Vision bible, the Global Resources bible, and the DH Surface Bible, and it appears in the
DH content-validation test matrix as a literal pass condition: **"no quests."**

## 3. Design pillars

| Pillar | Required outcome |
|---|---|
| Survival with freedom | Hunger, water, temperature, weight, danger, shelter, tools, and preparation matter without becoming constant micromanagement |
| A world worth inhabiting | Terrain, water, ruins, roads, resources, wildlife, settlements, weather, and landmarks create recognizable regional identities |
| Construction as a major playstyle | Practical, defensible, visually coherent settlements via one universal modular system |
| Living creature ecosystems | Wildlife, predators, herds, flyers, rare creatures, and intelligent companions occupy meaningful habitats and respond to the world |
| Specialized allies | Tames and companions provide travel, gathering, hauling, defense, combat, utility, and settlement roles — **never cosmetic followers** |
| PvE and optional PvP | One world supports exploration, survival, resource competition, clan cooperation, and player conflict **without making every location a mandatory choke point** |
| Persistent progression | Characters, inventories, structures, creatures, ownership, resources, and world state designed for authoritative multiplayer persistence |
| Regional identity with global consistency | Each region changes geography, ecology, materials, traversal, hazards, and visual culture while reusing stable global foundations |
| Performance is a design feature | World density, AI, structures, networking, assets, and effects designed around real multiplayer budgets |
| Original fantasy identity | Dwarven, forest, frozen, oceanic, aerial, mythical, and future cultures must feel part of one original setting |

## 4. Player fantasy

Begin vulnerable in a vast fantasy wilderness. Gradually become capable of surviving,
building, traveling, recruiting allies, controlling logistics, mastering dangerous
regions, and creating a persistent place in the world. Progress is earned through
knowledge, preparation, construction, exploration, equipment, allies, and player
skill — **never through a linear unlock path.**

## 5. Gameplay loops

| Loop | Player actions | Desired result |
|---|---|---|
| Immediate | Explore, gather, drink, eat, avoid danger, fight, craft, carry, shelter | Moment-to-moment survival decisions |
| Session | Harvest, craft, build, hunt, recruit/tame, transport, defend, scout, improve | A visible increase in capability or security |
| Long-term | Develop settlements, equipment, allies, logistics, regional knowledge, clan power, exploration reach | Persistent ownership and world presence |
| World progression | Move from safer lower terrain into increasingly demanding regions | Expansion without invalidating earlier systems |

## 6. The world — Primal Earth

The approved **Primal Earth World Map (Atlantean Isle variant)** is the global visual
placement authority. Preserve major regional placement and relationships unless the
product owner explicitly approves a replacement.

| Region | Subtitle | Character | Status |
|---|---|---|---|
| **Dwarven Highlands** | Kingdom of Stonewater | Western alpine — rivers, granite shelves, quarry roads, abandoned industry, fractured royal approaches | **ACTIVE — first production region** |
| Frostveil | The Frozen North | Glacial north; Crown River glacial source, The Frozen Throne, Aurora Temple, Shattered Ice Sea | Deferred |
| Elderwood | Kingdom of Elderflow | Forest; The Elder Tree, The Fallen Crown elven ruins, Moonwater Lake, Silverbend Groves | Deferred |
| Golden Plains | The Confluence / The Heartland | Central heartland; Crown Mesa & High Command Keep, Titan's Road, The Broken Arena | Deferred |
| Ashen Reach | Dominion of Emberwash | Volcanic; The Burning Crown, Dragon's Spine — **biologically dead** | Deferred |
| Goblin Underways | The Hidden Kingdoms | Eastern wetlands; Rift Fields, Hidden Canal Network, Sunken Markets | Deferred — **and gated, see C-08** |
| Atlantean Isle | The Sunken Ruins | Northeast island | Deferred |

**Five Rivers Confluence** — approved global geographic landmark, connectivity reference,
and the **future global world origin**. Named rivers: **Crown** (glacial), **Stonewater**
(dwarven lifeline), **Elderflow** (life of the forest), **Emberwash** (geothermal). The
map promises five; **the fifth is unnamed** — see C-06.

### Expansion gate — do not expand early

Elderwood, Golden Plains, Ashen Reach, Goblin Underways, Atlantean Isle, and Frostveil
**do not enter full implementation merely because concepts exist.** Full regional
production begins only after DH-VS1 proves the core loop, and then only after the
complete Dwarven Highlands surface passes full-region alpha acceptance.

**Underground content and future bosses remain deferred.** A concept map depicting
underground space does not authorize building it.

### Hard expansion triggers

- **DH-M3 must pass** before substantial implementation starts in a second region.
- **DH-M8 must pass** before committing to parallel full-production of several regions.
- The **region-anchor migration test** must prove DH can be positioned in the official
  map without save-ID or gameplay-logic breakage.
- **At least one non-Dwarven test biome** must instantiate shared systems without
  Dwarven hard-coded behavior.

## 7. Visual and technical quality target

Approximately the fidelity class of **ARK: Survival Evolved**, not Survival Ascended,
with an original Primal Earth art direction.

- Strong silhouettes and readable regional identity over maximum polygon density everywhere
- Production-quality terrain blending, rocks, vegetation, structures, props, water,
  lighting, and atmospheric composition
- Creatures and playable races receive enough modeling, material, rigging, animation,
  and VFX quality to match the environment
- UE5 features used selectively where they improve quality without undermining target
  hardware or server/client performance
- **Avoid prototype-looking asset inconsistency.** Materials, scale, weathering,
  architecture, and biome dressing should feel authored as one game
- **The final world must not look like an uncurated marketplace collage**

## 8. Asset pipeline — preference order

1. Reuse an already licensed project asset that fits the approved art direction
2. Create with Unreal native modeling, geometry scripting, PCG, materials, Niagara,
   Control Rig, or editor scripting
3. Create with an installed DCC through automation, importing source plus editable files
4. Use legally permitted generated assets, retaining prompts and source records
5. Acquire a paid or free third-party asset **only after license review** and paid
   approval where required
6. Milestone placeholder only when none of the above is available — with a replacement
   ticket and deadline

**Provenance is required** for every imported, generated, or externally sourced
production asset: AssetId · SourceType · SourceUriOrTool · License · Cost ·
PromptOrProcedure · EditableSourcePath · ImportedPath · Modifications · Reviewer ·
Status. Recorded in `Docs/AssetProvenance/AssetRegistry.yaml`.
