# TECHNICAL ARCHITECTURE

## 1. Core mandates

**Server authoritative.** Clients submit intent. The server validates damage, inventory
changes, crafting, building, ownership, recruitment, taming, commands, XP, progression,
transfers, and every persistent change.

**C++ core.** Security-sensitive, replicated, transaction-heavy, performance-sensitive, and
persistent systems use native parent classes, components, and subsystems.

**Blueprint presentation.** Blueprints configure species and assets, drive animation and
VFX, host widgets, expose designer tuning, and implement visual child behavior **without
owning permanent authority.**

**Data driven.** Items, recipes, structures, creatures, races, loot, progression, traits,
biomes, and spawn rules are definitions, not duplicated actor logic.

**Persistent IDs.** Stable GUIDs for players, items, creatures, structures, inventories,
clans, transfers, transactions. **Raw actor references are not persistence identity.**

**Versioned saves.** Every persistent record carries a schema version and migration support.

**Performance budgets.** AI, replication, structures, inventories, VFX, and world streaming
require explicit budgets before content expansion. **Avoid global per-frame scans and
uncontrolled actor ticking** — prefer events, spatial relevancy, subsystems, dormancy, and
scalable simulation.

### The universal authority boundary

```
Client input / UI request
  → Server RPC with minimal intent data
  → Ownership, permission, range, state, cooldown, inventory, rule validation
  → Server executes atomic gameplay change
  → Replicated state and owner notifications update clients
  → Audit event recorded for sensitive transactions
```

> **NEVER IMPLEMENT:** UI or client Blueprints directly awarding items, XP, levels, damage,
> ownership, recruitment progress, transfer completion, or permanent save changes.

**C++ owns:** damage validation and health changes · inventory transactions, stacking,
weight, unique IDs, audits · crafting validation and resource consumption · building
placement validation, support, ownership, damage, decay · creature ownership, progression,
traits, commands, threat response, save identity · taming and recruitment progression ·
clan permissions and access checks · world persistence, transfer validation, anti-dupe,
movement validation, transaction logging · server-side AI decisions where exploitation or
persistence is involved.

**Blueprints own:** character and creature child configuration · meshes, animation classes,
montages, effects, sounds, presentation · widgets, command wheels, HUD, menus, tooltips ·
designer-authored Behavior Trees and Blackboards using validated native tasks/services ·
build previews, markers, placement visuals, interaction prompts · cosmetic variants, biome
palettes, non-authoritative level scripting · testing and developer presentation assets.

## 2. Modules

| Module | Type | Responsibility |
|---|---|---|
| `MRCore` | Runtime | Identifiers, tags, settings, transactions, shared utilities |
| `MRGameplay` | Runtime | Player, inventory, interaction, resources, structures, creatures, clans, environment, persistence, networking |
| `MRRegions` | Runtime | Region definitions, anchors, districts, transitions, regional directors |
| `MRDwarvenHighlands` | Runtime | DH controller, definitions, district configuration, regional gameplay |
| `MREditor` | Editor | Validators, generators, migration tools, asset automation, map assembly |
| `MRTests` | Developer | Automation, functional, network, persistence, performance tests |

**Adaptation rule:** map this target onto the **existing** repository rather than creating
duplicate modules. Any changed module plan must preserve separation of authority and include
a migration note.

**Folders:** `Source/MRCore` · `Source/MRGameplay` · `Source/MRRegions` ·
`Source/MRDwarvenHighlands` · `Source/MREditor` · `Source/MRTests` ·
`Content/Environment/DwarvenHighlands` · `Content/Maps/DwarvenHighlands` ·
`Content/Gameplay` · `Content/DataAssets` · `Content/Developer/Tests` ·
`Docs/DesignAuthority` · `Docs/Implementation` · `Docs/TestReports` ·
`Docs/AssetProvenance` · `Tools/ClaudeAutomation`.

## 3. Class registry

**Game framework:** `AMRSurvivalGameMode` · `AMRSurvivalGameState` · `AMRPlayerController` ·
`AMRPlayerState` · `AMRPlayerCharacterBase` · `UMRGameInstance`

