# KEL-235 local stack verification

**Verified locally** using a network namespace, PostgreSQL 18, Redis, a
loopback Duitku simulator, a local email sink and synthetic accounts.
The [contract report](kel235-contracts.json) records the tested heads and
per-contract evidence. The merged changes are in
[Gateway PR 32](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/32),
[Identity PR 12](https://github.com/kelolakelas/kelolakelas-identity-service-rust/pull/12)
[Gateway PR 33](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/33) and [Billing PR 11](https://github.com/kelolakelas/kelolakelas-billing-service-rust/pull/11).
Billing readiness was merged in [PR 10](https://github.com/kelolakelas/kelolakelas-billing-service-rust/pull/10).

## Boot and rollback

The [local runbook](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/06c8228cc3cd98cf0f48a4cff35e8ab7d469f4f8/ops/local/final/README.md)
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
| Fresh | 3.33 ms | 13.09 ms | 0/90 | Equal |
| Upgraded | 2.66 ms | 14.40 ms | 0/90 | Equal |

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

## Final contract checks

The report covers 273 unique contract IDs on both histories. Each source
points to a tested Go and Rust revision pair. The three merged service trees
matched their tested PR heads. Gateway PR 33 pinned UTC and a 30-minute
catalog snapshot TTL for the fixture. The test runs use a combination of
whole-stack comparisons, mixed peers and isolated service probes.

The comparator matched 544 of 546 observations directly. Both remaining
entries cover Gateway configuration limits. The Go reference supplied five
samples per history for the stalled request body. Rust returned 502 on both.
The Go samples returned 502 on fresh and 502 or 504 on legacy. The comparator
requires the observed Rust status to occur in the corresponding Go sample
and the other fields to agree. The report includes the raw timer observations.

- Gateway compared 155 anonymous routes and separately checked forwarding
  and guards with a listener tap. The proxy suite covered 22 cases and the
  WebSocket suite exercised seven frame and connection modes. Active HTTP
  and WebSocket traffic drained on shutdown. The timeout test exited with
  status 1. Six callback and mutation arrivals occurred once each across
  the three listener lifetimes.
- The Redis test alternated Go and Rust listeners for five requests and
  reversed the starting owner. Both orders preserved counter expiry and
  returned 429 on the third request. The different method and path kept
  separate counters.
- Academic compared 105 catalog and 306 operations cases per history.
  Four read groups matched on Go, Rust and Go again. The write probes
  sampled 49 routes with independent resets. The four worker families
  generated sessions, captured a reminder and delivered both Chat events.
  A failed private event was requeued. The stale catalog test returned
  equal content. Go refreshed two stored snapshots and Rust overlaid the
  Identity data at read time. The separate 30-request p95 measurements
  are recorded under `catalog`.
- Identity passed 148 comparisons across the two histories. The platform
  and finance suite compared 27 contracts per history. Billing also
  checked signed callback replay, invoice lookup, preview, requeue and
  duplicate cancellation. The second cancellation omitted reconciliation
  fields. Chat compared REST endpoints and three internal writes. The
  switch retained three rooms, four messages and one read marker.
- Chromium rendered the catalog on both runtimes in each history. The
  browser checkout used the local payment simulator and email sink.

The report stores response digests and records the measured revisions.
The service probes normalize dynamic identifiers and timestamps where
needed. The switch and browser checks also verify state independently.
The local results cover the fixture only.
