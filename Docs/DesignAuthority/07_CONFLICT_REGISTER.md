# CONFLICT REGISTER

**Read this before implementing anything it touches.**

Per Master Vision §0.2, conflicts are **reported, not silently resolved**. If you find a
new one, add it here with an ID, state what each source says, and say what you did
instead of quietly picking a side.

Three status values are used:

| Status | Meaning |
|---|---|
| **RESOLVED** | Product owner has ruled. Implement as stated. |
| **OPEN** | Needs a decision. Do not implement the affected part without one. |
| **WORKING** | No ruling yet, but a reversible working decision is in force so work can continue. Logged in `Docs/Implementation/DecisionLog.md`. |

---

## PART 1 — RESOLVED BY PRODUCT OWNER

| ID | Conflict | Ruling |
|---|---|---|
| **C-01** | Two revisions of the Global Resources bible differ on 9 items and 7 recipes | **Rev July 29 (Copy B) is authoritative.** The metal cost-reduction pass is deliberate. Cooked Meat, Preserved Meat, and Metal Hammer restored as omissions. See **C-20** — this ruling is narrower than it appears. |
| **C-02** | 30° rotation step present in the Building bible, absent from DH §15 | **30° is legitimate.** DH §15 is an incomplete enumeration, not a narrowing. 30° serves triangle, radial, and hexagonal layouts. *The clause has still not been added to DH §15 — the bible text remains stale.* |
| **C-14** | Two world map variants — Atlantean Isle vs Worldscar Isle | **Atlantean Isle is official. Worldscar is dead.** Replace the 710×400 JPEG in Master Vision §3 with the 1672×941 master. |
| **C-04** | P3-007 requires a utility creature; the DH roster named none | **Giant Mountain Goat.** Full spec in the Gameplay Systems Addendum Part H. Trust taming, Flee default stance, cannot traverse DH-S4. |
| — | Blasting Powder as a new processed resource | **Approved.** 3 Coal + 2 Salt + 1 Bindroot Sap at the Mortar and Pestle. Weight 0.15 / stack 100. See **C-21** for propagation work. |
| — | Offline raiding | **Permitted.** Structures are raidable regardless of owner presence. This makes decay timers critical — see **C-22**. |
| — | Siege Charge fuse | **10 seconds**, reduced from a proposed 14. Device health cut 200 → 140 in the same pass. |
| — | Dwarf cold resistance | **Not approved. Do not implement.** "Resilience" is a thematic label, not permission to add passives. |

---

## PART 2 — OPEN, BLOCKING

### C-03 — Does a DH Surface Bible v1.2 exist?

Master Vision **§0.1** lists the authority stack as *"Newest approved active-region
bible (**Dwarven Highlands v1.2** is first)"*. Master Vision **§13** routes
*"Dwarven Highlands Surface Gameplay & Implementation Bible **v1.1**"*. **Same
document, two versions.**

The bible itself declares Version 1.1 in its own Document Control, and the entire
Implementation Pack binds to v1.1. Only v1.1 exists in the supplied set.

**Working decision:** treat **v1.1 as authoritative** and Master Vision §0.1 as an
erratum. Recheck flag retained here rather than deleted.
**Needed:** confirmation that no v1.2 was ever drafted.

### C-19 — Granite has no weight or stack size

Granite is a locked gameplay tag (`Resource.Granite`) and the sole input to the Granite
Reinforcement Kit. **Neither revision of the Resources bible assigns it a weight or
stack.** The Gameplay Systems Addendum audits hauling weights in detail and prices a
Siege Charge haul, but still does not price Granite.

Blocks balanced hauling for P2-005 and all of P4 Highrock.

**Working decision:** 0.50 weight / stack 100, carried in the Data Asset with
`status: NOT APPROVED` so it surfaces in the P2-005 report.
Rationale: heavier than Stone (0.40) to make Granite hauling a deliberate logistics cost.

### C-20 — "Copy A superseded" is materially wrong, and P1 will ship bad numbers if believed

**This is the most consequential entry in this register.**

The document register describes the July revision as *"Superseded — retain only for the
3 restored items."* That understates it by a factor of three.

Copy B is **not** a corrected Copy A. It is a **shorter rewrite** that added the metal
cost pass and **dropped numeric tables**. Verified line by line, the following are
treated as LOCKED or active across the handoff, the Implementation Pack, and
`tuning/resource_defaults.yaml`, but exist numerically **only in the superseded
revision**:

| Provision | Downstream status | Real source | In Copy B? |
|---|---|---|---|
| **Tool bias multipliers** — Pick 1.00 / Axe 0.45, 0.25, 0.35; Sickle 1.00 / Hands 0.55, 0.40; Knife 1.00 / Axe 0.50 | Marked **LOCKED**; **P1-005 tests "exact tool bias"** | Copy A §7.2 | **No numbers at all** |
| **Spoil durations** — Raw Meat 20 min · Berries 45 · Herbs 120 · Mushrooms 60 · Cooked Meat 60 · Preserved Meat 8 h | Required to populate `FMRItemInstance.SpoilAtUtc` | Copy A §10 | Boolean Yes/No only |
| **Node tier multipliers** — Small 0.55×/0.50×, Large 1.80×/2.00×, Rich 2.50×/3.00× | Quoted as locked | Copy A §5.3 | Qualitative only |
| **Node rare-chance and respawn multipliers** — 0.75/1.00/1.20/1.50 and 0.75/1.00/1.35/1.75 | **Absent from every downstream doc** | Copy A §5.3 | No |
| **Forge fuel ratios** — 1 Coal ≈ 8 Refined Metal batches; ~4 Wood ≈ 1 batch | In the handoff and the tuning YAML | Copy A §12.2 | No ratios |
| **80–90% mineable node global-geometry reuse** | Stated as an active rule | Copy A §5.2 | No |
| **200–350 heavily Weight-invested capacity** | Stated as an active rule | Copy A §9.3 | No |
| **"Spoilage uses stack timers, not per-item freshness"** | Governs how `SpoilAtUtc` is modelled | Copy A §12.3 | No |

Corroboration that Copy A's figures are load-bearing: the Addendum's independent
progression design lands the Weight cap at exactly **350** (base 100 + 25 points × +10),
matching Copy A's stated 200–350 range that Copy B dropped.

**Needed:** reclassify the July revision as *"Superseded for values Copy B restates;
authoritative for numeric detail Copy B omits."*
**Also needed:** add the four node-tier multipliers to `tuning/resource_defaults.yaml`
before P1-005.

**Working decision:** treat Copy A as authoritative wherever Copy B is silent. Both
revisions are committed under `SourceDocuments/` with explicit filenames so the
distinction is visible in the repo rather than living in someone's memory.

### C-21 — Blasting Powder is approved but not propagated

Approved as the fourth processed material, but it is absent from
`tuning/resource_defaults.yaml`, absent from the Implementation Pack's `Resource.*`
gameplay tags, and it contradicts the handoff's **"SIMPLIFICATION RULES — do not add"**
list on its face.

Without an explicit exception recorded, a future pass will "correct" it away as an
unapproved addition.

**Needed:** add `Resource.BlastingPowder` to the tag registry, add the item to the
resource defaults, and note the approved exception against the simplification rule.

### C-22 — Structure decay rates and timers are undefined

Escalated from low to **critical** by the offline-raiding approval. With raiding
permitted regardless of owner presence and no decay system, abandoned bases accumulate
permanently and are the only remaining pressure valve.