**Components:** `UMRVitalsComponent` · `UMRInventoryComponent` · `UMRInteractionComponent` ·
`UMREquipmentComponent` · `UMRBuildingComponent` · `UMRSaveIdentityComponent` ·
`UMRStructureSupportComponent` · `UMRSnapSocketComponent` ·
`UMRStructurePlacementComponent` · `UMRStructurePermissionComponent` ·
`UMRStructureDamageComponent` · `UMRStructureUpgradeComponent` · `UMRTemperatureComponent` ·
`UMROceanDepthComponent` · `UMROverloadComponent` · `UMRStatusEffectComponent` ·
`UMRClanMemberComponent` · `UMRRaceIdentityComponent` · `UMRCreatureProgressionComponent` ·
`UMRSpeciesTraitComponent` · `UMRCommandableAllyComponent` · `UMRThreatResponseComponent` ·
`UMRGuardAssignmentComponent` · `UMRCompanionRecruitmentComponent` · `UMRTamingComponent` ·
`UMRBreedingComponent` · `UMRAutoFarmComponent` · **`UMRCraftingComponent`**

> **`UMRCraftingComponent` comes from the Resources bible §22, not the Implementation
> Pack.** The pack lists no crafting component at all, yet P1-007 implements the full recipe
> flow. See C-26.

**Actors:** `AMRResourceNode` · `AMRHarvestableBoulderBase` ·
`AMRProtectedLandmarkBoulderBase` · `AMRStructureCluster` · `AMRStructurePiece` ·
`AMRCreatureBase` · `AMRHumanoidCompanionBase` · `AMRRegionAnchor` ·
`AMRDwarvenHighlandsRegionalController` · `AMRItemPickupBase` · `AMRItemBagBase` ·
`AMRWeaponBase` · `AMRProjectileBase` · `AMRBuildPiece` · `AMRTurretBase`

Also named by the Resources bible §22 and not in the pack (see C-26):
`AMRHarvestableResourceManager` · `AMRHarvestableTreeProxy` · `AMRHarvestableNodeProxy` ·
`UMRHarvestToolDefinition` · `UMRContainerDefinition` · `FMRItemStack` ·
`FMRRecipeIngredient` · `FMRServerResourceSettings`.

**Subsystems:** `UMRRegionalDirectorSubsystem` · `UMRResourceManagerSubsystem` ·
`UMRWildlifeDirectorSubsystem` · `UMREnvironmentDirectorSubsystem` ·
`UMRWaterNetworkSubsystem` · `UMRNavigationLogisticsSubsystem` ·
`UMRStructureSupportSubsystem` · `UMRSettlementInfluenceSubsystem` ·
`UMRSpawnManagementSubsystem` · `UMRSavePersistenceSubsystem` ·
`UMRReplicationBudgetSubsystem` · `UMRRegionCoordinateSubsystem` · `UMRUniqueIDSubsystem` ·
`UMRTransactionSubsystem` · `UMRPowerGridSubsystem` · `UMRSpawnDirectorSubsystem` ·
`MRAntiDupeSubsystem` · `MRTransactionLogger` · `MRServerValidationComponent` ·
`MRTransferValidator` · `MRMovementValidator` · `MRInventoryAuditSubsystem`

### The resource node architecture decision (C-27)

The Resources bible mandates that trees and common nodes use **instanced foliage or
instanced meshes**, with a harvest proxy "created or activated only when interaction
requires health, hit validation, damage stages, or destruction presentation." The pack
presents `AMRResourceNode` as a plain Actor per node.

**Working decision:** `AMRResourceNode` **is** that on-demand proxy over an instanced
representation — not one persistent actor per node. This is the only reading that satisfies
"no per-node Tick" and VS1 streaming budgets simultaneously.

## 4. Data schemas

Field names may be adapted to existing repository conventions **only after documenting the
mapping.** Semantic requirements, authority, persistence, and idempotency **cannot be
weakened.**

