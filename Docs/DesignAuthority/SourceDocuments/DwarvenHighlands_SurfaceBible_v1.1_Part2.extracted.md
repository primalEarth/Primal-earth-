Stonewater Ruins Resource Overlay

Verified. Approved visual reference; newest written specifications control exact implementation.

Stonewater Ruins Ecology Map

Verified. Approved visual reference; newest written specifications control exact implementation.

Stonewater Ruins Build-Zone and PvP Map

Verified. Approved visual reference; newest written specifications control exact implementation.

Stonewater Ruins 3D Terrain Overview

Verified. Approved visual reference; newest written specifications control exact implementation.

Stonewater Ruins Primal Earth Locator

Verified. Approved visual reference; newest written specifications control exact implementation.

Stonewater Ruins Concept Sheet 1

Verified. Approved sparse riverside ruin language; selected areas 10-20% local visual coverage, district-wide written spec controls final density.

# Highrock

Highrock Master Surface Gameplay Layout

Verified. Primary written Phase 2D remains authoritative.

Highrock Resource and Mining Overlay

Verified. Mining logic reference; terrain shape is not authoritative.

Highrock Creature Ecology Map

Verified. Approved ecology reference.

Highrock Build-Zone and PvP Map

Verified. Approved tactical reference.

Highrock 3D Terrain Blockout and Elevation

Verified. Approved terrain/elevation reference.

Highrock Official Primal Earth Locator

Verified. Official regional locator.

Highrock Placement and Water Locator

Verified. Preserve permanent western/northwestern Water corridor; visible title typo to be corrected in caption.

Highrock Quarry and Mining Remnants Concept Sheet 1

Verified. Current /mnt/data imagegen.png verified as Highrock concept sheet.

# Crownwall

Crownwall Master Surface Gameplay Layout

Verified. Approved district master.

Crownwall Surface Resources and Mining Overlay

Verified. Approved resource reference.

Crownwall Wildlife and Migration Atlas

Verified. Approved ecology reference.

Crownwall Build-Zone and PvP Atlas

Verified. Filename normalized; underlying image verified.

Crownwall 3D Terrain Overview

Verified. Approved terrain reference.

Crownwall Defensive Road Remnants Concept Sheet 1

Verified. Library materialized; static gates and permanent bypasses.

# Hammerfall

Hammerfall Master Surface Gameplay Layout

Verified. Approved gameplay map.

Hammerfall Industrial Resources Map

Verified. Approved resource reference.

Hammerfall Creature Activity Atlas

Verified. Approved ecology reference.

Hammerfall Strategic Build-Zone Map

Verified. Approved PvP/build reference.

Hammerfall Terrain and Elevation Overview

Verified. Approved terrain reference.

Hammerfall Bridge Corridor Map

Verified. Bridge and route reference.

Hammerfall Bridge Gorge Map

Verified. Supplementary gorge visual.

Hammerfall Industrial Remnants Concept Sheet 1

Verified. Approved industrial ruin language.

Hammerfall Great Drop Bridge Concept Sheet

Verified. Static, permanently deployed, non-operational landmark.

# Broken Crown

Broken Crown Master Surface Gameplay Layout

Verified. Image title identifies Broken Crown; written BC1-BC7 framework is authoritative.

Broken Crown Resource Map

Verified. Approved.

Broken Crown Ecology Atlas

Verified. Approved; official creature naming follows written Phase 2B.

Broken Crown Build-Zone and PvP Map

Verified. Approved.

Broken Crown 3D Terrain and Elevation

Verified. Approved.

Broken Crown Official Primal Earth Locator

Verified. Approved.

Broken Crown Royal Road Concept Sheet 1

Verified. Approved; 2-4% average remnants, 5% max per district.

# Crown Summit and Upper Ember

Crown Summit Master Surface Gameplay Layout

Verified. Approved; written Phase 2D is authoritative.

Crown Summit Resource and Logistics Overlay

Verified. Approved; any N9 label is a generated typo.

Crown Summit Creature Ecology Map

Verified. Approved visual reference; official CSM and CSMG definitions follow written Phase 2B.

Crown Summit 3D Terrain Overview

Verified. Approved.

Crown Summit Official Primal Earth Locator

Verified. Approved.

Crown Summit Monumental Surface Architecture Concept Sheet 1

Verified. Approved; Deepgate may later become a boss entrance but remains sealed and uncommitted.

