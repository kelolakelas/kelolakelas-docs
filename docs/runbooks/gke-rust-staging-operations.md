# GKE Rust Staging Operations Runbook

This runbook covers Waves 1–7 for deploying the five KelolaKelas Rust servers and `kel-db` CLI from `kelolakelas/kelolakelas-infra` (**GKE Standard**, `asia-southeast2`) without Go binaries.

> **Current state:** All Terraform, Kubernetes manifests, CI workflows, release/rollback scripts, and verification harnesses are implemented and CI-verified offline. **No live GCP resources have been provisioned yet.**

## 1. Prerequisites & Bootstrap (`KEL-285`, `KEL-286`)

1. Provide a staging GCP project ID (separate from production) and install `gcloud`, `terraform` (`1.10.x`), and `kubectl`.
2. Create the remote state bucket from `kelolakelas-infra/terraform/bootstrap/state-bucket`:
   - Copy `terraform.tfvars.example` → `terraform.tfvars` (never commit).
   - Run `terraform init && terraform plan && terraform apply`.
3. Provision staging foundation + data services + ingress from `kelolakelas-infra/terraform/environments/staging`:
   - Copy `backend.hcl.example` → `backend.hcl` and `terraform.tfvars.example` → `terraform.tfvars`.
   - Set `api_hostname` (and optional `dns_zone_name`) once DNS is ready.
   - Run `terraform init -backend-config=backend.hcl && terraform plan -out=staging.tfplan`.
   - Review plan carefully before `terraform apply staging.tfplan`. Confirm a second `terraform plan` shows no drift.
4. Create DB roles out-of-band using `scripts/bootstrap_db_roles.sql` via Cloud SQL Auth Proxy (`*_migrator` vs DML-only `*_app`).
5. Populate Secret Manager secret values outside Terraform (never log or commit values):
   - `staging-jwt-secret`, `staging-internal-service-credential`, `staging-redis-auth`, `staging-platform-factor-key`, `staging-resend-api-key`, `staging-google-maps-api-key`, `staging-duitku-api-key`, `staging-duitku-merchant-code`, `staging-{identity,academic,billing,chat}-db-runtime`, `staging-{identity,academic,billing,chat}-db-migrator`.
   - Migrator `DATABASE_URL` secrets must use `postgres://<user>:<pass>@127.0.0.1:5432/kelolakelas_<svc>?sslmode=disable` (matching the native Cloud SQL Auth Proxy loopback sidecar).

## 2. Configure GitHub Variables & Publish Immutable Images (`KEL-290`)

Set repository/organization variables (`GCP_WIF_PROVIDER`, `GCP_IMAGE_PUBLISHER_SA`, `GCP_ARTIFACT_REGISTRY_URL`, plus `GCP_STAGING_DEPLOYER_SA`, `GCP_TFSTATE_BUCKET`, `GCP_STAGING_PROJECT_ID`, `GKE_STAGING_CLUSTER_NAME`, `GKE_STAGING_CLUSTER_LOCATION` in `kelolakelas-infra`).

Trigger or wait for `publish-images.yml` after `CI` succeeds on `main` in all five Rust repositories, then record the six immutable `@sha256:` digests and commit SHAs in `kelolakelas-infra/releases/staging/digests.yaml`.

## 3. Replace Kustomize Placeholders & Release Staging (`KEL-291`–`KEL-295`)

Before the first live release, replace placeholder values in `k8s/overlays/staging/` (`STAGING_PROJECT_ID_PLACEHOLDER`, `STAGING_REDIS_HOST_PLACEHOLDER`, `CLOUDSQL_CONNECTION_NAME_PLACEHOLDER`, `GATEWAY_STATIC_IP_NAME_PLACEHOLDER`, `GATEWAY_CERT_NAME_PLACEHOLDER`, `API_HOSTNAME_PLACEHOLDER`).

Run dry-run first, then live release:

```bash
bash scripts/release_staging.sh --manifest releases/staging/digests.yaml --dry-run
# First-time empty DB bootstrap: add --bootstrap-seed
bash scripts/release_staging.sh --manifest releases/staging/digests.yaml --bootstrap-seed --audit-out audit-release.json
```

Or dispatch `.github/workflows/release-staging.yml` (`dry_run: true` default; `concurrency: release-gke-staging` prevents overlapping releases).

On any migration failure, rollout stops automatically before touching any server Deployment. Inspect `SELECT version, dirty FROM public.schema_migrations;` on the affected database before retrying (see [database recovery procedure](../evidence/kel283-kel287-kel288-database.md)).

## 4. Shared-Staging Verification Order (`KEL-296` → `KEL-297` → `KEL-298`)

Execute live verification **sequentially** on a shared staging cluster so fault injection and rollback drills do not pollute baseline results:

1. **Slot 1 — E2E & WebSocket rollout (`KEL-296`):**
   - `python3 -B ops/verification/e2e_staging.py --base-url https://<staging-api-hostname>`
   - `python3 -B ops/verification/ws_rollout_check.py --namespace kelolakelas-staging`
2. **Slot 2 — Load, resilience & log scan (`KEL-297`):**
   - `python3 -B ops/loadtest/load_profile.py --base-url https://<staging-api-hostname> --profile normal|peak|rollout`
   - Follow fault-injection checklist in `ops/loadtest/capacity_cost_model.md`.
   - `python3 -B ops/loadtest/resilience_checks.py <exported-logs.txt>`
