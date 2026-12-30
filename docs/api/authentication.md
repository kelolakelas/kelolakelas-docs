# Authentication and authorization

## Access token

Identity creates HS256 signed JWTs with `user_id`, `email`, optional `tenant_id`, `role_id`, `member_id`, `is_parent`, `iat`, and `exp`. Tokens last 24 hours. Gateway expects uppercase `Bearer`; identity accepts case-insensitive bearer scheme; academic and billing middleware have their own implementations. Evidence: identity `pkg/jwt/jwt.go`, gateway `middleware/auth_middleware.go`, each service `internal/delivery/http/middleware/auth_middleware.go`.

```mermaid
sequenceDiagram
  participant Browser
  participant Web
  participant Gateway
  participant Identity
  Browser->>Web: login form
  Web->>Gateway: POST /api/v1/auth/login
  Gateway->>Identity: proxy same request/path
  Identity-->>Web: token + user/tenant data
  Web->>Browser: HTTP-only auth cookie
  Browser->>Web: later dashboard request
  Web->>Gateway: server action with Authorization: Bearer token
  Gateway->>Gateway: validates HS256 JWT
  Gateway->>Identity: GET /api/v1/internal/session/check with signed JWT
  Identity-->>Gateway: 204 active, 401 revoked, 503 storage unavailable
  Gateway->>Service: forwarded Bearer token
  Service->>Service: validates HS256 JWT
```

