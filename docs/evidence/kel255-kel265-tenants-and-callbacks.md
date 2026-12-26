# Local tenant administration and payment callbacks

**Implemented locally.** Go remains the deployed owner. The fixtures use the
Go migrations, PostgreSQL 16, Redis and loopback email and payment sinks.
No schema changes or live provider calls were needed.

| Scope | Go | Rust |
| --- | --- | --- |
| Identity | `b38991a1c95295262061973f97867901958c135c` | `c936ccfa9f61dfa044a3c0a9755ef2aabe455ddd` |
| Billing | `147226cd1640d2baa21eb80302303cbdb48e3232` | `ee1e3799f12ac2c27e7b11c94387c2035f9c86c1` |
| Academic | `b5b197a062971e165b73ff9163ca4483514251ac` | `594d553986cd48c16a3c8544b5535d4d992fdf90` |

[Identity PR](https://github.com/kelolakelas/kelolakelas-identity-service-rust/pull/8),
[Billing PR](https://github.com/kelolakelas/kelolakelas-billing-service-rust/pull/7)
and [Gateway fixture PR](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/25)
record the checks. The Gateway contract inventory uses the pinned Go router
`eb446bfebd97b1d1f37b790df1806c5242c86823`.

## KEL-255

The [tenant fixture](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/0eaf0ee6fe8fd5f266447144b42b6ff1c4d3e002/ops/local/tenant/README.md)
runs the same assertions with Go and Rust as the primary server, switching
runtimes for login on the same database. The source is Identity Go
`cmd/server/main.go:154-208`, `internal/repository/existing_invitation.go`
and `internal/usecase/{role,member,tenant,invitation}_usecase.go`.

Rust `src/auth/tenant.rs` checks session time, active membership, tenant and
role from PostgreSQL. Tenant mutations lock the tenant row. Role changes
invalidate the existing Redis key after commit. The fixture observed
`tenant:<tenant>:role:<role>:permissions` with a positive TTL up to 86400
seconds. After a Rust role change the key was absent and the old token
received 403 on the member list. The database retained two membership rows
across two tenants and one user wallet for the Teacher.

| Contract | Route | Expected and observed in both runs |
| --- | --- | --- |
| `gateway.http.post.88d3b243b9569cd6` | `POST /api/v1/tenants/register` | Created tenant, user, wallets and Creator membership. Duplicate returned 409. |
| `gateway.http.get.46a391587192ed99` | `GET /api/v1/tenants/:id/public` | Returned active tenant name. |
| `gateway.http.get.c7d3e28ea8fe6f21` | `GET /api/v1/invitations/verify` | Reported existing account correctly. Replaced and expired tokens returned 400. |
| `gateway.http.post.decc809d8b50cf8b` | `POST /api/v1/invitations/register` | Created one user, wallet and member. Replay returned 400. |
| `gateway.http.post.183971c6f85a75b5` | `POST /api/v1/invitations/accept` | Existing Teacher joined a second tenant. Replay reused the member ID. Revoked, expired, wrong-account and deleted membership cases were rejected. |
| `gateway.http.post.47550d412e4d290c` | `POST /api/v1/invitations` | Creation delivered to the sink and hid the token. Listing returned one pending replacement. |
| `gateway.http.get.47550d412e4d290c` | `GET /api/v1/invitations` | Creation delivered to the sink and hid the token. Listing returned one pending replacement. |
| `gateway.http.delete.636cb0d4e1b0b72c` | `DELETE /api/v1/invitations/:id` | 204 revoked the token. Acceptance returned 409. |
| `gateway.http.get.5b4146f099a88db7` | `GET /api/v1/members` | Filtered by email and sorted. A role lost read access after revocation. |
| `gateway.http.get.5a0aa259f694703b` | `GET /api/v1/members/me/membership` | Creator resolved. A stale Teacher grant returned 403. |
| `gateway.http.get.af1202a55aac69b5` | `GET /api/v1/tutors` | Returned the Teacher user ID. |
| `gateway.http.get.a7497bcb5b5c366d` | `GET /api/v1/members/:id` | Own tenant returned the member. A different tenant returned 404. Self-removal returned 409. Removal blocked invitation reuse. |
| `gateway.http.put.7b4ab94d111ff6d5` | `PUT /api/v1/members/:id/role` | Changed to a custom role and back to Teacher. Self-change returned 409. |
| `gateway.http.delete.a7497bcb5b5c366d` | `DELETE /api/v1/members/:id` | Own tenant returned the member. A different tenant returned 404. Self-removal returned 409. Removal blocked invitation reuse. |
| `gateway.http.get.a95eadef807a21e7` | `GET /api/v1/tenant/settings` | Returned tenant ID. Updated the address. |
| `gateway.http.patch.a95eadef807a21e7` | `PATCH /api/v1/tenant/settings` | Returned tenant ID. Updated the address. |
| `gateway.http.get.665a3c65f80d8abb` | `GET /api/v1/tenants/settings` | Read the address through the alias. Updated name, address and about. |
| `gateway.http.patch.665a3c65f80d8abb` | `PATCH /api/v1/tenants/settings` | Read the address through the alias. Updated name, address and about. |
| `gateway.http.get.bc0b84601126ce93` | `GET /api/v1/tenant/settings/location` | Persisted supplied coordinates. Incomplete coordinates returned 400. |
| `gateway.http.put.bc0b84601126ce93` | `PUT /api/v1/tenant/settings/location` | Persisted supplied coordinates. Incomplete coordinates returned 400. |
| `gateway.http.get.05aa95d92a2f9323` | `GET /api/v1/permissions` | Returned the permission IDs used for the custom role. |
| `gateway.http.get.60e42da2561ed08e` | `GET /api/v1/roles` | Listed system roles and created a custom role with member:read. |
| `gateway.http.post.60e42da2561ed08e` | `POST /api/v1/roles` | Listed system roles and created a custom role with member:read. |
| `gateway.http.put.4c2734f01c2deba8` | `PUT /api/v1/roles/:id` | System role edit returned 403. Updated the custom role, rejected deletion while assigned and deleted after reassignment. |
| `gateway.http.delete.4c2734f01c2deba8` | `DELETE /api/v1/roles/:id` | System role edit returned 403. Updated the custom role, rejected deletion while assigned and deleted after reassignment. |

Registration reads the applied policy while holding a shared lock on its
configuration head. A system Creator invitation requires a matching approved
request. The fixture exercised supplied coordinates and the local email sink.
The optional remote geocoder was outside the run. A separate legacy case
used mixed-case stored email addresses. Six concurrent accept requests in
each runtime returned the same member ID and left one row for the target
tenant and user.

## KEL-265

The [callback fixture](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/0eaf0ee6fe8fd5f266447144b42b6ff1c4d3e002/ops/local/callback/README.md)
used all four Billing and Academic combinations. The Go reference is
`pkg/duitku/client.go:120-170`, `internal/usecase/transaction_usecase.go:751-1135`
and `internal/repository/payment_reconciliation_repository.go`.

| Contract | Route | Expected and observed in all four runs |
| --- | --- | --- |
| `gateway.http.post.805e6aa52d9c644f` | `POST /api/v1/billing/webhooks/duitku` | Confirmed payment, retained expiry evidence and applied one net credit. Invalid signature returned 401. Bad amount, timeout and mismatched confirmation returned 500. |
| `billing.internal.reconciliations.requeue` | `POST /internal/billing/reconciliations/requeue` | Wrong credential returned 401. A terminal job moved to pending once. Repeated request returned zero. |

Rust `src/invoice/callback.rs` confirms payment outside the transaction,
then locks the subscription and transaction before checking amount, order
and reference. Wallet credit, ledger and activation work commit together.
The callback claims an activation after commit. Failed and cancelled provider
outcomes enqueue release for an initial purchase. Existing workers own
background delivery.

Each run observed four credits of 9900, one per eligible transaction. Six
concurrent callbacks added one ledger row. Replay through the other runtime
preserved the balance. A sandbox payment activated the enrollment with no
credit. A failed payment enqueued one release. A missing enrollment caused
a retry, then a stale processing lease led to terminal failure at attempt
two. The fixture used a two-attempt limit. Renewal resumed a suspended
subscription and rolled January 31 to March 3 without initial activation.
The payment simulator validated the status request signature. The email
sink counted six outcome emails before the renewal. A separate legacy
transaction had no intent, method, checkout URL or billing email. Both
runtimes recorded the confirmed reference and NQ method, then left one
pending activation after Academic refused the connection.

## Checks

Cargo formatting, Clippy with warnings denied, locked tests and builds
passed in Identity, Billing and Gateway. The Go reference packages for
use cases, repositories and HTTP handlers passed. Gateway Python harness
tests passed. The fixtures use synthetic IDs and disable background workers.
