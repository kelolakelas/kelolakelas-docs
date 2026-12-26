# Identity auth and Billing invoices in the local Rust stack

**Implemented locally.** Gateway Rust [checkout fixture](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/9421942b86c79a0e5e000dba109e1370fab0faba/ops/local/checkout/README.md)
uses the Go migrations, PostgreSQL 16, Redis and a loopback simulator for
Duitku and Resend. The [Identity PR](https://github.com/kelolakelas/kelolakelas-identity-service-rust/pull/7),
[Billing PR](https://github.com/kelolakelas/kelolakelas-billing-service-rust/pull/6) and [Gateway PR](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/24)
record the checks. Go remains the deployed owner.

| Scope | Go baseline | Rust revision |
| --- | --- | --- |
| KEL-252 Identity | `b38991a1c95295262061973f97867901958c135c` | `b62c780a63105bc0dd3c7cd6ee4ac587b4b5e89f` |
| KEL-260 Billing | `147226cd1640d2baa21eb80302303cbdb48e3232` | `50981aea97b5f4d43c0438e31dba4af1b5ff02c5` |

## Identity

`src/auth.rs` mounts the HTTP routes on the existing runtime. The reference
is Go `cmd/server/main.go:144-160`, `pkg/jwt/jwt.go` and the authentication
use cases and repositories. `src/auth/token.rs` issues HS256 tokens and
checks the HMAC family used by Go. The session check requires an issued-at
time and verifies the committed revocation boundary. Tenant switching locks
the user and selected membership, role and tenant. The login lockout writes
failure counts in the same transaction as the password check.

| Contract ID | Expected behavior and observed fixture result |
| --- | --- |
| gateway.http.post.e85da6a20e39d63d | The parent registration path creates a bcrypt-backed user. The live fixture registered the parent in Go and authenticated the stored password in Rust. |
| gateway.http.post.f891fc0f43dab041 | Both runtimes accepted the mixed-case account and issued usable credentials. A two-failure threshold blocked the correct password. Login also succeeded with Redis unavailable. |
| gateway.http.get.88800506c2a6cd23 | Active memberships were available to the tenant user. Parent and incomplete session requests were refused. After Go accepted the invitation, Rust returned three choices. |
| gateway.http.post.69fd8e80ec8dcead | Switching to tenant B reissued the token and Go accepted it. A missing membership returned 403. |
| identity.internal.session-check | Valid tokens returned 204. Pending, expired, missing-iat and pre-reset tokens returned 401. Exact boundary passed, one second before it failed. |
| gateway.http.post.c3a7101965ddb1ca | Both peers delivered reset links to the local sink. An unknown address returned success with no third email. |
| gateway.http.post.cb285c1b12d1a37c | Go consumed a Rust reset and Rust consumed a Go reset. Replays returned 400 and the new passwords were usable across runtimes. |
| gateway.http.post.b83b26403c67a529 | Platform login produced a pending token. The session check refused that token. |
| gateway.http.post.81e9c8987722bdd4 | Go created an enrollment challenge and Rust created a verification challenge. Only enrollment returned a secret. |
| gateway.http.post.26f2fef629461db4 | Rust consumed the Go enrollment and Go verified the Rust challenge. One incorrect code incremented attempts, and replay returned 401. |
| gateway.http.get.16e83e9197908807 | Both peers accepted the verified platform token. Revocation returned 403 in Rust. |

The factor storage uses the existing AES-256-GCM nonce, ciphertext and tag
format and the six-digit SHA-1 TOTP window in `src/auth/factor.rs`.
`src/auth/reset.rs` updates the password, revocation boundary and token
consumption atomically. The invitation acceptance handler was exercised
on Go with a Rust token, keeping invitation mutations with their owner.

Chromium exercised the Next.js login and tenant switch through Gateway Rust
with Web revision `2ca20fabe286e35d9872da3f80224b299a925076`. The browser
navigated from /login to /dashboard/tenant, switched A to B, replaced
`auth_token` and `tenant_id`, and retained HttpOnly on both cookies.
The first run had no Billing peer and showed a sales summary 502. The
login and switch assertions also passed with Billing online. This was an
auth check, with the remaining dashboard features outside the fixture.

## Billing

The existing Billing executable defaults to read-only. The explicit invoice
profile enables four internal POSTs. `src/invoice/checkout.rs` serializes
enrollment creation, commits the claim before provider I/O and conditions
the final update on the claim timestamp and creating status. An existing
checkout keeps its order, amount and channel. `src/invoice/provider.rs`
uses the applied fee policy from Identity and the Go inquiry fields. The
reference is Go `cmd/server/routes.go`, `internal/usecase/transaction_usecase.go`,
`internal/usecase/voucher_checkout.go` and `pkg/duitku/client.go`.

| Contract ID | Expected behavior and observed fixture result |
| --- | --- |
| billing.internal.transactions | Replays reused Go and Rust invoices across runtimes. Six concurrent requests produced one inquiry. A timeout released the claim and the retry kept the order and method. An expired NQ invoice retained NQ on reissue. Foreign tenant lookup failed. The simulator checked the signed amount and order. |
| billing.internal.transactions.cancel | Repeated cancellation created one release record and returned the voucher use. An absent enrollment returned 404 and a paid enrollment returned 409. |
| billing.internal.voucher-preview | Both runtimes returned 1,250 discount on 10,000. A wrong credential returned 401. |
| billing.internal.private-request-invoice | Both runtimes read the private scope with no-store. A foreign tenant and missing invoice returned 404. |

The Billing dump hash matched before and after the preview and missing
proof calls. The run recorded eight new transactions and eight subscriptions,
ten simulator inquiries, and one private invoice email with an idempotency
key. The exhausted quota and excessive fee cases returned 422. The fee
failure left no transaction. The simulator used a stable reference for
each merchant order. The real provider's handling of ambiguous timeouts
remains outside the local test. No background worker was added.

## Verification

Formatting, Clippy with warnings denied, locked Rust tests and builds
passed in Identity, Billing and Gateway. Relevant Go handler, repository,
use case, JWT, email, Duitku and Identity client tests passed. The Web
auth, reset and tenant session suites passed 38 tests. The fixture uses
synthetic accounts and does not require external delivery.
