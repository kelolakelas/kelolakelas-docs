# KEL-258: Academic Rust public catalog and class configuration reads

**Implemented for local parity:** [Academic Rust PR #4](https://github.com/kelolakelas/kelolakelas-academic-service-rust/pull/4) merged as `37c2e88c689ed0d9af67d314a0f22a2b1de309ad`. The squash is reachable from `origin/main` and has the same content as the measured PR head `b58ed37fdafe9a0d408953a7c16c3ddafbae5855` (recorded as a `content-equivalent-squash` head transition in run 154). Go Academic oracle: `b5b197a062971e165b73ff9163ca4483514251ac`. Gateway Rust stayed unchanged at `c5476520c6276609e24a82caf6f72d5c75885f8b`, including `ops/local/inventory.json`.

## What changed

- New `academic-server` binary (`src/main.rs`, `src/http.rs`, `src/routes.rs`). It is configured only through the existing Go Academic environment keys and serves `/health`, `/ready` and eight read-only routes:
  - public: `GET /api/v1/catalog/classes`, `GET /api/v1/catalog/classes/{id}`, `GET /api/v1/catalog/classes/{id}/reviews`;
  - protected: `GET /api/v1/categories`, `GET /api/v1/classes`, `GET /api/v1/classes/{id}`, `GET /api/v1/classes/{id}/schedules`, `GET /api/v1/schedules`.
- `src/catalog_store.rs`, `src/config_store.rs`, `src/query.rs`: SELECT-only, tenant- and user-scoped queries. The public catalog applies the Identity catalog policy and hides unpublished or hidden classes. Pagination, search and catalog filters are validated before any query.
- `src/rpc.rs`: Identity gRPC for catalog policy, tenant info and `class:read` / `schedule:read` permission checks. A policy or permission failure, outage or timeout fails closed, as in Go. `/ready` reports `identity_grpc` `unavailable` with `503`.
- `ops/local/launcher`: input-only `leaf-inputs --issue 258` record (`kel.leaf-inputs/v1`) naming exactly the eight contract IDs. Never run it on the host.
- No migrations, DDL or DML. The Rust service writes nothing.

## What the sandbox measured

Run 154 (plan `5f4e5dc0901f341e7ee161b0f859c905b06e9470de3723c2a282252ca168b6e0`, capture `leaf-parity-live-b1ded9cf15eb4a57b8a4655ad6a3ed01`, `contract-ledger.json` SHA-256 `79c1d8006bc81bc24cc2474d5503ce3d0346452f48f7da2269361b4c0de0fcc3`) built Go and Rust in the no-egress sandbox and compared them against separately reset fresh and migrated legacy fixtures (two tenants, group and private classes).

- 16/16 ledger rows PASS: 8 contract IDs x fresh/legacy, 10–20 scenarios each (hidden/visible, protected scope, cross-tenant, denied permission, Identity outage and timeout, invalid input). Each row records the Go and Rust SHA, fixture, expected and actual responses.
- `/ready`: 16 captures (fresh/legacy x Go/Rust x open/closed/unavailable/timeout) are typed-equal: open/closed `200`, unavailable/timeout `503`. The readiness case is derived from those captures.
- SQL, Redis and sink digests are unchanged before and after every phase: the reads mutate nothing.
- Perf (DB-side statement count, 20 samples per scenario): Rust never issues more statements than Go (worst delta 0; for example public catalog 4 → 3, class detail 3 → 1). The largest p95 increase is +2.41 ms on the local fixture (public catalog and class schedules, about 4 → 6 ms).
- Teardown left no containers or networks. The merge hook ran an independent deferred validation of the same head, which finished `READY`.

A browser smoke on the real local stack (stack `8ab2d4c238a2`) switched only Academic Go → Rust → Go behind the same Gateway and Next.js URLs. Catalog, saved class detail and schedules returned `200`, and the class editor rendered the saved schedule in every phase.

## Gate lineage

Local checks on the final tree: `cargo fmt --all -- --check`, Clippy `-D warnings`, `cargo check`, `cargo test` (6 tests) and `cargo build --locked`. Linux `gate` and macOS `gate-macos` passed on the exact PR head, and the post-merge `main` run for `37c2e88` passed. To reproduce, an operator runs `kel_execution_collect.py refresh --run N --issue 258`, then `prove`.

## Not claimed

Academic writes, the remaining Academic routes and workers, a Gateway upstream switch outside the local stack, production deployment and load behaviour are not covered. The Go Academic service stays the deployed implementation.
