# dsh-memory-deletion-semantics

**A shared spec and test vectors for deletion semantics in local-first agent memory plugins.**

Motivation and full context: [deepseek-harness discussion #15410](https://github.com/deepseek-ai/deepseek-harness/discussions/15410) — two DSH memory plugins ([dsh-twin-memory](https://github.com/kabuda2004/dsh-twin-memory), [dsh-session-ledger](https://github.com/lishibin/dsh-session-ledger)) comparing deletion semantics and finding the same open problems: what happens to derived artifacts when original evidence is deleted, how to keep deleted content from resurfacing after index rebuilds, and how to reconcile immutable evidence with the user's right to remove their data.

**Status: draft skeleton — input wanted.**

## Core principle (from the discussion)

Immutability constrains the **agent/plugin**, never the **owner**. The machine never rewrites or deletes on its own; the human always can. Everything else in this spec follows from that line.

## The four primitives (draft)

| ID | Primitive | Meaning |
|---|---|---|
| D1 | **Retrieval-level tombstone** | Mark an event deleted; it disappears from retrieval immediately, but the original text stays on disk |
| D2 | **Logical retraction** | The event is excluded from *rebuilds*: derived artifacts must not re-materialize its content after a rebuild |
| D3 | **Physical purge** | Original bytes are destroyed. Anything derivable is rebuilt from what remains — the rebuild *is* the purge |
| D4 | **Deletion audit** | Deletion events are themselves append-only records (what was deleted, when, by whom: owner-only). Deletion leaves a trail, not a copy |

## The rebuild rule (draft)

> After a purge, nothing derived may contain content from the purged originals — neither through re-materialization nor through reindexing — unless that content is independently evidenced by surviving originals.

Open problem this rule exposes: artifacts that are *not* purely derivable (e.g. reviewed/distilled facts promoted from deleted originals) need explicit orphan handling. See spec §6.

## Test vectors

`test-vectors/vectors.json` is the first batch — each vector declares a setup (originals + derived artifacts), an action (one of D1–D3), and assertions per artifact. Plugins implement a small adapter and run the same vectors, so we can compare deletion behavior across plugins on identical scenarios.

## Scope guard

This repo only defines **generic semantics and test formats**. Plugin-internal designs stay in their own repositories.

## Links

- Context thread: [discussion #15410](https://github.com/deepseek-ai/deepseek-harness/discussions/15410)
- dsh-twin-memory: https://github.com/kabuda2004/dsh-twin-memory
- dsh-session-ledger: https://github.com/lishibin/dsh-session-ledger

## License

MIT