The only decay guidance anywhere is qualitative: isolated fence foundations, support
posts, and disconnected single walls decay faster than connected maintained compounds.
No timers exist.

### C-23 — "Highland Deer" is not an approved species

The Gameplay Systems Addendum assigns Highland Deer level-1 stats and a full resistance
profile. **The species appears in no other document.** The approved DH surface roster is:
Giant Mountain Goat, Mountain Hare, Mountain Wolf, Dwarven Cave Bear, Regular Boar,
Forge Boar, Armored Ram, Rock Lizard, Giant Eagle, Cyclops (rare), Frostward Yeti
(sign-only beyond CM5), Fire Drake (interior-only).

DH-CR-009 locks official creature common names. **Needed:** approve Highland Deer as a
roster addition or strike it from the addendum tables.

> **Update 2026-08-19 — the Addendum did not invent it.** Highland Deer appears in DH_14's
> creature-territory legend and as "Deer" under DH_06's Starter Wildlife. It is on approved DH
> maps. It remains absent from the *written* roster, so the conflict stands — but the burden has
> shifted toward the written roster being the incomplete source. Folded into **C-37**.

### V-02 — Highrock elevation, map vs bible

The Highrock master map places the district at **900–2,100 m**; the bible assigns
Highrock to **DH-E3, 650–1,150 m**. Under the addendum's lapse-rate thermal model this
is the difference between a mild quarry and a near-freezing one, so it propagates into
temperature calibration and all of P4.

Flagged as blocking in the addendum. **Assessment: it should not be.** The Visual
Authority Rule already states images are *"not exact heightmaps, GIS data, final
measurements, or code specifications."* The written band therefore wins by existing rule,
which is what the addendum does anyway.

**Working decision:** use the bible's DH-E3 650–1,150 m.

> **SUPERSEDED 2026-08-19 — see C-40.** The earlier recommendation to downgrade V-02 to a
> caption correction was wrong. Every district master uses a local five-band absolute elevation
> key with a 900 m valley floor, so V-02 is one instance of a **systemic parallel scheme**, not
> a single map typo. It needs one ruling covering all districts.
**Note:** the register defining V-01 and V-02 has not been supplied to this repo.

---

## PART 3 — OPEN, STRUCTURAL

| ID | Conflict | Needed |
|---|---|---|
| **C-05** | Race count. The Master Blueprint and Dwarf bible specify **six** (`Human, Elf, Dwarf, Orc, Goblin, Atlantean`); the world map legend shows **five kingdoms** with no Atlantean; Master Vision approves only Dwarf | Are Elves/Humans/Orcs/Goblins playable races, NPC factions, or lore-only? Is Atlantean a race or a region? |
| **C-06** | The fifth river is unnamed. Map text promises five, "binding the realms of stone, wood, fire, ice, and shattered magic"; only Crown, Stonewater, Elderflow, and Emberwash are named | Name the "shattered magic" river and its source region before world blockout |
| **C-07** | The Master Game Blueprint is routed as authority but broadly superseded — treats Primal Earth as one future region, DH as a biome, and its Appendix A lists ~40 obsolete building assets under a replaced tier scheme | Formally strike the superseded sections so nobody builds from that list |
| **C-08** | Goblin Underways is an approved map region but underground by definition, and underground content is deferred | Acknowledge the region is gated, or approve a surface-only interpretation |
| ~~**C-09**~~ ✅ | **LIKELY RESOLVED 2026-08-19 — see C-50.** Companion clearance vs the 3 m grid. Troll is 14+ ft, Tree Ent 18–24 ft. `DA_DH_ClearanceProfile` covers player, mount, cart, heavy creature, and Cyclops — **the Ent is absent** and no gate is specified as Ent-passable | **Now answerable with real numbers.** DH_62 gives measured clearances for all six entrances (Ironvein ~8–10 × ~6–7 m through Deepgate ~20–22 × ~15–18 m) and prints five clearance silhouettes — Player · Human · Pack Beast · Rock Lizard · Cyclops — **with the Ent absent from all six sheets**, confirming the gap exactly. A 5.5–7.3 m Ent clears Deepgate and Crown Vault but is marginal at Ironvein. Still needs a ruling adding an Ent class |
| **C-10** | Master Blueprint §22 describes the Tree Ent as a "living settlement keeper" with cultivation and regrowth; the Ent bible states it **never repairs ordinary buildings** | Strike the Blueprint entry |
| **C-24** | **Upper Ember tag namespace.** The Implementation Pack §14 lists `District.DH.UpperEmber` under Districts; the DH bible §50 stable-ID register and the handoff both say `Environment.DH.UpperEmber` | **Working decision: `Environment.DH.UpperEmber`.** The district registry lists exactly seven districts and Upper Ember is not among them — it is a protected thermal sub-environment inside Crown Summit, whose sector is CM6. Registering an eighth district would make the tag hierarchy misdescribe the region. Blocks P0-005 tag creation if unresolved. |
| **C-25** | **Addendum phase mapping vs the pack's actual tickets.** Addendum Part I.5 assigns Progression, Combat, Temperature, and Armor recipes to **P1**. The pack's P1 is eight tickets (P1-001…008) with **no** combat, armor, temperature, or XP ticket, and its gate reads "join, move, survive, interact, harvest, craft, store, die, respawn, reconnect" | Either add **P1-009 progression, P1-010 combat, P1-011 temperature, P1-012 armor** with an extended P1 gate, or treat the addendum mapping as aspirational. Recommendation: new tickets, so the gate keeps describing what it actually proved |
| **C-26** | **The Resources bible names classes the pack does not.** Copy B §22 requires `UMRCraftingComponent` (the pack has **no** crafting component at all, yet P1-007 implements crafting), plus `AMRHarvestableResourceManager`, `AMRHarvestableTreeProxy`, `AMRHarvestableNodeProxy`, `UMRHarvestToolDefinition`, `UMRContainerDefinition`, `FMRItemStack`, `FMRRecipeIngredient`, `FMRServerResourceSettings` | Reconcile the two registries. Adopt `UMRCraftingComponent`. |
| **C-27** | **Harvest proxy vs persistent node actor.** Copy B §22 mandates instanced foliage/meshes with a harvest proxy "created or activated only when interaction requires health, hit validation, damage stages, or destruction presentation." The pack presents `AMRResourceNode` as a plain Actor per node | **Working decision:** `AMRResourceNode` is the on-demand proxy over an instanced representation, not one persistent actor per node. This is the only reading that satisfies "no per-node Tick" and VS1 streaming budgets. |
| **C-28** | **`ChannelResistance` is named backwards.** In the addendum a value of 2.20 means the target takes *more* than double damage — the Troll's fire "resistance" is a vulnerability. With a 0.25–2.50 clamp, both directions read as plausible | **Working decision:** name the struct field `DamageTakenMultiplier` regardless of the document's wording. Inverting this ships as a bug that makes Trolls fireproof. |
| **C-29** | **"Titan tier" is undefined vocabulary.** Automated turrets are deferred to it; the phrase appears nowhere else in any document. Separately, three bibles' protection rules already prohibit "turret coverage" of spawn areas — rules referencing a now-deferred system | Define or replace the term |
| **C-30** | **Climb went from undefined to hidden.** The Resources bible says weight band 3 reduces "climbing efficiency" and band 4 gives "very slow climbing." No climb mechanic is defined anywhere. The addendum's band table has Walk / Sprint / Jump / Stamina columns and **no climb column** | Either define a climb system or strike climbing from the weight band descriptions. Band 3 is currently partly unimplementable |
| **C-33** | **Spike Barricade recipe disagreement.** The Global Building bible prices it at **20 Wood + 8 Fiber** — twice, as "Spike Barricade" in Sheet 8 and "Temporary Spike Barricade" in Sheet 11. The Gameplay Systems Addendum G.8 prices it at **30 Wood + 12 Fiber** with 25 damage and a 40% slow for 2 s. Both documents sit at **rank 3** | Resolvable by date: the Addendum is August 2026, the Building bible July 2026, so **the Addendum's 30 W + 12 F wins.** Flagged rather than silently applied because the Building bible states it twice and may intend Sheet 8's version as a distinct permanent-perimeter variant from Sheet 11's temporary one. **Confirm whether these are one piece or two** |
| **C-34** | **Granite concussive resistance vs "no special immunity to siege."** The Building bible states Granite gains "improved resistance to primitive attacks but **no special immunity to siege damage.**" The Addendum assigns Granite Masonry a concussive multiplier of **0.85×**, which is a siege-damage reduction | **Low urgency — the design intent survives either reading.** A Demolition Charge deals 2,600; at 0.85× that is 2,210 and at 1.00× it is 2,600. **Both are below Granite's 3,000 health, so two charges are required either way**, preserving the "Granite doubles the raid cost" conclusion. Confirm whether 0.85× is intended as a resistance bonus or should be 1.00× |
| **C-35** | **Reinforced Gate exists only in the Addendum.** Addendum G.8 defines a Reinforced Gate as **+8 Binding Paste for tier health ×1.5.** The Building bible's Sheet 7 gate registry has no such entry — it has Small Yard, Standard, Creature, Large Creature, Heavy Fortress, Portcullis, and Drawbridge gates | Confirm the Reinforced Gate is a **modifier applicable to any gate** rather than a distinct piece, and if so which gates are eligible |

