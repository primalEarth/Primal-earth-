# DWARVEN HIGHLANDS — REGIONAL AUTHORITY RECORD

**Ticket:** P0-004 · **Created:** 2026-08-18 · **Status:** initial record

This file is the durable statement of *which documents govern the Dwarven Highlands, at what
version, and what remains unconfirmed.* It exists so that assumptions get rechecked instead
of silently inherited.

---

## 1. Controlling documents for this region

| Rank | Document | Version | Confirmed? |
|---|---|---|---|
| 2 | Master Game Vision & Production Authority Bible | v1.2 · Aug 2026 | Yes |
| 3 | Global Resources, Harvesting & Early Crafting | **Rev 1.0 · July 29 2026** | Yes — but scope of the ruling is narrower than stated, see §3 |
| 3 | Global Building & Structure Design Bible | v1.0 · July 2026 | Yes — **Sheets 2–12 not supplied** |
| 3 | Primal Earth Gameplay Systems Addendum | Aug 2026 | Yes — rank 3 spec, overrides nothing |
| 4 | **DH Surface Gameplay & Implementation Bible** | **v1.1 · Aug 2026** | **UNCONFIRMED — possible v1.2 outstanding, see §2** |
| 5 | DH Claude Code Implementation Pack | v0.1 · Aug 2026 | Yes — 26 companion YAML/MD files not supplied |
| 6 | Dwarf Race Design Bible | v1.0 | Content captured indirectly; document not supplied |
| 6 | Minotaur / Cyclops / Troll / Yeti / Tree Ent bibles | v1.0 each | Content captured indirectly; documents not supplied |
| 7 | Approved visual atlas — 62 DH images | Approved | Embedded in the DH bible `.docx` files |

**Official region ID:** `Region.PrimalEarth.DwarvenHighlands`
**Development map:** `LV_PrimalEarth_DwarvenHighlands_Dev`
**Development local anchor:** `DHRegionAnchor`
**Global future anchor:** Five Rivers Confluence
**Implementation pack code:** `PE-DH-CCIP-0.1`
**Bible document code:** `PE-DH-SURFACE-IMPLEMENTATION-BIBLE`

---

## 2. UNCONFIRMED — DH bible version (C-03)

> **Recheck this before P1 begins. Do not let it pass silently.**

Master Vision **§0.1** lists the authority stack as *"Newest approved active-region bible
(**Dwarven Highlands v1.2** is first)."*
Master Vision **§13** routes *"Dwarven Highlands Surface Gameplay & Implementation Bible
**v1.1**."*

The contradiction is **internal to a single document.** The bible itself declares Version 1.1
in its Document Control, and the Implementation Pack binds to v1.1 throughout. Only v1.1
exists in the supplied set.

**Working treatment:** v1.1 is authoritative; §0.1 is recorded as an erratum.
**To close:** the product owner confirms no v1.2 was drafted.
**Risk if wrong:** any spec a v1.2 changed may already be implemented by the time it surfaces.

---

## 3. Resources bible — the ruling is narrower than the register says (C-20)

The product owner confirmed **Rev July 29 (Copy B) is authoritative** and that Cooked Meat,
Preserved Meat, and Metal Hammer were restored as omissions.

**Copy B is not a corrected Copy A.** It is a shorter rewrite that added the metal cost pass
and dropped numeric tables. **Eight** provisions treated as LOCKED or active downstream exist
numerically only in the superseded July revision — including the **tool-bias multipliers that
P1-005 explicitly tests** and the **spoil durations required to populate
`FMRItemInstance.SpoilAtUtc`.**

Both revisions are committed under `SourceDocuments/` with `AUTHORITATIVE` and `SUPERSEDED`
in their filenames. Full evidence table in `07_CONFLICT_REGISTER.md` under C-20.

**Working treatment:** Copy A is authoritative wherever Copy B is silent.
**To close:** amend the register to *"Superseded for values Copy B restates; authoritative
for numeric detail Copy B omits."*

---

## 4. Binding regional corrections — DH-CR-001 through 012

Reproduced in full in `03_DWARVEN_HIGHLANDS.md` §12. The five with the most implementation
reach:

