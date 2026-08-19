# TEST REPORTS

One file per milestone handoff, named `<milestone_id>_<date_utc>.md` — for example
`P1-002_2026-09-04.md`.

**No milestone is complete without a report here.** A report is how a gate is claimed, and
it is the only acceptable form of "this works."

## Required fields

Every report carries all of these. A field with nothing to say says "none" — it is never
omitted.

```yaml
milestone_id:
build_id:
git_commit:
date_utc:
authority_sections:        # exact bible/pack sections the work implements
changed_files:
editor_actions:
commands_run:
tests_passed:
tests_failed:
performance:
  server_fps:
  game_thread_ms:
  server_thread_ms:
  replication_ms:
  memory_mb:
build_artifact:
screenshots:
asset_provenance_changes:
known_limitations:
user_playtest_questions:   # answerable by playing, not by reading code
next_gate:
blocking_decisions:
```

## Playtest handoff requirements

A report is not a handoff on its own. The handoff also needs:

- A runnable packaged build, **or** exact editor / server / client launch commands
- Build ID and source commit
- Save compatibility note — does this wipe saves, migrate them, or neither?
- Controls and the test scenario to run
- Known limitations, stated plainly
- Screenshots or a short capture
- Focused questions the product owner can answer **by playing**

## Two rules that reports exist to enforce

> **No false performance claims.** The ~80-player target is never declared achieved from an
> empty map, a synthetic actor count alone, or a short editor session. Report representative
> structures, inventories, creatures, combat, resource interactions, streaming, saving, and
> network traffic — or report that you did not test them.

> **A feature is not complete because it compiles**, and not complete because it works for
> one player in the editor. It must work with two players, dedicated-server authority,
> reconnect, and server restart. If a report cannot say that, the gate is not passed.

## Performance stages

2 → 8 → 20 → 40 → 80 clients. Real clients where possible; validated simulated load only for
the part it accurately represents. State which was used.
