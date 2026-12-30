# Endpoint matrix

All public business rows below are **Implemented** gateway registrations. Gateway handler is `ProxyToIdentityService`, `ProxyToAcademicService`, or `ProxyToBillingService`; downstream path is identical to public path. `JWT` means gateway and target service JWT middleware; “role rule not found” means no per-route role middleware was found, not that resource checks are absent. Named schema means the corresponding handler/domain DTO; standard success is the usual `{status,message,data}` envelope. Evidence for every row is `kelolakelas-api-gateway/internal/delivery/http/router.go` (lines shown) and matching service `cmd/server/main.go`.

| Method | Public path | Gateway handler → service/downstream path | Auth / role rule | Request → response / important errors | Evidence |
|---|---|---|---|---|---|
| POST | `/api/v1/auth/register` | Identity → same | public | `RegisterPayload` → `AuthUserResponse`; 400/409 | gateway:57; identity main:103 |
| POST | `/api/v1/auth/login` | Identity → same | public | `LoginPayload` (optional `device_label`) → token/user + additive `session_id`, `refresh_token`, `access_expires_at`, `refresh_expires_at`; 400/401 | gateway `routes.rs`; identity `auth.rs` (KEL-300) |
| POST | `/api/v1/auth/refresh` | Identity → same | public (`rate.public`) | `{refresh_token}` → rotated token + `refresh_token` + `session_id` + expiries (`no-store`); reuse revokes family; 400/401/503 | gateway `routes.rs`; identity `auth/refresh.rs` (KEL-300) |
| POST | `/api/v1/auth/logout` | Identity → same | `Guard::Session` | empty or `{all_devices}` → `{revoked_all}` (`no-store`); revokes `sid` or all user sessions; 400/401/503 | gateway `routes.rs`; identity `auth/refresh.rs` (KEL-300) |
| GET | `/api/v1/auth/me` | Identity → same | `Guard::Session` | none → `{user_id, email, first_name, last_name, is_parent, is_platform_admin, tenant_id, role_id, member_id, session_id, membership_count, has_multiple_memberships}` (`no-store`); 401/503 | gateway `routes.rs`; identity `auth/refresh.rs` (KEL-300) |
| PUT | `/api/v1/devices/push-token` | Identity → same | `Guard::Session` | `{token, platform, provider?, app_version?}` → `{id, session_id, tenant_id, platform, provider, app_version, last_seen_at}` (`no-store`); 400/401/403/409/503 | gateway `routes.rs`; identity `auth/devices.rs` (KEL-304) |
| DELETE | `/api/v1/devices/push-token` | Identity → same | `Guard::Session` | optional `{token?}` → `{revoked_count}` (`no-store`); 400/401/403/409/503 | gateway `routes.rs`; identity `auth/devices.rs` (KEL-304) |
| POST | `/api/v1/tenants/register` | Identity → same | public | `RegisterTenantRequest` → token/user/tenant; 400/409 | gateway:59; identity main:105 |
| GET | `/api/v1/invitations/verify` | Identity → same | public | query `token` → invitation; 400/404 | gateway:60; identity main:106 |
| POST | `/api/v1/invitations/register` | Identity → same | public | invited-user payload → user; 400/404/409 | gateway:61; identity main:107 |
| POST | `/api/v1/invitations/accept` | Identity → same | signed ordinary session; live account/Teacher/tenant locks and email match | `{token}` → `{tenant_id,member_id,role_id}`; 400 expired/invalid,401 session,403 account/persona/role,404 missing,409 used/revoked/inactive,500 unavailable | KEL-225 identity `existing_invitation.go`, gateway `router.go` |
| GET | `/api/v1/catalog/classes` | Academic → same | public | catalog filters → catalog list; 400 | gateway:63; academic main:105 |
| GET | `/api/v1/catalog/classes/:id` | Academic → same | public | UUID path → catalog class with `rating_average` and `rating_count`; 400/404 | gateway `router.go`; academic `routes.go` (KEL-159) |
| GET | `/api/v1/catalog/classes/:id/reviews` | Academic → same | public; catalog visibility policy | UUID and bounded `page`/`page_size` → PII-free review list; 400/404/503 | gateway `router.go`; academic `routes.go` (KEL-159) |
| POST | `/api/v1/billing/webhooks/duitku` | Billing → same | public, provider HMAC | `DuitkuCallbackPayload` → envelope; 400/404 | gateway:67; billing main:94 |
| POST | `/api/v1/invitations` | Identity → same | JWT tenant claim; `member:invite` | create/resend invitation → token-free response; 400/403/409 | gateway `router.go`; identity `main.go`, `invitation_handler.go` |
| GET | `/api/v1/invitations` | Identity → same | JWT tenant claim; `member:invite` | unredeemed tenant invitations, token-free; 403 | gateway `router.go`; identity `main.go`, `invitation_handler.go` |
| DELETE | `/api/v1/invitations/:id` | Identity → same | JWT tenant claim; `member:invite` | revoke pending invitation → 204; 400/403/404 | gateway `router.go`; identity `main.go`, `invitation_handler.go` |
|| GET/POST | `/api/v1/creator-requests` | Identity → same | JWT tenant claim; live active Creator in tenant | list/create pending Creator requests, never grants role; 400/403/409 | gateway router.go; identity main.go and creator_request_handler.go |
| GET | `/api/v1/platform/creator-requests` | Identity → same | JWT platform claim at gateway; live active platform assignment at identity | pending cross-tenant queue, oldest first; 401/403/500 | gateway router.go; identity main.go and platform_creator_request_handler.go |
|| POST | `/api/v1/platform/creator-requests/:id/approve` and `/reject` | Identity → same | JWT `is_platform_admin`; identity rechecks live assignment in-transaction | decide a pending Creator request atomically with audit; approve grants once (member upgrade or email-bound invitation redeemed only on acceptance), reject stores reason; 400/403/404/409 | gateway router.go; identity main.go and creator_decision_handler.go |
| GET | `/api/v1/members` | Identity → same | JWT; tenant claim only | pagination/filter → member list; 400/403 | gateway:75; identity main:114 |
| GET | `/api/v1/tutors` | Identity → same | JWT; tenant claim only | pagination/filter → tutor list; 400/403 | gateway:76; identity main:115 |
| GET | `/api/v1/members/me/membership` | Identity → same | JWT; tenant claim only; parent/platform refused by identity | none → own `{member_id, role_id, role_name, permissions}` from the active membership; 403 tenantless/inactive | gateway:154; identity main:182 |
| GET | `/api/v1/members/:id` | Identity → same | JWT; tenant scope | UUID → member; 400/404 | gateway:77; identity main:116 |
| PUT | `/api/v1/members/:id/role` | Identity → same | JWT; caller role used | update role DTO → member; 400/403/404/409 | gateway:78; identity main:117 |
| DELETE | `/api/v1/members/:id` | Identity → same | JWT; `member:delete` (active membership); own membership refused | UUID → envelope; 400/403/404/409 (self-removal, KEL-81) | gateway:79; identity main:118 |
| GET/PATCH | `/api/v1/tenant/settings` | Identity → same | JWT; tenant claim only | none / settings DTO → tenant; 400/403/404 | gateway:80,77; identity main:119-120 |
| GET/PATCH | `/api/v1/tenants/settings` | Identity → same | JWT; alias | same as singular settings path | gateway:82,79; identity main:121-122 |
| GET/PUT | `/api/v1/tenant/settings/location` | Identity → same | JWT; tenant claim only | none / location DTO → location; geocode may fail; 403 without a tenant claim | gateway:84,81; identity main:123-124 |
| GET | `/api/v1/permissions` | Identity → same | JWT; no role rule found | none → permission list | gateway:86; identity main:127 |
| GET/POST | `/api/v1/roles` | Identity → same | JWT; tenant claim only | none / create role DTO → roles/role; 400/403/409 | gateway:87,84; identity main:128-129 |
| PUT/DELETE | `/api/v1/roles/:id` | Identity → same | JWT; custom-role ownership | update DTO/none → role/envelope; 400/403/404/409 | gateway:89,86; identity main:130-131 |
| GET/POST | `/api/v1/categories` | Academic → same | JWT; tenant claim | none / category DTO → list/category; 400 | gateway:93,90; academic main:109-110 |
| PATCH | `/api/v1/categories/:id` | Academic → same | JWT; `category:update` permission and tenant scope | `UpdateCategoryRequest` partial update; blank name 422 → category; 400/403/404/422 | gateway:181; academic main:51 |
| DELETE | `/api/v1/categories/:id` | Academic → same | JWT; tenant scope | UUID → envelope; 400/404/409 | gateway:95; academic main:111 |
| GET/POST | `/api/v1/classes` | Academic → same | JWT; tenant claim | filters / class DTO → list/class; 400 | gateway:96,93; academic main:112-113 |
| GET | `/api/v1/classes/:id` | Academic → same | JWT/session; class:read, parent denied; tenant SQL scope | Saved class including unpublished; no-store;400/401/403/404/503 | gateway router.go; academic class_configuration_read.go (KEL-227) |
| GET | `/api/v1/classes/:id/schedules` | Academic → same | JWT/session; class:read + schedule:read, parent denied | Scoped100/page current/future/history; no enrollment preload;400/401/403/404/503 | gateway router.go; academic class_configuration_read.go (KEL-227) |
| POST | `/api/v1/classes/with-category` | Academic → same | JWT; tenant claim | combined DTO → class/category | gateway:98; academic main:114 |
| DELETE | `/api/v1/classes/:id` | Academic → same | JWT; tenant scope | UUID → envelope; 400/404 | gateway:99; academic main:115 |
| PATCH | `/api/v1/classes/:id` | Academic → same | JWT; `class:update` permission and tenant scope | `UpdateClassRequest` partial update; `type` immutable → class; 400/403/404/422 | gateway:100; academic main:116 |
| PATCH | `/api/v1/classes/:id/published` | Academic → same | JWT; tenant scope | publication DTO → class | gateway:101; academic main:117 |
| GET/POST | `/api/v1/students` | Academic → same | JWT; handler rules | filters / student DTO → list/student | gateway:102,99; academic main:119-120 |
| GET/PATCH/DELETE | `/api/v1/students/:id` | Academic → same | JWT; access scoped by handler/use case | UUID / update DTO → student/envelope | gateway:104,102; academic main:121-123 |
| GET/POST | `/api/v1/attendance` | Academic → same | JWT | filters / attendance DTO (`session_id` XOR `schedule_id`+`date`, KEL-134) → list/item | gateway:107,104; academic main:124-125 |
| GET/POST | `/api/v1/attendance/by-session` | Academic → same | JWT (`Guard::Tenant`, user-scoped rate limit `KEL-301`) | `session_id`+`enrollment_id` (GET) / by-session DTO (POST) → item | gateway-rust `routes.rs`; academic `session_writes.rs`, `ops_routes.rs` |
| POST | `/api/v1/attendance/bulk` | Academic → same | JWT (`Guard::Tenant`, user-scoped rate limit `KEL-301`) | bulk DTO `{session_id, items[]}` → bulk response | gateway-rust `routes.rs`; academic `session_writes.rs` |
| GET/PATCH | `/api/v1/attendance/:id` | Academic → same | JWT | UUID / update DTO → item | gateway:109,106; academic main:126-127 |
| GET/POST | `/api/v1/reports` | Academic → same | JWT | filters / report DTO → list/item | gateway:111,108; academic main:128-129 |
| GET/PATCH/DELETE | `/api/v1/reports/:id` | Academic → same | JWT | UUID / update DTO → item/envelope | gateway:113,111; academic main:130-132 |
| GET/POST | `/api/v1/schedules` | Academic → same | JWT | filters / initial schedules DTO → list/created schedules | gateway:118,115; academic main:118,141 |
| DELETE | `/api/v1/schedules/:id` | Academic → same | JWT | UUID → envelope | gateway:120; academic main:142 |
| PUT | `/api/v1/schedules/permanent` | Academic → same | JWT | permanent change DTO → schedules/sessions | gateway:121; academic main:143 |
| PUT | `/api/v1/schedules/:id/permanent` | Academic → same | JWT | permanent change DTO → schedules/sessions | gateway:122; academic main:144 |
| PATCH/PUT | `/api/v1/schedules/tutor-permanent` | Academic → same | JWT | permanent tutor DTO → schedules/sessions | gateway:123,121; academic main:145,147 |
| PATCH/PUT | `/api/v1/schedules/:id/tutor-permanent` | Academic → same | JWT | permanent tutor DTO → schedules/sessions | gateway:124,122; academic main:146,148 |
| GET | `/api/v1/sessions` | Academic → same | JWT | filters → session list | gateway:129; academic main:151 |
| GET/DELETE | `/api/v1/sessions/:id` | Academic → same | JWT | UUID → session/envelope | gateway:130,127; academic main:152-153 |
| GET | `/api/v1/sessions/:id/attendees` | Academic → same | JWT | UUID → attendees | gateway:132; academic main:158 |
| POST | `/api/v1/sessions/reschedule` | Academic → same | JWT | reschedule DTO → changed session | gateway:133; academic main:154 |
| POST | `/api/v1/sessions/:id/reschedule` | Academic → same | JWT | reschedule DTO → changed session | gateway:134; academic main:155 |
| PATCH | `/api/v1/sessions/substitute-tutor` | Academic → same | JWT | substitute tutor DTO → changed session | gateway:135; academic main:156 |
| PATCH | `/api/v1/sessions/:id/substitute-tutor` | Academic → same | JWT | substitute tutor DTO → changed session | gateway:136; academic main:157 |
| GET | `/api/v1/enrollments` | Academic → same | JWT; tenant/parent scoped use case | filters → enrollment list (each item may carry an optional `schedule` summary, KEL-70) | gateway:139; academic main:136 |
| GET | `/api/v1/enrollments/:id` | Academic → same | JWT; tenant/parent scoped use case | UUID → enrollment (optional `schedule` summary, KEL-70) | gateway:140; academic main:137 |
| PATCH | `/api/v1/enrollments/:id/schedule` | Academic → same | JWT; parent required | schedule assignment DTO → enrollment; 403/409/422 | gateway:141; academic main:138 |
| POST | `/api/v1/enrollments/:id/cancel` | Academic → same | JWT; parent required | none → cancelled enrollment; 403/404/409 | gateway:142; academic main:135 |
| PUT | `/api/v1/enrollments/:id/review` | Academic → same | JWT; parent and eligible owned enrollment | rating 1–5, optional comment <=2000 characters → one upserted review; 400/403/404 | gateway `router.go`; academic `routes.go` (KEL-159) |
| POST | `/api/v1/tenants/:tenant_id/enrollments` | Academic → same | JWT; parent takes public flow, else claim must equal path | enrollment DTO + `Idempotency-Key` → enrollment/payment; 400/403 | gateway:143; academic main:133 |
| POST | `/api/v1/catalog/classes/:class_id/enrollments` | Academic → same | JWT; parent required | public enrollment DTO + `Idempotency-Key` → enrollment/payment; 403/409/422 | gateway:144; academic main:134 |
| POST | `/api/v1/catalog/classes/:class_id/schedule-requests` | Academic → same | JWT parent, student ownership | slots/billing cycle → 201 pending; invalid 4xx, duplicate 409 | gateway `router.go`; academic `routes.go` (KEL-107) |
| GET | `/api/v1/schedule-requests` | Academic → same | JWT parent own scope or tenant `enrollment:read` | optional status filter → scoped list | gateway `router.go`; academic `routes.go` (KEL-107) |
| GET | `/api/v1/schedule-requests/:id` | Academic → same | JWT parent own scope or tenant `enrollment:read` | detail; foreign ID 404 | gateway `router.go`; academic `routes.go` (KEL-107) |
| POST | `/api/v1/schedule-requests/:id/approve` | Academic → same | JWT tenant `enrollment:update`; parent denied | pending → enrollment, private schedules, checkout; foreign 404, decided 409, fee rejection 422 | gateway `router.go`; academic `routes.go` (KEL-108) |
| POST | `/api/v1/schedule-requests/:id/reject` | Academic → same | JWT tenant `enrollment:update` | optional reason and validated `recommended_slots` → rejected; foreign 404, decided 409 | gateway `router.go`; academic `routes.go` (KEL-107, KEL-115) |
| POST | `/api/v1/schedule-requests/:id/recommendation/accept` | Academic → same | JWT owning parent | recommended slots → enrollment and checkout; foreign 404, invalid state 409, fee rejection 422 | gateway `router.go`; academic `routes.go` (KEL-115) |
| POST | `/api/v1/schedule-requests/:id/recommendation/decline` | Academic → same | JWT owning parent | rejected offer → declined; foreign 404, invalid state 409 | gateway `router.go`; academic `routes.go` (KEL-115) |
| POST | `/api/v1/schedule-requests/:id/cancel` | Academic → same | JWT owning parent | pending → cancelled; foreign 404, decided 409 | gateway `router.go`; academic `routes.go` (KEL-107) |
| GET | `/api/v1/billing/transactions` | Billing → same | JWT; tenant members `billing:read` (identity `CheckPermission`), parents own scope | query → transaction list; 403/503 | gateway:147; billing `cmd/server/routes.go` |
| GET | `/api/v1/billing/transactions/summary` | Billing → same | JWT; tenant members `billing:read`; parents refused (403) before identity | `from`/`to` UTC dates → paid totals per currency; 400/401/403/503 | gateway `router.go` (protected, before `/:id`); billing `cmd/server/routes.go` (KEL-58) |
| GET | `/api/v1/billing/transactions/export` | Billing → same | JWT; tenant members `billing:read`; parents refused (403) before identity | list filters (defaults `status=paid`, `date_by=paid_at`, last 30 UTC days) → `text/csv` attachment; 400/401/403/503 | gateway `router.go` (protected, before `/:id`, KEL-147); billing `cmd/server/routes.go` (KEL-147) |
| GET | `/api/v1/billing/transactions/:id` | Billing → same | JWT; tenant members `billing:read`, parents own scope | UUID → transaction; 403/404/503 | gateway:148; billing `cmd/server/routes.go` |
| GET | `/api/v1/billing/wallet` | Billing → same | JWT; tenant members `billing:read`; parents refused (403) before identity | wallet balance; zero when no wallet (sandbox never credits) | gateway `router.go` (protected); billing `cmd/server/routes.go` (KEL-142) |
| GET | `/api/v1/billing/ledger` | Billing → same | JWT; tenant members `billing:read`; parents refused (403) before identity | paged ledger mutations, newest first; 400 bad pagination | gateway `router.go` (protected); billing `cmd/server/routes.go` (KEL-142) |
| GET | `/api/v1/billing/bank-accounts` | Billing → same | JWT; tenant members `billing:withdraw`; parents refused (403) before identity | payout accounts, numbers masked to last 4, primary first | gateway `router.go` (protected); billing `cmd/server/routes.go` (KEL-142) |
| POST | `/api/v1/billing/bank-accounts` | Billing → same | JWT; tenant members `billing:withdraw`; parents refused (403) before identity | create payout account; masked response | gateway `router.go` (protected); billing `cmd/server/routes.go` (KEL-142) |
| PATCH | `/api/v1/billing/bank-accounts/:id` | Billing → same | JWT; tenant members `billing:withdraw`; parents refused (403) before identity | update payout account; 404 foreign | gateway `router.go` (protected); billing `cmd/server/routes.go` (KEL-142) |
| DELETE | `/api/v1/billing/bank-accounts/:id` | Billing → same | JWT; tenant members `billing:withdraw`; parents refused (403) before identity | soft delete; 409 when primary with active withdrawal | gateway `router.go` (protected); billing `cmd/server/routes.go` (KEL-142) |
| POST | `/api/v1/billing/bank-accounts/:id/set-primary` | Billing → same | JWT; tenant members `billing:withdraw`; parents refused (403) before identity | atomic set-primary, exactly one primary per tenant | gateway `router.go` (protected); billing `cmd/server/routes.go` (KEL-142) |
| GET | `/api/v1/platform/withdrawals` | Billing → same | JWT platform claim at gateway; live active platform assignment + factor version at billing | cross-tenant `requested` queue oldest first by default, `page`/`page_size` (max 100), full unmasked destination; `?status=decided` returns paid/rejected decision history newest first, unknown status 400; 401/403/503 | gateway `router.go`; billing `cmd/server/routes.go`, `platform_withdrawal_handler.go` (KEL-144, KEL-163) |
| POST | `/api/v1/platform/withdrawals/:id/paid` | Billing → same | JWT platform claim at gateway; live active platform assignment + factor version at billing | `{transfer_reference}` required unique → `paid` with release + outflow ledger; 400/403/404/409/503 | gateway `router.go`; billing `cmd/server/routes.go`, `platform_withdrawal_handler.go` (KEL-144) |
| POST | `/api/v1/platform/withdrawals/:id/reject` | Billing → same | JWT platform claim at gateway; live active platform assignment + factor version at billing | `{reason}` required → `rejected` with release ledger; 400/403/404/409/503 | gateway `router.go`; billing `cmd/server/routes.go`, `platform_withdrawal_handler.go` (KEL-144) |
| GET | `/api/v1/chat/conversations` | Chat → same | JWT + session check; tenant claim or parent bypass | page/page_size → visible conversation array | gateway `router.go` (`ProxyToChatService`); chat `cmd/server/main.go` (KEL-122) |
| POST | `/api/v1/chat/conversations` | Chat → same | JWT + session check; tenant claim or parent bypass | kind/staff|schedule_request|report + subject → 201/200 conversation (KEL-122); users cannot create `notification` rows — those are written only by the internal endpoint below (KEL-154) | gateway `router.go`; chat `cmd/server/main.go` (KEL-122) |
| GET | `/api/v1/chat/conversations/:id` | Chat → same | JWT + session check; tenant claim or parent bypass | UUID → conversation; invisible 404 | gateway `router.go`; chat `cmd/server/main.go` (KEL-122) |
| GET | `/api/v1/chat/conversations/:id/messages` | Chat → same | JWT + session check; tenant claim or parent bypass | limit/before → newest-first messages | gateway `router.go`; chat `cmd/server/main.go` (KEL-122) |
| POST | `/api/v1/chat/conversations/:id/messages` | Chat → same | JWT + session check; tenant claim or parent bypass | body + client_message_id → 201 message/idempotent replay | gateway `router.go`; chat `cmd/server/main.go` (KEL-122) |
| POST | `/api/v1/chat/conversations/:id/read` | Chat → same | JWT + session check; tenant claim or parent bypass | no body → 200 | gateway `router.go`; chat `cmd/server/main.go` (KEL-122) |
| POST | `/api/v1/chat/ws-tickets` | Chat → same | JWT + session check; tenant claim or parent bypass (gateway); chat-service validates JWT again when minting | Bearer → ticket + expires_at | gateway `router.go`; chat `internal/delivery/http/ws.go` (KEL-121, KEL-122) |
| GET | `/api/v1/chat/ws?ticket=<ticket>` | Chat → same | no gateway JWT; chat-service single-use ticket; gateway explicit `Origin` check (foreign `Origin` 403 before upstream) | valid ticket → 101 upgrade; otherwise 401 | gateway `router.go` (`ProxyToChatWS`); chat `internal/delivery/http/ws.go` (KEL-121, KEL-122) |