| ID | Rule |
|---|---|
| **DH-CR-001** | Highrock has a **permanent western or northwestern water corridor.** Any visual omitting it is superseded. Must survive terrain blockout, roads, bridges, build zones, ecology, resource placement, World Partition, and final art |
| **DH-CR-002** | The Great Drop Bridge is **static, permanently deployed, non-operational.** No activation, power, repair objective, timed event, moving parts, or player control |
| **DH-CR-006** | **All underground interiors are sealed and deferred** for initial surface production |
| **DH-CR-007** | Deepgate is a **possible future boss entrance candidate only.** No boss, tribute, arena, access event, or activation is approved |
| **DH-CR-010** | **C++ authoritative core, Blueprint presentation and configuration** |

---

## 5. Regional items requiring a decision

| ID | Item | Blocks |
|---|---|---|
| **C-19** | Granite weight and stack unpriced in both Resources revisions and the Addendum. Working value 0.50 / stack 100, carried as `NOT APPROVED` | P2-005, all of P4 |
| **C-24** | Upper Ember tag namespace — `Environment.DH.UpperEmber` (bible) vs `District.DH.UpperEmber` (pack). Working value: `Environment.` | **P0-005** |
| **C-23** | "Highland Deer" carries stats and resistances in the Addendum but is on no approved roster. DH-CR-009 locks official creature names | P3-007 |
| **V-02** | Highrock elevation — map 900–2,100 m vs bible DH-E3 650–1,150 m. Working value: the bible's band, which the Visual Authority Rule already supports | Highrock thermal calibration, P4 |
| **C-31** | "Stonewind Arch" is named as the water corridor's origin but appears in no map or atlas entry | P4 |
| **C-09** | `DA_DH_ClearanceProfile` omits the Tree Ent, and no gate is specified as Ent-passable | Companion traversal |
| — | **CM route legend undefined.** `CM-R1 — T4 / D2-3 / E4 / P3` uses a T/D/E/P scheme defined nowhere in the supplied set. Likely in the unsupplied Surface Production Specification Parts 1–4 | P6 route metadata |

---

## 6. Migration contract — do not weaken

| Requirement | Rule |
|---|---|
| Region anchor | `AMRRegionAnchor` + a DH instance. District transforms and transition sockets are relative to it |
| Local coordinates | `FMRRegionLocalTransform` for every persistent region-authored reference |
| No absolute assumptions | Gameplay code must not identify districts, water, routes, entrances, or no-build areas from raw world-coordinate comparisons alone |
| Stable IDs | Resource nodes, entrances, landmark boulders, structures, and authored world objects use stable GUIDs or definition IDs |
| Migration utility | `EUW_DH_RegionMigration` validates or applies an anchor offset before official-world integration |
| Transition sockets | Frostveil, Golden Plains, Elderwood, future underground, and broader world routes expose stable transition IDs |
| Save compatibility | Region relocation **cannot** change object identity, district identity, entrance state, or persisted resource state |

**The region-anchor migration test is a hard expansion trigger.** DH must be positionable in
the official map without save-ID or gameplay-logic breakage before parallel regional
production is committed.

---

## 7. Content validation checklist — the "no quests" gate

These are literal pass conditions in the DH content-validation test matrix. All must be
verifiable by test, not by assertion.

- [ ] Highrock western water corridor present and unenclosed
- [ ] Great Drop Bridge static and non-operational
- [ ] All six entrance façades sealed, with protected no-build thresholds and multiple exterior approaches
- [ ] Ruin density within district targets — SWR ~15%, HR 5–8%, BC 2–4% (5% max per sector), CM 1–3% (3–5% at Deepgate)
- [ ] Boulder classes readable — ordinary harvest, landmark permanent with no prompt and no fake hit reaction
- [ ] **No quests** — no campaign, story mode, quest giver, dialogue mission, escort chain, fetch quest, mandatory lore, or mission marker
- [ ] No accessible underground interior
- [ ] No surface Fire Drake population at Crown Summit
- [ ] Every mandatory connection has multiple approaches or bypasses
- [ ] No landmark boulder creates an invulnerable settlement back
