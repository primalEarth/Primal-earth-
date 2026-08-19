PRIMAL EARTH
Dwarven Highlands
Claude Code Autonomous Implementation Pack
Version 0.1 — Foundation Through DH-VS1
Claude builds everything. The product owner playtests, approves, and requests tweaks.
Operational companion to the Dwarven Highlands Surface Gameplay and Implementation Bible v1.1
August 2026

# Document Control

| Field | Value |
|---|---|
| Pack code | PE-DH-CCIP-0.1 |
| Status | Foundation and DH-VS1 implementation-ready |
| Authority | Dwarven Highlands Surface Gameplay and Implementation Bible v1.1 |
| Operator | Claude Code |
| Product-owner role | Play builds, approve or reject results, request tweaks, approve paid licenses/credentials |
| Immediate target | P0 repository audit, then DH-VS1 |
| Initial release | Dwarven Highlands surface with sealed entrance façades |
| Unreal target | UE5 C++ project; exact version confirmed during audit |
| Server target | Dedicated-server compatible, staged toward approximately 80 players |

# Purpose of This Pack
The Master Bible explains the intended game and region. This pack converts that design authority into an execution system Claude Code can follow inside the repository and Unreal Editor. It defines operating ownership, schemas, class boundaries, RPC contracts, defaults, phase tickets, tests, build handoffs, and playtest iteration rules.
Claude Code performs code, Blueprint, asset, level, editor, test, cook, package, and iteration work.
The product owner does not perform production tasks; the product owner evaluates builds and gives experiential feedback.
Version 0.1 fully operationalizes repository bootstrap through the DH-VS1 gameplay tester and provides controlled skeletons for later surface phases.
Machine-readable YAML and Markdown files are included in the companion ZIP and are the preferred inputs for Claude Code task execution.

# Authority and Conflict Rule
Master Bible v1.1
This implementation pack where it operationalizes but does not contradict the Bible
Newest approved user correction
Approved written regional specifications
Approved visual references
Older drafts and generated image labels
Where this pack conflicts with the Master Bible, the Master Bible wins. Where this pack provides an implementation detail not fixed by the Bible, the detail is the starting contract and remains data-driven unless the product owner approves a permanent change.

# How to Use the Package
Give Claude Code the ZIP and the Master Bible v1.1.
Paste the kickoff instruction from workflow/claude_kickoff.md.
Require P0-001 as a read-only audit before any repository modification.
Approve the proposed P0 plan or request corrections.
Claude implements one gate at a time and delivers a runnable build or editor target.
The product owner playtests and reports what feels wrong; Claude reproduces, fixes, tests, rebuilds, and returns a new version.

# BOOK I — Autonomous Production Contract

## 1. Product-Owner and Claude Responsibilities

| Role | Required responsibilities | Explicit exclusions |
|---|---|---|
| Product owner | Play builds; describe feel and priorities; approve/reject variants; authorize paid licenses/credentials | No coding, Blueprint work, modeling, texturing, level construction, navigation, routine testing, cooking, or packaging |
| Claude Code | Audit and edit repo; operate Unreal Editor; create code and assets; assemble maps; run tests; package builds; implement feedback | May not delegate production tasks to product owner; may not stop merely because a specialist would be preferable |

## 2. Non-Delegation Rules
Audit and modify the repository.
Launch and operate Unreal Editor and commandlets.
Create C++, Blueprints, Data Assets, maps, PCG graphs, materials, UI, audio/VFX integration, tests, and packaged builds.
Create or obtain legally usable assets, record provenance and licenses, and integrate them.
Use temporary placeholders only when they unblock an active milestone, then replace them before that milestone production gate.
Produce reviewable builds and implement user-requested tweaks.
Claude must not:
Tell the user to create an asset or edit the project.
Treat editor work as a human handoff.
Stop because a specialist artist would be preferable; use available procedural, generated, licensed, or scripted methods.
Spend money or accept a license without user approval.

## 3. Tool and Asset Blockers
For missing credentials, paid licenses, unavailable hardware, or inaccessible services, document the exact blocker and continue all unblocked tasks.
Provide a no-cost or local fallback when technically possible.
Never convert a tool limitation into a request for the user to perform production work.
A blocker report must name the missing tool or credential, the exact task affected, the attempted commands, the error, the fallback path, and the work Claude will continue while the blocker is unresolved.

## 4. Full Production Ownership

| Production area | Claude responsibility |
|---|---|
| Code | C++, Build.cs, targets, plugins, configuration, tests and documentation |
| Unreal Editor | Maps, Data Layers, World Partition, Blueprints, Data Assets, materials, PCG, collision, navigation, lighting, UI, VFX and audio integration |
| Assets | Create, procedurally generate, import, modify, optimize and record provenance |
| Builds | Cook, package, launch server/client, save fixtures and deliver review instructions |
| Iteration | Reproduce feedback, change implementation, add regression coverage, rebuild and retest |

## 5. Placeholder Policy
A placeholder is allowed only when it unlocks a current test and has a named replacement ticket.
A placeholder may not survive the production-quality gate for the milestone it represents.
Debug primitives must be stored in Developer or clearly tagged prototype content.
Claude must never hide an unfinished system behind a visually polished mockup without working gameplay.

# BOOK II — Operating Workflow and Repository Contract

## 6. Milestone Work Cycle
Audit current state and cite exact repository paths and symbols.
Write a minimal plan tied to ticket IDs and authority sections.
Implement the smallest buildable vertical change.
Run unit, functional, editor, network, persistence and content validations relevant to the change.
Operate Unreal Editor to assemble or verify required content.
Cook or package a reviewable build when the milestone is playable.
Produce a milestone report and focused playtest questions.
Apply product-owner feedback and repeat until the gate passes.

## 7. Required Repository Modules

| Module | Type | Responsibility |
|---|---|---|
| MRCore | Runtime | Identifiers, tags, settings, transactions, shared utilities |
| MRGameplay | Runtime | Player, inventory, interaction, resources, structures, creatures, clans, environment, persistence, networking |
| MRRegions | Runtime | Region definitions, anchors, districts, transitions, regional directors |
| MRDwarvenHighlands | Runtime | Dwarven Highlands controller, definitions, district configuration, regional gameplay |
| MREditor | Editor | Validators, generators, migration tools, asset automation, map assembly |
| MRTests | Developer | Automation, functional, network, persistence, and performance tests |