| Struct | Fields | Rules |
|---|---|---|
| `FMRStableId` | Guid : FGuid · DefinitionId : FPrimaryAssetId | Guid valid for persistent instances; DefinitionId for authored definitions |
| `FMRRegionLocalTransform` | RegionId : FGameplayTag · Location : FVector · Rotation : FRotator · Scale : FVector | **Serialized references never depend solely on absolute world coordinates** |
| `FMRItemInstance` | InstanceId : FGuid · ItemDefinitionId : FPrimaryAssetId · Quantity : int32 · Durability : float · Quality : uint8 · SpoilAtUtc : FDateTime? · CustomPayload : FInstancedStruct | InstanceId server-generated; Quantity validated against stack limit. **Spoilage uses stack timers, not per-item freshness** |
| `FMRInventoryTransactionRequest` | RequestId : FGuid · SourceInventoryId : FGuid? · DestinationInventoryId : FGuid? · Operations : TArray\<FMRInventoryOperation\> · ExpectedVersions : TMap\<FGuid,int64\> | **Idempotent by RequestId. All operations atomic.** |
| `FMRTransactionReceipt` | RequestId · Result : EMRTransactionResult · NewVersions : TMap\<FGuid,int64\> · ChangedStacks : TArray\<FMRItemStackDelta\> · ErrorTag : FGameplayTag | Server authoritative; **safe to replay** |
| `FMRInteractionRequest` | RequestId · TargetNetId · InteractionTag · ClientViewOrigin : FVector_NetQuantize · ClientViewDirection · ToolInstanceId? · ClientTimestamp : double | Server retraces and validates. **Client transform is evidence, not authority** |
| `FMRResourceNodeState` | NodeId · DefinitionId · LocalTransform · Health · Depleted · NextEligibleRespawnUtc · SuppressionState · StateVersion | **No per-node Tick.** Respawn managed by queued subsystem |
| `FMRStructurePieceState` | PieceId · ClusterId · DefinitionId · LocalTransform · Tier : FGameplayTag · Health · OwnerId · ClanId? · SupportState · Attachments · StateVersion | **Upgrade in place preserves PieceId and attachments** |
| `FMRMilestoneReport` | MilestoneId · Commit · ChangedFiles · CommandsRun · Tests · KnownLimitations · BuildArtifact · Screenshots · NextGate | Required at every playtest handoff |

**Primary Data Assets:** `UMRItemDefinition` · `UMRRecipeDefinition` ·
`UMRResourceDefinition` · `UMRStructureDefinition` · `UMRCreatureDefinition` ·
`UMRRegionDefinition` · `UMRDistrictDefinition` · `UDHModuleDefinition` ·
`UDHAssemblyDefinition` · `DA_MRDistrictArchitectureProfile` · `DA_DH_ClearanceProfile` ·
`DA_DH_ValidationRules` · `DA_DH_MaterialProfile` · `DA_DH_ModularLibraryRegistry` ·
`DA_RaceDefinition` · `DA_TamingProfile` · `DA_CompanionRecruitmentProfile` ·
`DA_TraitTreeDefinition` · `DA_ApexTraitDefinition` · `DA_LootTable` · `DA_BiomeDefinition` ·
`DA_BossDefinition` · `DA_LevelRules_Creatures`.

**From the Gameplay Systems Addendum:** `DA_MRRegionThermalProfile` ·
`DA_MRWeatherThermalProfile` · `DA_MRShelterProfile` · `DA_MRArmorInsulation` ·
`DA_MRArmorDefinition` · `DA_MRResistanceProfile` · `DA_MRExplosiveDefinition` ·
`DA_MRSiegeEngineDefinition` · `DA_MRStructureResistanceProfile` · `DA_MRXPSourceTable` ·
`DA_MRCreature_GiantMountainGoat` · `DA_TamingProfile_GiantMountainGoat`.

## 5. Settings classes

Every tuning value ships as a `UDeveloperSettings` class or a Data Asset, exposed in the
P1-002 debug widget. **None may be hardcoded.**

| Class | Contents |
|---|---|
| `UMRProgressionSettings` | XP curve, level cap, per-stat values, 25-point cap, XP sources |
| `UMRCombatSettings` | Weapon damage, reach, cadence, stamina costs, arcs |
| `UMRMovementSettings` | Speeds, jump, weight band multipliers |
| `UMRVitalsSettings` | Health/food/water/stamina rates, regen rules |
| `UMRTemperatureSettings` | Every temperature and exposure value |
| `UMRFallDamageSettings` | Threshold and curve |
| `UMRSwimSettings` | Swim speeds, depth thresholds |

