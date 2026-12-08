# KEL-247 measured differential harness (corrective follow-up)

**Implemented:** Gateway Rust [PR #5](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/5), squash `9ec1e22342c1c01adbd701235619e13377bcac0a`, merged into `main` and reachable from `origin/main` (`merge-base --is-ancestor` PASS). Follow-up to PR #4 (`4ab2ee6`), which is retained as history, not replayed. Go, SQL migrations and web source are unchanged (4 files: `ops/local/harness.py`, `ops/local/launcher`, `ops/local/test_harness.py`, `tests/local_fixture.rs`; +414/−166).

## Why a follow-up was needed

PR #4's launcher supplied expected/actual observations itself from a single measured baseline and asserted PASS without executing the comparator on real captures (assertion-only proof). The corrective removes every observation-supplying path: the candidate launcher now prints **input-only** drivers (`{"requests":[...]}`), the isolated collector executes them with reset-separated replays, and phase reports consume the collector's sealed receipt and comparator inputs. No live-count or copied-state fallback remains.

## Delivered surface

- `ops/local/launcher` declares the 7 fixed harness operations plus 14 scenario drivers (`harness-scenario-fresh`, `legacy`, `auth-failure`, `timeout`, `replay`, `state-transition`, `va`, `qris`, `card`, `callback-duplicate`, `callback-late`, `callback-out-of-order`, `provider-timeout`, `email`). Each driver prints only bounded loopback requests against fixture ports; the collector executes them and records measured observations independently. Later phases stay denied (`unsupported phase; no fallback`).
- `ops/local/harness.py` requires complete per-scenario evidence: every record carries `scenarioEvidence` for all 14 scenarios with `source`/`fixture` provenance and independent `expected`/`actual` captures (`captureId` c1 != c2, full 8-observable sets: status, headers, body, rpc, sql, redis, events, sink). Coverage rejects missing owner/evidence/version, duplicate IDs, malformed revisions, missing scenarios and same-capture pairs. `compare` diffs every scenario/observable with stable contract IDs.
- `phase_report` consumes only sealed collector evidence: a root-owned read-only receipt (`kel.collector-state/v1`, 64-hex `planHash`, expected/actual sql/redis/sink digests) plus the unique positive sealed comparator input; negative-control inputs are never mistaken for the measured golden.
- `tests/local_fixture.rs` wires the 15 Python comparator regressions through `cargo test` (`python_comparator_regressions`), so the locked `cargo test` gate enforces them.

## Observed validation

- Local locked gates on the shipped tree: `cargo fmt --check`, `clippy -D warnings`, `check`, `test`, `build` PASS; `test_harness.py` 15/15 OK (equal PASS, corrupt-golden FAIL with `body` diff, missing owner/evidence rejected, every observable compared, scenario gaps/duplicates rejected, label-only records rejected, same-capture rejected, scenario corruption reported with stable ID `timeout/status`, invalid revision rejected); `git diff --check` PASS.
- PR CI on the proven head `c809170` ([run 48116191213](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/actions/runs/48116191213)): Linux `gate` and `gate-macos` both passed; `mergeable_state` was clean; squash-merged with `expectedHeadSha` guard.
- Post-merge `main` CI ([run 48124682574](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/actions/runs/48124682574)): required check `gate` **success** (branch protection requires only `gate`); `gate-macos` was **cancelled** by runner infrastructure after the merge commit, not by a code failure. No code change is owed for it.
- Sanctioned `refresh`/`prove` on run-144/issue-247 bound to the shipped sources (base `5087728`, head `c809170`): `execution-evidence.json` planHash `c0478ad565cc85ba0bf6d7f88cc03fe0df0149689cfad3ef79986a3bc42bd2ea`, 11 cases — `go-vs-go` PASS, `corrupt-golden` EXPECTED_REJECTION, `missing-coverage` EXPECTED_REJECTION, `sql`/`redis`/`sink` PASS, AC-1..AC-5 PASS — with 55+ proof artifacts.
- Measured captures: a 60-file sealed directory holds 56 reset-separated captures (14 scenarios x 2 cycles x before/after, all `captureId` distinct per pair), `measured-state-receipt.json` (expected == actual aggregate digests), `measured-comparator-controls.json` (trusted positive PASS plus negative controls through the real comparator), `observations.json` and `sandbox-journal.json` (isolated `kel247-sandbox-*` containers, cleaned after run). Captures record full row snapshots (tables plus `schema_migrations` ledger versions), RPC health/tenant probes, Redis key scans with wall-clock windows, and loopback sink bodies — not hash-only labels.

Evidence lives outside Git under run-144 `execution-evidence.json`, `harness-proof-*.json` and `harness-live-*`; no credentials, DB dumps or provider payloads are copied here.

## Remaining limits (not parity, no scope deferral approved)

- Both differential sides are Go on identical fixtures; there is still **no Rust business server peer** (unit-test `rustSha` values are synthetic placeholders, never runtime proof).
- Snapshots show post-reset empty tables with ledger versions `1790900007` (academic) and `20261006000000` (billing); they prove reset isolation and schema position, not business row semantics.
- The sink digest is a trusted loopback response, not a measured email/payment event count or signed-callback verification against a live provider.
- No live Duitku/Resend sandbox, controllable clock, or mixed/all-Rust mode is delivered here.

## Current-state correction

The KEL-244 bootstrap paragraph stays valid for the sandbox itself, but the claim that the harness surface was "collector-compatible observations" understated the defect: PR #4 never executed the comparator on measured captures. This follow-up replaces that surface — the launcher no longer supplies observations, and every acceptance statement above is backed by sealed captures plus genuine comparator controls. Local development, gaps, revision snapshot and evidence index now point at the merged corrective instead of the assertion-only inventory. No service API, production configuration or deployment behavior changed.
