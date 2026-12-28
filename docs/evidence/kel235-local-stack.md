# KEL-235 local stack verification

**Verified locally** using a network namespace, PostgreSQL 18, Redis, a
loopback Duitku simulator, a local email sink and synthetic accounts.
The [contract report](kel235-contracts.json) records the tested heads and
per-contract evidence. The local changes are in
[Gateway PR 32](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/32),
[Identity PR 12](https://github.com/kelolakelas/kelolakelas-identity-service-rust/pull/12)
and [Billing PR 11](https://github.com/kelolakelas/kelolakelas-billing-service-rust/pull/11).
Billing readiness was merged in [PR 10](https://github.com/kelolakelas/kelolakelas-billing-service-rust/pull/10).

## Boot and rollback

The [local runbook](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/be15eb2334b6ea6cb3957bc7644551df42eb2328/ops/local/final/README.md)
describes the sealed launcher and the independent comparison runs. Fresh and
upgraded histories each booted the Rust stack twice. The upgraded history
started two migrations earlier, with an existing user and an unrelated wallet.
Both reached clean ledgers for Identity 17, Academic 1790900007, Billing
20261006000000 and Chat 4. The collector checked the executable for each
backend, HTTP readiness, Identity gRPC serving status and the Next.js login
page. An invalid mode and a dirty Academic ledger stopped startup.

The switch used a separate reset for the all-Go control and the Go → Rust → Go
test. Each runtime used the same listeners, database and Redis within a run.
Rust completed a Go invoice. Go completed a Rust invoice. Duplicate callbacks
left two paid invoices, two active enrollments, two ledger entries, IDR 20,000
available, two provider inquiries and two emails. The digest covers those
business records, reconciliation status and simulator effects. Chat REST,
WebSocket open and close, and single-use ticket rejection ran at each stage.

| History | Go p95 | Rust p95 | HTTP 5xx | State digest compared with Go |
| --- | ---: | ---: | ---: | --- |
| Fresh | 4.23 ms | 14.44 ms | 0/90 | Equal |
| Upgraded | 5.63 ms | 13.18 ms | 0/90 | Equal |

These are local catalog reads, with 30 samples at each stage. Go combines
the first and last stage. The sample does not measure production capacity.

## Browser and service checks

Chromium logged in, opened the catalog, checked out with VA, received a
paid enrollment after two signed callbacks and displayed a chat notification.
Both histories passed on the all-Rust stack. The sealed launcher also passed
the fresh browser flow on ports 3000 and 8000. Next.js used the locked web
dependencies, a local font fixture and a test-only module resolver for the
extensionless security headers import.

All five Go test suites passed. Rust formatting, Clippy, check, tests, locked
builds and local dependency audits passed in the five repositories. The
offline comparator passed 15 tests. Billing readiness matched Go across
eight cases with invoices enabled and disabled and PostgreSQL available
or stopped. The 70 Billing read and worker observations matched, including
grace, renewal, expiry, recovery and both directions of worker handoff.
The Chat switch passed with Go and Rust Academic on both histories.

## Evidence scope

The report contains 273 unique contract IDs with a Rust owner and both
histories. The `source` index identifies the measured revision pair. The
service sweeps combine earlier leaf captures with current Billing probes.
The report stores SHA-256 digests of the expected and actual observations.
For 507 of 546 entries the observations were identical. For 39 entries the
original comparator passed with differing raw observations. These are
marked `source-comparator` for review.

The separate `stack` section covers the current heads. All 155 Gateway
routes matched for both histories on anonymous requests and empty JSON,
including the three service Swagger pages. The probes compare HTTP status,
media type, redirects and body. The Billing probes also compare authenticated
internal invoice creation, replay, cancellation, voucher preview, private
invoice lookup, requeue and duplicate signed callback effects. Dynamic
timestamps were parsed and normalized before comparison.

The archived leaf results preserve their original revisions. A complete
new replay of every authenticated and internal contract against a single
set of final merged heads remains outstanding.