Claude must map this target onto the existing repository rather than creating duplicate modules. Any changed module plan must preserve separation of authority and include a migration note.

## 8. Target Folder Layout
Source:
Source/MRCore
Source/MRGameplay
Source/MRRegions
Source/MRDwarvenHighlands
Source/MREditor
Source/MRTests
Content:
Content/Environment/DwarvenHighlands
Content/Maps/DwarvenHighlands
Content/Gameplay
Content/DataAssets
Content/Developer/Tests
Docs:
Docs/DesignAuthority
Docs/Implementation
Docs/TestReports
Docs/AssetProvenance

## 9. Source-Control and Change Discipline
One active milestone and clearly scoped commits.
No silent mass rename or module replacement.
Every generated asset must have reproducible source or provenance.
Deprecated assets are migrated and reference-checked before removal.
Every milestone report lists changed files, editor actions, commands, tests, limitations and build artifact.

## 10. Definition of a Playtest Handoff
Runnable packaged build or exact editor/server/client launch commands.
Build ID and source commit.
Save compatibility note.
Controls and test scenario.
Known limitations.
Screenshots or short capture.
Focused questions that the product owner can answer by playing.

# BOOK III — Technical Architecture Contracts

## 11. Core Class Registry

### Game framework

| Type | Responsibility |
|---|---|
| AMRSurvivalGameMode | Server rules, spawn and respawn authority |
| AMRSurvivalGameState | Replicated session and world-state summary |
| AMRPlayerController | Input/UI routing and validated server requests |
| AMRPlayerState | Identity, progression, clan, persistent player metadata |
| AMRPlayerCharacterBase | Movement integration, components, damage/death hooks |

### Components

| Type | Responsibility |
|---|---|
| UMRVitalsComponent | Health, stamina, food, Water, temperature-ready state |
| UMRInventoryComponent | Slots, Weight, stacks, atomic transactions |
| UMRInteractionComponent | Trace, focus, interaction request and result |
| UMREquipmentComponent | Equipment slots and replicated presentation |
| UMRBuildingComponent | Build mode, preview state, placement request |
| UMRSaveIdentityComponent | Stable GUID and save-version hooks |
| UMRStructureSupportComponent | Support graph and local collapse |
| UMRSnapSocketComponent | Socket definitions and compatibility tags |
| UMRStructurePermissionComponent | Ownership, clan ranks, locks, audit |
| UMRStructureDamageComponent | Health, damage, repair and destruction |
| UMRStructureUpgradeComponent | In-place tier and Granite upgrades |

### Actors

| Type | Responsibility |
|---|---|
| AMRResourceNode | Shared harvestable node |
| AMRHarvestableBoulderBase | Ordinary Stone boulder specialization |
| AMRProtectedLandmarkBoulderBase | Permanent non-harvestable landmark classification |
| AMRStructureCluster | Connected structure ownership, support and replication aggregation |
| AMRStructurePiece | One placed structure module or instanced representation |
| AMRCreatureBase | Shared creature identity, stats, AI, persistence and commands |
| AMRHumanoidCompanionBase | Shared humanoid companion base |
| AMRRegionAnchor | Region-local transform and official-world migration root |
| AMRDwarvenHighlandsRegionalController | Dwarven Highlands registration and district coordination |

### Subsystems

| Type | Responsibility |
|---|---|
| UMRRegionalDirectorSubsystem | Region and district lifecycle |
| UMRResourceManagerSubsystem | Resource states and respawn queue |
| UMRWildlifeDirectorSubsystem | Population budgets and habitats |
| UMREnvironmentDirectorSubsystem | Weather/exposure state |
| UMRWaterNetworkSubsystem | Water sources and protection |
| UMRNavigationLogisticsSubsystem | Routes and clearance classes |
| UMRStructureSupportSubsystem | Support graph scheduling |
| UMRSettlementInfluenceSubsystem | Build/resource/wildlife influence |
| UMRSpawnManagementSubsystem | Spawn and respawn validation |
| UMRSavePersistenceSubsystem | Versioned saves and recovery |
| UMRReplicationBudgetSubsystem | Spatial relevancy and budgets |
| UMRRegionCoordinateSubsystem | Region-local coordinate conversion |

## 12. Data Architecture
These schemas are starting contracts. Claude may adapt field names to existing repository conventions only after documenting the mapping. Semantic requirements, authority, persistence, and idempotency cannot be weakened.

### FMRStableId

| Field | Type |
|---|---|
| Guid | FGuid |
| DefinitionId | FPrimaryAssetId |

Guid valid for persistent instances
DefinitionId valid for authored definitions

### FMRRegionLocalTransform

| Field | Type |
|---|---|
| RegionId | FGameplayTag |
| Location | FVector |
| Rotation | FRotator |
| Scale | FVector |

Serialized references never depend solely on absolute world coordinates

### FMRItemInstance

| Field | Type |
|---|---|
| InstanceId | FGuid |
| ItemDefinitionId | FPrimaryAssetId |
| Quantity | int32 |
| Durability | float |
| Quality | uint8 |
| SpoilAtUtc | FDateTime optional |
| CustomPayload | FInstancedStruct |

InstanceId server-generated
Quantity validated against stack limit

### FMRInventoryTransactionRequest

| Field | Type |
|---|---|
| RequestId | FGuid |
| SourceInventoryId | FGuid optional |
| DestinationInventoryId | FGuid optional |
| Operations | TArray<FMRInventoryOperation> |
| ExpectedVersions | TMap<FGuid,int64> |

Idempotent by RequestId
All operations atomic

### FMRTransactionReceipt

| Field | Type |
|---|---|
| RequestId | FGuid |
| Result | EMRTransactionResult |
| NewVersions | TMap<FGuid,int64> |
| ChangedStacks | TArray<FMRItemStackDelta> |
| ErrorTag | FGameplayTag |

Server authoritative
Safe to replay

### FMRInteractionRequest

| Field | Type |
|---|---|
| RequestId | FGuid |
| TargetNetId | FNetworkGUID or actor reference |
| InteractionTag | FGameplayTag |
| ClientViewOrigin | FVector_NetQuantize |
| ClientViewDirection | FVector_NetQuantizeNormal |
| ToolInstanceId | FGuid optional |
| ClientTimestamp | double |

Server retraces and validates
Client transform is evidence, not authority

### FMRResourceNodeState