---

## PART 3B — RAISED BY THE VISUAL ATLAS

The 62 approved DH maps carry production data absent from the written bible, and several
overlays are labeled **Phase 2A / Phase 2D** — pieces of the Surface Production Specification.
Detail in `11_VISUAL_ATLAS_FINDINGS.md`.

### C-36 — Eight resources appear on approved maps but not in the locked registry

**BLOCKING for P3-006 and P4.**

| Resource | Where | Treatment on the map |
|---|---|---|
| **Riverstone** | DH_13, DH_14, DH_06 | Splitstone Riverlands resource identity; listed under Highlands Resources |
| **Quarry Rubble** | DH_14, DH_06 | Highrock Shoulder resource identity |
| **Silver Ore** | DH_06, DH_25, DH_56 | "Rare Silver Seam (Cliff)"; **"Silver (Rare Eligibility)"**; scarcity rating "Very Low (Eligibility)" |
| **Runestone** | DH_06 | Rare & Special Resources |
| **Storm Crystal** | DH_06, DH_56 | Rare & Special; **has its own "Storm Crystal Exposure Cores" protected zone class** |
| **Sulfur** | DH_06 | Rare & Special Resources |
| **Dwarven Salvage** | DH_06 | Rare & Special Resources |
| **Dwarven Alloy Scrap** | DH_06 | Rare & Special Resources |

The locked registry is 17 raw core + 4 secondary + processed + Granite, and the handoff's
**SIMPLIFICATION RULES explicitly forbid adding materials.** But Silver appears on **three
separate approved maps** with a dedicated eligibility mechanic and a scarcity rating, and Storm
Crystal has its own protected-zone class. **These are not generated label artifacts.**

Salvage is at least partly supported in writing — the DH bible lists "salvage" among Stonewater
Ruins gameplay, and DH_56 defines a full four-tier salvage system — but no salvage *item*
exists in the registry.

**Needed:** approve each as a registry addition, or strike it from the maps. Written rules win
by the authority stack, so **implementing them without a ruling would violate the locked
registry**, and ignoring them means shipping resource overlays the maps contradict.

### C-37 — Creatures on approved maps but not in the written DH roster

| Species | Where | Note |
|---|---|---|
| **Highland Deer** | DH_14 creature territories, DH_06 "Starter Wildlife: Deer" | **Partly vindicates C-23** — the Addendum did not invent it. It is on an approved DH map. Still absent from the written roster |
| **Forest Panther** | DH_14, "Southern Fallsward" | Written roster assigns Forest Panther to **Elderwood.** Fallsward transitions to Elderwood, so ecologically sensible — but unwritten for DH |
| ~~Storm Roc~~ | — | ✅ **STRUCK 2026-08-19.** DH_20 states "**External Presence Only — not a local habitat; periodic overflight**" and its notes repeat "appears only as external event." Consistent with the written Sky/Mythical placement. **Not an unregistered species** |
| **Lynx**, **Dire Boar** | DH_06 "Predators" | Neither in any written roster |
| **Rabbits**, **Small Birds** | DH_06 "Starter Wildlife" | Ambient fauna; may be presentation only |
| **Undead guardians, dwarven constructs** | DH_06 "Ruins & Undead" | **No undead or construct appears in any written roster.** The most significant addition |
| **War Boar** | DH_39 large creatures | A third boar alongside Regular Boar and Forge Boar, or a relabel of one |
| **River Stalker** | DH_39, with full behaviour spec | Lurks in deep pools and under bridges; ambushes swimmers; night/storm active |
| **Grove Stalker** | DH_39, with full behaviour spec | Stealth hunter in trees and brush |
| **Stone Hound** | DH_39, with full behaviour spec | Pack hunter, rocky mid-terrain, daylight active |
| **Gore Mauler** | DH_39, with full behaviour spec | Territorial charger from brush and cave mouths |
| **Scavengers** (rats, vultures) | DH_39 small creatures | Attracted by foundry venting |
| **Alpha Wolf / Alpha Cave Bear** | DH_20 "Alpha ... Eligible Territory" | **A rotating alpha-variant system.** Distinct from the level model's Apex tier, which is a companion reward. Appears in no written document |

> **Five of these — River Stalker, Grove Stalker, Stone Hound, Gore Mauler, War Boar — arrive
> with authored behaviour, activity windows, and territory types on DH_39.** That is more
> specification than several *approved* species have. They are either an intended roster
> expansion or a parallel draft; either way the written roster and these sheets cannot both be
> complete.

Also confirmed as **label artifacts** per DH-CR-009, now precisely located: DH_03 prints
**"Bighorn Ram"** for Armored Ram and **"Gray Wolf"** for Mountain Wolf.

**Needed:** approve or strike each. The undead/construct entry in particular implies a creature
category with no design behind it.

### C-38 — District lettering A–L versus the seven written districts

The regional maps (DH_04, DH_05, DH_06) subdivide the Highlands into **twelve lettered areas**
with different boundaries from the seven written districts. Four have no written district at
all: **Eastern Highland Meadows · Stonewater Falls / Elderwood Verge · Ironvein Mine Entrances ·
Crown of the Mountain.**

The letters are also **inconsistent between maps**: DH_04 labels Eastern Highland Meadows **J**
with G unassigned; DH_05 labels the same area **G** with no J.

**Needed:** confirm whether A–L is a superseded scheme, a finer planning layer beneath the seven
districts, or the intended production subdivision. This affects `DA_MRDistrictDefinition`
boundaries and `District.DH.*` tags.