## 6. RPC contracts

| RPC | Owner | Server checks |
|---|---|---|
| `Server_RequestInteraction` | `AMRPlayerController` / `UMRInteractionComponent` | possession · target relevance · distance · line trace · target state · tool · permissions · request replay |
| `Server_RequestInventoryTransaction` | `UMRInventoryComponent` | inventory ownership/access · expected version · slot/weight/stack limits · item identity · atomic reservation |
| `Server_RequestBuildPlacement` | `UMRBuildingComponent` | definition · inventory · permission · collision · terrain · slope · water · support · restricted zones · enemy rules · regional budget |
| `Server_RequestStructureAction` | `UMRBuildingComponent` | target stable ID · ownership/permission · action state · cost · pickup grace · support consequences |
| `Server_RequestCreatureCommand` | `AMRPlayerController` | ownership/permission · creature state · command validity · range where required · anti-spam |

**Principles:** clients submit intent · server recreates validation · server performs atomic
mutation · result includes stable request ID · **duplicate requests return prior receipt** ·
presentation may be predicted but corrected. All reliable, all rate-limited per action
policy.

## 7. Persistence

**Nine save layers:** Account · Character · Creature · Structure · Resource · Wildlife ·
Environment · Entrance · Regional.

**Principles:** stable GUIDs · schema version per record · region-local transforms ·
idempotent critical transactions · **snapshot plus durable mutation log** for critical
state · crash recovery test required. Save schedules separate high-frequency
player/inventory state from lower-frequency regional state.

**Migration:** every schema change provides migration · old save fixture included in
automated test · unknown definition IDs fail safely and are logged · **region anchor
relocation preserves identity and local transforms.**

**Regional records:** `ST_MRDwarvenHighlandsRegionalState` · `...ResourceState` ·
`...WildlifeState` · `...EnvironmentState` · `...StructureState` · `...EntranceState`.
Crown Summit adds `ST_MRCrownSummitResourceState` · `...WildlifeState` ·
`...EnvironmentState` · `...RegionalState`.

**Restore order:** restore containers before actors that reference them. Detect duplicate
persistent IDs during load and **quarantine conflicting records rather than deleting.**

## 8. Region anchor and migration contract

| Requirement | Implementation |
|---|---|
| Region anchor | `AMRRegionAnchor` + a Dwarven Highlands instance. District transforms and transition sockets are relative to it |
| Local coordinates | `FMRRegionLocalTransform` for all persistent region-authored references |
| No absolute assumptions | Gameplay code must not identify districts, water, routes, entrances, or no-build areas from raw world-coordinate comparisons alone |
| Stable IDs | Resource nodes, entrances, landmark boulders, structures, and authored world objects use stable GUIDs or definition IDs |
| Migration utility | `EUW_DH_RegionMigration` validates or applies a region-anchor offset before official-world integration |
| Transition sockets | Frostveil, Golden Plains, Elderwood, future underground, and broader world routes expose stable transition IDs |
| Save compatibility | Region relocation cannot change object identity, district identity, entrance state, or persisted resource state |

**Development map:** `LV_PrimalEarth_DwarvenHighlands_Dev` ·
**Official region ID:** `Region.PrimalEarth.DwarvenHighlands` ·
**Global future anchor:** Five Rivers Confluence ·
**Development local anchor:** `DHRegionAnchor`.

## 9. Networking

Standard replication plus a **Replication Graph** designed for player, clan, structure,
creature, resource, and environment relevancy. Inventory contents are owner- or
permission-relevant, **not globally replicated.** Dormant structures and inactive resource
nodes do not continuously replicate. Regional weather uses **compact replicated state and
Material Parameter Collection reconstruction**, not per-object replication. AI target
decisions, damage, movement authority, ownership, and commands remain server-owned.
Persistent transactions use unique IDs, idempotent processing, and audit records.

**~30 Hz ordinary server simulation is a profiling target, not a promise.**

## 10. World Partition data layers

