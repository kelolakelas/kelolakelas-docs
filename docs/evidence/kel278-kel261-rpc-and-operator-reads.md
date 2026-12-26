# Identity RPCs and Billing operator reads

**Implemented locally.** The Gateway Rust [fixture and replay instructions](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/6543e7578393fa094a63e488f73853cdbc409b0a/ops/local/operators/README.md)
pin the following revisions. The [Identity change](https://github.com/kelolakelas/kelolakelas-identity-service-rust/pull/6),
[Billing change](https://github.com/kelolakelas/kelolakelas-billing-service-rust/pull/5) and [Gateway change](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/23)
record the associated checks. Go remains the deployed owner.

| Scope | Go revision | Rust revision |
| --- | --- | --- |
| KEL-278 Identity | `b38991a1c95295262061973f97867901958c135c` | `fa9107fff8639a6e4beee8fa36ea18ff0a063955` |
| KEL-261 Billing | `147226cd1640d2baa21eb80302303cbdb48e3232` | `e4e4ad280dfa2d6f51a4c2c8313bc31e2dcf4bce` |

The comparison used PostgreSQL 16, Redis and disposable databases migrated
from Go. Gateway Rust `ops/local/operators/parity.py` runs each peer in
turn. The runner uses the Go Academic, Billing and Chat clients at the
revisions recorded in `ops/local/operators/pins.json`. The client probes
and direct Struct calls matched in both runs. The Rust Identity descriptor
`proto/identity.rpc.json` is pinned by SHA-256 in Gateway. The existing
typed tenant descriptor still defines the two TenantService messages.

## KEL-278

The seven methods are registered by `src/rpc.rs` on the existing
`identity-server` listener. The Go reference is
`internal/delivery/grpc` at the revision above. The permission handler
requires a tenant whenever a member is supplied. When the member is absent,
only the disabled strict flag permits an unscoped role lookup. This follows
the Go handler at `permission_service.go:88-149` and resolves the conflicting
sentence in the Linear acceptance text.

| Gateway contract ID | Go expectation and Rust observation |
| --- | --- |
| gateway.grpc.ValidateTenantStatus.8f1f9e90ff50153e | Academic received the typed active response and the message Tenant is active. |
| gateway.grpc.GetTenantPublicInfo.c5e0bd440b891a2a | The active and inactive tenants were returned once each. Invalid input was omitted. A zero coordinate pair retained has_location=true. |
| gateway.grpc.CheckPermission.2a5e466b34898de7 | Active membership allowed billing:read. Foreign, revoked and role-changed memberships returned false. Missing tenant with member, malformed tenant, role and member returned matching InvalidArgument messages. Both strict and transitional modes matched. |
| gateway.grpc.CheckActiveMembership.7dbd1bf805dcd9ae | Chat saw true for the active member, then the direct probe saw false after revocation. Missing member returned InvalidArgument. |
| gateway.grpc.GetPublicCatalogPolicy.e2b501b5ea27f745 | The seeded catalog was open. A desired-only version closed it. Applied and desired versions remained distinct. |
| gateway.grpc.GetPlatformFeePolicy.eb1722b145e30250 | The zero baseline matched. A desired-only version returned FailedPrecondition. Applied version 1 with desired version 2 returned 125 bps and 300 fixed units. A malformed value returned Unavailable. |
| gateway.grpc.CheckActive.86cac978879380fa | The active assignment with factor version 2 was allowed. Stale, zero and fractional versions and a revoked assignment returned false. |

The runner intentionally updates synthetic rows during the lifecycle cases
and restores them. It counted two memberships, four grants, one assignment,
zero reports and zero Redis keys before and after. Both implementations read
the live authorization state from PostgreSQL. The fixture does not populate
a permission cache. The measured evidence covers these cases and the
existing Go and Rust suites. PostgreSQL TLS remains a deployment prerequisite.

## KEL-261

Billing Rust `src/operator.rs` and `src/auth.rs` implement eight GETs.
The reference is Go `cmd/server/routes.go` and the associated handlers.
The Gateway manifest keeps internal contracts separate from public routing.
The runner compared responses with both Go and Rust Identity serving the
permission and platform checks.

| Contract ID | Fixture and outcome |
| --- | --- |
| gateway.http.get.b1d3177c6c7a3f72 | Bank accounts matched primary ordering, last-four masking, full masking of a four-digit value, empty tenant and parent rejection. |
| gateway.http.get.4044ae7e09327235 | Voucher pagination, out-of-range page totals, invalid page size and tenant isolation matched. |
| gateway.http.get.3cb448433df6cce5 | Voucher detail matched 200 for the owner, 404 for another tenant, 403 for a parent and 400 for an invalid ID. |
| gateway.http.get.ecc57e51b9f9b908 | Withdrawal pages matched totals, masks and scope. |
| gateway.http.get.81ef924df5b6d9e4 | Detail used the masked frozen destination and matched the owner, foreign, parent and malformed-ID responses. |
| gateway.http.get.cba35342d1430d48 | Platform requested and decided queues exposed the frozen destination for a current signed factor. Stale or revoked assignments and non-platform callers were refused. Empty and unknown status returned 400. |
| billing.internal.reconciliations | Credential-only diagnostics matched pending, active, invalid status and invalid credential responses. |
| billing.internal.subscription-lifecycle | Credential-only lifecycle diagnostics matched the same filters and error envelopes. |
| billing.internal.voucher-preview | Go capture only. The valid preview returned 200, the wrong credential 401 and another tenant 422. The invoice implementation owns this POST. |
| billing.internal.private-request-invoice | Go capture only. Exact scope returned 200 with no-store, the wrong credential 401 and another tenant 404. The invoice implementation owns this POST. |

The initial fixture exposed a Go startup email poller that claimed the
synthetic invoice. The clean replay used a previously delivered invoice,
which excludes it from that poller. The Billing data-only dump matched
before and after each peer at SHA-256
`76e2827b33edb57886492d768851bdbceb503169d6f342957346526c37349b30`.
The Rust binary opens read-only sessions and starts no worker. The fixture
uses no real provider configuration.

## Checks

Formatting, Clippy with warnings denied, locked tests and builds passed
locally in all three Rust repositories. Go Identity gRPC, repository and
usecase tests, Go Billing handler, middleware, repository, usecase and
Identity client tests and the Go Academic and Chat gRPC client tests passed.