There is no user-facing invoice-creation route. `POST /api/v1/billing/transactions` is **Not found** in the gateway: it was deliberately removed (commit `bdaa8797b05d7e5bc85d6d6fe3e043196d62ca60`, “block user-facing invoice creation”), and `kelolakelas-api-gateway/internal/delivery/http/router_test.go` (`TestUserFacingBillingTransactionCreationIsNotRouted`) asserts the path returns 404. Invoice creation exists only at `POST /internal/billing/transactions` below; see [billing API](billing.md) and [ADR 0014](../decisions/014-parent-enrollment-checkout.md).

## Cross-cutting gateway errors

**Implemented:** every proxied row above can additionally fail before or at the gateway, independently of the downstream handler's own errors. These failures use the same `{status,message,data}` envelope and apply to every `/api/v1` route:

| Condition | Status | `message` |
|---|---|---|
| Downstream does not answer within `PROXY_UPSTREAM_TIMEOUT_SECONDS` (default 30) | `504` | `Upstream service timed out` |
| Downstream cannot be reached | `502` | `Upstream service is unavailable` |
| Request body exceeds `PROXY_MAX_BODY_BYTES` (default 1 MiB) | `413` | `Request body exceeds the configured limit` |

The `502`/`504` responses never name the downstream host, path, or transport error. `GET /health`, `GET /ready`, `GET /swagger`, the prefixed Swagger UIs, and `OPTIONS` preflight are not proxied and are unaffected. Evidence: gateway `internal/delivery/http/handler/proxy_handler.go`, `internal/delivery/http/middleware/error_response.go`, `internal/delivery/http/middleware/body_limit_middleware.go`; see [ADR 0021](../adr/0021-bounded-gateway-proxy-and-error-envelope.md).