### C-39 — VS1 dimensions disagree

DH_13's Map Information panel: **valley length ~4–5 km, width ~1.5–2.5 km.**
Written spec: **~3.5 × 3.0 km** macro district with a 6–8 km² polished focus.

Different aspect ratio, not just different numbers. Affects P3-002 terrain blockout and the
World Partition cell plan.

### C-40 — A third elevation scheme, and V-02 is systemic rather than a typo

**This revises the earlier recommendation to downgrade V-02.**

Three elevation schemes now exist:

1. **Written region-wide:** DH-E1 0–350 m … DH-E6 2,300–2,900 m
2. **Map region-wide terrain bands 1–8** (DH_05): Lower Foothills · Habitable Valley Basins ·
   Highland Slopes/Quarry Shelves · Crownwall Alpine Heights · Ravines/Fractured · Upper
   Passes/Summit · Drakefire Heated Scar · Southern Falls/Forest Transition
3. **Per-district local five-band absolute keys**, all starting at a **900 m valley floor**:

| District | Valley Floor | Lower Slopes | Mid Terraces | Upper Terraces | High Peaks |
|---|---|---|---|---|---|
| Highrock (DH_25) | 900–1,200 | 1,200–1,500 | 1,500–1,800 | 1,800–2,100 | 2,100+ |
| Crown Summit (DH_55) | 900–1,200 | 1,200–1,600 | 1,600–2,100 | 2,100–2,600 | 2,600+ |

**V-02 reported the Highrock map as 900–2,100 m against the bible's DH-E3 650–1,150 m. That is
now explained: the maps use absolute altitude with the regional valley floor at ~900 m, while
the written DH-E bands are region-relative from 0.** A ~+900 m offset reconciles the lower bands
closely — bible DH-E1 0–350 m + 900 = 900–1,250 m versus the maps' Valley Floor 900–1,200 m —
but **the offset does not cleanly extend to the summit**, so it is not a complete explanation.

**Needed:** one ruling establishing which scheme is authoritative and what the regional datum
is, covering all districts. This is not a per-map caption correction. It blocks Part D thermal
calibration everywhere, since the Addendum's lapse-rate model consumes altitude directly.

### C-41 — Dynamic events on approved maps versus the locked prohibition

The regional rules ban "**dynamic rockfalls, road closures, movement-control weather**, wind
knockback, snow traction changes, or unavoidable environmental stunlock."

DH_14's Environment & Events legend and designer notes carry: **Flood-Affected Channels
(Stonewater Rise)** with "Stonewater Rise alters channels seasonally — **lowland farms and
crossings may flood**" · Stormwash Deposit Zones · **Fallsward Forage Bloom** · **Seasonal Herd
Passage** · a **"Dynamic Event Zone"** legend class · Chill / Cold Water Caution. DH_05 also
describes Drakefire as "a hostile hazard area with heat vents and **unstable terrain**."

**Seasonal flooding that makes crossings impassable is a dynamic road closure.** The Chill /
Cold Water entry is fine — it matches the Addendum's thermal model and removes no control.

**Needed:** either approve a bounded seasonal-water system that never fully closes a mandatory
crossing, or strike the flooding and Dynamic Event Zone from the maps.

### C-42 — River Transport Route

DH_06 defines a **River Transport Route** among hauling classes and advises "**River Transport
is fastest for stone & ore.**" No written document describes river transport, boats, or rafts,
and none of the Building bible's water pieces is a vessel. **Needed:** confirm whether river
transport is an intended system or presentation only.

### C-43 — Rotating salvage cache eligibility

DH_56 and DH_25 define **Tier 3 caches with "5 Eligible / 1 Active"** and mark which is
typically active. A rotating-eligibility loot system with server-side rotation state is a real
mechanic with persistence implications, present in **no** written document and absent from the
nine save layers.

### C-44 — Fire Drake surface territory

DH_06 draws **Fire Drake Territory as a surface region at Drakefire Hollow**, and DH_03 lists
"Fire Drake — Beyond Drakefire Hollow." The written roster says Fire Drake is **interior-only**
and specifically "never a Crown Summit surface population." Drakefire Hollow is not Crown
Summit, so this may not violate the letter of the rule — but it contradicts "interior-only."

---

## PART 4 — OPEN, HOUSEKEEPING

| ID | Item |
|---|---|
| **C-11** | The Cyclops, Troll, Yeti, and Ent bibles all carry the stale line "Primal Earth remains reserved as a future map region" |
| **C-12** | The Cyclops bible calls the binder "Bindroot Paste"; the locked name is **Binding Paste** |
| **C-13** | Map label artifacts: "Drenatter Falls" is not a word · "Storebreeze" is likely "Stonebreeze" · "Grave of Giants" appears twice · the Frostveil temple label is doubled ("Aurora Temple" / "Aurora's Light") |
| **C-15** | "Water" is capitalized mid-sentence throughout the source set and means the thirst stat in some places and the water-body / UE plugin system in others |
| **C-16** | The Minotaur defaults to Guardian stance, the Cyclops to Self Defense — confirm this is a decision, not drift |
| **C-17** | Five Rivers Confluence — region, sub-location, or geographic feature? Listed alongside seven regions but also appears as the Golden Plains subtitle |
| **C-18** | Fire Drake / Ember Drake naming conflict, flagged unresolved in Master Blueprint Appendix E |
| ~~**C-31**~~ | ✅ **RESOLVED 2026-08-19.** Stonewind Arch is a real, drawn, labeled feature at Highrock's northwest on DH_25, with adjacent "Stonewind Steps." Not an invention |
| **C-32** | The DH bible's §53 source inventory counts 65 references; the Visual Atlas Index catalogues 62 DH images. Reconcile |

---

## PART 5 — UNSUPPLIED DOCUMENTS REFERENCED AS AUTHORITY

These are cited by documents in the stack but have never been provided. Anything
depending on them is blocked or running on inference.

| Document | Cited by | Consequence |
|---|---|---|
| **Surface Production Specification Parts 1–4** | DH bible's own authority hierarchy, at **rank 3** | ⚠️ **Partly located.** Several DH maps are labeled **"Phase 2A Overlay"** and **"Phase 2D"** — they are pieces of this spec, embedded as overlay sheets rather than a separate document. **T and D are now decoded** from DH_05 and DH_06; **E** maps to per-district elevation keys; **P remains undecoded.** See `11_VISUAL_ATLAS_FINDINGS.md` §1. A written Parts 1–4 document may still exist |
| ~~Global Building bible, Sheets 2–12~~ | — | ✅ **SUPPLIED 2026-08-19.** Complete, both parts. All 12 sheets, ~138 recipes, now transcribed in `10_BUILDING_REGISTRY.md`. P2-001, P2-003, and P3-005 are unblocked |
| **Siege Weapons, Automated Defenses, Power, and Advanced Utility Design Bible** | The Global Building bible, as its next structure-system dependency | Partly superseded by the Addendum Part G |
| **Crown Summit Build-Zone and PvP Exposure Detail Sheet** | DH-CR-012 | Missing approved visual. Written CM rules remain authoritative |
| **The Implementation Pack's 26 companion YAML/MD files** | The pack calls them its "preferred inputs" | Only `resource_defaults.yaml` was supplied. The pack's docx reproduces most content as prose, so this is friction rather than a blocker |
| **`DH_VS1_Utility_Role_GiantMountainGoat.md`** | Addendum Part H, as the full utility species spec | Part H summarises it adequately for P3-007 |
| **The register defining V-01 / V-02** | Addendum Part D and Part K | V-02 assessed above |
| Race bibles for Human, Elf, Orc, Goblin, Atlantean | C-05 | Only Dwarf is specified |