3. **Slot 3 — Rollback & isolated backup restore drill (`KEL-298`):**
   - Export current `schema_migrations` state to `ledgers.json`.
   - `bash scripts/rollback_staging.sh --manifest releases/staging/<previous>.yaml --ledger-json ledgers.json --dry-run` (then drop `--dry-run`).
   - `bash scripts/restore_backup_drill.sh --dry-run` (then pass `--execute` with `GCP_PROJECT_ID` to clone into an isolated temporary instance, verify all 4 databases, record RPO/RTO, and delete the drill instance).

## 5. Worker Rollout & Recovery Notes (`KEL-293`)

- API Deployments (`kel-academic-api`, `kel-billing-api`) keep all worker flags `false`. `kel-billing-api` keeps `BILLING_INVOICE_ENABLED=true`.
- Worker Deployments (`kel-academic-worker`, `kel-billing-worker`) use `replicas: 1` and `strategy: Recreate` with no blocking PDB, ensuring the previous pod terminates before the replacement starts.
- Pause workers cleanly during incident triage by scaling `kel-academic-worker` or `kel-billing-worker` to `0`.

## 6. Low-Cost Dev Budget Profile (`dev-budget`, <= $40/month)

For early development under a `$40/month` GCP credit (`kelolakelas-infra` PR #11, merge `7298393`), use the `dev-budget` environment (`terraform/environments/dev-budget` + `k8s/overlays/dev-budget`):

- **Cluster & cost profile (`~$26.7/month` estimate):** GKE Zonal Free Tier (`asia-southeast2-a`, `$0` control plane for the first zonal cluster per billing account), 1× `e2-standard-2` Spot node (30 GB `pd-balanced` disk), public node (`enable_private_nodes = false`, no Cloud NAT), and Managed Prometheus disabled.
- **State isolation:** GCS remote backend prefix `kelolakelas/dev-budget` with `dev_budget_state_writers` IAM condition in `terraform/bootstrap/state-bucket`.
- **Ingress (`kelolakelas.com`):** Regional External ALB / Gateway API resources are deleted; only `kel-gateway:8000` is exposed via Cloudflare Tunnel (`cloudflared`, `CF-Connecting-IP` trusted from pod CIDR `10.80.0.0/14`). Create `cloudflared-tunnel-secret` out-of-band in `kelolakelas-dev` before rollout.
- **External data services:** Cloud SQL and Memorystore Redis are disabled (`cloud-sql-proxy` sidecars are removed by Kustomize patch). ConfigMaps target external Neon PostgreSQL (`DB_SSLMODE=require`, egress TCP `5432`) and Upstash Redis (`REDIS_TLS=true`, egress TCP `6379`).
- **Release dry-run & rollout:**

```bash
python3 -B scripts/release_staging.py \
  --overlay k8s/overlays/dev-budget \
  --manifest releases/dev-budget/digests.yaml \
  --dry-run
```

  When `cloudflared` is present in the rendered overlay, `release_staging.py` rolls it out after `kel-gateway`.
- **Neon TLS prerequisite:** `kel-db` already includes `tls-rustls-ring-native-roots`, and Gateway/Identity already include Redis TLS (`tokio-rustls-comp`) for Upstash. However, the four Rust servers (`identity`, `academic`, `billing`, `chat`) still compile `sqlx` without TLS features and with hardcoded pool sizes; enable `tls-rustls-ring-native-roots` (and ideally configurable `DB_MAX_CONNECTIONS`) before deploying against Neon.

## 7. Operational Config Rollout & Secret Rotation (`KEL-100`, `KEL-101`, `KEL-102`)

Apply identity migration `000020_configuration_rollout_and_secrets.up.sql` (`schema_heads.identity: 20`) before enabling the new `kel-identity` and `kel-gateway` images.

- **Non-secret ConfigMap rollout & rollback:**
  ```bash
  python3 -B scripts/apply_config_rollout.py \
    --application academic \
    --environment dev-budget \
    --namespace kelolakelas-dev \
    --updates-json updates.json \
    --dry-run
  ```
  Validates cross-key invariants and `DB_MAX_CONNECTIONS` environment budgets before patching only specified keys, restarts APIs before `Recreate` workers (`KEL-293`), checks replica readiness, and automatically restores previous ConfigMap values and restarts affected Deployments on failure.
- **GCP Secret Manager + GKE CSI rotation:**
  ```bash
  printf '%s' "$NEW_SECRET" | python3 -B scripts/rotate_secret.py \
    --project-id kelolakelas-519217 \
    --environment dev-budget \
    --namespace kelolakelas-dev \
    --secret-key jwt-secret \
    --dry-run
  ```
  Payload is read exclusively from `stdin` (no trailing `\n`/`\r`), added via `gcloud secrets versions add --data-file=-`, never placed in CLI arguments or audit JSON, and automatically disabled on rollback if any consumer Deployment fails readiness. For `jwt-secret` and `internal-service-credential`, set `JWT_SECRET_PREVIOUS` / `INTERNAL_SERVICE_CREDENTIAL_PREVIOUS` before rotating to keep active sessions and internal calls healthy during the rollout window.