**Implemented (KEL-122):** `GET /api/v1/chat/ws` is the one proxy exempt from the upstream deadline: the hijacked WebSocket connection outlives any single request bound by design, so the shared `PROXY_UPSTREAM_TIMEOUT_SECONDS` deadline would cut every long-lived socket. Without `CHAT_SERVICE_URL` it answers `503` `Chat service is unavailable` like the REST chat routes; otherwise it forwards with no deadline. See [ADR 0048](../adr/0048-gateway-chat-websocket-forwarding.md).

## Internal, non-gateway endpoints

| Method/path | Target authentication | Purpose / evidence |
|---|---|---|
| GET `/internal/chat-context/schedule-requests/:id` | internal credential | Minimal schedule-request context for chat-service, 400 invalid UUID, 404 absent or deleted related student/class; no gateway route (KEL-118); academic `cmd/server/routes.go` |
| GET `/internal/chat-context/reports/:id` | internal credential | Minimal report context for chat-service, 400 invalid UUID, 404 absent or deleted report/enrollment/student/class; no gateway route (KEL-118); academic `cmd/server/routes.go` |
| PUT `/internal/enrollments/:id/activate` | internal credential | Billing activates a paid pending enrollment; `kelolakelas-academic-service/cmd/server/main.go:162` |
| PUT `/internal/enrollments/:id/release` | internal credential | Billing releases the seat of a pending enrollment whose payment failed or expired (KEL-26, [ADR 0012](../adr/0012-release-enrollment-seat-on-failed-payment.md)); idempotent, 409 for a non-releasable status; `kelolakelas-academic-service/cmd/server/main.go:163` |
| PUT `/internal/enrollments/:id/suspend` | internal credential | Billing parks an active enrollment whose payment lapsed (KEL-149, [ADR 0050](../adr/0050-enrollment-suspend-resume-end.md)); `active` → `suspended`, idempotent, 409 for a non-suspendable status; `kelolakelas-academic-service/cmd/server/routes.go` |
| PUT `/internal/enrollments/:id/resume` | internal credential | Billing restores a suspended enrollment after late payment (KEL-149, [ADR 0050](../adr/0050-enrollment-suspend-resume-end.md)); `suspended` → `active` under row+schedule lock, idempotent, 409 when full/ended/re-enrolled (stays suspended); `kelolakelas-academic-service/cmd/server/routes.go` |
| PUT `/internal/enrollments/:id/end` | internal credential | Billing ends an active or suspended enrollment permanently, e.g. after a manual refund (KEL-149, [ADR 0050](../adr/0050-enrollment-suspend-resume-end.md)); → `dropped`, idempotent, 409 for `pending`/terminal; `kelolakelas-academic-service/cmd/server/routes.go` |
| POST `/internal/billing/transactions` | internal credential | Academic creates a billing invoice; `kelolakelas-billing-service/cmd/server/main.go:102` |
| POST `/internal/billing/transactions/cancel` | internal credential | Academic withdraws the unpaid invoice of a cancelled enrollment (KEL-27, [ADR 0016](../adr/0016-cancel-pending-enrollment.md)); idempotent, 404 when no transaction exists, 409 once the transaction settled; `kelolakelas-billing-service/cmd/server/main.go:103` |
| GET `/internal/billing/reconciliations` | internal credential | Operator lists durable reconciliation jobs, optionally filtered by the four statuses the state machine writes; unknown status answers 400; 503 when no store is configured (KEL-29); `kelolakelas-billing-service/cmd/server/main.go:107` |
| POST `/internal/billing/reconciliations/requeue` | internal credential | Operator moves at most 200 `terminal_failed` jobs back to `pending` without a provider callback; only `terminal_failed` rows match, so replaying it never resets a pending, in-flight, or completed job (KEL-29); `kelolakelas-billing-service/cmd/server/main.go:108` |
| POST `/internal/notifications` | `X-Internal-Service-Credential` shared internal credential | Sibling service writes an idempotent system message into the (tenant, parent) notification conversation for chat; no gateway route (KEL-154); chat `cmd/server/main.go` |