---

## PART 6 — KNOWN UNDEFINED VALUES

Do not invent these. Expose them as data and request a decision.

| Gap | Blocks | Severity |
|---|---|---|
| Structure decay rates and timers | Critical now that offline raiding is permitted | **High** |
| Fire spread between connected Timber | Undecided. Recommendation: no spread in the first pass — spread could make Timber non-viable in PvP entirely | **High** |
| Creature XP required per level | Creature progression. Universal upgrade rates are locked; XP-per-level is not | **High** |
| Spoil durations from an authoritative source | `FMRItemInstance.SpoilAtUtc` — see C-20 | **High** |
| Granite weight and stack | C-19 | Medium |
| Healing items and rates | Bleed is cancelled by healing and Medicinal Herbs removes Poison; neither has an authored value | Medium |
| Hot prepared meal recipes | The +6 temperature bonus has no dish behind it; Clay Cooking Pot outputs are unauthored | Medium |
| Fire fuel burn duration | Campfire +12 assumes a lit fire; burn time and fuel cost unspecified | Medium |
| Weather state machine | Frequency, duration, transitions per district. Without it the temperature weather modifiers never fire | Medium |
| Day/night cycle length | **Proposed** at 60 real minutes (40 day / 20 night) and never approved. Load-bearing: every time-of-day modifier and both survival-pacing checks depend on it | Medium |
| Companion food, hunger, upkeep, rest and recovery | Companion sustainability | Medium |
| Companion population limits per player and clan | PvP balance | Medium |
| Death XP policy | Recommendation is no loss; needs a ruling | Medium |
| Climb system | C-30 | Medium |
| Respec cost and cooldown | Proposed as a Smithing Bench interaction; values unassigned | Low |
| Hardwood regional abundance | The Battering Ram needs 90 Hardwood; no abundance listed in either Resources revision | Low |
| Trait and Apex resistance modifiers | No companion bible specifies them | Low |
| Boss group scaling | Boss framework — intentionally deferred | Low |
| Worldforged recipe | **Intentionally deferred** pending cross-region rare-material economy. Do not invent a placeholder ingredient | Low |
| Server rates and decay durations generally | Server configuration | Low |
| Monetization and release platforms | Not defined in any document | Low |

---

## PART 3C — RAISED BY THE SECOND ATLAS PASS

### C-45 — Ruin density: concept sheets carry stale percentages

| District | Concept sheet says | Written / register says |
|---|---|---|
| **Broken Crown** (DH_54) | "Moderate ruins density **~10–15%**" and "Sparse ruins **~10% coverage**" | **DH-CR-005: ~2–4% average, max ~5% per sector** |
| **Hammerfall** (DH_46) | Ruin Density Guide: **30%** | **No written figure exists** |
| Highrock (DH_32) | "~5–8%" | ~5–8% ✅ agrees |

Broken Crown is a **3–5× contradiction**, and the atlas index annotates that very image with the
corrected figure — which is the Visual Authority Rule and DH-CR-005 working as designed. **The
written figure governs; the sheet is stale.** Logged so nobody art-passes Broken Crown to 15%.

**Hammerfall's 30% is the live question.** It is unopposed because no written Hammerfall density
exists, and Hammerfall is legitimately "the most industrial surface district." But it is 2× the
Stonewater Ruins target and 6× Highrock, and the neighbouring sheet needed a 3–5× correction.
**Needed:** a written Hammerfall density figure.

### C-46 — Two traversal systems with no written basis

**Rooftop Movement classes** (DH_20) — RT-1 Open Rooftops (Easy Traverse) · RT-2 Partial Cover ·
RT-3 High/Vertical · RT-4 Restricted/Hazardous. Tied to route **R-R9 Rooftop & Parapet Network**
in the Stonewater Ruins master. A four-tier vertical traversal grammar for ruin districts,
implying authored traversal links and a movement-class system.

**Migration Routes** (DH_20) — nine named creature migration corridors RM-1…RM-9, plus
`DH_39`'s eight movement-route types and `DH_33`'s movement patterns (Grazing Circuit · Territory
Chain · Mineral Route · Rotating Patrol).

Neither appears in any written document. Both are directly relevant to
`UMRNavigationLogisticsSubsystem` and `UMRWildlifeDirectorSubsystem`. **Needed:** confirm whether
these are intended systems or planning annotation.

### C-47 — Alpha creature variants with rotating eligibility

DH_20 marks "**Alpha Wolf Eligible Territory**" and "**Alpha Cave Bear Eligible Territory**" —
the same eligible-but-not-always-active pattern as the Tier 3 salvage caches (C-43).

An alpha wild-variant tier appears in **no** written document. It is **not** the level model's
Apex tier, which is a companion reward gated on natural level-100 acquisition. This would be a
separate wild-spawn variant system with its own rotation state and persistence.

DH_20 also states "**Cave Bear dens reset on server cycles**," a persistence rule with no written
equivalent.

### C-48 — The underground map contains a Crown Vault boss chamber

**Deferred, not live — but it must never be read as authorization.**

DH_11 is correctly marked reference-only, and DH-CR-006 defers all interiors. It nonetheless
contains: a **Relic / Boss Areas** legend class · **Sealed Progression Gates** · a **Boss
Activation Chamber** at Crown Vault (6b) · **Trap Corridors** at the Hall of the Fallen King ·
and the note *"Sealed gates require keys or progression events to open."*

**The surface spec states Crown Vault is "Sealed — no boss chamber or mechanism."** The map
contradicts it directly. Since interiors are deferred this is a future conflict, but it should be
resolved before any interior phase opens, and **nothing in DH_11 authorizes surface work.**

One incidental benefit: DH_11's *"vertical shafts may have lifts, winches, or **climb routes**"*
is evidence that **C-30's climb system was intended**, not referenced by accident.

### C-49 — "Emberwash Reach" versus "Ashen Reach"

The global-reference inset on DH_33 labels the volcanic region **"EMBERWASH REACH — Dominion of
Emberwash."** The official world map and Master Vision name the region **Ashen Reach**, with
**Emberwash** being its river. The inset conflates the two. Housekeeping, alongside C-13.

Also newly located: **"Downaren Highlands"** on DH_28, describing the Western Lower Highlands.
Attested nowhere else — probably an artifact in the family of "Drenatter Falls." And **"The
Isolded"** on DH_61, presumably "The Isolated."

### C-50 — Clearance profile located; C-09 likely resolved

DH_60 prints the clearance-class scale with dimensions, which is the content
`DA_DH_ClearanceProfile` was specified to hold:

| Class | Dimension |
|---|---|
| Player | ~2 m |
| Pack Beast | ~2.5 m |
| Freight Cart | ~4 m wide |
| Cyclops Scale Freight | ~10 m+ long |
| **Large Creature** | **~6 m+ tall** |

**C-09 asked for an Ent clearance class. One already exists.** A Tree Ent at 18–24 ft
(5.5–7.3 m) falls inside **Large Creature (~6 m+ tall)**. The class is not missing; the Ent is
simply not named as a member.

Cross-checks: Royal Freight Gate "Freight Clearance ~6 m+ Wide" · Great Drop Bridge deck
~10–15 m · Highland Freight Bridge 10–12 m usable width, matching the written freight-bridge
class exactly · DH_32 gives Cart Road 6–8 m and Pack Path 2–3 m.

