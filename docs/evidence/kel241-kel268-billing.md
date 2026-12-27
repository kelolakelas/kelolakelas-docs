# Billing read cutover and worker recovery

**Implemented locally.** The default Billing Rust profile serves 14 GETs
on read-only PostgreSQL connections. The writable invoice profile can
start workers with an extra flag. Go remains the deployed owner. There
are no new migrations or Gateway routes.

| Component | Go reference | Rust revision under test | Delivery |
| --- | --- | --- | --- |
| Billing | `147226cd1640d2baa21eb80302303cbdb48e3232` | `b646b91a43466a23fb2d81221d5393b9b78b71df` | [PR 9](https://github.com/kelolakelas/kelolakelas-billing-service-rust/pull/9) |
| Gateway fixture | `eb446bfebd97b1d1f37b790df1806c5242c86823` | `0b39244379ad579be2ebf35942c0e19d14aa831e` | [PR 28](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/28) |

The [fixture instructions](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/0b39244379ad579be2ebf35942c0e19d14aa831e/ops/local/billing/README.md), [pins](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/0b39244379ad579be2ebf35942c0e19d14aa831e/ops/local/billing/pins.json)
and [paired observations](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/0b39244379ad579be2ebf35942c0e19d14aa831e/ops/local/billing/evidence.json) cover fresh and upgraded
PostgreSQL 18, Redis and loopback payment and email simulators. The
upgraded arm retained a synthetic user and an unrelated wallet through
Identity migration 17 and Billing migration 20261006000000. Both migration
ledgers were clean.

## KEL-241

The [Billing route table](https://github.com/kelolakelas/kelolakelas-billing-service/blob/147226cd1640d2baa21eb80302303cbdb48e3232/cmd/server/routes.go)
maps 12 external GETs and two internal diagnostics to KEL-256 and KEL-261.
The four internal invoice POSTs, including voucher preview and private
invoice proof, belong to KEL-260 under KEL-242. KEL-265 owns the webhook and
requeue. KEL-266 owns the finance mutations.

The runner compared 308 requests across two histories and two Identity
peers. Each Go → Rust → Go switch preserved the Billing data dump, including
pending jobs, wallets and ledger. It compared status, media type, JSON and
raw CSV, including the disposition header. The export contained 502 rows
plus the header. The fixture included paid-time UTC boundaries, created-time
filters, cancelled and pending invoices, two currencies, null fields and an
empty database. The direct API preserved an integer above JavaScript's safe
integer limit. The web fixture used a balance of 900000.

Member and role checks denied unauthorized reads. Parent access was limited
to owned payments. Tenant bank numbers stayed masked. The platform queue
required an active assignment and current factor. The Next.js smoke read
tenant finance, transactions, platform withdrawals and CSV through Gateway
Rust. The read-only process left the expired invoice and pending jobs intact.

## KEL-268

Billing Rust `src/invoice/workers.rs` starts the enabled jobs and stops
taking work on shutdown. `workers/renewal.rs` takes the subscription lock,
uses the applied fee and claims an invoice by period. The existing Go
voucher trigger released a use on expiry and restored it after late payment.
A renewal expiry did not release an enrollment. Grace expiry suspended the
subscription, then a late renewal payment queued resume. A live claim
blocked a second inquiry and a stale claim allowed one recovery.

The worker fixture observed one inquiry, one private invoice email, one
payment link, one reminder and one payment confirmation. Killing the sender
after provider acceptance produced two requests with the same idempotency
key and one stored acknowledgement in both directions. The provider's
24-hour idempotency window limits deduplication.

`workers/recovery.rs` handles refunds, suspension and resume. The payment
worker shares the callback claim and backoff path. Three refund jobs
completed. A duplicate late callback added one ledger entry and credited
9900 once. The callback suite passed with all four Go/Rust Academic and
Billing combinations. The worker comparison used an Academic simulator.

**Observed difference.** Go `internal/repository/subscription_lifecycle_repository.go`
compares the original nanosecond claim time to a PostgreSQL timestamp
stored at microsecond precision. In both histories the Go worker left a
resume in processing after a response. Rust uses the stored timestamp and
records failure for retry or acknowledges success. The fixture advanced the
lease to recover the Go claim. Go → Rust completed after two resume calls.
Rust → Go required a third call after switching back to Rust. Both paths
ended active. The result file marks this difference explicitly.

## Verification

The Rust repositories passed formatting, clippy, locked tests and builds.
The Go Billing repository, use case, HTTP handler, Academic client, email
and server packages passed. The Gateway offline harness passed 15 tests.
The required GitHub gate passed on both PR heads.
