# DECISION LOG

Every judgement call made in the absence of an explicit ruling. **All entries are
reversible.** The point of this file is that a decision made to keep work moving is
visible rather than buried in code.

**Format:** ID · date · the question · what was decided · why · what it would cost to
reverse · who can close it.

---

## D-001 — DH Surface Bible version

**Date:** 2026-08-18 · **Conflict:** C-03 · **Status:** WORKING

**Question.** Master Vision §0.1 cites "Dwarven Highlands v1.2" in the authority stack;
§13 of the same document routes v1.1. Which is authoritative?

**Decision.** Treat **v1.1 as authoritative.** Record Master Vision §0.1 as an erratum
rather than evidence of a missing document.

**Why.** The bible's own Document Control declares Version 1.1. The Implementation Pack
binds to v1.1 throughout. Master Vision §13 says v1.1. Only v1.1 exists in the supplied
set. One reference against four, and the disagreement is *internal to a single document*.

**Reversal cost.** Low now, high later. If a v1.2 surfaces after P1 begins, any spec it
changes may already be implemented.

**Closes when** the product owner confirms no v1.2 was drafted.

---

## D-002 — VS1 utility species

**Date:** 2026-08-18 · **Conflict:** C-04 · **Status:** SUPERSEDED BY APPROVAL

**Question.** P3-007 requires one prey, one predator, and one utility creature. The DH
roster named prey and predators but no utility species.

**Decision.** Adopted **Giant Mountain Goat**.

**Why.** Already in the approved DH roster. Its ore-transport role exercises exactly what
P3-007 tests and de-risks P4's Highrock hauling loop. As a herbivore it fits Passive or
Trust taming, which matters because no tranquilliser, torpor, or knockout item is defined
anywhere in the document set. The Cyclops would drag the full thirteen-state job machine
into P3; the Minotaur is explicitly not the first code task.

**Outcome.** The Gameplay Systems Addendum Part H **approves Giant Mountain Goat** with a
full spec matching this reasoning, including Trust taming for the same stated reason. No
revision needed. Entry retained to show the reasoning was independent.

---

## D-003 — Granite weight and stack

**Date:** 2026-08-18 · **Conflict:** C-19 · **Status:** WORKING

**Question.** Granite is a locked tag and the sole input to the Granite Reinforcement Kit,
but neither Resources revision — nor the Addendum — assigns it a weight or stack.

**Decision.** **0.50 weight / stack 100**, carried in the Data Asset with
`status: NOT APPROVED` so it surfaces in the P2-005 milestone report rather than hardening
silently.

**Why.** Heavier than Stone (0.40) so Granite hauling is a deliberate logistics cost in
Highrock, which is the district's whole identity. Stack 100 matches Stone and Metal Ore.

**Reversal cost.** Trivial — one Data Asset field. Balance implications for P4 hauling only.

**Closes when** the product owner approves a value.

---

## D-004 — Upper Ember tag namespace

**Date:** 2026-08-18 · **Conflict:** C-24 · **Status:** WORKING

**Question.** The Implementation Pack §14 lists `District.DH.UpperEmber` under Districts.
The DH bible §50 stable-ID register and the Master Handoff both say
`Environment.DH.UpperEmber`.

**Decision.** **`Environment.DH.UpperEmber`.**

**Why.** The DH district registry lists exactly **seven** districts and Upper Ember is not
among them. It is a protected thermal sub-environment inside Crown Summit, whose sector is
CM6 Drakefire Upper Scar. Registering an eighth district would make the tag hierarchy
misdescribe the region's structure. Two of three sources agree, and the dissenting one is
the operational pack, which ranks below the regional bible.

**Reversal cost.** **Rises sharply after saves exist.** Gameplay tags are persistent
identifiers. Cheap to change during P0-005, expensive once regional state records
reference it.

**Closes when** the product owner or `gameplay_tags.yaml` confirms the namespace.

---

