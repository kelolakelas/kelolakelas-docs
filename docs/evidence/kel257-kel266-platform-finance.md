# Platform policies and financial operations on the local stack

**Implemented locally.** Go remains the deployed owner. The tests used
PostgreSQL 18, loopback Redis and local email and payment simulators.
The Go migration and seed commands ran twice. Both histories finished clean
at Identity 17 and Billing 20261006000000. The legacy fixture retained an
existing user and a separate tenant wallet through the final two migrations.

| Component | Go revision | Rust revision | Review |
| --- | --- | --- | --- |
| Identity | `b38991a1c95295262061973f97867901958c135c` | `22dd7491d603eef36387f7761ec70417e49716b0` | [PR 9](https://github.com/kelolakelas/kelolakelas-identity-service-rust/pull/9) |
| Billing | `147226cd1640d2baa21eb80302303cbdb48e3232` | `9e28f23527431aa8f7eca7e3ba87dc348d48f0b6` | [PR 8](https://github.com/kelolakelas/kelolakelas-billing-service-rust/pull/8) |

The [Gateway fixture](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/e7f6c1321ca43e6e5247ddfa12e68d9e496a50bc/ops/local/platform-finance/README.md)
and [contract results](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/e7f6c1321ca43e6e5247ddfa12e68d9e496a50bc/ops/local/platform-finance/evidence.json)
record 54 passing rows for 27 HTTP contracts across both database histories.
[Gateway PR 27](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/27) updates inventory and fixture inputs.

## Identity

The Go reference is `cmd/server/main.go`, `internal/repository/configuration_repository.go`
and `internal/repository/creator_decision_repository.go`. Rust
`src/auth/platform.rs` checks the live assignment and factor version.
The catalog in `src/auth/platform_catalog.json` comes from the pinned Go
`ConfigurationCatalog()`. The inventory redacts sensitive settings and
version writes reject them. The operator can request a new version, report
its outcome and roll back to the last acknowledged value.

The fixture observed a stale version conflict, an invalid null value and a
failed rollback report. Go Academic read a closed catalog with applied
version 1 and desired version 3. Go Billing read version 1 with 125 basis
points and a fixed fee of Rp300. The opposite runtime read all three policies
from the same database after each run.

The Creator decision transaction locks the assignment, request and target.
Two concurrent approvals produced one success and one conflict. The deleted
membership stayed pending. The final state held three audit rows, one active
Creator membership and one invitation. The email sink received one message.
The local `platform-admin --user-id UUID` command reset the factor and
invalidated challenges. Two grants produced factor version 2.

## Billing

The Go reference is `cmd/server/routes.go` and
`internal/repository/{voucher_reservation,withdrawal,refund}_repository.go`.
Rust `src/finance.rs` and its withdrawal and refund modules use the writable
invoice profile. Each request checks the relevant permission or active
platform assignment. Tenant responses mask account numbers.

Concurrent checkout attempts used the last voucher once and generated one
provider inquiry. Concurrent promotions left one primary account. A repeated
withdrawal request held funds once. Cancellation and payment had a single
winner. Across five withdrawals, the ledger contained five holds, five
releases and one paid entry per successful transfer. The pending balance
returned to 12. The available balance fell by exactly 50000 per successful
transfer from 9007199254740993. Duplicate references were rejected.

A repeated refund returned the first audit record. The subscription case
cancelled its pending sibling and the activation job was removed. The other
runtime replayed the refund without adding a row. Two refund jobs remained
pending for the existing Go cleanup worker. The fixture ran with workers
disabled.

## Verification

The service and Gateway checks used `cargo fmt --all -- --check`,
`cargo clippy --locked --all-targets --all-features -- -D warnings`,
`cargo test --locked --all-features` and `cargo build --locked --all-features`.
Go repository, use case and HTTP handler tests ran with their disposable
PostgreSQL integration settings. The comparison normalizes generated IDs and
timestamps. The fixture checks race outcomes against persisted effects.
