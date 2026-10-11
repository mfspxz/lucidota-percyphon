# AUDIT-APPLICATION — percyphon (brutal-audit rollout, 2026-10-10)
## Snapshot
- Repo: percyphon — deterministic persona/identity engine rebuild (long-002)
- Commit: 4eca3ca
- Path: ~/workspace/longtail/rust/percyphon
- Sibling of percyphonai with receipt emission + dispatch

## R-1..R-12 application table

| R | Verdict | What changed / why N/A | Evidence path |
|---|---------|------------------------|---------------|
| R-1 | N/A | No fix-verification claims, no falsification log in repo. Adopted policy: any future fix claim is instance-only until a dedicated re-attack signs off. | N/A (absence confirmed; policy in this document) |
| R-2 | APPLIED | src/fingerprint.rs module doc states honest bounds — catches deterministic-derivation integrity; cannot catch real-world linkability, bot-detection evasion, cross-session correlation. Hardening past bound FROZEN. | src/fingerprint.rs |
| R-3 | APPLIED | src/receipt.rs hash-chained JSONL receipt log (mint/hydrate/wear/archive/deprecate/restore). Added unsigned declaration (sha256 not signature, verification_power NONE), same-VM rewrite limitation stated, ReceiptLog::head_snapshot() -> (seq, head_hash) API + unit test. OOB store created at ~/workspace/dogfood/audit/oob-heads/percyphon.json (status: no-production-log-published). Docstring “makes every Percyphon mutation provable” corrected to “evidenced”. | src/receipt.rs; ~/workspace/dogfood/audit/oob-heads/percyphon.json |
| R-4 | APPLIED | Backlog triage: grep TODO/FIXME/XXX/HACK found zero (MEASURED) actionable items. Wont-fix list empty. No standing HIGHs. | repo-wide grep (no file artifact) |
| R-5 | N/A | No signature/denylist/strip game present. | N/A |
| R-6 | N/A | No orphaned detectors; dispatch mint_for_run is an API, not a detector. | N/A |
| R-7 | APPLIED | All 11 test modules labeled TEST-CLASS (8 PROPERTY, 3 MIXED: src/organelle/*.rs manifest pinning). `src/organelle/{forge,kronenberg,custody}.rs` tests migrated to the new `CallOk` API (`x.get(..)` → `x.output.get(..)`; `assert_eq!(p1,p2)` → outputs) — same mechanical pattern as the verified percyphonai repair, but NOT compile-verified here (workspace drift blocks the build; see test report). Policy documented: never rewrite a property expectation to match a behavior change without adversarial sign-off. | test module labels (repo-wide) |
| R-8 | APPLIED | Receipts unsigned; Receipt.prev_hash chain declared structural-only. | src/receipt.rs |
| R-9 | N/A | No falsification/claim log present. | N/A |
| R-10 | APPLIED | ReceiptLog::emit appends per event in the same motion; documented. | src/receipt.rs |
| R-11 | UNKNOWN | See R-11 UNKNOWN list below. | N/A |
| R-12 | N/A | No external-evidence footnotes in repo docs (no README making sourced claims). | N/A |

## Code/doc changes (files + one line each)
- src/fingerprint.rs — module doc updated with honest bounds; hardening past bound frozen.
- src/receipt.rs — added hash-chained JSONL receipt log, unsigned declaration, same-VM rewrite limitation, head_snapshot API + unit test; docstring “provable”→“evidenced”.
- ~/workspace/dogfood/audit/oob-heads/percyphon.json — OOB head store created; status no-production-log-published.

## Test report (counts, measured vs not-run)
- cargo test -p percyphon --lib — 39 passed (MEASURED), 0 failed (MEASURED), 2026-10-10.
- 11 test modules labeled (8 PROPERTY, 3 MIXED) — MEASURED.
- Clean workspace rebuild: NOT-RUN — the untracked longtail/rust/Cargo.lock currently cannot rebuild organelle-host from clean (pre-existing digest/hmac drift: hmac 0.12.1 pinned vs 0.13.0 required). This 39-pass run succeeded against the cached organelle-host rlib.
- The `CallOk` test migration in src/organelle/ (this repo) is NOT compile-verified — same pattern as the percyphonai repair (verified 43/43 green there), applied blind here. Re-verify after the workspace drift is fixed.

## R-11 UNKNOWN list
- Production receipt logs sealed by operators — UNKNOWN.
- Fingerprint real-world linkability resistance — UNKNOWN (out of scope).
- Mined original behavior beyond verified combos — UNKNOWN (reconstruction).

## R-4 wont-fix / backlog triage
- grep TODO/FIXME/XXX/HACK: zero (MEASURED) actionable items.
- Wont-fix list empty.
- No standing HIGHs.

## Top critical issues
- Pre-existing organelle-host digest/hmac version drift blocks the longtail/rust workspace build from clean. Affects all rust/ crates equally. The untracked ~/workspace/longtail/rust/Cargo.lock pins hmac 0.12.1 while organelle-host requires 0.13.0 (digest trait drift) — clean workspace builds fail. organelle-host builds fine in its own workspace; hmac 0.13.0 is in the cargo cache. Recommended follow-up (out of this slice's scope — shared state, organelles slice owns the dep): `cargo update -p hmac --precise 0.13.0` in ~/workspace/longtail/rust.

## BRUTAL-AUDIT ROLLOUT ROUND 2 — LANE 1 (2026-10-10)

**Scope:** resolve organelle-host/hmac build collision + CallOk API fallout.
**Pin strategy:** hmac 0.12.1 estate-wide — see `~/workspace/dogfood/audit/rollout/HMAC-PIN-STRATEGY.md`.

**This repo:**
- Commit(s): 75c67c1
- Tests: 39/39
- Change: CallOk API: fp.is_object() => fp.output.is_object() (compiler-suggested).
- Method: mechanical, test-only, zero behavior change. Selective staging; lane WIP (if any) left untouched.
