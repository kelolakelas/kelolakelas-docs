# Configuration

All Go services call `godotenv.Load()`, then Viper reads `.env` if present and consults process environment. Variables and defaults are inventoried in [environment variables](reference/environment-variables.md). Billing's `SUBSCRIPTION_GRACE_PERIOD_DAYS` defaults to 7 when unset or nonpositive; it controls the renewal scan and overdue suspension boundary, not the Duitku invoice lifetime. Apply billing migration `20261002020000_subscription_lifecycle` before enabling the KEL-150 worker deployment. `JWT_SECRET` is required by every Go service that issues or verifies JWTs (gateway, identity, academic, and billing): it must be nonblank and use the same strong value at each JWT boundary. The loaders never provide a source fallback.

Configuration precedence for database settings is **Implemented:** `DATABASE_URL`, when supplied, fills otherwise-empty individual DB settings; individual settings retain precedence. Identity, academic, and billing validate PostgreSQL scheme and channel-binding value. Evidence: their `internal/config/config.go` `applyDatabaseURL` functions.

The web reads variables directly at render/action time. `NEXT_PUBLIC_*` values are browser-exposable by Next.js convention; do not use them for secrets. `AUTH_COOKIE_NAME` and `TENANT_ID_COOKIE_NAME` are cookie keys, not credentials.


## Academic parent notifications (KEL-155)

Apply migration `1790900002` before deploying the new academic binary. Configure `CHAT_SERVICE_URL` and `INTERNAL_SERVICE_CREDENTIAL` to reach chat directly, plus `RESEND_API_KEY` and `RESEND_FROM_EMAIL` for email. Never publish credential values. `PARENT_NOTIFICATION_WORKER_ENABLED` defaults to `true`; setting it `false` pauses dispatch but leaves transactional capture active. `PARENT_NOTIFICATION_INTERVAL_SECONDS` defaults to 15 and must be 1–3600. `RESEND_FROM_EMAIL` is optional at startup but, when supplied, must parse as an email address. Missing sender/key leaves email deliveries retrying; configure dependencies before enabling the worker. HTTP timeout is fixed at 10 seconds, independent of billing's Resend timeout.

Up to 100 rows are processed per pass, one claim per actual send. Leases last 60 seconds. Exponential retry starts at 5 seconds and caps at one hour; 12 failed attempts require operator reconciliation. Email retries stop at 23 hours after the first claim, before Resend's 24-hour idempotency window. The original key, content and addresses must be preserved on retry. Successful acceptance of one channel does not retry that channel because the other failed. See [operations](07-operations.md#parent-notification-operations-kel-155).


## Academic session reminders (KEL-156)

Apply migration `1790900003_session_reminders` after `1790900002` and before the new binary, even on replicas with reminder capture disabled: notification dispatch also checks the coverage table to suppress stale reminders.

| Variable | Default | Bounds and effect |
|---|---|---|
| `SESSION_REMINDER_WORKER_ENABLED` | `true` | Enable periodic reminder capture on this replica |
| `SESSION_REMINDER_INTERVAL_SECONDS` | `900` | 1–3600 seconds; startup pass then polling |
| `SESSION_REMINDER_DAYS_AHEAD` | `1` | 1–30 calendar days after today in WIB |
| `SESSION_REMINDER_WINDOW_DAYS` | `1` | 1–7 calendar days, exclusive upper date bound |

The default window is tomorrow's whole WIB date. Changing the window does not reset coverage or resend an existing parent/session reminder. The separate `PARENT_NOTIFICATION_WORKER_ENABLED` switch controls delivery; disable both switches when pausing capture and dispatch. Existing chat credential and Resend settings are reused. Downtime that skips a date window is not backfilled after that window has passed; reschedules/new active enrollments inside the current window are reconsidered every poll. No preference is stored per parent.


## Private request chat worker (KEL-226)

**Implemented:** Academic `PRIVATE_REQUEST_CHAT_WORKER_ENABLED` defaults true; `PRIVATE_REQUEST_CHAT_INTERVAL_SECONDS` defaults5, accepts1..3600. Existing CHAT_SERVICE_URL, BILLING_SERVICE_URL and matching INTERNAL_SERVICE_CREDENTIAL must reach the new credential-only contracts. Disabling dispatch retains transactional event capture and owed messages. No background user JWT is configured or stored. Deploy billing read contract and chat migration/protocol first, then Academic migration/producer/worker. Source: academic config/private_chat_test.go and cmd/server/main.go; [ADR0082](adr/0082-durable-private-request-chat-events.md).