Crown Summit Upper Ember Concept Sheet 2

Verified. Approved; non-operational thermal infrastructure, no surface Fire Drake population.

## Crown Summit Build-Zone and PvP Exposure Detail Sheet

| MISSING APPROVED VISUAL |
|---|
| This approved sheet was not located in the conversation files or Library during the inventory pass. Do not invent a replacement image inside the implementation. Use the written CM-A through CM-E build zones, CM-R1 through CM-R9 routes, protection rules, and tactical requirements in this document until the original sheet is reattached or a corrected sheet is explicitly approved. |

# Deferred Entrance Façades

Dwarven Highlands Deferred Entrance Façade Collection

Verified. Ironvein, Crown Vault, Hall of the Fallen King, Drakefire Hollow, Deepforge Chasm, and Deepgate; all sealed for initial release.
BOOK VII
Registers and Claude Code Handoff
Corrections, stable IDs, naming, glossary, source status, and a ready-to-use implementation kickoff
◆  ◆  ◆

# 49. Correction Register

| ID | Subject | Final authority |
|---|---|---|
| DH-CR-001 | Highrock Water | Permanent western/northwestern Water corridor is mandatory |
| DH-CR-002 | Great Drop Bridge | Static, permanently deployed, non-operational |
| DH-CR-003 | Crown Summit remnants | Approximately 1-3% region-wide; localized Deepgate areas 3-5% |
| DH-CR-004 | Stonewater Ruins density | Approximately 15% district target; selected local areas 10-20%; natural/open terrain dominates |
| DH-CR-005 | Broken Crown remnants | Approximately 2-4% average, maximum approximately 5% per district sector |
| DH-CR-006 | Underground access | All interiors sealed and deferred for initial surface production |
| DH-CR-007 | Deepgate boss use | Possible future entrance candidate only; no approved boss or activation |
| DH-CR-008 | Boulders | Most ordinary boulders harvest Stone; landmark/connector boulders permanent and non-harvestable |
| DH-CR-009 | Creature labels | Use official common names, including Armored Ram and Mountain Wolf |
| DH-CR-010 | Technical authority | C++ authoritative core and Blueprint presentation/configuration |
| DH-CR-011 | Crown Summit resource labels | No N9 node; written N1-N8 and CG1-CG4 framework is authoritative |
| DH-CR-012 | Crown Summit PvP visual | Missing source image; written CM build, route, and protection rules remain authoritative |

# 50. Key Stable IDs

| Region.PrimalEarth.DwarvenHighlands
District.DH.StonewaterValley
District.DH.StonewaterRuins
District.DH.Highrock
District.DH.Crownwall
District.DH.Hammerfall
District.DH.BrokenCrown
District.DH.CrownSummit
Environment.DH.UpperEmber
Entrance.DH.Ironvein
Entrance.DH.CrownVault
Entrance.DH.FallenKingHall
Entrance.DH.DrakefireHollow
Entrance.DH.DeepforgeChasm
Entrance.DH.Deepgate
Rock.DH.Harvestable
Rock.DH.Landmark
Rock.DH.TerrainConnector
Rock.DH.Decorative |
|---|

# 51. Naming Standards

| Asset type | Pattern | Example |
|---|---|---|
| C++ class | AMR / UMR / FMR prefix | AMRDwarvenHighlandsRegionalController |
| Static mesh | SM_DH_<Family>_<ID>_<Variant> | SM_DH_Wall_B01_Damaged |
| Blueprint | BP_DH_<Purpose> | BP_DH_QuarryOverlook |
| Data Asset | DA_DH_<Definition> | DA_DH_ArchitectureProfile_Highrock |
| Material | M_DH_ / MI_DH_ / MF_DH_ | MI_DH_Granite_CrownSummit |
| Decal | D_DH_<Purpose>_<Variant> | D_DH_RustRunoff_02 |
| PCG graph | PCG_DH_<Purpose> | PCG_DH_QuarryDebris |
| Validation level | LV_DH_<Purpose> | LV_DH_TraversalClearance |
| Editor Utility | EUW_DH_<Purpose> | EUW_DH_AssetValidator |

# 52. Glossary

