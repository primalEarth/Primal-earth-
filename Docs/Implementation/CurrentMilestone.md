# CURRENT MILESTONE

**Last updated:** 2026-08-18
**Active phase:** P0 — Repository Audit and Bootstrap
**Active ticket:** P0-001 — read-only repository audit *(finding recorded, plan pending
approval)*
**Next gate:** P0 acceptance

---

## Where things actually stand

**No code has been written. No Unreal project exists yet.** What exists is the design
authority set, consolidated into this repository so that every team member — and every
Claude session — works from the same canon.

### P0-001 finding

The repository was **empty at bootstrap**: zero branches, zero commits, zero tracked files.
Verified three ways — `git ls-remote origin` returning no refs with exit 0, the GitHub API
`list_branches` returning an empty array (not a 403 or 404), and a local clone containing
only `.git`.

This is the answer to the audit, not a failure of it. See `DecisionLog.md` **D-012**.

**Consequence:** P0 is **bootstrap**, not audit-and-reconcile. There is no existing
architecture to map onto, no duplicate-module risk, and no reuse/conflict matrix to
negotiate. That is the favourable case.

**Open question blocking full commitment to bootstrap:** every bible assumes an existing
UE5 C++ project with modules, plugins, and build targets. If that project exists somewhere
this session cannot reach — another repository, a workstation, Perforce — it must be
identified **before** structure is created here.

---

## Environment blocker — reported per the pack's §3 format

| Field | Detail |
|---|---|
| **Missing capability** | Unreal Engine 5, Blender, and GPU access |
| **Exact tasks affected** | P0-002 build target verification · P0-003 editor automation verification · P0-006 validation map creation · every ticket marked "Unreal Editor operation required" · all cooking, packaging, and playable-build delivery |
| **Attempted** | Environment inspection of the session container |
| **Result** | This session runs in a remote cloud container with no Unreal installation, no DCC tooling, and no GPU |
| **Fallback path** | All C++ source, module definitions, Data Asset schemas, gameplay tag registries, tuning files, automation test scaffolding, editor utility scripts, and documentation can be authored here and are gate-relevant work. Editor-dependent verification must run on a workstation with UE5 installed |
| **Work continuing meanwhile** | Design authority consolidation (this commit), P0-004 authority and status files, conflict and decision registers, and the P0 implementation plan |

Per Master Vision §7.3 this is a genuine hardware/tooling blocker, not a delegation of
production work. It is named rather than worked around silently.

---

## Document set status — complete as of 2026-08-19

Every global system bible, the regional bible, and the operational pack are now in the
repository, with full text under `SourceDocuments/`. **The Global Building & Structure Design
Bible arrived complete on 2026-08-19**, which closes the last blocking document gap: P2-001,
P2-003, and P3-005 no longer depend on unsupplied recipes.

**The 62 DH visual atlas maps are now committed** to
`Docs/DesignAuthority/VisualAtlas/DwarvenHighlands/`, and several are labeled **Phase 2A /
Phase 2D** — they are pieces of the **Surface Production Specification** previously listed as
missing. They carry production data absent from every written document. Extracted findings and
the nine conflicts they raise are in `11_VISUAL_ATLAS_FINDINGS.md`.

**Still never supplied**, each affecting a later phase rather than the active one: a *written*
Surface Production Specification Parts 1–4 (the overlays cover much of it; **P** in the route
codes is still undecoded) · the Siege and Automated Defenses bible (largely superseded by
Addendum Part G, P4+) · the Crown Summit Build-Zone and PvP visual (DH-CR-012, written rules
govern) · the Implementation Pack's 26 companion YAML files (content reproduced in its docx) ·
race bibles for the five unspecified races (C-05).

---

## Immediate next steps, in order

1. **Product owner reviews this commit** and the conflict register.
2. **Resolve C-20** — amend the Resources bible register so the tool-bias table that P1-005
   tests has an authoritative source. This is the single highest-value ruling available.
3. **Resolve C-24** — the Upper Ember tag namespace, before P0-005 creates gameplay tags.
   Cheap now, expensive after saves exist.
4. **Confirm C-03** — whether a DH Surface Bible v1.2 exists.
5. **Confirm the UE5 project situation** — greenfield here, or an existing project elsewhere.
6. **Decide C-25** — whether P1 gains tickets P1-009 through P1-012 for the Addendum's
   progression, combat, temperature, and armor systems.
7. **Settle C-33 and C-35** before P2-005 — the Spike Barricade recipe disagreement and the
   Addendum-only Reinforced Gate. Neither blocks earlier P2 tickets.
8. **Rule on C-36 before P3-006** — eight resources appear on approved maps but not in the
   locked registry, including Silver on three maps with its own eligibility mechanic. Resource
   distribution cannot be placed correctly until this is approved or struck.
9. **Rule on C-40 before any thermal calibration** — the district maps use a local five-band
   absolute elevation key with a 900 m valley floor while the written bands are 0–2,300 m
   region-relative. One ruling covers all districts; this also supersedes the earlier V-02
   recommendation.
10. **Approve the P0 plan**, then execute P0-004 through P0-006 as far as this environment
    allows.

---

## Ready to write, not yet written

Pending approval of the P0 plan:

- `Docs/DesignAuthority/DwarvenHighlandsAuthority.md` — expanded regional authority record
  *(stub committed)*
- `Source/MRCore` … `Source/MRTests` module skeletons with `Build.cs`
- Gameplay tag registry (`Config/DefaultGameplayTags.ini`)
- `FMRStableId`, `FMRRegionLocalTransform`, `FMRItemInstance` and the transaction structs
- `UMRProgressionSettings`, `UMRCombatSettings`, `UMRMovementSettings`, `UMRVitalsSettings`,
  `UMRTemperatureSettings`, `UMRFallDamageSettings`, `UMRSwimSettings`
- Automation test scaffolding for stable ID serialization and region-local transform round
  trip
- `Tools/ClaudeAutomation` workspace for editor launch, asset import, validation,
  screenshots, cooking, packaging, and test orchestration

---

## Gate reminders

> **A feature is not complete because it compiles.** It must work with two players,
> dedicated-server authority, reconnect, and server restart before becoming a foundation for
> more content.

> **No false performance claims.** The ~80-player target is never declared achieved from an
> empty map, a synthetic actor count, or a short editor session.

> **Never implement later-phase content before the preceding acceptance gate passes** unless
> the work is isolated, reversible, and does not delay the active gate.