| Field | Type |
|---|---|
| NodeId | FGuid |
| DefinitionId | FPrimaryAssetId |
| LocalTransform | FMRRegionLocalTransform |
| Health | float |
| Depleted | bool |
| NextEligibleRespawnUtc | FDateTime |
| SuppressionState | EMRResourceSuppression |
| StateVersion | int64 |

No per-node Tick
Respawn managed by queued subsystem

### FMRStructurePieceState

| Field | Type |
|---|---|
| PieceId | FGuid |
| ClusterId | FGuid |
| DefinitionId | FPrimaryAssetId |
| LocalTransform | FMRRegionLocalTransform |
| Tier | FGameplayTag |
| Health | float |
| OwnerId | FGuid |
| ClanId | FGuid optional |
| SupportState | EMRSupportState |
| Attachments | TArray<FGuid> |
| StateVersion | int64 |

Upgrade in place preserves PieceId and attachments

### FMRMilestoneReport

| Field | Type |
|---|---|
| MilestoneId | FName |
| Commit | FString |
| ChangedFiles | TArray<FString> |
| CommandsRun | TArray<FString> |
| Tests | TArray<FMRTestResult> |
| KnownLimitations | TArray<FString> |
| BuildArtifact | FString |
| Screenshots | TArray<FString> |
| NextGate | FName |

Required at every playtest handoff

## 13. Primary Data Assets

| Data Asset | Required content |
|---|---|
| UMRItemDefinition | ID, display data, weight, stack, spoilage, tags, icon, world visual |
| UMRRecipeDefinition | ingredients, outputs, station, duration, unlock, refund policy |
| UMRResourceDefinition | node health, yield table, tool multipliers, respawn, suppression, visual children |
| UMRStructureDefinition | recipe, tier, health class, dimensions, sockets, placement tags, visuals, collision profile |
| UMRCreatureDefinition | stats, role, habitat, AI, acquisition, equipment, progression |
| UMRRegionDefinition | region ID, anchor, bounds, districts, transition sockets, environment |
| UMRDistrictDefinition | bounds, build profile, resources, wildlife, weather, routes, protection |
| UDHModuleDefinition | asset metadata, snap, pivot, clearance, district usage, approval |
| UDHAssemblyDefinition | prefab membership, footprint, sockets, HLOD, protection metadata |

## 14. Gameplay Tags

### Regions
Region.PrimalEarth.DwarvenHighlands

### Districts
District.DH.StonewaterValley
District.DH.StonewaterRuins
District.DH.Highrock
District.DH.Crownwall
District.DH.Hammerfall
District.DH.BrokenCrown
District.DH.CrownSummit
District.DH.UpperEmber

### Resources
Resource.Stone
Resource.Flint
Resource.MetalOre
Resource.Coal
Resource.Clay
Resource.Salt
Resource.Wood
Resource.Fiber
Resource.Berries
Resource.MedicinalHerbs
Resource.BindrootSap
Resource.Seeds
Resource.RawMeat
Resource.Hide
Resource.Bone
Resource.Fur
Resource.Water
Resource.RefinedMetal
Resource.BindingPaste
Resource.Granite

### Rock Classes
Rock.DH.Harvestable
Rock.DH.Landmark
Rock.DH.TerrainConnector
Rock.DH.Decorative

### Tools
Tool.Hands
Tool.Pick
Tool.Axe
Tool.Sickle
Tool.Knife

### Structures
Building.Tier.Temporary
Building.Tier.Timber
Building.Tier.Masonry
Building.Tier.GraniteMasonry
Building.Tier.ForgedMetal
Building.Tier.Worldforged

### Support
Support.Stable
Support.Braced
Support.Stressed
Support.Unsupported

### Interactions
Interaction.Harvest
Interaction.Drink
Interaction.FillContainer
Interaction.OpenInventory
Interaction.Build
Interaction.Repair
Interaction.Upgrade
Interaction.Demolish
Interaction.CommandCreature

### Protection
Protection.Spawn
Protection.Water
Protection.Route
Protection.Entrance
Protection.Transition
Protection.Landmark
Protection.FutureInterior

### Errors
Error.InvalidTarget
Error.OutOfRange
Error.LineOfSight
Error.InvalidTool
Error.InventoryFull
Error.OverWeight
Error.PermissionDenied
Error.VersionConflict
Error.RestrictedZone
Error.Unsupported
Error.RateLimited

## 15. Network and RPC Contract
Clients submit intent
Server recreates validation
Server performs atomic mutation
Result includes stable request ID
Duplicate requests return prior receipt
Presentation may be predicted but corrected

### Server_RequestInteraction

| Field | Contract |
|---|---|
| Owner | AMRPlayerController or UMRInteractionComponent |
| Reliability | Reliable for discrete interaction |
| Request | FMRInteractionRequest |
| Response | Client_InteractionResult(FMRInteractionResult) |
| Rate limit | Configurable per interaction tag |
| Server checks | possession, target relevance, distance, line trace, target state, tool, permissions, request replay |

### Server_RequestInventoryTransaction

| Field | Contract |
|---|---|
| Owner | UMRInventoryComponent |
| Reliability | Reliable |
| Request | FMRInventoryTransactionRequest |
| Response | Client_InventoryTransactionResult(FMRTransactionReceipt) |
| Rate limit | Per action policy |
| Server checks | inventory ownership/access, expected version, slot/weight/stack limits, item identity, atomic reservation |

### Server_RequestBuildPlacement

| Field | Contract |
|---|---|
| Owner | UMRBuildingComponent |
| Reliability | Reliable |
| Request | FMRBuildPlacementRequest |
| Response | Client_BuildPlacementResult(FMRBuildPlacementResult) |
| Rate limit | Per action policy |
| Server checks | definition, inventory, permission, collision, terrain, slope, Water, support, restricted zones, enemy rules, regional budget |

### Server_RequestStructureAction

| Field | Contract |
|---|---|
| Owner | UMRBuildingComponent |
| Reliability | Reliable |
| Request | FMRStructureActionRequest |
| Response | Client_StructureActionResult |
| Rate limit | Per action policy |
| Server checks | target stable ID, ownership/permission, action state, cost, pickup grace, support consequences |

### Server_RequestCreatureCommand

| Field | Contract |
|---|---|
| Owner | AMRPlayerController |
| Reliability | Reliable |
| Request | FMRCreatureCommandRequest |
| Response | Client_CreatureCommandResult |
| Rate limit | Per action policy |
| Server checks | ownership/permission, creature state, command validity, range where required, anti-spam |

