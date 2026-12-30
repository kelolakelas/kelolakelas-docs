# Chat API (KEL-119, KEL-120, KEL-121, KEL-122, KEL-154)

**Implemented (KEL-303), Rust multi-instance Redis WS tickets & Pub/Sub:** when `REDIS_URL` or `REDIS_HOST` is configured on `kelolakelas-chat-service-rust` (supports `rediss://` / `REDIS_TLS=true`), single-use WebSocket tickets are stored as SHA-256 hex keys in Redis and consumed atomically via Lua `GET`+`DEL`, and `message.created` / `conversation.read` events fan out across replicas via Redis Pub/Sub (origin-filtered to avoid self-echo). Per-frame visibility/revocation rechecks (`1008`) remain enforced before every frame leaves the socket. **Mobile reconnect contract:** mobile clients must close the WebSocket when entering background, perform REST catch-up on foreground (`GET /conversations/{id}/messages`), and mint a fresh ticket (`POST /api/v1/chat/ws-tickets`) without sending a browser `Origin` header.

**Implemented (KEL-254), local Rust parity:** `POST /api/v1/chat/ws-tickets` and `GET /api/v1/chat/ws` now also run on the Rust Chat leaf with the ticket, event, limit and close behaviour described under Realtime WebSocket below. No production routing change. [Contract IDs and measurements](../evidence/kel254-chat-websocket.md).

**Implemented (KEL-253), local Rust parity:** the three credential-only internal POST routes (`/internal/notifications`, `/internal/schedule-request-payment-links`, `/internal/private-request-events`) now also run on the Rust Chat leaf with Go-equal decoding, constant-time credential guard, scoped room lock, post-lock projection refresh and SQL wall-clock expiry; still served directly by Chat and never gateway-proxied. WebSocket/tickets are covered by KEL-254 above; deployment remains Go-owned, with no production routing change. [Contract IDs and measurements](../evidence/kel253-chat-internal-writes.md).

**Implemented (KEL-246), local Rust parity:** the six conversation/message/read REST routes below run on the Rust Chat leaf with the same verified actor scope, SQL data, success/error envelopes and retry semantics on fresh and migrated legacy fixtures. Ticket/WS are covered by KEL-254 and the three internal writes by KEL-253 above; no production routing change. [Contract IDs and measurements](../evidence/kel246-rust-chat-rest.md).

**Implemented (KEL-129):** internal-only `POST /internal/schedule-request-payment-links` requires `X-Internal-Service-Credential`, not a browser JWT. Academic supplies request/tenant/parent/transaction UUIDs, checkout URL and trusted `invoice_expires_at`. Chat checks academic context independently and atomically inserts/replays one system message in the request conversation, rejecting expiry after lock wait. It is not gateway-proxied. Contract, errors and invariants: [ADR 0063](../adr/0063-private-payment-link-chat.md). Evidence: chat `internal/chat/payment_link.go`, `internal/postgres/payment_link.go`, PR #6 squash `4a3f9d6b6bdf12ec21cfdb390127ee24e025c807`.

The chat service directly serves these routes under `/api/v1/chat`; since KEL-122 they are also wired through the gateway behind its JWT/session/tenant checks (see [gateway](gateway.md) and [ADR 0048](../adr/0048-gateway-chat-websocket-forwarding.md)). Every route requires `Authorization: Bearer <JWT>` with the shared HS256 secret. Tenant, role, member and user identifiers come from verified claims, never a supplied tenant header. Responses use `{ "status": "success|error", "message": "...", "data": ... }`.

| Method | Route | Input | Success |
|---|---|---|---|
| GET | `/api/v1/chat/conversations` | `page` default 1, `page_size` default 20, max 100 | 200, visible conversation array |
| POST | `/api/v1/chat/conversations` | `{"kind":"staff"}` or `{"kind":"schedule_request","subject_id":"<UUID>"}` or `{"kind":"report","subject_id":"<UUID>"}` | 201 when new, 200 when existing; conversation |
| GET | `/api/v1/chat/conversations/{id}` | UUID | 200, conversation |
| GET | `/api/v1/chat/conversations/{id}/messages` | `limit` default 20, max 100; optional `before` message UUID | 200, newest-first message array |
| POST | `/api/v1/chat/conversations/{id}/messages` | `{"body":"plain text","client_message_id":"stable retry key"}` | 201, new or prior message for same key |
| POST | `/api/v1/chat/conversations/{id}/read` | no body required | 200, `data: null` |

Conversation fields: `id`, `tenant_id`, `kind` (`staff`, `schedule_request`, `report`, `notification` since KEL-154), `subject_id`, `parent_user_id`, `member_user_id`, `context`, `created_by_user_id`, `created_at`, `last_message_at`, `last_message` (optional), `unread_count`. Message fields: `id`, `conversation_id`, `sender_user_id` (null for system messages since KEL-154), `sender_kind` (`parent`, `member`, `system` since KEL-154), `body`, `client_message_id`, `created_at`. Body is trimmed and limited to 1–2000 Unicode code points; unrecognized JSON fields are rejected. A repeated client key for the same conversation and sender returns the originally stored message, not a new write. Notification rows are never user-creatable (`POST /api/v1/chat/conversations` rejects kind `notification`); they are written only through the internal endpoint below.