`DL_DH_Terrain` · `DL_DH_Water` · `DL_DH_Routes` · `DL_DH_Architecture` ·
`DL_DH_Resources` · `DL_DH_Wildlife` · `DL_DH_GameplayProtection` ·
`DL_DH_DeferredEntrances` · `DL_DH_Validation`

Gameplay cell ~256 m; loading range ~768–1,024 m; tune from profiling.
**Do not bind persistent identity to a transient streamed actor instance without a stable
saved ID.** HLODs preserve landmark silhouettes, snowline, dominant material identity, and
major damage while baking small detail. **PCG output is deterministic** and respects roads,
water, build zones, spawn sectors, entrances, routes, sightlines, and navigation exclusions.

## 11. AI and navigation

Use habitat and movement-class profiles instead of one full-region behavior tree
configuration. Navigation areas distinguish roads, ordinary terrain, steep terrain, water
edge, mountain paths, Rock Lizard routes, and protected zones. Explicit traversal links
handle selected ledges, stairs, bridge transitions, climb points, and authored special
routes. Wildlife uses territory anchors, finite pursuit, unreachable-target timeout,
target-switch cooldown, and return-to-home logic. Settlement influence suppresses or
redirects ordinary wildlife **without deleting the regional ecology.** Rare population caps
and spawn ownership remain server-authoritative and World Partition safe.

## 12. Gameplay tags

**Regions:** `Region.PrimalEarth.DwarvenHighlands`
**Districts:** `District.DH.StonewaterValley` · `.StonewaterRuins` · `.Highrock` ·
`.Crownwall` · `.Hammerfall` · `.BrokenCrown` · `.CrownSummit`
**Environment:** `Environment.DH.UpperEmber` — *see C-24; the pack incorrectly lists this
as `District.DH.UpperEmber`*
**Resources:** `Resource.Stone` · `.Flint` · `.MetalOre` · `.Coal` · `.Clay` · `.Salt` ·
`.Wood` · `.Fiber` · `.Berries` · `.MedicinalHerbs` · `.BindrootSap` · `.Seeds` ·
`.RawMeat` · `.Hide` · `.Bone` · `.Fur` · `.Water` · `.RefinedMetal` · `.BindingPaste` ·
`.Granite` · **`.BlastingPowder`** *(approved addition, see C-21)*
**Rock classes:** `Rock.DH.Harvestable` · `.Landmark` · `.TerrainConnector` · `.Decorative`
**Tools:** `Tool.Hands` · `.Pick` · `.Axe` · `.Sickle` · `.Knife`
**Structures:** `Building.Tier.Temporary` · `.Timber` · `.Masonry` · `.GraniteMasonry` ·
`.ForgedMetal` · `.Worldforged`
**Support:** `Support.Stable` · `.Braced` · `.Stressed` · `.Unsupported`
**Interactions:** `Interaction.Harvest` · `.Drink` · `.FillContainer` · `.OpenInventory` ·
`.Build` · `.Repair` · `.Upgrade` · `.Demolish` · `.CommandCreature`
**Protection:** `Protection.Spawn` · `.Water` · `.Route` · `.Entrance` · `.Transition` ·
`.Landmark` · `.FutureInterior`
**Errors:** `Error.InvalidTarget` · `.OutOfRange` · `.LineOfSight` · `.InvalidTool` ·
`.InventoryFull` · `.OverWeight` · `.PermissionDenied` · `.VersionConflict` ·
`.RestrictedZone` · `.Unsupported` · `.RateLimited` · `.ProtectedZone` ·
`.NoDemolishPermission` · `.BlastRadiusProtected`
**Entrances:** `Entrance.DH.Ironvein` · `.CrownVault` · `.FallenKingHall` ·
`.DrakefireHollow` · `.DeepforgeChasm` · `.Deepgate`
**XP:** `XP.Source.Harvest` · `.Craft` · `.Build` · `.Kill` · `.Tame` · `.Explore` ·
`.Passive`
**Progression:** `Progression.Stat.Health` · `.Stamina` · `.Weight` · `.MeleePower` ·
`.CraftingSpeed` · `.Oxygen` · `.FoodEfficiency` · `.WaterEfficiency`
**Damage channels:** `Damage.Channel.Physical` · `.Fire` · `.Cold` · `.Poison` ·
`.Explosive` · `.Kinetic` · `.Pressure`
**Structure damage:** `Damage.Structure.Fire` · `.Concussive` · `.Kinetic`
**Status:** `Status.Burn` · `.Chill` · `.Poison` · `.Bleed` · `Status.Troll.PostExtinguish`
**Exposure:** `Exposure.Cold.Chilled` · `.Cold` · `.Severe` · `.Freezing` ·
`Exposure.Heat.Warm` · `.Hot` · `.Severe` · `.Scorching` · `Exposure.Wetness.Dry` ·
`.Damp` · `.Soaked` · `Exposure.Shelter.None` · `.Partial` · `.Enclosed` · `.Fire`
**Siege:** `Siege.Device.FireFlask` · `.BlastingCharge` · `.DemolitionCharge` ·
`.SiegeCharge` · `.SmokeFlask` · `Siege.Engine.Ballista` · `.Catapult` · `.BatteringRam`