## 16. Persistence and Migration Contract
Stable GUIDs
Schema version per record
Region-local transforms
Idempotent critical transactions
Snapshot plus durable mutation log for critical state
Crash recovery test required

| Save layer | Purpose |
|---|---|
| Account | Versioned persistent state |
| Character | Versioned persistent state |
| Creature | Versioned persistent state |
| Structure | Versioned persistent state |
| Resource | Versioned persistent state |
| Wildlife | Versioned persistent state |
| Environment | Versioned persistent state |
| Entrance | Versioned persistent state |
| Regional | Versioned persistent state |

Required regional records:
ST_MRDwarvenHighlandsRegionalState
ST_MRDwarvenHighlandsResourceState
ST_MRDwarvenHighlandsWildlifeState
ST_MRDwarvenHighlandsEnvironmentState
ST_MRDwarvenHighlandsStructureState
ST_MRDwarvenHighlandsEntranceState
Every schema change provides migration
Old save fixture included in automated test
Unknown definition IDs fail safely and are logged
Region anchor relocation preserves identity and local transforms

## 17. World Partition and Region-Anchor Contract
Development map may be standalone, but all authored persistent transforms are region-local.
World Partition gameplay cell starts near 256 m and client loading near 768-1,024 m, then is profile-tuned.
Data Layers separate terrain, Water, routes, architecture, resources, wildlife, protection, deferred entrances and validation.
Persistent identity never depends on transient streamed actor instances.
PCG is deterministic and respects roads, Water, build zones, spawns, entrances, sightlines and navigation.
Official-map migration changes the region anchor, not stable object identities or district definitions.

# BOOK IV — Exact Baselines and Tuning Controls

## 18. Resource and Inventory Defaults

| Setting | Default |
|---|---|
| base_weight_capacity | 100 |
| weight_per_invested_point | 10 |
| primitive_backpack_bonus | 20 |
| movement_penalty_begins_pct | 50 |
| strong_penalty_pct | 70 |
| encumbered_pct | 85 |
| movement_stops_pct | 100 |
| temporary_overflow_pct | 125 |
| general_slots | 60 |
| hotbar_slots | 10 |

### Tool Bias

| Resource group | Multipliers |
|---|---|
| Stone/Flint | Pick 1.00x, Axe 0.45x |
| MetalOre/Coal/Salt | Pick 1.00x, Axe 0.25x |
| Wood/Hardwood | Axe 1.00x, Pick 0.35x |
| Fiber/Reeds/Herbs/Berries | Sickle 1.00x, Hands 0.55x |
| BindrootSap | SickleOrAxe 1.00x, Hands 0.40x |
| Meat/Hide/Bone/Fur | Knife 1.00x, Axe 0.50x |

### Item Weights and Stack Sizes

| Item | Weight/unit | Stack |
|---|---|---|
| Stone | 0.4 | 100 |
| Flint | 0.2 | 200 |
| Metal Ore | 0.8 | 100 |
| Coal | 0.25 | 200 |
| Clay | 0.2 | 200 |
| Salt | 0.1 | 300 |
| Wood | 0.25 | 100 |
| Fiber | 0.02 | 500 |
| Berries | 0.05 | 100 |
| Medicinal Herbs | 0.03 | 200 |
| Bindroot Sap | 0.1 | 200 |
| Seeds | 0.01 | 100 |
| Raw Meat | 0.1 | 100 |
| Hide | 0.05 | 300 |
| Bone | 0.15 | 200 |
| Fur | 0.1 | 200 |
| Hardwood | 0.5 | 100 |
| Common Mushrooms | 0.05 | 100 |
| Refined Metal | 0.6 | 100 |
| Binding Paste | 0.1 | 250 |

### Node Respawn Ranges

| Node | Minutes |
|---|---|
| Common Rock | 20-35 |
| Flint-Rich Rock | 25-40 |
| Metal-Bearing Rock | 35-55 |
| Coal Deposit | 35-55 |
| Clay Deposit | 20-35 |
| Salt Deposit | 30-50 |
| Rich Mineral Node | 50-80 |
| Loose Stone | 10-20 |
| Fiber Plant | 10-20 |
| Berry Bush | 15-25 |
| Medicinal Herbs | 20-35 |
| Bindroot Cluster | 30-50 |

### Initial Recipes

| Output | Ingredients | Quantity | Station |
|---|---|---|---|
| Refined Metal | 2 Metal Ore | 1 | Basic Forge |
| Binding Paste | 2 Bindroot Sap + 3 Clay | 1 | Mortar and Pestle |
| Stone Pick | 5 Stone + 3 Wood + 2 Fiber | 1 |  |
| Stone Axe | 6 Stone + 4 Wood + 3 Fiber | 1 |  |
| Flint Knife | 4 Flint + 2 Wood + 2 Fiber | 1 |  |
| Primitive Sickle | 3 Flint + 3 Wood + 4 Fiber | 1 |  |
| Campfire | 15 Stone + 8 Wood + 4 Flint | 1 |  |
| Mortar and Pestle | 40 Stone + 10 Wood | 1 |  |
| Basic Forge | 120 Stone + 60 Clay + 40 Wood + 20 Coal | 1 |  |
| Smithing Bench | 10 Refined Metal + 30 Wood + 50 Stone | 1 |  |

## 19. Building Defaults

| Setting | Default |
|---|---|
| square_module_m | [3, 3] |
| wall_m | [3, 3] |
| half_wall_height_m | 1.5 |
| triangle_edge_m | 3 |
| rotations_deg | [15, 30, 45, 90] |
| adaptive_leg_max_m | [2.5, 3.0] |
| unsupported_span_modules | 2 |
| pickup_grace_seconds | 300 |

Support states: Stable, Braced, Stressed, Unsupported
Collapse warning: 3-5 seconds, local to the affected support failure.

### Core Structure Recipes

