# ADR 0096: Rotating Refresh Tokens, Per-Device Logout, and `/api/v1/auth/me`

Status: accepted for KEL-300. Date: 2026-12-30.

## Context

Identity previously issued only self-contained HS256 JWTs with a fixed 24-hour (`86400s`) lifetime, no refresh token, no per-device session identifier (`sid`), and no server-side logout endpoint. Revocation relied exclusively on `users.session_valid_after`, bumped only during password reset (logging out every device at once). In addition, `GET /api/v1/members/me/membership` refuses parent accounts (`403`), leaving native iOS (Swift) and Android (Kotlin) clients without a unified session bootstrap endpoint.

## Decision

1. **Forward migration `identity/000018_auth_sessions.up.sql`** (owned by `kelolakelas-api-gateway-rust/ops/database` and executed via `kel-db`):
   - `auth_sessions`: tracks each device session (`id`, `user_id`, `family_id`, nullable `tenant_id`/`role_id`/`member_id`, optional `device_label`, `expires_at`, `revoked_at`, `last_refreshed_at`).
   - `auth_refresh_tokens`: stores only lowercase SHA-256 hex hashes (`token_hash`) of 32-byte CSPRNG opaque refresh tokens with `session_id`, `family_id`, `expires_at`, `used_at`, `revoked_at`, and `replaced_by_hash`. Raw refresh tokens are never persisted or logged.
2. **Additive token issuance & configurable TTLs:**
   - `POST /api/v1/auth/login` (accepting optional `device_label`) and `POST /api/v1/tenants/register` preserve existing fields (`token`, `tenant_id`, `user`, etc.) and add `session_id`, `refresh_token`, `access_expires_at`, and `refresh_expires_at` with `Cache-Control: no-store`.
   - Access JWTs carry optional `sid` (session UUID). `ACCESS_TOKEN_TTL_SECONDS` defaults to `86400` (`60..=86400`); `REFRESH_TOKEN_TTL_DAYS` defaults to `30` (`1..=365`). `platform_pending` remains capped at `300s`.
3. **Atomic rotation & reuse detection (`POST /api/v1/auth/refresh`):**
   - Public Gateway route on the `rate.public` bucket (preventing login's strict `5/60s` limit from throttling refreshes).
   - Locks `auth_refresh_tokens` and `auth_sessions` `FOR UPDATE OF t, s`.
   - Presenting an already-used or revoked token immediately revokes the entire `family_id` (all sessions/tokens from that login chain) without affecting other device families, returning `401`.
   - Non-parent tenant sessions re-verify live active membership `FOR SHARE` before issuing the new access JWT.
   - Mobile clients MUST serialize concurrent `401` refreshes with a single-flight mechanism (Swift `actor` / Kotlin `Mutex` or synchronized OkHttp `Authenticator`) so parallel requests do not trigger reuse revocation.
4. **Per-device and global logout (`POST /api/v1/auth/logout`):**
   - Requires a valid session (`Guard::Session` on Gateway).
   - Empty body or `{"all_devices": false}` revokes only the caller's `sid`.
   - `{"all_devices": true}` monotonically advances `users.session_valid_after` and revokes every session and refresh token for the user.
   - `POST /api/v1/auth/password-reset/confirm` also revokes all `auth_sessions` and `auth_refresh_tokens` atomically inside the reset transaction.
5. **Unified profile endpoint (`GET /api/v1/auth/me`):**
   - Returns `200` (`Cache-Control: no-store`) for both `is_parent=true` and tenant/platform accounts (excluding `platform_pending`), including `session_id`, `membership_count`, and `has_multiple_memberships`.
6. **Backward compatibility:**
   - `GET /api/v1/internal/session/check` verifies `users.session_valid_after` and, when `sid` is present, checks that `auth_sessions` is unrevoked and unexpired. Legacy JWTs without `sid` continue to work until expiry or `session_valid_after` advance.
   - `POST /api/v1/auth/tenant` preserves `sid` and updates `auth_sessions.tenant_id`/`role_id`/`member_id` inside the same transaction so subsequent refreshes bind to the switched tenant.

## Consequences & Follow-ups

- Enables `KEL-304` (device push tokens bound to `session_id`) and mobile foundations `KEL-306`/`KEL-307`.
- Requires applying `kel-db migrate identity` (`000018`) before rolling out `identity-rust` and `api-gateway-rust`.
- No new Cargo dependencies were added to either Rust repository.