**Needed:** confirm the Ent is a Large Creature for clearance purposes, and populate
`DA_DH_ClearanceProfile` from this table. Then C-09 closes.

### C-51 — Written DH-B5 collapses two distinct build classes

DH_12's build-suitability legend has **six** classes where the written spec has five:

| Map class | Written |
|---|---|
| 1 Large Settlement Zones | DH-B1 |
| 2 Medium Defensive Zones | DH-B2 |
| 3 Hidden Outpost Zones | DH-B3 |
| 4 Temporary Camp Zones | DH-B4 |
| **5 Limited-Build Zones** (utility pockets / restricted) | **DH-B5** |
| **6 Permanent No-Build Zones** (world objects / corridors) | **DH-B5** |

Limited-build utility pockets and permanent no-build cores are **different placement rules** and
should be separate categories and separate `Protection.*` tags. **Needed:** split DH-B5, or
confirm the map's class 5 is an unapproved subdivision.

### C-52 — Lumen is specified only on a concept sheet

DH_32's Unreal Engine Notes panel specifies "**Nanite for rock detail, Lumen for lighting**."
The DH bible's technical standards name Nanite, HLOD, collision, PCG, and material strategy but
**never a global illumination choice**, and Lumen has real dedicated-server and performance
implications at the ~80-player target.

**Needed:** confirm Lumen as the lighting path, or record it as concept-sheet art direction
rather than a technical decision.

---

## PART 3D — RAISED BY THE THIRD ATLAS PASS AND THE GLOBAL-BIBLE SHEETS

Source: the 31 previously unread DH atlas sheets (`11_VISUAL_ATLAS_FINDINGS.md` §10) and the 27
approved images embedded in the Global Building bible, Global Resources bible, and Master Vision
Bible, which had never been extracted (`12_APPROVED_SHEETS_FINDINGS.md`).

### C-53 — The building grid: written 3 m versus approved sheets at 4 m

**This is the most expensive discrepancy in the corpus.**

`GlobalBuilding_v1.0_Part1` §3 gives the authoritative value: **square module 3 m × 3 m**, full
wall 3 m × 3 m, half wall 3 m × 1.5 m, triangle module 3 m edge. Three independent sources
confirm 3 m — that table, the Gameplay Systems Addendum ("derived from … the 3 m building grid"),
and the Player Calibration Spec, whose companion-reach table is arithmetically consistent only at
a 300 cm module.

**Approved Sheets 1, 2 and 4 — embedded in that same document — print 4 m × 4 m** for the
foundation, floor, ceiling and tier footprint, with a 2 m × 4 m half piece. Sheet 6 adds "all
pieces snap on **1 m grid**."

A 4 m module is 33% larger linearly and ~78% larger in area. If any mesh, blockout, or build-zone
footprint is authored to the sheets, the whole modular kit is wrong and nothing snaps. The written
rule governs under the visual authority rule, but the sheets are what an artist builds to.

Sheet 2 also annotates the Triangle Foundation "Equilateral 45°/90°/45°", which is self-
contradictory (equilateral is 60/60/60).

**Needed:** confirm 3 m as the module, state whether 1 m is an approved sub-grid, and either
re-issue Sheets 1/2/4/6 with corrected dimensions or stamp them "dimensions superseded by §3."

### C-54 — Structural tiers: four or three, and where Forged Metal ends

Sheet 1 shows **four** tiers — Timber → Masonry → Forged Metal → **Worldforged Reinforcement**.
Sheets 2, 3 and 8 show **three**, and Sheet 2 labels Forged Metal the "**End tier**". DH-1 adds
Granite-Reinforced Masonry between Masonry and Forged Metal, giving a five-step ladder overall.

**Needed:** confirm the canonical tier ladder and whether Worldforged is a tier or a late-game
reinforcement pass.

### C-55 — Support states: four or three

The written §4 table and Sheet 5 agree on **Stable / Braced / Stressed / Unsupported**. Sheet 9
(Mountain Building Kit) prints **Stable / Stressed / Invalid** — three states, with "Invalid"
replacing two. This is the state machine the P2 support graph implements and the player-facing
preview feedback, so the mismatch is not cosmetic.

**Needed:** confirm the four-state model and correct Sheet 9.

### C-56 — "Mages" on an approved building sheet

Sheet 8's design tips read "place archers, crossbowmen, or **mages** on battlements for superior
range." No written document describes player magic, a caster role, or spell combat. The world
map's own strapline names "shattered magic" as a setting element, which is not the same as a
playable system.

**Needed:** confirm whether player-facing magic exists at all. This is an identity-level question
that touches combat, progression, crafting and armour.

### C-57 — "Tribe" versus "clan"

Sheet 12's access panel reads "Default Access: **Tribe** Members" and "Settings: All / **Tribe** /
Allies / Private." Every written bible uses **clan**, and "tribe" is the term of art in the named
fidelity reference — so this is an originality-policy issue as well as a consistency one.

**Needed:** confirm "clan" everywhere and correct Sheet 12.

### C-58 — Unrostered mounts in approved building art

Sheets 6, 7, 8, 11 and 12 depict a **horse** (ridden, stabled, in camp) and a large **armoured
rhinoceros-type beast** drawing a cart — the plausible referent for Sheet 6's "Large Mount / Cart
~3.5 m at shoulder." Neither appears on the DH creature roster (DH_41, "approved roster only") nor
in the companion list (Minotaur, Frostward Yeti, Cyclops, Troll, Tree Ent).

These are global sheets, so a global mount roster may be unwritten rather than contradicted — but
a clearance number depends on which animal it is.

**Needed:** confirm the global mount and pack-animal roster, or restate Sheet 6's clearance
against an approved species.

### C-59 — Two approved world maps, one approval statement

Master Vision §3 embeds **two** full-resolution world maps beside the text "**this exact map** is
the approved global visual reference." They are identical except the north-east island:

| Variant | Island |
|---|---|
| A | **Worldscar Isle — The Shattered Isle** |
| B | **Atlantean Isle — The Sunken Ruins** |

This is not cosmetic. `GlobalBuilding_v1.0_Part1` §1 lists the playable races as "Elven, Human,
Orcish, Goblin, **Atlantean**, or general Dwarven" — **Atlantean is a playable race**, so Variant
B names its homeland and Variant A deletes it. Variant B also keeps a real-world mythological
name in a project with an explicit originality policy.

**Probable resolution — product-owner evidence, rank 1.** The world map the product owner
supplied directly at the start of the design handoff is byte-identical (md5 `401b184b…`) to
**Variant B**, and their own filename for it is
`PrimalEarth_WorldMap_OFFICIAL_Atlantean_1672x941.png`. Preserved in the repo as
`SourceDocuments/Originals/14_ProductOwner_WorldMap_OFFICIAL_Atlantean.png`.

A file the product owner supplies, names "OFFICIAL", and presents as the world map is a rank-1
act, which outranks the ambiguity inside the rank-2 document. **Recommendation: Variant B
(Atlantean Isle) is the approved world map, and the sixth playable race is Atlantean.**

**Needed:** confirm that reading — one sentence closes it. If instead "Worldscar" is the intended
rename, Variant A becomes the map and the sixth race needs a new name, since the Global Building
bible's race list would then reference a place that does not exist.

### C-60 — "The Five Rivers Confluence" labels four rivers