Invalid JWT returns 401; invalid request 400; missing or invisible conversation 404; unsupported method 405; internal errors 500 with generic wording. A parent cannot access staff conversations. Staff owners can access their own conversation; other tenant members need `chat:manage` from identity, with actual permission denial masked as404 and permission/membership dependency failures returned as503 (KEL-223). Staff listing is tenant-filtered; parent listing covers their conversations across tenants. Notification conversations are parent-only: the owning parent reads them through the same JWT routes, but any send into one answers 403 (`Operation not allowed`) and tenant members never see them on any path. Unauthorized detail is masked as 404. `GET /health` is unauthenticated and independent of the chat routes.

## Internal notifications (KEL-154)

Sibling services write system messages directly to chat without user JWTs. `POST /internal/notifications` is served by chat-service itself and is deliberately not proxied through the gateway (see [ADR 0053](../adr/0053-internal-system-notification-channel.md)).

| Method | Route | Input | Success |
|---|---|---|---|
| POST | `/internal/notifications` | `{"tenant_id":"<UUID>","parent_user_id":"<UUID>","body":"plain text","idempotency_key":"stable sender key","kind?":"system_notification|billing_paid|billing_failed|billing_renewal|billing_expired","enrollment_id?":"<UUID>","transaction_id?":"<UUID>"}` with `X-Internal-Service-Credential: <shared credential>` | 201 with the message when new, 200 with the existing message on idempotent replay |