## Mobile Universal Links & App Links (KEL-302)

`kelolakelas-web` serves `GET`/`HEAD` `/.well-known/apple-app-site-association` and `/.well-known/assetlinks.json` directly on the `APP_URL` domain (no duplication on `kelolakelas-api-gateway-rust`; ensure `DUITKU_RETURN_URL` shares the `APP_URL` host if Duitku returns are expected to open in the mobile app). Values are public app identifiers (not secrets) read dynamically at request time:

| Variable | Format & validation | Effect |
|---|---|---|
| `IOS_TEAM_ID` | 10 uppercase alphanumeric chars (`^[A-Z0-9]{10}$`) | Apple Team ID prefix in `applinks.details[].appID` / `appIDs` |
| `IOS_BUNDLE_ID` | Reverse-DNS bundle ID (`com.kelolakelas.app`) | Combined with `IOS_TEAM_ID` for `/reset-password*`, `/invitations/*`, `/dashboard/parent/enrollments*`, `/dashboard/parent/chat*` |
| `ANDROID_PACKAGE_NAME` | Reverse-DNS package name (`com.kelolakelas.app`) | Target `package_name` for `delegate_permission/common.handle_all_urls` |
| `ANDROID_SHA256_CERT_FINGERS` | Comma-separated SHA-256 hex fingerprints (`XX:XX:...`, 32 bytes) | Trimmed, uppercased, deduplicated into `sha256_cert_fingerprints` (supports debug/release/Play App Signing) |

When any required variable for a platform is unset, blank, or fails validation, the endpoint fails closed with HTTP `404` (`Cache-Control: no-store`) and never publishes placeholder IDs. Verify after setting variables on the web host:

```bash
curl -si https://<app-host>/.well-known/apple-app-site-association
curl -sI https://<app-host>/.well-known/apple-app-site-association
curl -si https://<app-host>/.well-known/assetlinks.json
curl -sI https://<app-host>/.well-known/assetlinks.json
```

Expect HTTP `200 OK` (no `301`/`302`/`307`/`308` redirect), `Content-Type: application/json; charset=utf-8`, `X-Content-Type-Options: nosniff`, and `Cache-Control: public, max-age=300` (or `404` with `Cache-Control: no-store` while unconfigured).


## Mobile push notification worker (KEL-305)

Apply `kel-db migrate chat` to head `5` (`push_notification_outbox`) before enabling the new `kel-chat` binary. `kel-chat` runs in safe no-op mode when FCM credentials or `IDENTITY_SERVICE_URL` are unset.

| Service | Variable | Default / bounds | Effect |
|---|---|---|---|
| `chat` | `PUSH_WORKER_ENABLED` | `true` (`true`/`false`) | Enables background outbox dispatcher |
| `chat` | `PUSH_WORKER_INTERVAL_SECONDS` | `5` (`1–3600`) | Poll interval |
| `chat` | `PUSH_MAX_ATTEMPTS` | `8` (`1–20`) | Terminal `failed` cap with exponential backoff (5 s → 3600 s) |
| `chat` | `IDENTITY_SERVICE_URL` | unset | Base URL for Identity internal token query/prune endpoints |
| `chat` | `FCM_BASE_URL` | `https://fcm.googleapis.com` | Validated HTTP/HTTPS override for isolated test sinks |
| `chat` | `FCM_PROJECT_ID` | unset | Firebase/GCP project ID for FCM HTTP v1 |

## Audit P0–P2 runtime & build hardening (KEL-320–KEL-325, PRs open)