**Implemented (KEL-23):** ordinary login tracks failures per existing account in PostgreSQL, serialized on the user row. After `LOGIN_FAILURE_THRESHOLD` consecutive failures (default 5), the account rejects even the correct password until `LOGIN_LOCKOUT_MINUTES` elapse (default 15). Both lockout and incorrect credentials return the same 401 `Invalid email or password` body. A successful login clears the failure state; an expired lockout resumes with a fresh count. An unknown email performs a dummy bcrypt check before the same 401 response. Store errors return a generic 500; Redis is not required for tracking. Apply identity migration `000010_login_lockout.up.sql` before deploying. See [ADR 0038](../adr/0038-postgres-account-login-lockout.md) and identity [PR #26](https://github.com/kelolakelas/kelolakelas-identity-service/pull/26) (`f04ba1d4ecc452a0324fc74b8f33494f2af8e221`). This does not alter the separate platform-admin login.

**Implemented (KEL-89):** an account email is case-insensitive, and one address belongs to at most one account. Identity trims and lowercases the email (`domain.NormalizeEmail`) in the register, login, platform login, password-reset request, tenant registration and invitation creation payloads, before binding validation runs. It stores new accounts and invitations in that form and matches every account lookup as `LOWER(email) = <normalized input>`. Accounts stored mixed-case before KEL-89 are not rewritten and still sign in with any letter case. Registering an address that differs from an existing account only by case (or by surrounding spaces) returns **409**, like an exact duplicate. A concurrent race is decided by the unique index `uq_users_email_lower` on `users (lower(email))`, whose violation also maps to 409. An invalid address is still 400. The JWT `email` claim is always issued in the normalized form. Apply identity migration `000011_users_email_case_insensitive.up.sql` before deploying. It stops, without changing data, when accounts already share an address that differs only by case (see the [authentication flow](../flows/authentication.md#account-email-identity-kel-89)). Evidence: identity [PR #31](https://github.com/kelolakelas/kelolakelas-identity-service/pull/31), squash `6dd2c7a163668526fe06ed14256c7cc74cfa0cb6`; [ADR 0041](../adr/0041-case-insensitive-account-email.md).

**Implemented (KEL-300 — Rust backend):** Identity (`kelolakelas-identity-service-rust`) now supports persistent per-device sessions (`auth_sessions`) and rotating opaque refresh tokens (`auth_refresh_tokens`, SHA-256 hex hashed, migration `identity/000018_auth_sessions.up.sql` in `kelolakelas-api-gateway-rust/ops/database`). Access JWTs carry an optional `sid` claim; `ACCESS_TOKEN_TTL_SECONDS` defaults to `86400` (`60..=86400`) and `REFRESH_TOKEN_TTL_DAYS` defaults to `30` (`1..=365`). `POST /api/v1/auth/login` (optional `device_label`) and `POST /api/v1/tenants/register` keep existing fields and add `session_id`, `refresh_token`, `access_expires_at`, and `refresh_expires_at` (`Cache-Control: no-store`).

- `POST /api/v1/auth/refresh` (public Gateway route, `rate.public` bucket) atomically rotates the refresh token in PostgreSQL (`FOR UPDATE OF t, s`), re-checks live tenant membership for non-parent sessions, and revokes the entire `family_id` on reuse (`401`). Mobile clients must use single-flight refresh serialization.
- `POST /api/v1/auth/logout` (`Guard::Session`) revokes only the caller's `sid`, or with `{"all_devices": true}` revokes all sessions/refresh tokens and advances `users.session_valid_after`.
- `GET /api/v1/auth/me` (`Guard::Session`, `no-store`) returns active identity, tenant binding, `session_id`, `membership_count`, and `has_multiple_memberships` for both Parent and Tenant/Platform accounts.
- `POST /api/v1/auth/tenant` preserves `sid` and updates the session's bound tenant/role/member so subsequent refreshes issue tokens for the switched tenant. `POST /api/v1/auth/password-reset/confirm` revokes all active sessions and refresh tokens atomically.
- `GET /api/v1/internal/session/check` validates `session_valid_after` plus active `sid` when present; legacy JWTs without `sid` remain accepted until expiry or global revocation. See [ADR 0096](../adr/0096-mobile-refresh-tokens-and-per-device-sessions.md).

**Implemented (KEL-66):** `POST /api/v1/auth/password-reset/request` accepts `{ "email": "..." }` and returns the same generic 200 response for registered and unknown email, including delivery failure. `POST /api/v1/auth/password-reset/confirm` accepts `{ "token": "...", "password": "..." }`, returns 200 after atomic consumption and password replacement, and answers 400 `Invalid or expired reset token` for absent, used, rotated, or expired tokens; malformed input is 400. Both routes are public gateway proxies on the sensitive-login quota. Identity generates a 256-bit random token, stores only its SHA-256 hash and expiry, and emails a link under `APP_URL`; `PASSWORD_RESET_TTL_MINUTES` defaults to 60. Every protected gateway request checks the signed JWT against identity's per-user `session_valid_after` boundary: revoked or unknown sessions get 401, and identity/database unavailability gets 503 rather than passing through. The check endpoint is not publicly proxied. Evidence: identity `internal/usecase/auth_usecase.go`, `internal/repository/password_reset_repository.go`, `internal/delivery/http/handler/{auth_handler,session_handler}.go`, `migrations/000006_password_reset.up.sql`; gateway `internal/delivery/http/{router.go,middleware/auth_middleware.go}`; [ADR 0030](../adr/0030-password-reset-and-gateway-session-revocation.md). Direct academic/billing calls remain outside this revocation boundary.

On the web app, `logoutAction` deletes the browser's auth and tenant cookies and redirects to `/login`; see [ADR 0022](../adr/0022-web-logout-ends-browser-session-only.md) and the [authentication flow](../flows/authentication.md#logout) for historical web-only behavior. Identity enforces permission checks for member role mutation and tenant administration: invitation creation requires `member:invite`, tenant settings/location mutation requires `tenant:update`, and custom-role mutation requires `role:create`, `role:update`, or `role:delete`. The service looks up the current persisted role permission at each protected mutation, so a valid token without a `role_id` or the required assignment receives 403. Other HTTP routes may still only require a valid token; this is an observed authorization limitation, not a claim that every resource lacks tenant scoping.

## Internal service credential

Academic `/internal/enrollments/:id/activate` and billing `/internal/billing/transactions` accept a static credential through the internal middleware. The exact header contract is `Authorization: Bearer <INTERNAL_SERVICE_CREDENTIAL>` (`kelolakelas-academic-service/internal/delivery/http/middleware/auth_middleware.go:13-42`, same billing path). It is distinct from the user JWT.