## D-005 — Copy A of the Resources bible is still authoritative for what Copy B dropped

**Date:** 2026-08-18 · **Conflict:** C-20 · **Status:** WORKING — **highest priority**

**Question.** The document register says the July revision is "Superseded — retain only for
the 3 restored items." Is that safe to follow literally?

**Decision.** **No.** Treat Copy A as authoritative wherever Copy B is silent. Both
revisions are committed under `SourceDocuments/` with explicit filenames so the distinction
lives in the repo rather than in someone's memory.

**Why.** Copy B is not a corrected Copy A — it is a shorter rewrite that added the metal
cost pass and **dropped numeric tables.** Eight provisions treated as LOCKED or active
downstream exist numerically only in Copy A, including the **tool bias multipliers that
P1-005 explicitly tests** and the **spoil durations required to populate
`FMRItemInstance.SpoilAtUtc`.** Following the register literally means P1 ships with a
tested-as-locked value whose authoritative source does not contain it.

Independent corroboration: the Addendum's progression design lands the Weight cap at
exactly 350 (base 100 + 25 × +10), matching Copy A's stated 200–350 range that Copy B
dropped.

**Reversal cost.** None — this is a documentation correction, not a gameplay change.

**Closes when** the register is amended to *"Superseded for values Copy B restates;
authoritative for numeric detail Copy B omits."*

**Also required:** add the four node-tier multipliers (rare/secondary chance and per-tier
respawn) to `tuning/resource_defaults.yaml` before P1-005.

---

## D-006 — Seeds do not spoil

**Date:** 2026-08-18 · **Conflict:** part of C-20 · **Status:** WORKING

**Question.** Copy B marks Seeds as spoiling. Copy A marks them as non-spoiling and names
them explicitly among non-spoiling items. Which is intended?

**Decision.** **Keep Seeds non-spoiling**, as a deliberate documented deviation from Copy B.

**Why.** Copy B flipped Seeds to spoiling **while simultaneously raising the stack from 100
to 300.** Stockpiling three times more of something that now rots is internally incoherent,
and neither revision's farming section states any seed shelf life. This reads as an editing
slip rather than a balance decision.

**Reversal cost.** One boolean in a Data Asset.

**Closes when** the product owner rules. Flagged rather than silently applied, per §0.2.

---

## D-007 — `AMRResourceNode` is an on-demand proxy, not one actor per node

**Date:** 2026-08-18 · **Conflict:** C-27 · **Status:** WORKING

**Question.** The Resources bible §22 mandates instanced foliage/meshes with a harvest proxy
created only when interaction requires it. The Implementation Pack presents
`AMRResourceNode` as a plain Actor per node. Which shape?

**Decision.** `AMRResourceNode` **is** the on-demand proxy over an instanced
representation.

**Why.** It is the only reading that satisfies "no per-node Tick," the DH bible's "pooled or
instanced presentation for high-count nodes," and VS1 streaming budgets at the same time.
An actor per node across a 6–8 km² district with the specified node densities is not
viable.

**Reversal cost.** **High after P1-005.** This is a foundational architecture choice, not a
tuning value.

**Closes when** reviewed at the P1 gate.

---

## D-008 — `ChannelResistance` ships as `DamageTakenMultiplier`

**Date:** 2026-08-18 · **Conflict:** C-28 · **Status:** WORKING

**Question.** In the Addendum a `ChannelResistance` of 2.20 means the target takes **more**
than double damage. The name inverts the conventional meaning.

**Decision.** Name the struct field **`DamageTakenMultiplier`** regardless of the
document's wording. Keep the document's *values* exactly.

**Why.** With a 0.25–2.50 clamp, both interpretations read as plausible to someone
implementing from the table. Getting it backwards makes Trolls fireproof and Masonry
flammable, and it would pass a naive unit test written from the same misreading. The rename
costs nothing and removes the failure mode.

**Reversal cost.** None — semantics and values are unchanged.

