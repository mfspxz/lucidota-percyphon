# percyphon — organelle mapping decisions

Wave 3 (2026-10-10), corrected doctrine: decompose what the code ACTUALLY does.

This is the long-002 rebuild of Zackary's PALANTOUR `pt-percyphon` crate (via
the 32MB repomix pack; code-verified 2026-07-26), closing the 90%->100% gaps:
auto-mint dispatch, receipt emission, MCP stdio server. It is a *sibling* of
the percyphonai crate (SPEC-PERCY reconstruction, wave-27) — same engine
lineage, different rebuild. Both are migrated; the organelle names are
disambiguated (`percyphon-rs-*` here vs `percyphon-*` there), codons are
workspace-unique (`pg`/`pq`/`pv` here vs `pf`/`pk`/`pu` there).

The pre-staged skeleton made ONE organelle (`percyphon`/`pa`) exposing only
`generate` + `fingerprint` — a single facade ignoring the dispatch, receipt
log, store lifecycle, and Kronenberg borrowing. Three organelles instead.

## Capability units found (from src/*.rs + src/bin/*)

### `percyphon-rs-forge` (`pg`) — pure derivation, ReadOnly, Proven

| Unit | Source | Op |
|---|---|---|
| Deterministic 128-slot persona from (seed, index, env) | `engine::PersonaGenerator` | `generate` |
| Persona -> stealth fingerprint | `fingerprint::Fingerprint::from_persona` | `fingerprint` |

**Bespoke.** Same justification as percyphonai's forge: the derivation is the
product's core; the fingerprint is a pure projection of it. One organelle,
two ops, one indivisible core.

### `percyphon-rs-kronenberg` (`pq`) — identity decomposition, ReadOnly, Proven

| Unit | Source | Op |
|---|---|---|
| Copy-on-borrow composite (sources NEVER mutated) | `kronenberg::KronenbergEngine::wear` | `wear` |
| Drift detection | `kronenberg::KronenbergEngine::verify_link` | `verify_link` |

**Bespoke.** Same justification as percyphonai's kronenberg.

### `percyphon-rs-custody` (`pv`) — lifecycle + receipts + dispatch, Write, Candidate

| Unit | Source | Op |
|---|---|---|
| Generate + persist (idempotent) + mint receipt | custody `mint` | `mint` |
| Auto-mint dispatch: stable index from run_id (sha256->u32), idempotent per run | `dispatch::mint_for_run` | `mint_for_run` |
| Hydrate (REFUSES archived; integrity-checked) | `store::PersonaStore::hydrate` | `hydrate` |
| Lifecycle transition (Archived terminal) | `store::PersonaStore::set_state` | `set_state` |
| Deprecate a slot | `store::PersonaStore::deprecate_slot` | `deprecate_slot` |
| Retire to Valhalla | `store::PersonaStore::archive` | `archive` |
| Audited restore of a Valhalla snapshot | `store::PersonaStore::restore` | `restore` |
| Verify the receipt chain | `receipt::ReceiptLog::verify_chain` | `verify_receipts` (ReadOnly) |

**Bespoke.** Same ref checks as percyphonai's custody, with this variant's
differences recorded: the receipt log here is `ReceiptLog` (op/vuuid/detail
string receipts, hash-chained — still not `ref-ledger-append`, which has no
chain); `dispatch::mint_for_run` derives the index from the run_id (no
separate runs module); the store has an audited `restore` path Valhalla does
not have in percyphonai. The seed phrase is an input and never lands in a
receipt (detail carries index/env/wordlist_hash/actor only).

The capability name is shared with percyphonai's custody
(`percyphon.custody.write`) — same product trust domain; the codon (`pu` vs
`pv`) selects which store. Documented, not hidden.

### Deliberate exclusions

- `src/bin/cli.rs` and `src/bin/mcp.rs` — transport surfaces over the same
  three organelles; no independent capability.
- `wordlist.rs`, `epigenome.rs` — support modules, not independently callable units.

## Why three organelles, not one or eight

Same seams as percyphonai: pure derivation (stateless, Proven) vs. identity
decomposition (stateless, Proven, distinct identity capability) vs. custody
(stateful, Write, Candidate). The eight custody ops share one redb store +
one receipt log — one organelle.

## Reference-organelle check (all 12 considered, 3 seriously, none adopted)

- `ref-kv-store`: generic KV; the PersonaStore has lifecycle + integrity +
  Valhalla + audited-restore semantics. Bespoke.
- `ref-ledger-append`: plain append, no chain; the ReceiptLog is
  hash-chained. Bespoke.
- `ref-hash-seal`: seals one payload; this is a chained log. Bespoke.
- Others: no overlap.
- Verdict: genuinely bespoke. Nothing reinvented that already existed.

## Execution facts

- `pg`, `pq`: ReadOnly, Proven. No fs, no network, no secrets. Stateless:
  suspend = no-op, kill = drop. Envelopes: 1 cpu / 256 MB / 30 s.
- `pv`: Write (verify_receipts ReadOnly), Candidate, capability-gated.
  redb + JSONL under caller-supplied paths (`..` rejected); suspend =
  finish current op, kill = drop in-flight (redb rolls back; receipts
  append-only).
- Receipts: content-addressed sha256, chained; `verify_chain` green in tests
  for all three organelles.