Both world-map variants carry the title "The Five Rivers Confluence" and the strapline "five
great rivers … converge in the Golden Plains," but label only **four**: Crown River (Glacial
Source), Stonewater River (Dwarven Lifeline), Elderflow River (Life of the Forest), Emberwash
River (Geothermal Flow). No sheet names a fifth.

**Needed:** name the fifth river or correct the title.

### C-61 — Player reference height: 142 cm or 1.8 m

The Player Calibration Spec derives every reach, arc and clearance figure from a **142 cm Dwarf**.
Three approved sheets print a **1.8 m** human scale reference — Building Sheet 6 ("Player
(average) 1.8 m"), Building Sheet 7 ("Player ~1.8 m"), and Resources Figure 1 (1.8 m figure beside
the trees).

A 27% difference in the reference body propagates into melee reach, gate clearance, stair rise,
camera height and every "does it fit" judgement. Note also that Sheet 7's gate ladder (player
~1.8 m, mounted rider ~2.5 m, cart ~3 m+, giant creature ~6 m+) is close to but not identical
with `DA_DH_ClearanceProfile` (player ~2 m, pack beast ~2.5 m, freight cart ~4 m wide, large
creature ~6 m+ tall).

**Needed:** fix the reference height, and reconcile the two clearance ladders into one table.

### C-62 — The playable elevation ceiling (extends C-40)

C-40 established that district sheets use per-district elevation keys. The third pass adds the
convention that reconciles them — DH_52 states "**heights are relative to Crownstep Lower
Approaches (0 m)**," i.e. each sheet uses a local datum — and two ceilings that the written
envelope cannot contain:

- **Broken Crown (DH_52): Crown Peaks 2,600 m+**
- **Crown Summit (DH_58): Protected Crown Peaks 3,850–4,400 m+**

against a written playable elevation of **0–2,300 m**. Hammerfall (DH_43) meanwhile drops metres
entirely for a qualitative six-band key, and Crownwall (DH_37) uses a 0–1,000 m relative scheme.

**Needed:** approve the local-datum convention, and set one playable elevation ceiling. If 2,300 m
stands, Crown Summit's bands need re-issuing.

### C-63 — Slope classes and terrain grades

**Slope:** four sheets (DH_22, DH_29, DH_52, DH_58) print Easy 0–15° / Moderate 15–30° / Hard
30–50° / Near-Vertical 50°+. **DH_43 alone** prints Hard 30–**45**° / Very Hard **45**°+, and is
the only sheet binding slope to buildability ("ideal for building … **not buildable**"). The
threshold gates build-placement validation.

**Terrain grade:** DH_21 gives a **four**-step guide (Level / Terraced / Sloped / Cliff); DH_51
shows a **five**-pip "Terrain Grade / Foundation Difficulty" meter.

**Needed:** one slope table with the unbuildable threshold stated, and one terrain-grade scale.
DH_58's "slope affects build viability, traversal speed, and logistics cost" is a good basis.

### C-64 — Material taxonomies that disagree, and one unregistered material

**Granite is graded three ways:** plain "Granite" in the registry · **Standard / Dense / Rich**
concentrations (DH_26, Highrock) · **Granite Bands G1–G4** (DH_49, Broken Crown).

**"Dwarven alloy scrap"** appears as T4 salvage content (DH_40) with no registry entry.
**Copper** and "rare metals" (DH_49) and **Storm Crystal** (DH_34, DH_50) extend C-36's list.
DH_34 supplies an abundance vocabulary (Abundant / Rich Veins / Dense Seams / High Volume / Rare
Finds / **Chance Node** / Sparse Exposure) and DH_49 a five-step intensity scale.

**Needed:** one granite classification, a ruling on dwarven alloy, and C-36 extended with Copper
and Storm Crystal.

### C-65 — Seasonal cycles as a world system (extends C-41 and C-43)

Seasonality appears on six sheets and is stated as a **rule** on DH_49: "Resources, salvage sites,
and routes **reset on seasonal cycles**. Active-cache locations **rotate**."

Also: seasonal water levels with a build constraint — DH_15's **Maximum Stonewater Rise** and the
production note "**build terraces positioned above maximum seasonal rise**" · seasonal migration
saddles (DH_35) · seasonal tarns, snowmelt and runoff channels (DH_52, DH_57, DH_58) · seasonal
water sources (DH_49) · rotating maintenance caches with three named points (DH_40).

DH_57 refers the reader to written material that does not exist: "**seasonal variation applies
(see design docs)**."

**Needed:** approve or strike a seasonal cycle system. If approved it needs persistence design
(season state, cache rotation state, respawn interaction) and it must not close a mandatory
crossing — see C-41. If struck, six approved sheets need amending.

### C-66 — Hammerfall's dynamic-event panel (extends C-41)

C-41 was raised from DH_14. DH_44 goes further and prints a titled "**Environment & Dynamic
Events**" panel naming six events *with affected districts*: Hammerfall River Rise · Gorge
Washdown · Industrial Stormwash · Foundry Venting · Maintenance Cache Rotation · Gorge Thermal
Mist. DH_40 adds "gorge routes are hazardous — watch for **flash floods** and debris."

Related machinery questions: DH_37 lists a "**Lift / Pack Elevator**" as a route icon, while
DH_45 describes "**abandoned liftworks** … useful for salvage and repurposing." The abandoned
static reading is consistent with the ban on active machinery; a functional route icon is not.

**Needed:** rule on the six named events together with C-41, and confirm whether liftworks are
static props or operable.

### C-67 — Turrets, structure suppression, and siege equipment with no written bible

The Siege and Automated Defenses bible was never supplied, yet approved sheets carry:

- **Turret restriction buffers with distances** — DH_42: "**25 m** buffer from H-R7 route",
  "**15 m** buffer from foundry route"; DH_21 marks turret restriction corridors without numbers.
  These are the only turret figures in existence.
- **Structure-suppression areas** — DH_40: "reduced structure / deployable effectiveness within
  area." A building-effectiveness modifier zone bearing directly on the P2 placement validator.
- **Named siege equipment** — DH_42: "**catapults, trebuchets, and rams** have clear
  line-of-approach", plus "infantry and **cavalry** approaches."
- **Protected spawn buffers** — DH_21 and DH_57 site spawn protection geographically.

**Needed:** confirm whether turrets and automated defenses are in scope at all before P2-005, and
if so whether the 15/25 m buffers are approved values or placeholders.

### C-68 — Creature rarity is assigned three different ways (extends C-37)

DH_41 is the strongest creature sheet in the atlas — an "**Approved Hammerfall Creature Roster**"
of twelve species under "approved roster only — no unapproved species," which settles **Rock
Lizard** and **Cyclops** as canon and confirms **Storm Roc** as external-only (upholding the
earlier strike from C-37). But the rarity tiers disagree across sheets:

| Species | DH_35 | DH_41 | DH_44 |
|---|---|---|---|
| Armored Ram | Common | **Rare** | — |
| Rock Lizard | Common | Uncommon | — |
| Giant Eagle | Scarce | Uncommon | **Rare** |
| Dwarven Cave Bear | Uncommon | **Rare** | — |
| Cyclops | Uncommon | roster only | **Rare** |

DH_41 also writes "**Forest** Boar" where every other sheet says "**Forge** Boar."

