# KEL-262: Academic Rust category, class, student and schedule writes

[Academic Rust PR #7](https://github.com/kelolakelas/kelolakelas-academic-service-rust/pull/7) merged as `391fbdc6fdba3449dfcaf949ec1ffdf9879a0f48` (measured head `4b7e4630d68cd2f3bb88aec789d32302be3ba575`, base `a4b9cbd5e61f9225b43ebde1a93b1fa4bb0d8fc6`). The Go Academic oracle is `b5b197a062971e165b73ff9163ca4483514251ac`; Gateway Rust stays at `3005f056cabc92623cbec6ee49c9d342dc0ffe08` (no change).

## What changed

- `src/writes.rs` and `src/schedule_writes.rs` add 19 write contracts. They cover category create/update/delete, class create/update/publish/delete, the class-with-category wizard (`POST /api/v1/classes/with-category`), permanent schedule and tutor replacement (PUT/PATCH), schedule delete, student create/update/delete and student notes. Each handler runs in one PostgreSQL transaction and mirrors the Go use case. The wizard claims its idempotency key with `INSERT ... ON CONFLICT DO NOTHING` plus `SELECT ... FOR UPDATE` and hashes the payload like Go `json.Marshal`. A replay returns the stored response; a different payload under the same key is rejected. Parse and database failures roll back.
- `src/gojson.rs` reproduces Go `encoding/json` decode-error messages. `src/rpc.rs` adds Identity `TenantService/ValidateTenantStatus` and `MembershipService/CheckActiveMembership`. `Guard::Require` in `src/ops_routes.rs` mirrors Go `RequirePermission`, which denies a parent token before the permission RPC.
- `src/main.rs` adds a separate lazily connected writer pool (max 25 connections). The existing read pool keeps `default_transaction_read_only=on`, so every earlier GET stays read-only at the database.
- `ops/local/launcher leaf-inputs --issue 262` lists the 19 contract IDs; outputs for earlier issues are byte-identical.
- No migration, DDL, worker or Gateway change. Rust writes the existing Go-owned schema. The schedule writes also move live enrollments to the new schedule (`enrollments.schedule_id`), as Go `TransferSchedule` does.

## Validation

- Run 157, final plan `fe8f6e1c3d32202a5ceb47c218a353cae0926c799718e24b52f8b3977c54a360` on the committed head, capture `leaf-parity-live-f8683c092e8941418989f3abc93a502c`: `domainProof: true`, 38/38 ledger rows PASS (19 IDs x fresh/migrated legacy). Each row records Go/Rust/Gateway SHA, fixture, expected, actual and result. Cases include success, permission and parent deny, invalid JSON, validation, not found, Identity unavailable and timeout, cross-tenant, replay, idempotency-key conflict, invalid-update rollback, foreign-key rollback and parallel requests.
- Concurrency cases are checked against a sealed Go variance spec (`academic-write-variance-262.json`, measured from seven Go arms). A candidate outcome must lie in the sealed Go outcome set, and the effect must happen exactly once. The winner order can differ from Go between runs.
- Negative controls on the comparator rejected an extra row on replay, a partial rollback, a duplicate under concurrency, a write to a non-granted table, a wrong DTO field, an outcome outside the sealed set, Go drift, and a tampered, missing or widened spec.
- The merge gate re-ran the stack independently (generation `41a92d9b`, READY in 897 s) before merge. A first attempt during heavy host load hit the measurement deadline and was rejected, which is expected fail-closed behaviour.
- Browser smoke `kel_e2e_stack.py academic-cutover 262 --run 157` (stack `82c04e0ca42347729eaca948ab558d2a`): 7/7 checks true. It ran a wizard (category + class + initial schedule), one edit and one publish across Go -> Rust -> Go on one stack, and DB state matched Go per epoch.
- Cargo fmt, Clippy, check, test (26 passed) and build passed locally. Required `gate` passed on the PR head and on post-merge `main`. No separate review session ran (owner decision).

## Limits

Local parity only: no production deployment or upstream switch. At this slice's delivery, enrollment checkout/lifecycle, reschedule and attendance writes, other deferred write contracts and all Rust workers stayed in Go. Later [session writes](kel264-rust-academic-session-writes.md) and [enrollment writes](kel263-rust-academic-enrollment-writes.md) narrow the local write parity gap; Go remains deployed.