| Term | Meaning |
|---|---|
| Build shelf | Terrain intentionally suitable for settlement construction and attack access |
| Protected corridor | A route, Water access, spawn, entrance, or transition kept free from blocking and denial |
| Harvestable boulder | Ordinary resource actor that yields Stone and has depletion/recovery state |
| Landmark boulder | Permanent world geometry used for identity, routes, Water, support, or gameplay layout |
| Terrain connector | Permanent geology joining landscape, architecture, cliffs, bridges, and entrances |
| Clearance class | Player, standard mount, heavy creature, cart, or Cyclops dimensional compatibility |
| Hero asset | Rare unique asset justified by silhouette, navigation, lore, gameplay, or future integration |
| Landmark assembly | Reusable prefab built from modular pieces |
| No-build threshold | Protected volume preserving access, visibility, Water, transition, or future content |
| Region-local transform | Position and rotation stored relative to the Dwarven Highlands anchor |
| Surface-only | Initial release includes exterior terrain and sealed façades, not underground interiors |

# 53. Source Status
The source inventory verified 65 document and visual references. Four source documents, regional and district maps, gameplay overlays, resource and ecology sheets, terrain overviews, architectural concept sheets, and the deferred entrance collection were staged for this consolidation. One approved visual remains missing: the Crown Summit Build-Zone and PvP Exposure Detail Sheet.
Dwarf Race Design Bible — verified source reference.
Global Resources, Harvesting, and Early Crafting Design Bible — verified source reference.
Global Building and Structure Design Bible — verified source reference.
Master Game Blueprint — reference source; newest regional rules override conflicts.
Underground map — reference only and not initial-release authority.

# 54. Ready-to-Use Claude Code Kickoff

| PASTE THIS WITH THE DOCUMENT |
|---|
| Treat the attached Dwarven Highlands Surface Gameplay and Implementation Bible as both design authority and an autonomous production contract. You are responsible for all implementation and content production: code, Blueprints, Unreal Editor operation, maps, terrain, PCG, assets, materials, textures, collision, navigation, lighting, animation integration, audio, VFX, UI, tests, cooking, packaging, captures, and iteration. The user will only define intent, playtest delivered builds, approve or reject results, and request tweaks. Do not assign technical or art-production tasks to the user. First audit the repository and report the existing UE5 version, modules, plugins, C++ architecture, maps, data assets, automation, editor access, DCC/generation tools, tests, and conflicts with the bible. Do not modify files until the audit and first milestone plan are presented. Then propose Phase 0 and DH-VS1 dependencies, map every class and asset to a bible section or ID, identify genuine tool or credential blockers, define tests and exit conditions, and after approval execute the milestone autonomously. Use placeholders only temporarily, record asset provenance, deliver runnable builds and review captures, and continue all unblocked work. Do not implement underground interiors, quests, active Great Drop Bridge machinery, a Deepgate boss, or other unapproved features. |

# 55. Final Implementation Checklist
Dwarven Highlands is treated as an official region and the first gameplay proving ground.
Claude is the primary production operator and performs all code, asset, Unreal Editor, integration, testing, and packaging work.
The user’s production role is limited to direction, playtesting, approval, and tweak requests.
Every playable milestone provides a runnable build or editor target and a review package; no milestone ends with implementation work assigned to the user.
Shared systems are reusable and not hard-coded to one district or race.
DH-VS1 is completed before broad regional expansion.
C++ owns authority; Blueprints own presentation and configuration.
Most ordinary boulders harvest Stone; protected landmark boulders remain permanent.
Highrock Water corridor is preserved.
Great Drop Bridge remains static.
Crown Summit remains sparse and Deepgate remains sealed.
No underground interior is exposed.
No quest or campaign architecture is introduced.
Every persistent object has a stable ID and versioned save state.
Every milestone has automated and dedicated-server acceptance tests.
Official-map migration uses region-local coordinates and preserves saves.
New regions do not enter full production until the defined Dwarven Highlands gates pass.

| VERSION 1.1 REVISION NOTE |
|---|
| Version 1.1 replaces any wording that implied the user, an external artist, or a level designer would complete production tasks. Claude owns end-to-end execution, including Unreal Editor operation and asset creation/integration. The user evaluates builds and directs iteration. |

| VERSION 1.1 LOCKED DIRECTION |
|---|
| Build Dwarven Highlands first through an autonomous Claude-operated production pipeline, prove the shared systems in runnable Unreal Engine builds, use the user as product owner and playtester, preserve official-map integration, and expand Primal Earth only after the region passes its acceptance gates. |