A time-of-day contradiction sits alongside it: DH_27 says activity rises "dawn/dusk/night" and
"night and storm increase predator activity"; DH_41 says "Peak Dawn–Midday · Moderate
Midday–Dusk · **Low Night**", and also names dawn as both peak activity and a "safest crossing
window."

**Needed:** one rarity table (DH_35's five-step taxonomy — Common / Uncommon / Scarce / Rare /
External — is the best basis), the Forge/Forest Boar spelling, and one activity-by-time model.

### C-69 — Boss-framework geography for two unapproved sites (escalates C-48)

C-48 recorded a Crown Vault boss chamber on the **reference-only underground** map, and noted
that "the surface spec states Crown Vault is **sealed — no boss chamber or mechanism**."

**The surface sheets now contradict that directly.** DH_49, DH_50, DH_51 and DH_52 site: a
**Vaultward Tribute Staging Terrace** · a **Crown Vault Plaza (Activation Zone)** with a
**No-Build / Activation Perimeter** · **Vaultward Final Approach Routes** · a Crown Vault Gate ·
"Crown Vault (carved into massif)" with six numbered approaches including a "Lower Tribute-Staging
Terrace" · BC-F's role as "**Vault Preparation** / Forward Base" · and "no creatures camp at the
Crown Vault Gate or plaza."

Tribute staging plus an activation zone is the approved boss loop's first two steps, built — for a
boss that is not approved, at a site the register does not mention.

**Deepgate is equally sited** (DH_57, DH_58, DH_59): district CM4 "Deepgate Approach" · **Deepgate
Main Portal** · **Deepgate Spawn-Free Buffer** · "To Deepgate **Interior** (Deep Mountain)" ·
"carved directly into the massif with a broad freight approach and turning yard." Canon: "**No
Deepgate boss.** Deepgate is a possible future candidate only."

**Needed:** state whether Crown Vault and Deepgate are approved boss candidates. Nothing here
authorizes interior or boss work; the surface façades and no-build perimeters are buildable now
either way, and should be, since they are load-bearing for traffic flow.

### C-70 — "Questing" and restoration unlocks on approved sheets (extends §8.13)

**DH_27 prints the word "questing":** "Safer Pockets — lower activity zones ideal for travel,
gathering, and **questing**." "No quests" is a locked rule *and* a literal pass condition in the
content-validation test matrix.

**DH_18 prints restoration unlocks:** "**restore aqueduct flow to unlock water systems**" and
"**reopen roads to reestablish trade connectivity**."

Both are probably generated-legend slippage and level-design intent respectively. Neither can be
silently ignored on an approved sheet.

**Needed:** strike "questing" from DH_27, and confirm whether aqueduct/road restoration is a
player-facing world-state unlock or purely a description of the built environment.

### C-71 — Is the Hammerfall Bridge the Great Drop Bridge?

DH_45 describes the Hammerfall Bridge as "the **main crossing and trade route** between upper and
lower levels" spanning the **Stonewater Drop**; DH_41 shows heavy traffic across it and treats it
as the fastest major crossing. The locked rule for the **Great Drop Bridge** is "permanently
lowered, static, non-operational world architecture."

A permanently lowered static bridge can still be walked across, so these may be compatible — but
no document states whether the two names denote the same structure.

**Needed:** confirm whether Hammerfall Bridge and the Great Drop Bridge are one bridge.

### C-72 — Region scale and remnant density

**Scale.** DH_59 is the only sheet in the corpus with world- and region-level scale bars: World
Map 0–1,000 km, **Dwarven Highlands 0–200 km**, Crown Summit inset 0–10 km. The written envelope
is **~12 × 12 km** — a ~16× discrepancy. The written value governs; this is recorded because it
is the only such statement and it is off by an order of magnitude.

**Density.** DH_58 says Crown Summit is "approx. **10–20%** ruins/structures"; DH_59 says the same
district is "**1–3% dwarven remnants**, localized maximum ~5% near Deepgate." Broken Crown is
"**2–4%**" (DH_53) and Stonewater Ruins "**10–20%**" (DH_24). Two sheets disagree about one
district by an order of magnitude. Extends C-45.

**Needed:** confirm the region envelope is 12 × 12 km and correct DH_59's bar, and set one
remnant-density figure per district.

### C-73 — District and build-zone identifiers disagree across approved sheets

| District | Disagreement | Majority |
|---|---|---|
| Highrock | DH_27: HQ-E = Crownstep Lower Bench, no HQ-F · DH_29 + DH_30: HQ-E = Ironvein Service Shelf, HQ-F = Crownstep Lower Bench | DH_29 + DH_30 |
| Broken Crown | DH_51: BC-C = Crownshadow Terrace, BC-F = Vaultward Lower Terrace · DH_52 + DH_53: BC-C = Vaultward Lower Terrace, BC-F = Eastern Service Shelf | DH_52 + DH_53 |
| DH-VS1 | DH_15 numbers build zones **1–8** · DH_13 + DH_14 letter them **A–H** | DH_13 + DH_14 |

Crownwall district names also drift (C2 "Western Quarry Shelves" vs "Western Crownwall Shelves";
C4 "Central Steps Plateau" vs "Central Crownwater Steps"; C5 "Eastern Traverse" vs "Eastern
Crownwall Traverses"), and DH_15 shortens VS1 sub-district 1 to "Upper Headlands" from "Upper
Stonewater Headlands."

These identifiers become Data Asset names, gameplay tags and save-data keys.

**Needed:** freeze one identifier set per district **before P0-005 creates gameplay tags.** Cheap
now, expensive after save data references them.

### C-74 — The superseded Resources copy holds an approved plate (extends C-20)

C-20 records that the superseded Resources revision is the only source for eight numeric
provisions. The image extraction adds a ninth item of a different kind: **CopyA (superseded)
contains the "Dwarven Highlands — Harvestable Tree Species" approved plate; CopyB (authoritative)
does not.** The two revisions are otherwise image-identical.

Committed as `VisualAtlas/GlobalResources/GR_Fig01_DH_Harvestable_Tree_Species_COPYA_ONLY.png`.

**Needed:** fold into the C-20 ruling — amend the authoritative revision to re-include the plate,
or record CopyA as the visual source of record for tree species.

### C-75 — Two approved figures are placeholders with visible generation artifacts

Global Resources **Figure 8** (Primitive Tools and Weapons) and **Figure 11** (Basic Metal
Crafting) are rendered in a flat cartoon UI style unlike every other plate in the corpus, and both
have literal generation artifacts baked into the pixels — captions reading "`[cite: 1]`" and
"`[cite: 13]`" — plus an empty slot in Figure 11. The bible itself concedes it next to Figure 11:
"Written recipes above supersede any placeholder image text."

Filenames carry `_PLACEHOLDER`. Per the placeholder rule these need named replacement tickets and
may not survive the art gate for the milestone they represent.

**Needed:** replacement tickets for both figures, and a check that no other approved image carries
baked-in artifacts.

### Recommended resolution — C-44 (Fire Drake surface territory)

Not a new conflict but a resolution now available. C-44 noted DH_06 drawing Fire Drake territory
on the surface against a written "interior-only" rule. **DH_50 states the written position
explicitly and twice:** "**Fire Drake surface population: ZERO.** No Fire Drakes on the surface.
Drakefire activity is subterranean only," and "no emergence." DH_57 repeats it.

**Recommendation:** treat DH_06's territory band as the Drakefire-edge react zone (DH_50 defines
one: "responds to interior sounds"), not a surface population, and close C-44 with the written
rule intact.