| Piece | Tier | Ingredients |
|---|---|---|
| Square Foundation | Timber | 30 Wood + 12 Fiber |
| Square Foundation | Masonry | 60 Stone + 20 Wood |
| Square Foundation | Forged Metal | 30 Refined Metal + 30 Stone + 10 Binding Paste |
| Full Wall | Timber | 20 Wood + 8 Fiber |
| Full Wall | Masonry | 40 Stone + 12 Wood |
| Full Wall | Forged Metal | 20 Refined Metal + 20 Stone + 6 Binding Paste |
| Square Floor/Ceiling | Timber | 20 Wood + 8 Fiber |
| Square Floor/Ceiling | Masonry | 35 Stone + 12 Wood |
| Square Floor/Ceiling | Forged Metal | 18 Refined Metal + 20 Stone + 6 Binding Paste |
| Full Pillar | Timber | 12 Wood + 6 Fiber |
| Full Pillar | Masonry | 30 Stone + 6 Wood |
| Full Pillar | Forged Metal | 12 Refined Metal + 15 Stone + 4 Binding Paste |

### Granite Reinforcement

| Field | Value |
|---|---|
| Recipe | 20 Granite + 5 Refined Metal + 4 Binding Paste |
| Target durability | 20-30% above Masonry, below Forged Metal |
| Identity | In-place upgrade preserves stable ID, ownership, transform, snaps and attachments |

Upgrade in place preserves transform, ownership, stable ID, snaps, and attachments
Support recalculation only for affected cluster events
Localized collapse only
No hidden terrain-fit legs
Ancient world landmarks use separate damage/persistence

## 20. Provisional Gameplay Calibration
Provisional calibration defaults; Claude must expose all values through settings/Data Assets and tune from user playtests.

### Movement

| Parameter | Starting value |
|---|---|
| walk_cm_s | 400 |
| sprint_cm_s | 650 |
| crouch_cm_s | 250 |
| jump_z_velocity | 420 |
| interaction_range_cm | 250 |

### Stamina

| Parameter | Starting value |
|---|---|
| max | 100 |
| sprint_drain_per_s | 12 |
| regen_per_s | 18 |
| regen_delay_s | 1.25 |

### Vitals

| Parameter | Starting value |
|---|---|
| health | 100 |
| food | 100 |
| water | 100 |
| food_drain_per_s | 0.025 |
| water_drain_per_s | 0.04 |

### Combat Baseline

| Parameter | Starting value |
|---|---|
| friendly_fire | server setting, off during initial systems test unless PvP test requires it |
| death_inventory | drop eligible inventory into persistent loot bag |
| respawn | protected sectors and valid owned bedrolls |

No provisional value becomes final merely because it compiles. Each gameplay milestone includes a calibration build and explicit playtest questions.

# BOOK V — Autonomous Asset and Unreal Editor Pipeline

## 21. Asset Creation Order
Reuse an already licensed project asset that fits the approved art direction.
Create with Unreal native modeling, geometry scripting, PCG, materials, Niagara, Control Rig, or editor scripting.
Create with an installed DCC through automation and import source plus editable files.
Use legally permitted generated assets and retain prompts/source records.
Acquire a paid or free third-party asset only after license review and paid approval when required.
Use a milestone placeholder only when none of the above is immediately available; assign a replacement ticket and deadline.

## 22. Provenance Registry

| Required field | Purpose |
|---|---|
| AssetId | Required for every imported, generated or externally sourced production asset |
| SourceType | Required for every imported, generated or externally sourced production asset |
| SourceUriOrTool | Required for every imported, generated or externally sourced production asset |
| License | Required for every imported, generated or externally sourced production asset |
| Cost | Required for every imported, generated or externally sourced production asset |
| PromptOrProcedure | Required for every imported, generated or externally sourced production asset |
| EditableSourcePath | Required for every imported, generated or externally sourced production asset |
| ImportedPath | Required for every imported, generated or externally sourced production asset |
| Modifications | Required for every imported, generated or externally sourced production asset |
| Reviewer | Required for every imported, generated or externally sourced production asset |
| Status | Required for every imported, generated or externally sourced production asset |

## 23. Unreal Editor Automation
Unreal Python scripts
Editor Utility Widgets
commandlets
AutomationTool
functional tests
PCG generation
Data Validation
map checks
cook/package scripts
Claude must prove these paths in P0 and record exact commands in the repository. Editor work is not a handoff to the product owner.

## 24. Art and Level Production Gate
Gameplay blockout proves dimensions, routes, collision and system integration before final dressing.
Claude creates or integrates production assets and replaces milestone placeholders before the relevant gate.
Every production asset passes design, technical, visual, gameplay and performance review.
Claude captures comparisons or variants when subjective direction needs product-owner selection.
No visual polish may break approved routes, build shelves, Water access, ruin density or PvP counterplay.

# BOOK VI — Phase Tickets

## P0 — Repository Audit and Autonomous Bootstrap

### P0-001 — Read-only repository audit
Goal: Establish the actual project state before modifying files.
Claude deliverables
UE version, target platforms, modules, plugins, maps, C++ classes, Blueprints, Data Assets, tests, build scripts and source-control report
Conflict and reuse matrix against Master Bible v1.1 and this pack
Proposed module mapping and first milestone plan
Required tests
No files changed
Report references exact discovered paths and symbols

### P0-002 — Build target verification
Goal: Prove the project can build in required modes.
Claude deliverables
Documented editor build command
documented client/game build command
documented dedicated-server build command
failure log and fix commits
Required tests
Editor target builds
Dedicated server target builds or a precise blocker is documented

### P0-003 — Unreal Editor automation verification
Goal: Prove Claude can operate Unreal Editor and automation.
Claude deliverables
Command to launch editor
commandlet smoke script
Unreal Python smoke script
AutomationTool smoke command
screenshot or log proof
Required tests
Editor starts project
Python creates/deletes a test asset in Developer folder
commandlet exits successfully
Unreal Editor operation required. Claude performs this work directly through Editor, Python, commandlets, or Editor Utilities.

### P0-004 — Authority and status files
Goal: Install project-local instructions that prevent drift.
Claude deliverables
Docs/DesignAuthority/DwarvenHighlandsAuthority.md
Docs/Implementation/CurrentMilestone.md
Docs/Implementation/DecisionLog.md
Docs/AssetProvenance/AssetRegistry.yaml
Required tests
Files are version controlled
Authority links Master Bible v1.1 and pack ID

### P0-005 — Core identifiers and settings
Goal: Create minimal shared identity scaffolding.
Claude deliverables
Region and district gameplay tags
stable GUID service
transaction request ID utility
developer settings classes
Data Asset base types
Required tests
Automation test for stable ID serialization
Tag validation test
No Dwarven-specific hard coding in shared classes

