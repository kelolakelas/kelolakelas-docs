# Identity runtime and Billing reads in the local Rust stack

**Implemented locally.** The pinned comparisons use the Gateway Rust
`ops/local/finance` fixture at `505b62eac6cf7b435b3ce315ecdfe0f46ba49bcb`.
The [Identity runtime PR](https://github.com/kelolakelas/kelolakelas-identity-service-rust/pull/5), [Billing reads PR](https://github.com/kelolakelas/kelolakelas-billing-service-rust/pull/4)
and [Gateway fixture PR](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/22) record their CI checks.
The Go services remain the deployed owners.

| Scope | Go revision | Rust revision |
| --- | --- | --- |
| KEL-243 Identity | `b38991a1c95295262061973f97867901958c135c` | `144053181738c52f7b181f6956dc3a51601e4610` |
| KEL-256 Billing | `147226cd1640d2baa21eb80302303cbdb48e3232` | `1fc206ab310d2111970575064554fcaebeb687dd` |

The comparisons used PostgreSQL 16 with the Go migrations, synthetic
`identity.sql` and `billing.sql`, Redis on loopback and the Go gRPC health
client. The runner switched binaries on the same ports. The Go Identity peer
served permission checks during both Billing runs. The Gateway inventory
records the Gateway router source separately from the service pins.

## KEL-243

`src/bin/identity-server.rs` starts the runtime in `src/runtime.rs`.
It binds gRPC on 50051 and HTTP on PORT before accepting on either listener.
The HTTP listener uses the deadline implementation adapted from Chat Rust
in `src/limits.rs` and `src/serve.rs`. The existing KEL-249 fixture and
the pinned descriptor remain available. The runtime serves the health
service. KEL-278 owns the tenant RPC surface.

| Contract | Fixture and Go expectation | Rust observation |
| --- | --- | --- |
| identity.runtime.health | GET /health while PostgreSQL paused | 200, healthy, identity-service |
| identity.runtime.ready | GET /ready with both peers, Redis unavailable, then PostgreSQL paused | 200 healthy, 200 degraded, 503 unavailable. The last probe exhausted the shared second and reported Redis degraded |
| identity.runtime.grpc | Check with an empty service name | SERVING |
| identity.runtime.listeners | Occupy each port in turn | Startup failed and both ports could be rebound after exit |
| identity.runtime.timeouts | Partial header and idle keep-alive with one-second bounds | Both closed. Rust socket tests also exercised partial body and delayed write |
| identity.runtime.drain | SIGTERM on idle service and during an open health Watch with a one-second budget | Clean exit when idle, forced exit within the measured 0.8–3 s interval on Watch |
| identity.runtime.config | Blank JWT, short factor key, non-loopback HTTP email origin | All rejected before serving |
| identity.runtime.pool | Go `pkg/database/db.go` configures 100 open, 10 idle and one-hour lifetime | SQLx open and lifetime settings, plus the release callback checking the idle count. The idle cap was reviewed in code |
| identity.runtime.logging | HTTP and gRPC correlation IDs and a query sentinel | Correlation with status and no query sentinel in the logs |
| identity.runtime.descriptor | Go tenant protobuf source at the KEL-249 pin and b38991a | No source diff. Rust digest test passed for `801ea85a74e01c1e1de6481e493e5324e6af7337bf82d360395a39c50c08c830` |

PostgreSQL TLS remains a deployment prerequisite. The local runtime uses
plaintext PostgreSQL and supports an optional Redis client. The four HTTP
defaults are 5, 30, 60 and 120 seconds. The shared shutdown default is 15 seconds.

## KEL-256

`src/lib.rs` mounts the six read routes under `/api/v1/billing`.
`src/auth.rs` verifies signed claims and asks the Go permission service
for `billing:read` with tenant, role and membership. Parent ownership
applies only to transaction list and detail. The SQL filters in `src/query.rs`
and projections in `src/transactions.rs` use the existing schema. The
binary opens read-only PostgreSQL sessions.

| Gateway contract | Fixture and expected Go result | Rust result |
| --- | --- | --- |
| gateway.http.get.e3bd50e0f8ea6226 | List, parent scope, date and search filters, bad pagination, invalid token and denial | Matched all 9 requests |
| gateway.http.get.c9200c303079023d | Detail, reconciliation, pending and expired checkout, deleted and foreign records, invalid ID | Matched all 8 requests |
| gateway.http.get.6077b68881f02dc8 | Summary with IDR and USD, inclusive last microsecond, empty and invalid ranges, parent rejection | Matched all 4 requests |
| gateway.http.get.388e6f6f369e285e | Export with paid and creation dates, quoted formula cell, bad range, parent rejection | Matched all 4 requests including raw CSV bytes, filename and media type. The paid export crossed the 500-row batch boundary with 502 rows |
| gateway.http.get.9eac89bb8182a465 | Wallet with 9007199254740993 units, missing wallet and parent denial | Matched all 3 requests. Four concurrent reads agreed. Unreachable Identity returned 503 |
| gateway.http.get.699e13e98f558bee | Ledger ties, page boundaries, missing wallet and parent denial | Matched all 4 requests |

The fixture contains 506 transactions, two tenants, two ledger entries and
a reconciliation record. The Billing data-only dump hash before and after
each run was `816cde2324c36d9239ad1b6f6814f368ee93ca7ac1fb5a69ad74eb42c9e974ea`.
The runner removes pg_dump's random restriction markers before hashing.
No provider calls were part of the fixture. The Go private payment email
poller had no eligible rows. The Rust executable has no worker.

## Verification

The three Rust repositories passed formatting, Clippy with warnings denied,
locked tests and locked builds. The Go Identity server, config, gRPC and
HTTP middleware tests and the Go Billing handler, middleware, domain,
repository, usecase and permission tests passed. The Billing PostgreSQL
integration tests for summary and export passed with a fresh database.
The [fixture instructions](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/505b62eac6cf7b435b3ce315ecdfe0f46ba49bcb/ops/local/finance/README.md)
give the replay commands.