---

## D-009 — Highrock uses the bible's elevation band, not the map's

**Date:** 2026-08-18 · **Conflict:** V-02 · **Status:** WORKING

**Question.** The Highrock master map places the district at 900–2,100 m; the bible assigns
Highrock to DH-E3, 650–1,150 m. The Addendum flags this as blocking P4.

**Decision.** Use the bible's **DH-E3 650–1,150 m.** Recommend downgrading V-02 from
blocking to a caption correction.

**Why.** The Visual Authority Rule already states images are "not exact heightmaps, GIS
data, final measurements, or code specifications." The written band therefore wins by
existing rule — no new ruling is required, which is what the Addendum does anyway while
still marking itself blocked.

**Reversal cost.** Moderate. It changes Highrock's thermal calibration and quarry feel.

**Closes when** the map caption is corrected or the product owner rules otherwise.

---

## D-010 — The global authority stack governs, not the pack's local list

**Date:** 2026-08-18 · **Status:** WORKING

**Question.** The Implementation Pack states its own authority order as DH Bible → the pack
→ newest approved user correction → regional specs → visuals → older drafts. That omits the
Master Vision Bible entirely and ranks **product-owner corrections below the pack.**

**Decision.** The global stack governs: product-owner instruction → Master Vision v1.2 →
global system bibles → DH v1.1 → the pack. Read the pack's list as scoped narrowly to "pack
versus DH bible."

**Why.** Master Vision §0.1 and the Master Handoff both put product-owner instruction at
rank 1. Under the pack's literal ordering, a direct instruction from the product owner would
be outranked by a document the product owner commissioned — plainly not the intent.

**Reversal cost.** None.

---

## D-011 — Proposed new P1 tickets for the Addendum's systems

**Date:** 2026-08-18 · **Conflict:** C-25 · **Status:** PROPOSED, needs approval

**Question.** The Addendum Part I.5 assigns Progression, Combat, Temperature, and Armor
recipes to **P1**. The pack's P1 is eight tickets with no combat, armor, temperature, or XP
ticket, and its gate reads "join, move, survive, interact, harvest, craft, store, die,
respawn, reconnect."

**Decision (proposed, not acted on).** Add **P1-009 progression · P1-010 combat ·
P1-011 temperature · P1-012 armor** and extend the P1 acceptance gate accordingly.

**Why.** Stuffing four systems into existing tickets would blur what the P1 gate actually
proved, which is the one thing the gate exists to state precisely. New tickets keep the gate
honest.

**Closes when** the product owner approves the ticket additions or rules the Addendum
mapping aspirational.

---

## D-012 — Repository bootstrap rather than audit

**Date:** 2026-08-18 · **Status:** WORKING

**Question.** P0-001 is a read-only audit of an existing repository, and `modules.yaml`
instructs mapping onto "the existing repository rather than creating duplicate modules."
The repository is empty — zero branches, zero commits, zero files, confirmed via
`git ls-remote` and the GitHub API.

**Decision.** P0-001's finding **is** "greenfield." Report it as the audit result rather
than treating the ticket as unsatisfiable, and read P0 as bootstrap.

**Why.** The audit's purpose is to prevent duplicate architecture and surface conflicts with
existing code. With no existing code, both are satisfied trivially and the finding is itself
the deliverable. This is the easy case: no legacy conflicts, no reuse matrix to negotiate.

**Open question for the product owner.** Every bible assumes an existing UE5 C++ project
with modules, plugins, and targets. **If that project exists somewhere unreachable — another
repo, a workstation, Perforce — it must be identified before bootstrap**, or the structure
built here will later need reconciling with it.

---

## D-013 — Re-extract the Gameplay Systems Addendum with MacRoman decoding

**Date:** 2026-08-20 · **Status:** DONE, reversible