### P0-006 — Validation and test maps
Goal: Create empty but runnable validation framework.
Claude deliverables
LV_DH_ModularGridTest
LV_DH_TraversalClearance
LV_DH_CollisionValidation
LV_DH_MaterialValidation
LV_DH_VS1_GameplayTest
LV_DH_DedicatedServerSoak
Required tests
Maps load without errors
Dedicated-server smoke test travels to test map
Unreal Editor operation required. Claude performs this work directly through Editor, Python, commandlets, or Editor Utilities.

### P0 Acceptance Gate
Editor, client, and dedicated server targets build
Automation tests execute
Claude can launch Unreal Editor and commandlets
Region definition loads
No duplicated architecture created after repo audit

## P1 — Shared Gameplay Spine

### P1-001 — Game framework spine
Goal: Implement server-authoritative player framework.
Claude deliverables
GameMode, GameState, PlayerController, PlayerState, PlayerCharacter base
component initialization and replication rules
Required tests
Two clients possess correct characters
reconnect restores identity

### P1-002 — Vitals and Weight
Goal: Implement health, stamina, food, Water and approved Weight stages.
Claude deliverables
UMRVitalsComponent
Weight calculation in inventory
movement modifiers driven by exact Weight thresholds
debug widget and console commands
Required tests
Weight thresholds at 50/70/85/100/125%
server correction under latency
Product-owner playtest questions
Does movement become noticeably but not annoyingly constrained at each Weight stage?

### P1-003 — Item and inventory system
Goal: Implement item definitions, stacks, equipment slots and atomic transfers.
Claude deliverables
FMRItemInstance and definitions
60-slot inventory, 10 hotbar, equipment slots
transaction receipts and audit log
storage crate
Required tests
Concurrent transfer test
duplicate request idempotency
slot and Weight rejection
crash/reconnect fixture

### P1-004 — Interaction system
Goal: Implement focus, trace, prompt and validated interaction request.
Claude deliverables
UMRInteractionComponent
interaction interface
prompt widget
server retrace and error tags
Required tests
Out-of-range and LOS rejection
spoofed target rejection
rate limit

### P1-005 — Resource system
Goal: Implement reusable nodes and respawn queue.
Claude deliverables
AMRResourceNode
AMRHarvestableBoulderBase
common rock, Flint-rich, Metal, Coal, Clay, Salt, tree and plant definitions
queued respawn/suppression
harvest effects
Required tests
Exact tool bias
respawn ranges
structure suppression
no per-node Tick
restart persistence
Unreal Editor operation required. Claude performs this work directly through Editor, Python, commandlets, or Editor Utilities.
Product-owner playtest questions
Do harvest hits feel responsive?
Are ordinary harvestable rocks visually obvious?

### P1-006 — Protected landmark geology
Goal: Implement non-harvestable landmark and connector classification.
Claude deliverables
protected boulder actor/metadata
no-build integration
debug visualization
example landmark in VS1 test map
Required tests
No harvest prompt or damage
stable collision through streaming
cannot create unraidable base geometry
Unreal Editor operation required. Claude performs this work directly through Editor, Python, commandlets, or Editor Utilities.

### P1-007 — Early crafting
Goal: Implement hand, camp, workbench and basic metal recipe flow.
Claude deliverables
Recipe Data Assets
Campfire, Mortar, Primitive Workbench, Basic Forge, Smithing Bench
craft reservations, cancel/refund and output overflow
Required tests
Exact recipes from resource Bible
server timers
disconnect during craft
no duplication

### P1-008 — Death and respawn
Goal: Implement death, loot bag, spawn selection and reconnect.
Claude deliverables
death state
persistent loot bag
respawn UI
spawn-sector validation
bedroll stub
Required tests
Inventory atomically moves once
loot persists after restart
spawn blocking rejected

### P1 Acceptance Gate
Player can join server, move, survive, interact, harvest, craft, store, die, respawn, reconnect
Inventory/resource transactions are atomic and replay-safe
Exact global Weight, stack, recipe, and respawn defaults are data-driven

## P2 — Shared Building Spine

### P2-001 — Structure definitions and previews
Goal: Create data-driven structure registry and local preview.
Claude deliverables
3 m square and triangle definitions
Timber foundation, wall, floor, doorframe, door, stair, ramp, pillar, roof
preview colors and snap cycling
Required tests
Dimensions and rotations match authority
preview does not grant authority
Unreal Editor operation required. Claude performs this work directly through Editor, Python, commandlets, or Editor Utilities.

### P2-002 — Server placement validation
Goal: Implement authoritative placement transaction.
Claude deliverables
FMRBuildPlacementRequest/result
collision, slope, terrain, Water, support, permission, restricted-zone and budget validation
atomic cost consumption
Required tests
Client spoof tests
double request idempotency
blocked placement leaves inventory unchanged

### P2-003 — Support graph and clusters
Goal: Implement event-driven structural support.
Claude deliverables
AMRStructureCluster
support nodes/edges
Stable/Braced/Stressed/Unsupported states
3-5 second local collapse warning
Required tests
No cluster-wide Tick
remove support under latency
restart preserves valid graph
unrelated pieces never collapse

### P2-004 — Permissions and persistence
Goal: Implement owner/clan access and saved structures.
Claude deliverables
permission component
locks/access
cluster and piece save records
repair/demolish/pickup grace
Required tests
300-second pickup grace
ownership transfer
crash recovery
schema fixture

### P2-005 — Tier upgrades
Goal: Implement in-place Timber to Masonry and Masonry to Forged Metal plus Granite reinforcement.
Claude deliverables
upgrade transaction
approved recipes
Granite kit
visual child swap while preserving ID and attachments
Required tests
No duplicate structure or resource refund
save/reload retains tier
Granite remains below Forged Metal

### P2-006 — Editor construction validators
Goal: Create placement and asset validation tools.
Claude deliverables
EUW_DH_AssetValidator
grid/pivot/socket checks
structure Data Asset completeness report
test assembly
Required tests
Validator catches deliberately broken fixture
Unreal Editor operation required. Claude performs this work directly through Editor, Python, commandlets, or Editor Utilities.

### P2 Acceptance Gate
Timber room builds through validated snaps
Support graph and local collapse work after restart
Permissions, repair, demolition, upgrade, pickup grace, and anti-duplication tests pass

## P3 — DH-VS1 Lower Stonewater Valley

