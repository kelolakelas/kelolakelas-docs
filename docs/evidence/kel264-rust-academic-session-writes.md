# KEL-264: Academic Rust reschedule, substitute tutor, attendance and report writes

[Academic Rust PR #8](https://github.com/kelolakelas/kelolakelas-academic-service-rust/pull/8) merged as `7f6ce4c0f0fcf9ea2aaf0d1efa09b4e72f9500d3` (measured head `a5828c4a446f3e2156022b79305219f5efd16a7c`, base `391fbdc6fdba3449dfcaf949ec1ffdf9879a0f48`). [Gateway Rust PR #15](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/15) merged as `97d2493a8490e00620debd2a20f99800a1ddb932` (measured head `dc6fb2ea8792f82e3f74edd8ff024fab0be5799a`, base `3005f056cabc92623cbec6ee49c9d342dc0ffe08`). The Go Academic oracle is `b5b197a062971e165b73ff9163ca4483514251ac`.

## What changed

- `src/session_writes.rs` (new) adds 12 write contracts: attendance create, by-session, bulk and update (`/api/v1/attendance*`), report create, update and soft delete (`/api/v1/reports*`), session soft delete, reschedule in body and path form, and substitute tutor (`/api/v1/sessions*`). The router is merged into the existing write router in `src/writes.rs`.
- Every handler runs in one PostgreSQL transaction on the writer pool. A reschedule marks the origin session `rescheduled` and inserts the replacement in the same transaction. A bulk attendance request is all-or-nothing: one invalid item returns 400 before any SQL, and a database failure rolls the whole batch back. An invalid time rolls back with 500, as in Go.
- Each operation is a single-statement write, so the Go-owned `parent_notification_outbox` triggers persist exactly one event intent per operation. Rust adds no top-level outbox INSERT, no DELETE statement (report and session deletes are soft deletes), no migration or DDL, and no worker.
- `Guard::TenantResourceDenyParent` in `src/ops_routes.rs` mirrors Go `RequirePermissionForTenantResourceDenyParent`. `src/gojson.rs` adds the Go DTO shapes, and `src/ops_store.rs` exposes its session, attendance and report preload SQL builders for the write responses.
- `ops/local/launcher leaf-inputs --issue 264` lists the 12 contract IDs. Outputs for earlier issues are unchanged.
- Gateway Rust `ops/local/inventory.{json,py}` adds `academicDirectContracts`, which lists the two routes Academic serves directly on `:8085` and the Gateway never proxies (`POST /api/v1/attendance/bulk`, `POST /api/v1/attendance/by-session`). The Gateway router is unchanged.

## Validation

- Run 158, final plan `ea7aea1a521fe78f4638ab61ac4e233720950e2c176a62048cc66de6e9f99554` on the committed heads, capture `leaf-parity-live-86858408a59a4c52bf7fe0852e849926`: `domainProof: true`, 24/24 ledger rows PASS (12 IDs x fresh/migrated legacy), teardown problems `[]`. Each row records Go/Rust/Gateway SHA, fixture, expected, actual and result. Cases include success, permission and parent deny, invalid JSON and validation, not found, cross-tenant, Identity unavailable and timeout, bulk rollback, invalid-time rollback and parallel requests.
- Concurrency cases are checked against the sealed Go variance spec `academic-write-variance-264.json` (v2, sha256 `c587a345...`), which was measured from Go arms and serial linearizations. In the final ledger, five rows (reschedule, by-session and bulk attendance under parallel requests) produced a concurrency outcome that differed from the Go arm of that run. Each lies in the sealed Go outcome set, so the comparator accepted it on that basis. All non-concurrent cases matched Go exactly.
- The merge gate re-ran the stack independently for each PR operation before its merge: academic PR #8 (generation `845209a7`, READY in 960 s) and Gateway PR #15 (generation `f1810fd6`, READY in 955 s). Two earlier attempts were rejected fail-closed and then re-run: the first academic attempt was killed 7.5 s after it started, before any container ran (exit -9), and one Gateway attempt hit a `docker container create` timeout under host load. Each retry started a fresh generation.
- Browser smoke `kel_e2e_stack.py academic-cutover 264 --run 158` (stack `687303d778944e3fa9ab134ebf76b9e6`): 7/7 checks true. It ran attendance, reschedule, substitute tutor and report create + edit across Go -> Rust -> Go on one stack, and DB state matched Go per epoch.
- Locally on the final tree, cargo fmt, Clippy (`-D warnings`), check, test and build passed: Academic 31 tests; Gateway 26 + 7 + 7 + 4 tests plus `ops/local` unittest 15 OK. Required `gate` (and `gate-macos`) passed on both PR heads and on post-merge `main`. No separate review session ran (owner decision).

## Limits

Local parity only: no production deployment or upstream switch, and Go remains the deployed implementation. The Academic session generation and reminder workers, the parent-notification outbox worker, enrollment checkout/lifecycle and the remaining deferred write contracts stay in Go.