- **Rust DB pools:** `identity`, `academic` (read + writer), `billing`, and `chat` all enforce `acquire_timeout(5s)`.
- **Academic catalog caching (KEL-324):** `CATALOG_POLICY_CACHE_TTL_SECONDS` (default 15 s) caches both `open` and `closed` policy outcomes with single-flight refresh; errors remain fail-closed and uncached. Tenant location overlays are cached in-process for `CATALOG_TENANT_INFO_TTL_MINUTES` (default 5 min) with single-flight refresh.
- **Chat WebSocket & push outbox (KEL-320):** positive per-connection room access rechecks are cached for 5 s (`ACCESS_RECHECK_TTL`); `PushWorker` uses a 120 s reclaim lease, `claimed_at` fencing on final `UPDATE`s, and dispatch concurrency 8. Redis bus reconnects use a 1 s backoff without blocking concurrent callers; hub publishes use a bounded `mpsc(1024)` queue.
- **Gateway rate limiter (KEL-321):** Redis reconnects use a 1 s backoff and fail open immediately for concurrent requests while a connect is in flight.
- **Identity login cache write removed (KEL-323):** unused `tenant:<tenant>:role:<role>:permissions` writes on login, refresh, and tenant registration are removed (`invalidate` remains).
- **Web polling & public catalog cache (KEL-325):** tenant badge and context pollers run every 30 s with hidden-tab guards; `ChatInbox` polls every 10 s only while WebSocket is not `connected`; anonymous `/kelas`, `/kelas/[id]`, and `/tenant/[id]` catalog reads pass `{ revalidateSeconds: 60, forwardClientIp: false }`.
- **Rust release builds:** all five Rust repositories set `[profile.release]` (`lto = "thin"`, `codegen-units = 1`, `strip = "debuginfo"`) and BuildKit cache mounts for Cargo git and `/build/target`.
| `chat` | `FCM_SERVICE_ACCOUNT_JSON` / `FCM_ACCESS_TOKEN` | unset | Service account JSON (RS256 OAuth cached) or static bearer token (supply via Secret Manager, never commit) |
| `chat` | `FCM_OAUTH_TOKEN_URL` | `https://oauth2.googleapis.com/token` | OAuth token endpoint override |
| `billing` | `CHAT_SERVICE_URL` | unset | Best-effort post-commit notification trigger URL (reuses `INTERNAL_SERVICE_CREDENTIAL`) |

## Operational config control plane & GKE rollout (`KEL-100`, `KEL-101`, `KEL-102`)

`kelolakelas-identity-service-rust` serves the expanded configuration catalog (`src/auth/platform_catalog.json`, 166 entries covering `web`, `api-gateway`, `identity`, `academic`, `billing`, and `chat`) with explicit `apply_mode` classification (`dynamic`, `restart-required`, or `rotation`).

- **Dynamic keys:** `identity/TENANT_REGISTRATION_OPEN`, `academic/PUBLIC_CATALOG_OPEN`, `billing/PLATFORM_FEE_POLICY`.
- **Restart-required keys:** All other non-secret ConfigMap values (applied via `kelolakelas-infra/scripts/apply_config_rollout.py` with cross-key validation, ordered rollout respecting single-replica `Recreate` workers from `KEL-293`, per-Deployment replica readiness status, and automatic ConfigMap restore/rollback on failure).
- **Cross-key & bounds checks (enforced in both `identity-rust` and `apply_config_rollout.py`):**
  - `api-gateway`: `SERVER_WRITE_TIMEOUT_SECONDS > PROXY_UPSTREAM_TIMEOUT_SECONDS`; `TRUSTED_PROXY_CIDRS` and `TRUSTED_CLIENT_IP_HEADER` must be paired and reject `/0` or zones; `APP_URL` must be an origin without path/query/userinfo.
  - `billing`: `SUBSCRIPTION_PAYMENT_REMINDER_INTERVAL_DAYS < SUBSCRIPTION_PAYMENT_EXPIRY_PERIOD_DAYS`; `WITHDRAWAL_MINIMUM_AMOUNT >= 10000`.
  - `academic`: `SESSION_GENERATION_HORIZON_MONTHS` in `1..=12`.
  - All Rust services: `DB_MAX_CONNECTIONS` in `1..=200` (`1..=20` in the budget `production` rollout script; up to `100` in `production-ha`); `DB_WRITER_MAX_CONNECTIONS` in `1..=100`.
- **Dual-key secret rotation env vars (`KEL-102`):** optional `JWT_SECRET_PREVIOUS` (all five Rust servers) and `INTERNAL_SERVICE_CREDENTIAL_PREVIOUS` (`identity`, `academic`, `billing`, `chat`) enable zero-downtime key verification fallback during rotation windows. Signing and outbound calls always use the primary secret.
- **Identity GCP Secret Manager control plane env vars:** `GCP_SECRET_MANAGER_PROJECT_ID`, `GCP_SECRET_MANAGER_ENABLED` / `GCP_SECRET_MANAGER_ACCESS_TOKEN`, and optional `GCP_SECRET_MANAGER_API_BASE` (fails closed HTTP `503` when unset).
