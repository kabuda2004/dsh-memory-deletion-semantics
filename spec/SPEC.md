# Deletion Semantics for Local-first Agent Memory Plugins (draft v0.1)

> Feedback period open. Discuss in [deepseek-harness #15410](https://github.com/deepseek-ai/deepseek-harness/discussions/15410) or open issues/PRs here.

## 1. Scope

This spec defines vocabulary, behavioral levels, and test-vector format for **deletion of memory content** in agent memory plugins that (a) keep original evidence locally, (b) maintain derived artifacts (indexes, facts, summaries), and (c) treat the owner as the sole deletion authority. It does not prescribe storage engines or plugin internals.

## 2. Definitions

- **Original evidence**: the append-only store of raw captured events. Never rewritten by the machine.
- **Derived artifact**: any data generated from originals (search indexes, projections, summaries, distilled facts, ledgers). Rebuildable from originals **unless explicitly marked non-derivable**.
- **Owner**: the human authority for the store. Only the owner may authorize deletion.
- **Machine**: the plugin/agent. May never initiate deletion of originals; may execute owner-authorized deletions and apply D1 automatically at ingestion time only for garbage (out of scope here).

## 3. Primitives

### D1 — Retrieval-level tombstone

- Effect: immediate disappearance from all retrieval surfaces.
- Original text remains on disk (still present in backups, exports).
- Reversibility: tombstone is itself removable by the owner.

### D2 — Logical retraction

- Effect: event content is excluded from any *rebuild* of derived artifacts.
- Original text remains; derived artifacts must not re-materialize it.
- Must be enforced deterministically at rebuild time (not by convention).

### D3 — Physical purge

- Effect: original bytes destroyed; derived artifacts rebuilt from remainder.
- Consequence (the **rebuild rule**, §4): no resurfacing.
- Irreversible by design; must require explicit owner authorization.

### D4 — Deletion audit

- Every D1/D2/D3 action writes an append-only audit record: scope, timestamp, primitive, authorizer.
- The audit trail must never contain the deleted content itself.

## 4. Rebuild rule

> After D3, no derived artifact may contain content from purged originals, via any path (reindex, projection regeneration, distillation), unless independently evidenced by surviving originals.

## 5. Non-derivable artifacts

Reviewed/distilled artifacts (e.g. promoted facts citing an original) may lose their evidence after a purge. Required behavior: flag as **orphaned** (e.g. evidence-missing status), never silently retain content, and surface the count to the owner. How much text an orphaned fact may retain is an open question (§7).

## 6. Residue matrix (draft)

| Deletion level | Retrieval | Indexes/projections | Non-derivable artifacts | Backups/exports | Audit |
|---|---|---|---|---|---|
| D1 tombstone | hidden | may retain | may retain | retain | record |
| D2 retraction | hidden | excluded on rebuild | excluded on rebuild | retain | record |
| D3 purge | gone | gone after rebuild | orphaned-flagged | out of scope (owner's copies) | record (no content) |

## 7. Open questions

1. How much text may a non-derivable artifact retain after its evidence is purged — flag only, or truncated reference, or full removal?
2. Should D1 tombstones expire (auto-purge after N days) or persist indefinitely?
3. Session-level deletion (a whole conversation) vs event-level: same primitives, different scoping?
4. How do backups interact with deletion rights (purge does not reach old backups — is that acceptable to disclose?).