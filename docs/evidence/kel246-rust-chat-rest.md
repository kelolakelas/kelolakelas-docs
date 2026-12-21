# KEL-246: Chat Rust scoped REST and shared persistence

[Chat Rust PR #4](https://github.com/kelolakelas/kelolakelas-chat-service-rust/pull/4) merged as `2ee4947abc5318e2e6a93412489c468b870a226d` (tested head `8cc5d0d2736c10b5fc34bd0f3d6591d59f36ae3f`). [Gateway Rust PR #18](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/18) merged as `013254985220b7953e5daedb2439dd5acebabb95` (tested head `31c859d750601ac4ee76aa74f856bcac2f9bbadc`). Both squash trees equal their measured heads and are reachable from fetched `origin/main`. Go Chat reference: `2ddc1be448accd14353ec82a534e4eab6d2faa03`.

## Scope and implementation

- `src/auth.rs`, `src/http.rs` and `src/service.rs` enforce signed JWT scope, live membership and strict permission verdicts through Go Identity, and stored ownership/context. Go Academic supplies credential-protected context on creation (`src/peers.rs`). Scope precedes SQL pagination; unavailable dependencies fail closed. Parent notification history is readable by its owner, but cannot be replied to.
- `src/store.rs` uses the existing schema, including NULL system sender, unread count, stable timestamp/UUID ordering and monotonic reads. The unique `(conversation_id, sender_user_id, client_message_id)` constraint arbitrates concurrent sends. One transaction inserts and advances `last_message_at` only on a new message; replay selects the original row. No new DDL.
- `ops/local/launcher` declares exactly six contracts. Gateway `ops/local/inventory.{json,py}` attributes their ownership without changing routing.

| Contract ID | REST route |
|---|---|
| `gateway.http.get.bc60aff0edd71c38` | GET `/api/v1/chat/conversations` |
| `gateway.http.post.bc60aff0edd71c38` | POST `/api/v1/chat/conversations` |
| `gateway.http.get.0cb42da8eb0ffe03` | GET `/api/v1/chat/conversations/:id` |
| `gateway.http.get.cb3ac598036759d0` | GET `/api/v1/chat/conversations/:id/messages` |
| `gateway.http.post.cb3ac598036759d0` | POST `/api/v1/chat/conversations/:id/messages` |
| `gateway.http.post.94e2c3c299280e16` | POST `/api/v1/chat/conversations/:id/read` |

## Validation

- Run 161 committed-head plan `9928b5520df1594a49cf580aeac73d5cfa9115474be19dfa6a2de779b41862c3`, collection `leaf-parity-live-8cf17bd4ebfd42d3857b07bd8c9afe47`: 12/12 contract-fixture rows PASS, execution-evidence/v2 `domainProof: true`. The trusted collector executes four independent arms (Go/Rust, fresh v4/legacy v3→4), rebuilding/resetting fixtures and preserving database rows across owner changes. 26 cases per arm, 104 executions and 456 HTTP requests. Captures include semantic SQL rows, DTO/status, Redis route counts and TTL, peer SQL, sink events, process ownership and teardown. Volatile IDs/timestamps are normalized only after relational/time-window validation. The sealed Go fixture admits only measured race winners.
- Go→Rust, Rust→Go and concurrent same-key send return identical message DTOs (201 each), with message counts 28→29→29 in both fixtures. Create 201 then replay 200; repeated read 2→3→3 rows, future watermark not regressed. Two tenants and two parents, denied/revoked membership, permission revocation, invalid cursor, anonymous/direct guards and dependency outages are exercised. Tenant membership revocation yields 403/404, Identity outage 503 for six member requests and 200 for the authorized parent detail; Academic outage yields 503 create and 200 existing detail. No peer DB or external sink change for the cases.
- Land reran the actual comparator against independent raw captures: corrupted candidate error text failed `gateway.http.get.bc60aff0edd71c38` in each fixture, missing owner and missing case were rejected. Fresh sanctioned `refresh`/`prove` on final content and again on committed heads both exited 0. Independent merge validations READY and consumed for Chat generation `15fb5d965cb14c2bbed001b40e0ab576` (620.63s) and Gateway generation `9d87379897d74940acd4ef078184fede` (620.40s), 13/13 cleanup entries absent each. No owned network/container remains from these validations.
- Implementer ran six pinned Go race-test packages and the real Next.js + Go Gateway browser `chat-cutover` (run 161), 7/7 checks: history/inbox, Go send, outage no write, Rust retry persistence, create, read and owned switch. No provider egress. Browser artifact `browser-write-610dd01d8a4c4d7a907319043960d30a/browser-write-smoke.json`.
- Land independently reran `cargo fmt --all -- --check`, `cargo clippy --locked --all-targets --all-features -- -D warnings`, `cargo check --locked --all-targets --all-features`, `cargo test --locked --all-features`, `cargo build --locked --all-features` on each repo: 5 Chat tests, 44 Gateway Rust tests and 15 Python regressions, all exit 0. No separate review session (owner decision); land audited source, fixture stimulus and captures.
- Exact-head PR CI [Chat](https://github.com/kelolakelas/kelolakelas-chat-service-rust/actions/runs/50703890809) and [Gateway](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/actions/runs/50703913148): `gate` and `gate-macos` successful. Post-merge [Chat main](https://github.com/kelolakelas/kelolakelas-chat-service-rust/actions/runs/50706143669) and [Gateway main](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/actions/runs/50707546199) also successful on exact squash SHA.

## Limits

Local REST parity only, not an aggregate cutover. Go remains the deployed implementation. Existing Go migrations, Next.js, ticket/WS fan-out and credential-only lifecycle/payment/notification writes are unchanged. The new local binary does not own those routes or prove full service lifecycle, production credentials, deployment or production load behavior. Keep direct service/peer traffic private; the fixture's plaintext Identity gRPC is not a new production security guarantee. No approved product delta.
