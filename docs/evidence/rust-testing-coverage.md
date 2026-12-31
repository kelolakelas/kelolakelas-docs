# Rust Backend Testing Coverage (Unit, Integration, E2E — Non-Duitku)

**Implemented and merged (`P-KEL-38`, `KEL-313`–`KEL-319`):** All five Rust backend repositories (`billing`, `identity`, `academic`, `chat`, `api-gateway`) plus `kelolakelas-infra` now run automated unit, database/Redis integration, and cross-service E2E checks in GitHub Actions without adding any new Cargo dependencies.

## Merged Pull Requests and CI Gates

| Issue | Repository | Pull Request | Merged `main` SHA | CI Jobs | Local Verified Counts |
|---|---|---|---|---|---|
| `KEL-313` | `kelolakelas-billing-service-rust` | [#18](https://github.com/kelolakelas/kelolakelas-billing-service-rust/pull/18) | `c4d10ead2616a1667d95604e9a02118ddf43dce6` | `CI/gate` (3m39s, Postgres 18), `CI/gate-macos` (1m23s) | 16 unit + 7 DB = 23/23 |
| `KEL-314` | `kelolakelas-identity-service-rust` | [#21](https://github.com/kelolakelas/kelolakelas-identity-service-rust/pull/21) | `bf7b2096e4c6a9cc9a1770a20ade19fca4e65bda` | `CI/gate` (3m30s, Postgres 18 + seed), `CI/gate-macos` (1m6s) | 42 unit/wire + 3 DB = 45/45 |
| `KEL-315` | `kelolakelas-academic-service-rust` | [#16](https://github.com/kelolakelas/kelolakelas-academic-service-rust/pull/16) | `6a5c061e16e8946b54c087f2939d29dc0b0d6fd5` | `CI/gate` (3m45s, Postgres 18), `CI/gate-macos` (2m3s) | 53 unit + 2 DB = 55/55 |
| `KEL-316` | `kelolakelas-chat-service-rust` | [#15](https://github.com/kelolakelas/kelolakelas-chat-service-rust/pull/15) | `566dc5b15b08c631bf379e964b277a17b5e68b58` | `CI/gate` (5m31s, Postgres 18 + Redis 7), `CI/gate-macos` (3m12s) | 52 unit + 2 integration = 54/54 |
| `KEL-317` | `kelolakelas-api-gateway-rust` | [#45](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/45) | `8f782c04f61f2ae711a199fdd0fee1ca461e800a` | `CI/gate` (7m41s, Postgres 18 + Redis 7 + `compatibility.py`), `CI/gate-macos` (54s) | 37 unit + 9 `gateway_live` + 8 `local_fixture` + 4 `proto_client` + 1 `redis_rate_limit` = 59/59 |
| `KEL-318` | `kelolakelas-api-gateway-rust` | [#46](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/46) | `6b925d7258d967e0dcd43ee256ee755d5190ce52` | `CI/e2e` (3m34s), `CI/gate` (8m47s), `CI/gate-macos` (54s) | 5/5 cross-service flows + SIGTERM exit 0 (~17s) |
| `KEL-319` | `kelolakelas-infra` | [#18](https://github.com/kelolakelas/kelolakelas-infra/pull/18) | `bc677c2ea69583ca05a553043904dcaff8494236` | `CI/gate` (17s) | 17/17 offline unit tests |

## Coverage by Layer

- **Billing (`KEL-313`, non-Duitku core):** Unit tests in `src/auth.rs`, `src/query.rs`, `src/transactions.rs`, `src/operator.rs`, and `src/finance.rs`; derived `Debug` on `Error` in `src/lib.rs`; real PostgreSQL 18 integration tests in `tests/common/mod.rs`, `tests/reads_and_auth_db.rs`, and `tests/finance_db.rs` covering bank accounts, vouchers, voucher preview, withdrawal hold/cancel, ledger, summary, CSV export, and manual refund.
- **Identity (`KEL-314`):** Unit tests in `src/auth.rs`, `src/auth/reset.rs`, `src/auth/factor.rs`, `src/auth/tenant.rs`, and `src/limits.rs`; real PostgreSQL 18 integration tests in `tests/fixture_sql.rs` and `tests/identity_db.rs` (including real `PgTenantStore` gRPC and full `identity-server` auth/lockout/refresh/reuse/tenant/RBAC/invitations/devices/reset via a loopback Resend sink); optional `GRPC_PORT` env var (default `50051`) in `src/runtime.rs`.
- **Academic (`KEL-315`):** Unit tests in `src/catalog_store.rs` and `src/writes.rs`; PostgreSQL 18 integration tests in `src/enrollment_writes.rs` (`postgres_enrollment_mutations`) and `tests/academic_db.rs` (real `academic-server` with loopback gRPC Identity stubs covering categories, classes, publish, schedules, public catalog, students, cross-tenant isolation, internal outbox requeue guard, and graceful SIGTERM).
- **Chat (`KEL-316`):** Unit tests in `src/model.rs` and `src/limits.rs`; real PostgreSQL 18 integration tests in `tests/chat_db.rs`; real Redis 7 multi-instance test in `tests/chat_redis.rs` (2 `chat-server` instances verifying single-use WebSocket ticket race and Pub/Sub realtime frame delivery).
- **API Gateway (`KEL-317`):** Unit tests in `src/gateway/proxy.rs`, `src/gateway/assets.rs`, and `src/gateway/routes.rs`; `dual_key_jwt_rotation_and_multi_upstream_routing` in `tests/gateway_live.rs`; real Redis 7 rate-limit test in `tests/redis_rate_limit.rs` (public IP bucket via `TRUSTED_PROXY_CIDRS` + `TRUSTED_CLIENT_IP_HEADER`, protected per-user bucket isolation, `429` + `Retry-After`).
- **Cross-Service E2E (`KEL-318`):** Python 3 stdlib-only suite `ops/e2e/suite.py` in `kelolakelas-api-gateway-rust`, executed by the `e2e` job in `.github/workflows/ci.yml` against PostgreSQL 18, Redis 7, a loopback Resend sink, and all 5 server binaries checked out at the merged SHAs above:
  1. Identity, Tenant & RBAC (self-registration, login, `/auth/me`, refresh rotation, roles, invite email, teacher signup, gateway `401`/`200`/`403`)
  2. Academic Core (category, class, publish, schedules, public catalog, parent registration, student creation)
  3. Billing Core non-Duitku (bank accounts + `set-primary`, voucher CRUD + `/internal/billing/vouchers/preview`, seeded wallet/paid transaction, withdrawal hold/cancel, ledger, summary, CSV export, manual refund)
  4. Chat REST + Realtime WebSocket via Gateway (staff conversation, single-use WS ticket, WS upgrade, live frame delivery, mark-as-read, non-member `404` isolation)
  5. Gateway Redis Rate-Limit (`429` + `Retry-After`)
  - All 5 binaries are verified to exit `0` on `SIGTERM`.
- **Production Smoke Verification (`KEL-319`):** `kelolakelas-infra/ops/verification/e2e_production.py` adds read-only non-destructive checks `academic_public_catalog` (`GET /api/v1/catalog/classes`) and `chat_creator_conversations_read` (`GET /api/v1/chat/conversations` when `creator_token` is supplied), verified offline by `tests/test_e2e_harness.py` including a full pass with no Duitku environment variables.

## CI Execution Model

- All five Rust repositories run `gate` on `ubuntu-latest` (with Docker service containers for PostgreSQL 18 and/or Redis 7), and `kelolakelas-api-gateway-rust` additionally runs `e2e` on `ubuntu-latest`.
- **Implemented (2026-12-31):** The redundant `gate-macos` (`macos-latest`) job was removed from `.github/workflows/ci.yml` in all five Rust repositories because production container images target `linux/amd64` only, branch protection on `main` requires only `gate`, and `macos-latest` runner cancellations could mark the `CI` workflow non-success and block `Publish Images` (`workflow_run.conclusion == 'success'`). Historical `KEL-313`–`KEL-319` rows above retain the checks that ran on those PRs, and immutable `KEL-249` spike manifests (`ops/local/pins/proto.json`) were left unchanged. `kelolakelas-ios` remains the only repository running CI on `macos-latest`.
  - `kelolakelas-academic-service-rust`: [#17](https://github.com/kelolakelas/kelolakelas-academic-service-rust/pull/17) (`274e333378fe8c1891b77b9d3c965d18e05aa86b`)
  - `kelolakelas-api-gateway-rust`: [#47](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/47) (`3302e6273448728b5285d31af3a28d91b4db72ad`)
  - `kelolakelas-billing-service-rust`: [#19](https://github.com/kelolakelas/kelolakelas-billing-service-rust/pull/19) (`441db2e6090ce27ae14843d0b4816571052974d1`)
  - `kelolakelas-chat-service-rust`: [#16](https://github.com/kelolakelas/kelolakelas-chat-service-rust/pull/16) (`ad61944e59f8bc763b2d056f257b0515028394c7`)
  - `kelolakelas-identity-service-rust`: [#22](https://github.com/kelolakelas/kelolakelas-identity-service-rust/pull/22) (`8ba2a6fb5e48292c383d7884223c451718cb56f1`)
- DB and Redis integration tests carry `#[ignore = "requires PostgreSQL"]` or `#[ignore = "requires Redis"]`, panic when `CI_REQUIRE_DB_TESTS=1` or `CI_REQUIRE_REDIS_TESTS=1` is set without the matching connection URL env var, and run in `gate` via `-- --include-ignored`.
- Canonical SQL migrations reside in `kelolakelas-api-gateway-rust/ops/database/migrations/{identity,academic,billing,chat}/*.up.sql` and `ops/database/src/identity_seed.sql`. Migrations run in numeric prefix order, and `identity_seed.sql` runs in a single transaction (`psql -1`).

## Local Verification Commands

```bash
# Service tests (with local Postgres 18 and/or Redis 7 running)
CI_REQUIRE_DB_TESTS=1 TEST_DATABASE_URL="postgres://keltest@127.0.0.1:55493/<db>?sslmode=disable" \
  cargo test --locked --all-features -- --include-ignored

# Chat / Gateway Redis tests
CI_REQUIRE_REDIS_TESTS=1 TEST_REDIS_URL="redis://127.0.0.1:16379" \
  cargo test --locked --all-features -- --include-ignored

# Cross-service 5-binary non-Duitku E2E (from kelolakelas-api-gateway-rust)
PGHOST=127.0.0.1 PGPORT=55493 PGUSER=keltest \
REDIS_HOST=127.0.0.1 REDIS_PORT=16379 \
KEL_E2E_IDENTITY_BIN="../kelolakelas-identity-service-rust/target/debug/identity-server" \
KEL_E2E_ACADEMIC_BIN="../kelolakelas-academic-service-rust/target/debug/academic-server" \
KEL_E2E_BILLING_BIN="../kelolakelas-billing-service-rust/target/debug/billing-server" \
KEL_E2E_CHAT_BIN="../kelolakelas-chat-service-rust/target/debug/chat-server" \
KEL_E2E_GATEWAY_BIN="./target/debug/kel-gateway" \
  python3 -B ops/e2e/suite.py

# Infra smoke harness offline unit tests (from kelolakelas-infra)
python3 -B -m unittest discover -s tests -p "test_*.py" -v
```

Pass `KEL_PG_DOCKER=<container-name>` when running `ops/e2e/suite.py` on a host without a local `psql` binary.

## Deferred Duitku Scope

**Deferred (payment gateway replacement planned):** Duitku-specific code and flows are intentionally excluded from unit, integration, and cross-service E2E coverage until the replacement payment gateway is implemented:

- `kelolakelas-billing-service-rust`: `src/invoice/provider.rs`, `src/invoice/callback.rs`, `src/invoice/checkout.rs`, and Duitku polling paths in `src/invoice/workers/{recovery,renewal}.rs`.
- `kelolakelas-api-gateway-rust` `ops/e2e/suite.py`: Duitku checkout and webhook replay are excluded; Flow 3 seeds the wallet and paid transaction directly in PostgreSQL.
- `kelolakelas-infra/ops/verification/e2e_production.py`: optional Duitku callback replay check is retained but marked `[DEPRECATED / DEFERRED]`; the smoke harness passes without Duitku environment variables.

## Observed Follow-Up Note

- **Observed mismatch (not changed under `KEL-319`):** `kelolakelas-infra/ops/verification/e2e_production.py` still calls `GET /api/v1/billing/wallets` (plural), whereas `kelolakelas-api-gateway-rust/src/gateway/routes.rs` defines `GET /api/v1/billing/wallet` (singular). Reconcile this path in a separate infra follow-up before running the script against the Rust gateway in production.
