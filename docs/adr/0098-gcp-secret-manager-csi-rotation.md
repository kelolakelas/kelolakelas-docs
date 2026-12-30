# ADR 0098: GCP Secret Manager and GKE Secrets Store CSI Rotation Protocol

- **Status:** Accepted
- **Date:** 2026-12-30
- **Issues:** `KEL-100`, `KEL-101`, `KEL-102`, `KEL-104`

## Context

All Rust backend services (`kelolakelas-api-gateway-rust`, `kelolakelas-identity-service-rust`, `kelolakelas-academic-service-rust`, `kelolakelas-billing-service-rust`, `kelolakelas-chat-service-rust`) receive sensitive credentials from GCP Secret Manager via GKE Secrets Store CSI (`kelolakelas-infra/k8s/base/secrets/secret-provider-classes.yaml`) injected as `envFrom` Kubernetes Secrets. Because `envFrom` values are read at process startup, secret rotation requires coordinated version creation, consumer restarts, health verification, and rollback without exposing plaintext secrets or interrupting active sessions and internal service calls.

## Decision

1. **Zero plaintext in application DB or control-plane responses.**
   - Migration `identity/000020_configuration_rollout_and_secrets.up.sql` adds `secret_rotations` storing only `environment`, `secret_key`, `gcp_secret_name`, `target_secret_version`, `previous_secret_version`, `status`, `reason`, `deployments`, and actor audit metadata.
   - `POST /api/v1/platform/secrets/{secret_key}/rotations` is write-only, strictly protected by Platform Admin TOTP 2FA (`factor::operator`), and immediately drops plaintext after forwarding it to GCP Secret Manager `:addVersion`.
   - When GCP Secret Manager integration environment variables are not configured, the API fails closed with HTTP `503` (never silently falls back).

2. **Trailing-newline prohibition (`KEL-299` hygiene).**
   - Both `identity-rust` (`src/auth/platform/secrets.rs`), `kelolakelas-infra/scripts/rotate_secret.py`, and `kelolakelas-web` Server Actions reject values ending in `\n` or `\r` before writing to Secret Manager.
   - CLI rotation passes secret bytes on `stdin` (`--data-file=-`), never in process `argv`, and redacts any matching substring from error messages and audit output.

3. **Dual-key verification for shared auth secrets.**
   - `jwt-secret` supports optional `JWT_SECRET_PREVIOUS`: all five Rust servers verify incoming JWTs against `JWT_SECRET` first and fall back to `JWT_SECRET_PREVIOUS` only on invalid signature, while `identity-rust` always signs new tokens with `JWT_SECRET`.
   - `internal-service-credential` supports optional `INTERNAL_SERVICE_CREDENTIAL_PREVIOUS`: `identity`, `academic`, `billing`, and `chat` accept either digest via constant-time HMAC verification on incoming internal routes, while outbound calls always send the primary credential.

4. **Coordinated rollout and rollback.**
   - Consumers are restarted producers-before-consumers (`kel-identity` → APIs & `Recreate` workers → `kel-gateway`), keeping worker single-replica isolation (`KEL-293`).
   - On any readiness failure, `rotate_secret.py` (and `POST /api/v1/platform/secrets/{secret_key}/rollback`) disables the new Secret Manager version and restarts affected Deployments so CSI re-syncs the previous enabled version.
   - Least-privilege IAM (`roles/secretmanager.secretVersionAdder`, `roles/secretmanager.secretVersionManager`) is opt-in via Terraform `enable_secret_rotation_iam` and scoped to individual app secrets rather than project-wide roles.

## Consequences

- Active mobile/web sessions and service-to-service requests survive `JWT_SECRET` and `INTERNAL_SERVICE_CREDENTIAL` rotation windows without mass logout or `401` spikes.
- `kelolakelas-web` (`/platform/configurations`) can manage non-secret settings and initiate write-only rotations with explicit `pending`/`partial`/`applied`/`failed`/`rolled_back` status and zero read-back.
- Provider credentials without dual-key support (`duitku-api-key`, `resend-api-key`, `google-maps-api-key`, `fcm-service-account`) must be rotated during low-traffic windows or with provider-side overlapping keys when supported.