### P3-001 — World Partition map and region anchor
Goal: Create standalone development map as an official-region module.
Claude deliverables
LV_PrimalEarth_DwarvenHighlands_Dev
AMRRegionAnchor instance
World Partition settings
Data Layers
region/district definitions
Required tests
Region-local transform round trip
anchor relocation test
cells stream without duplicate actors
Unreal Editor operation required. Claude performs this work directly through Editor, Python, commandlets, or Editor Utilities.

### P3-002 — VS1 terrain blockout
Goal: Create the 3.5 x 3 km macro boundary and 6-8 km2 polished focus.
Claude deliverables
lower valley terrain
Lower Granite Rise
Highrock transition
Crownwall approach
Elderwood-facing edge
distant Crown silhouette
Required tests
Slope bands and build shelves validate
multiple routes remain open
Unreal Editor operation required. Claude performs this work directly through Editor, Python, commandlets, or Editor Utilities.

### P3-003 — Stonewater River and Water gameplay
Goal: Build the permanent freshwater network.
Claude deliverables
22-35 m typical river
broad bend
ford, normal depth and pool classes
drink/fill/swim interactions
protected banks
wildlife access
Required tests
Drinkability
container fill
depth transitions
streaming
no blocked access
Unreal Editor operation required. Claude performs this work directly through Editor, Python, commandlets, or Editor Utilities.
Product-owner playtest questions
Is river navigation clear?
Do crossings feel useful without being mandatory choke points?

### P3-004 — Spawn sectors and routes
Goal: Implement VS-SP1-4 and VS-R1-5.
Claude deliverables
spawn protection
route markers/debug data
Highrock/Crownwall/Elderwood direction readability
anti-turret and anti-cage protection
Required tests
Spawn obstruction tests
multiple valid exits from each sector
Unreal Editor operation required. Claude performs this work directly through Editor, Python, commandlets, or Editor Utilities.

### P3-005 — Build test shelves
Goal: Implement VS-B1-4.
Claude deliverables
flat shelf
stepped shelf
retaining-wall shelf
river-adjacent shelf
raid approach lanes
Required tests
All building modes pass
landmark boulders do not create invulnerable backs
Unreal Editor operation required. Claude performs this work directly through Editor, Python, commandlets, or Editor Utilities.

### P3-006 — VS1 resource distribution
Goal: Place and tune the early resource loop.
Claude deliverables
Stone, Flint, Wood, Fiber, Clay, Bindroot, Berries, Herbs, Water
ordinary and landmark rock sets
respawn and suppression zones
Required tests
No spawn lacks a viable early loop
no single shelf controls every required resource
Unreal Editor operation required. Claude performs this work directly through Editor, Python, commandlets, or Editor Utilities.
Product-owner playtest questions
Can you craft starter tools without wandering too long?
Do resource locations encourage movement?

### P3-007 — Wildlife and utility role
Goal: Implement one prey, one predator and one utility creature/companion through shared architecture.
Claude deliverables
habitats
finite pursuit
Water access
settlement suppression
persistent utility role
commands/UI
Required tests
World Partition safe spawning
no endless pursuit
restart and ownership persistence
Unreal Editor operation required. Claude performs this work directly through Editor, Python, commandlets, or Editor Utilities.
Product-owner playtest questions
Does wildlife make the valley feel alive without overwhelming new players?

### P3-008 — Clan and PvP proving loop
Goal: Create two-group settlement and raid test.
Claude deliverables
clan creation/invite/ranks
structure permissions
PvP damage
multiple raid approaches
death recovery
test admin commands
Required tests
Two hostile groups test
spawn protection
route denial limits
restart during raid state

### P3-009 — Stonewater visual production pass
Goal: Replace milestone placeholders with autonomous production assets sufficient for the VS1 gate.
Claude deliverables
terrain materials
river materials
harvestable rock families
landmark rocks
starter vegetation
Highland Freight Bridge assembly
roadside shelter
small sealed maintenance entrance
lighting/fog/audio baseline
asset provenance
Required tests
No critical placeholder remains
performance budget met
approved identity preserved
Unreal Editor operation required. Claude performs this work directly through Editor, Python, commandlets, or Editor Utilities.
Product-owner playtest questions
Does the region feel like the intended natural, hidden Dwarven frontier?

### P3-010 — VS1 packaged playtest build
Goal: Deliver the first user-facing gameplay tester.
Claude deliverables
packaged build or exact editor launch target
save wipe/migration instructions
control guide
known issues
screenshots/video
playtest questionnaire
Required tests
Clean-machine or equivalent launch
server start and client connect
30-minute smoke playtest
save/restart
Product-owner playtest questions
What feels slow, confusing, unfair, empty, or visually wrong?
Which part is most fun?

### P3 Acceptance Gate
DH-VS1 terrain and river exist
Four spawn sectors and four build tests work
ordinary vs landmark boulders are readable
prey/predator/utility loop works
two hostile groups can build and raid
restart/streaming does not duplicate state
playable build delivered to user

## 25. Later Dwarven Highlands Phases

### P4 — Highrock
quarry terrain
Granite loop
hauling routes
mandatory western Water corridor
build/PvP/ecology
Ironvein sealed threshold
Gate:
Highrock quarry loop and mandatory Water corridor work

### P5 — Mid-Highlands
Stonewater Ruins
Crownwall
Hammerfall
static Great Drop Bridge
industrial remnants
Gate:
Stonewater Ruins, Crownwall, Hammerfall and static Great Drop Bridge work

### P6 — Upper Highlands
Broken Crown
Crown Summit
Upper Ember
Deepgate and sealed façades
Gate:
Broken Crown, Crown Summit, Upper Ember and sealed façades work

### P7 — Full Surface Beta
all districts
representative 80-player tests
save migration
official-map anchor migration
optimization
exploit and balance acceptance
Gate:
Full surface 80-player representative test, saves, migration, optimization and exploit gates pass

# BOOK VII — Testing, Reporting, and Playtest Iteration

## 26. Test Matrix

### Unit Automation
stable ID serialization
inventory operations
recipe validation
Weight stages
support graph
schema migration
region-local transform

### Functional
harvest
craft
build
upgrade
collapse
Water
spawn
death/respawn
creature command

### Network
latency
packet loss
duplicate RPC
hostile request
reconnect
ownership relevancy
dormancy