The credential is compared constant-time (SHA-256 + `subtle.ConstantTimeCompare`, ported from academic's `InternalServiceAuth` to `net/http`); a missing or wrong credential answers 401, and an unconfigured server credential fails closed on every request. Invalid UUIDs, an empty/overlong body, a missing key, unknown fields, or trailing JSON answer 400; non-POST answers 405; upstream store failure answers 503 or generic 500.

The write targets exactly one conversation scoped to `(tenant_id, parent_user_id)` (`subject_id = parent_user_id`, enforced by the `conversations_participants_check` CHECK and re-checked in `Store.Notify` after the upsert): tenant and parent live in the body rather than the path so a misrouted URL can never put a message into the wrong scope. The message is stored with `sender_kind=system` and `sender_user_id=NULL` (JSON `sender_user_id: null` for these rows), idempotent through the partial unique index `messages_system_idempotency` on `(conversation_id, client_message_id) WHERE sender_kind='system'` plus `ON CONFLICT DO NOTHING` followed by a SELECT of the existing row, all inside one transaction. WS fan-out (`message.created`) fires only for newly created messages, so an idempotent replay never re-broadcasts, and the parent's unread count counts system rows (`IS DISTINCT FROM` in the unread subquery). KEL-154 supplies the channel only. Since KEL-155, academic dispatches session/absence outbox messages to this endpoint; push and WhatsApp remain unimplemented. Academic email dispatch is separate and its live Resend verification is pending.

**Implemented (KEL-154):** `internal/delivery/http/handler.go` (`notifyInternal`, `internalCredentialOk`), `internal/chat/chat.go` (`Service.NotifyInternal`, `ErrForbidden` on `Send` into notification rows, `conversationKinds` allowlist shared by `Visible` and `visibleFrozen`, nullable `SenderUserID`), `internal/postgres/store.go` (`Store.Notify`, `ListOwner` includes `notification`, unread subquery counts system rows), `cmd/server/main.go` (route registration before JWT dispatch, `InternalCredential` wiring), `migrations/000003_notification.{up,down}.sql` (rollback refuses while notification data exists). Sources: [chat-service PR #4](https://github.com/kelolakelas/kelolakelas-chat-service/pull/4), squash `db7136962a3fff585fece2992c3025e1f8215296`.

## Realtime WebSocket (KEL-121)

The socket is server-to-client only: messages keep flowing through REST `POST .../messages`, and the server fans out events over WebSocket. Browsers cannot send an `Authorization` header on upgrade, so the client first mints a single-use ticket over authenticated HTTP, then upgrades with it in the query string. The JWT itself is never sent in the query.

| Method | Route | Input | Success |
|---|---|---|---|
| POST | `/api/v1/chat/ws-tickets` | `Authorization: Bearer <JWT>` | 200, `data: {"ticket": "<opaque>", "expires_at": "<RFC3339Nano>"}` |
| GET | `/api/v1/chat/ws?ticket=<ticket>` | valid, unused, unexpired ticket | 101 upgrade; otherwise 401 with no upgrade |

Ticket rules: at least 32 bytes of crypto-random entropy, returned once as plaintext and stored only as a SHA-256 hash; valid at most 60 seconds; single-use with atomic consume (concurrent double-use lets exactly one caller win); bound to `user_id`, `tenant_id`, `role_id`, `member_id`, `is_parent` and the token `exp`. Missing/invalid JWT on the ticket endpoint answers 401; an unconfigured store answers 500.

Events are JSON `{ "type": ..., "conversation_id": ..., ... }`: `message.created` carries the conversation ID and the message after another participant's REST send; `conversation.read` carries the conversation ID, reader `user_id` and `read_at` after a REST `/read`. Fan-out reaches only connections whose frozen connect-time rights pass the same visibility boundary as REST (`internal/chat/chat.go` `Service.Visible`); rights `chat:manage`/`report:read` are evaluated once at connect, as an upper bound. Since KEL-223 the connection pump additionally revalidates persisted visibility immediately before each queued frame is written; denial or dependency failure closes with1008 and no payload. New grants still require reconnect.

Liveness: server ping every 30 s, close after two missed pong intervals; close at token `exp` or after a 30-minute connection lifetime, whichever comes first (the client then mints a new ticket). Client frames are capped at 4 KB and each user holds at most 5 concurrent connections; a 6th registration is refused with a policy-violation close. A slow consumer whose 16-event buffer fills is disconnected instead of blocking the hub. Fan-out is in-memory for a single instance (multi-instance is out of scope; see known gaps). Shutdown closes every connection with the normal-close code.

**Implemented (KEL-121):** `internal/chat/wsticket.go` (`TicketStore`), `internal/chat/wshub.go` (`WSHub`, `WSEvent`), `internal/delivery/http/ws.go` (ticket issue, upgrade, connection pump), `internal/chat/chat.go` (`Service.Hub` broadcast on `Send`/`Read`, `Service.Rights`), `cmd/server/main.go` (hub/ticket wiring, `hub.Close()` on shutdown). Sources: [chat-service PR #3](https://github.com/kelolakelas/kelolakelas-chat-service/pull/3), squash `0fd73a2a69981677db3cf6fe6bb4914e40dffd5e`.

**Implemented (KEL-120):** For `schedule_request` and `report`, `subject_id` is mandatory and must resolve through academic's credential-protected internal context endpoint. Schedule-request creation allows the owning parent or a matching-tenant `chat:manage` member; report creation permits only a matching-tenant `report:read` member. The student parent and members with the kind's permission can see and reply to the persisted conversation; other callers see 404. Context snapshots include `class_name`, `student_first_name`, `report_title`, and `tenant_name`; read paths use stored participants and do not call academic. Academic not-found returns 404; academic outage/5xx yields generic 503 on creation while existing conversations remain readable. Staff creation remains `{"kind":"staff"}` without `subject_id`. Sources: `pkg/academic/client.go`, `internal/chat/chat.go`, `internal/postgres/store.go`, `internal/delivery/http/handler.go`, [PR #2](https://github.com/kelolakelas/kelolakelas-chat-service/pull/2), squash `d99fa2423426490396a9a64658a2d40d6a7e4135`.

Staff baseline: [PR #1](https://github.com/kelolakelas/kelolakelas-chat-service/pull/1), squash `b434adaf2ba849d6202d6c69e36337ea623305cb`. System messages are `sender_kind=system` with null `sender_user_id` only (see internal notifications above).

## Inbox recovery and authorization failures (KEL-223)

The existing page/page_size visible-array contract remains compatible. Web offers
older-page navigation and revalidates the selected room outside the page window.
Production chat checks active tenant membership even for staff owners through the
existing identity membership RPC. Inactive membership:403 list, masked404 detail;
permission denial:authorized subset/404 detail; upstream membership/permission
error or malformed reply:503, without a partial successful list. Parent ownership
does not depend on tenant permission RPC. No schema or new public route. See
[ADR0079](../adr/0079-chat-inbox-pagination-and-live-revalidation.md).


## Automatic private lifecycle messages (KEL-226)

**Implemented:** credential-only POST `/internal/private-request-events` accepts exactly event_id, request_id, tenant_id, parent_id UUIDs. Unknown fields (including sender/body) are rejected400; missing/wrong credential401. Chat resolves the persisted Academic proof and validates exact event/request/tenant/parent, version and kind/actor shape; scope denial404, dependencies unavailable503. Successful data is the existing message shape (parent/member actor), status201 for insertion and200 for idempotent replay.

The same schedule_request room freezes its parent; source_event_id uniquely identifies one logical event globally. Delivery refreshes proof/invoice after the room lock and checks wall-clock expiry at insertion. Pending active invoices include authoritative URL/deadline; paid/terminal/elapsed invoices omit a payable link. Public Send refuses the reserved `private-event:` client key namespace. Typed lifecycle text may be8192 code points; ordinary public user text remains2000. New rows use existing unread/read and single-instance WS fan-out; replay neither rebroadcasts nor advances last_message_at. Manual system payment-link and notification contracts are unchanged. Sources: chat `internal/chat/private_lifecycle.go`, `internal/postgres/private_lifecycle.go`, `internal/delivery/http/private_lifecycle.go`; [ADR0082](../adr/0082-durable-private-request-chat-events.md).
