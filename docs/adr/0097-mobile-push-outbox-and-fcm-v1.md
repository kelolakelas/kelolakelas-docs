# ADR 0097: Durable push notification outbox and FCM HTTP v1 delivery

- Status: Accepted
- Date: 2026-12-30
- Issue: KEL-305

## Context

KelolaKelas mobile apps (iOS SwiftUI and Android Kotlin) require background push notifications for chat messages, Academic notifications/reminders (`KEL-155`, `KEL-156`), private schedule request updates (`KEL-226`), payment links (`KEL-129`), and Billing payment events (`paid`, `failed`, renewal, expiry). Calling a push provider synchronously inside Chat or Billing HTTP transactions would couple user-facing latency and payment settlement reliability to external availability.

## Decision

1. **Transactional outbox (`chat/000005_push_outbox.up.sql`):** `push_notification_outbox` lives in the Chat database and stores idempotent delivery intents (`idempotency_key` unique), target (`target_user_id` or `target_tenant_id` + allowlisted `target_permission` + optional `exclude_user_id`), privacy-safe lock-screen `title`/`body`, deep-link `data` JSON, and retry state (`pending`, `processing`, `sent`, `skipped`, `failed`).
2. **Single delivery hub:** `kelolakelas-chat-service-rust` enqueues intents in the same database transaction as new messages (`send`, `system_message`, `lifecycle_message`). Replays produce zero duplicate rows. `kelolakelas-billing-service-rust` triggers `billing_paid`, `billing_failed`, `billing_renewal`, and `billing_expired` post-commit via Chat's credential-only `POST /internal/notifications` (extended additively with optional `kind`, `enrollment_id`, and `transaction_id`), keeping in-app inbox and push consistent without failing payment flows on outage.
3. **Provider: FCM HTTP v1:** default single adapter for Android and iOS (via APNs relay). Supports service account JSON (RS256 JWT exchanged and cached in memory) or static bearer token, plus validated `FCM_BASE_URL` override for isolated test sinks. Missing credentials run the worker in safe no-op mode.
4. **Session & tenant safety:** workers resolve active tokens from Identity's internal `POST /internal/devices/push-tokens/query` (supporting `user_ids` and allowlisted tenant-permission queries `chat:manage`/`report:read` with `exclude_user_id`) and prune permanently invalid tokens (`UNREGISTERED`/`InvalidToken`) via `POST /internal/devices/push-tokens/prune`.
5. **Lock-screen privacy:** URLs, email addresses, and 10+ digit runs (e.g. VA numbers) are stripped before persisting preview copy; `payment_link` and `billing_*` kinds use static safe copy.

## Consequences

- Multi-replica-safe batch claiming via `FOR UPDATE SKIP LOCKED` and 60s stale lease recovery.
- Exponential retry backoff (`5s * 2^(attempt-1)`, capped at `3600s`, default max `8` attempts).
- FCM credentials and `IDENTITY_SERVICE_URL` must be configured in Secret Manager / deployment env when enabling live delivery.