### Persistence
normal save
crash recovery
transaction replay
schema migration
World Partition load/unload
anchor relocation

### Performance
server frame
game thread
replication
AI
structures
materials
memory
streaming
save spikes

### Content Validation
Highrock Water corridor
static Great Drop Bridge
sealed entrances
ruin density
boulder classes
no quests

## 27. Performance Stages

| Stage | Purpose |
|---|---|
| 2 | 2-client/player representative validation stage |
| 8 | 8-client/player representative validation stage |
| 20 | 20-client/player representative validation stage |
| 40 | 40-client/player representative validation stage |
| 80 | 80-client/player representative validation stage |

Use real clients where possible
Use validated simulated load only for the part it accurately represents
Representative structures, inventories, wildlife, combat, saving and streaming required
Long-duration soak and restart required
Approximately 30 Hz ordinary server simulation is a profiling target, not a guarantee.

## 28. Required Milestone Report

| Field | Required content |
|---|---|
| milestone_id | Required |
| build_id | Required |
| git_commit | Required |
| date_utc | Required |
| authority_sections | Required |
| changed_files | Required |
| editor_actions | Required |
| commands_run | Required |
| tests_passed | Required |
| tests_failed | Required |
| performance | {'server_fps': '', 'game_thread_ms': '', 'server_thread_ms': '', 'replication_ms': '', 'memory_mb': ''} |
| build_artifact | Required |
| screenshots | Required |
| asset_provenance_changes | Required |
| known_limitations | Required |
| user_playtest_questions | Required |
| next_gate | Required |
| blocking_decisions | Required |

## 29. Product-Owner Playtest Loop
Claude delivers a build with focused questions.
The product owner plays and reports experience, not implementation steps.
Claude turns feedback into reproducible issue statements.
Claude changes code/assets/editor content and adds regression coverage.
Claude rebuilds, reruns tests and delivers before/after notes.
The product owner approves the gate or requests another tweak cycle.

## 30. Feedback Classification

| Class | Claude response |
|---|---|
| Defect | Reproduce, fix root cause, add regression test |
| Tuning | Expose or adjust data-driven value, provide before/after build |
| Usability | Improve feedback, controls, prompts or flow |
| Art direction | Create corrected pass or reviewable variants without breaking gameplay |
| Performance | Profile, isolate cost, optimize and prove with comparable test |
| Authority conflict | Stop only affected task and request a decision with options |
| New feature | Log separately; do not derail active acceptance gate |

## 31. Final Definition of Done for DH-VS1
DH-VS1 terrain and river exist
Four spawn sectors and four build tests work
ordinary vs landmark boulders are readable
prey/predator/utility loop works
two hostile groups can build and raid
restart/streaming does not duplicate state
playable build delivered to user
No production task is assigned to the product owner.
The build is playable through documented launch steps.
All exact global resource and building defaults are in Data Assets/settings.
All provisional feel values are exposed for rapid tweak cycles.
The region can later move under an official-map anchor without invalidating saves.

# BOOK VIII — Ready-to-Paste Claude Code Kickoff
# Claude Code Kickoff Instruction

Treat the attached **Dwarven Highlands Surface Gameplay and Implementation Bible v1.1** as design authority and this implementation pack as its operational contract.

You are the primary production operator. The user will not create code, Blueprints, assets, levels, materials, navigation, audio, VFX, tests, or packaged builds. You must perform those tasks by operating the repository, Unreal Editor, Unreal Python, commandlets, AutomationTool, available DCC tools, and legally usable asset sources. The user's job is to play your builds, approve or reject results, and request tweaks.

Begin with **P0-001 Read-only repository audit**. Do not modify repository files during that ticket. Report:

1. Unreal Engine version and project type.
2. Existing modules, plugins, targets, maps, C++ classes, Blueprints, Data Assets, tests, build scripts, source-control status, and editor automation.
3. Which existing systems can be reused, which conflict with the Bible, and which are missing.
4. A mapping from this pack's target classes/modules to the existing repository.
5. Exact commands you propose for editor, client, dedicated server, commandlets, Python, tests, cook, and package.
6. Risks, blockers, credentials or licenses required, and no-cost/local fallbacks.
7. The smallest P0 implementation plan with tests and exit conditions.

Do not implement underground interiors, quests, active Great Drop Bridge machinery, a Deepgate boss, or unapproved resources. Do not tell the user to create assets or perform Unreal Editor work. When a subjective visual or gameplay decision is unresolved, create reviewable variants and ask the user to choose after you provide a build or clear visual comparison.

## 32. First Required Response from Claude
Read-only audit report.
Repository-to-pack architecture mapping.
Exact editor/build/test commands.
Reuse/conflict/missing-system matrix.
P0 plan and acceptance test list.
Tool/license blockers with fallbacks.
Confirmation that no production work will be delegated to the product owner.

## 33. Pack File Index

| File | Type |
|---|---|
| README.md | md |
| architecture/class_registry.yaml | yaml |
| architecture/data_schemas.yaml | yaml |
| architecture/gameplay_tags.yaml | yaml |
| architecture/modules.yaml | yaml |
| architecture/rpc_contracts.yaml | yaml |
| architecture/save_contracts.yaml | yaml |
| authority/authority.yaml | yaml |
| authority/autonomous_production_ownership.yaml | yaml |
| pack_manifest.yaml | yaml |
| production/asset_pipeline.yaml | yaml |
| production/later_phases.yaml | yaml |
| production/phase_0_repo_bootstrap.yaml | yaml |
| production/phase_1_gameplay_spine.yaml | yaml |
| production/phase_2_building_spine.yaml | yaml |
| production/phase_3_dh_vs1.yaml | yaml |
| testing/acceptance_gates.yaml | yaml |
| testing/performance_stages.yaml | yaml |
| testing/test_matrix.yaml | yaml |
| tuning/building_defaults.yaml | yaml |
| tuning/provisional_gameplay_defaults.yaml | yaml |
| tuning/resource_defaults.yaml | yaml |
| workflow/claude_kickoff.md | md |
| workflow/issue_response_protocol.md | md |
| workflow/milestone_report_template.yaml | yaml |
| workflow/user_playtest_feedback_template.md | md |

# Version 0.1 Locked Direction
Claude builds and operates the entire Dwarven Highlands production pipeline. The product owner playtests, approves, and requests tweaks. DH-VS1 proves the systems before the rest of the official map expands.