**Question.** The committed `GameplaySystemsAddendum.extracted.md` contained 129 corrupted
characters — `§` rendered as `ÂS.`, `°C` as `Â degC`, em dashes as `Ã`, curly quotes as `Ã`,
`façades` as `faÂades`. The earlier extraction pipeline decoded the PDF's text strings as
Latin-1 and an intermediate cleanup replaced some of the resulting glyphs with ASCII
approximations, compounding the damage.

**Decision.** Re-extract from the original PDF using the encoding the file actually declares.
Every font in the document specifies `/Encoding /MacRomanEncoding`; decoding the unescaped string
bytes as `mac_roman` produces correct text with **zero** replacement characters.

**Verification before replacing the committed file.** Token-level comparison of old versus new:
**all 1,111 numbers preserved identically**, and the only word-frequency difference is the five
occurrences of the corrupt token `degc`, now correctly `°C`. No content was lost.

**Why it mattered.** This file is the searchable canon for six systems that exist in no other
document — progression, weapon damage, armour, temperature thresholds, resistances and siege.
Temperature thresholds are stated in degrees Celsius, and every one of them was corrupted. A
grep for `°C` returned nothing.

**Reversal cost.** None. The original PDF is unchanged and the extraction is reproducible.

---

## D-014 — Commit the global bibles' embedded images as approved visual references

**Date:** 2026-08-20 · **Status:** DONE, reversible

**Question.** Only the DH Surface Bible's 61 images had ever been extracted. Five other documents
carry images — Global Building Parts 1 and 2 (13), Global Resources (11), Master Vision (3) — none
of which had been extracted or read. Should they be committed, given they total 67 MB?

**Decision.** Commit all 27 at full resolution under `VisualAtlas/GlobalBuilding/`,
`VisualAtlas/GlobalResources/` and `VisualAtlas/World/`, with descriptive filenames, and record
their content in a new `12_APPROVED_SHEETS_FINDINGS.md`.

**Why.** They are not decoration. The thirteen Global Building sheets are the approved
piece-by-piece visual registry for the **entire** building system, and they carry dimensioned data
that exists nowhere in writing — ramp angles (18°/26°/34°), gate clearances, span recommendations,
specialized storage percentages, the Granite kit recipe, an eight-component damage model, and the
support-state feedback colours. The Master Vision images are the authoritative world map. Leaving
them inside `.docx` files meant nobody on the team could see them without opening Word, and no
Claude session could read them at all.

No image tooling (PIL, ImageMagick) exists in this environment, so recompression was not possible;
full resolution was the only option. The repository grows to ~90 MB, which is unremarkable for a
design-authority repo and well inside GitHub's limits.

**Reversal cost.** Low. Deleting the directories loses nothing — the originals remain in the
source `.docx` files, which the README already names as authoritative for embedded images.

---

## D-015 — Correct the second pass's "nothing structural" claim rather than quietly rewriting it

**Date:** 2026-08-20 · **Status:** DONE

**Question.** `11_VISUAL_ATLAS_FINDINGS.md` §9 previously asserted that the 33 unread sheets held
"nothing structural — every taxonomy, legend, and scale in the atlas has now been captured from at
least one sheet of each type," and recommended deferring them to their phases. Reading them showed
that was wrong: they carry a five-category salvage system, terrain-grade and access-class scales,
four incompatible elevation schemes, a six-event dynamic-environment panel, turret buffer
distances, creature movement classes, footprints in metres and hectares, and the corpus's only
region-scale bar.

**Decision.** State the error explicitly in §9, name the faulty reasoning, and keep the corrected
claim next to it — rather than silently replacing the sentence.

**Why.** The register's value depends on being able to trust what it says has been checked. A
reader who acted on "nothing structural" would have deferred sheets that gate P2 and P3 decisions.
The reasoning error is worth recording too: the assumption was that a per-district variant of a
characterised sheet type contains variant data. Two sheets of the same type routinely disagree —
which is how C-63, C-68, C-72 and C-73 were found.

**Reversal cost.** None.