## 13. Performance discipline — no per-frame evaluation

| System | Schedule |
|---|---|
| Temperature | 0.5 s timer per player + immediate re-eval on water, weather, shelter, armor, food events |
| Status effects (DoT) | Subsystem-scheduled 1 s ticks, batched across all affected actors |
| Explosive fuses | Subsystem-scheduled, **not** per-device Tick |
| Shelter detection | Overlap events, **never** distance polling |
| Altitude | Player Z against region anchor, **never** a landscape trace |
| Explosive radius | Single overlap query against structure pieces only, **never** a scene sweep |
| Resource respawn | Queued subsystem, **no per-node Tick** |
| Structure support | Recalculated only on support-affecting events, **no per-piece Tick** |

## 14. Anti-cheat and anti-dupe

**Required primitives:** unique item IDs for non-stackable/valuable instances and
transaction-aware stack identity · unique creature IDs from first server creation through
storage, transfer, breeding, and death · atomic inventory and crafting transactions · server
validation for movement, damage, build, command, tame, recruitment, XP, levels, traits,
transfers · transaction IDs and audit records · duplicate ID detection during load, transfer,
and deployment · **freeze/quarantine rather than deleting uncertain records** · admin
visibility without exposing private account identifiers.

**Suspicion signals:** impossible inventory deltas · repeated conflicting item IDs ·
movement outside validated limits · attack timing or range violations · building requests
outside legal transform · transfer retries with mismatched manifests · creature deployment
while already active · client attempts to spend unavailable points.

> **EARLY REQUIREMENT:** the complete admin dashboard may wait. **Unique IDs, atomic
> transactions, server validation, and audit hooks may not wait** until after content
> expansion.

## 15. Testing

**Unit automation:** stable ID serialization · inventory operations · recipe validation ·
weight stages · support graph · schema migration · region-local transform
**Functional:** harvest · craft · build · upgrade · collapse · water · spawn ·
death/respawn · creature command
**Network:** latency · packet loss · duplicate RPC · hostile request · reconnect · ownership
relevancy · dormancy
**Persistence:** normal save · crash recovery · transaction replay · schema migration ·
World Partition load/unload · anchor relocation
**Performance:** server frame · game thread · replication · AI · structures · materials ·
memory · streaming · save spikes
**Content validation:** Highrock water corridor · static Great Drop Bridge · sealed
entrances · ruin density · boulder classes · **no quests**

**Required test contexts:** standalone local · listen server · dedicated server · one
player · two allied players · two hostile players · clan permissions · high latency and
packet loss · disconnect/reconnect · server restart and save restore · **invalid and
malicious client requests.**

**Performance stages:** 2 → 8 → 20 → 40 → 80 clients. Real clients where possible;
validated simulated load only for what it accurately represents.

> **NO FALSE PERFORMANCE CLAIMS:** do not declare the 80-player target achieved from an
> empty map, synthetic actor count alone, or a short editor session. Test representative
> structures, inventories, creatures, combat, resource interactions, streaming, saving, and
> network traffic.

> **QUALITY GATE:** a feature is not complete because it works for one player in the
> editor. It must work with two players, dedicated-server authority, reconnect, and server
> restart before becoming a foundation for more content.
