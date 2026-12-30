# GKE Rust Production Operations Runbook

This runbook covers deploying and operating the five KelolaKelas Rust servers and `kel-db` CLI from `kelolakelas/kelolakelas-infra` (**GKE Standard**, `asia-southeast2`) without Go binaries.

> **Current state (updated 2026-12-30):** Per [ADR 0099](../adr/0099-single-budget-production-environment.md) (`kelolakelas-infra#16`, `eea93a0`), the repository manages a **single `production` environment** using the low-cost budget profile (`~$26.7/month`: GKE Zonal Free Tier `asia-southeast2-a`, 1× `e2-standard-2` Spot node, Cloudflare Tunnel `cloudflared`, external Neon PostgreSQL & Upstash Redis). Preserved `terraform/modules/data-services` and `terraform/modules/ingress` modules remain validated in CI for future HA scaling (`KEL-312`).

## 1. Prerequisites & Bootstrap

1. Provide the production GCP project ID and install `gcloud`, `terraform` (`1.10.x`), and `kubectl`.
2. Create the remote state bucket from `kelolakelas-infra/terraform/bootstrap/state-bucket`:
   - Copy `terraform.tfvars.example` → `terraform.tfvars` (never commit).
   - Run `terraform init && terraform plan && terraform apply`.
3. Provision the `production` cluster and Secret Manager shells from `kelolakelas-infra/terraform/environments/production`:
   - Copy `backend.hcl.example` → `backend.hcl` and `terraform.tfvars.example` → `terraform.tfvars`.
   - Run `terraform init -backend-config=backend.hcl && terraform plan -out=production.tfplan`.
   - Review plan carefully before `terraform apply production.tfplan`. Confirm a second `terraform plan` shows no drift.
4. Create `cloudflared-tunnel-secret` out-of-band in `kelolakelas-prod` and configure the Cloudflare Zero Trust public hostname route to `http://kel-gateway.kelolakelas-prod.svc.cluster.local:8000`.
5. Populate Secret Manager secret values (`production-*`) outside Terraform without trailing newlines (`printf '%s' ... | gcloud secrets versions add ... --data-file=-`).

## 2. Configure GitHub Variables & Publish Immutable Images

Set repository/environment variables (`GCP_WIF_PROVIDER`, `GCP_IMAGE_PUBLISHER_SA`, `GCP_ARTIFACT_REGISTRY_URL`, plus `GCP_DEPLOYER_SA`, `GCP_TFSTATE_BUCKET`, `GCP_PROJECT_ID`, `GKE_CLUSTER_NAME`, `GKE_CLUSTER_LOCATION` in `kelolakelas-infra`).

Trigger or wait for `publish-images.yml` after `CI` succeeds on `main` in all five Rust repositories, then record the six immutable `@sha256:` digests and commit SHAs in `kelolakelas-infra/releases/production/digests.yaml`.

## 3. Replace Kustomize Placeholders & Release Production

Before live release, replace placeholder values in `k8s/overlays/production/` (`PROD_PROJECT_ID_PLACEHOLDER`, `PROD_REDIS_HOST_PLACEHOLDER`, `PROD_DB_HOST_PLACEHOLDER`) and `releases/production/digests.yaml`.

Run dry-run first, then live release:

```bash
bash scripts/release_production.sh \
  --overlay k8s/overlays/production \
  --manifest releases/production/digests.yaml \
  --dry-run
# First-time empty DB bootstrap: add --bootstrap-seed
bash scripts/release_production.sh \
  --overlay k8s/overlays/production \
  --manifest releases/production/digests.yaml \
  --bootstrap-seed \
  --audit-out audit-release.json
```

Or dispatch `.github/workflows/release-production.yml` (`dry_run: true` default; `concurrency: release-gke-production` prevents overlapping releases). When `cloudflared` is present in the rendered overlay, `release_production.py` rolls it out after `kel-gateway`.

On any migration failure, rollout stops automatically before touching any server Deployment. Inspect `SELECT version, dirty FROM public.schema_migrations;` on the affected database before retrying (see [database recovery procedure](../evidence/kel283-kel287-kel288-database.md)).

## 4. Rollback Production

Export current `schema_migrations` state to `ledgers.json`, then run:

```bash
bash scripts/rollback_production.sh \
  --overlay k8s/overlays/production \
  --manifest releases/production/<previous>.yaml \
  --ledger-json ledgers.json \
  --dry-run
# Drop --dry-run to execute rollback
```

`rollback_production.py` refuses rollback if any database is `dirty` or behind the target manifest's `schema_heads`, and rolls back consumers before producers (`kel-gateway` → workers → API services → `kel-identity`).

## 5. Worker Rollout & Recovery Notes

- API Deployments (`kel-academic-api`, `kel-billing-api`) keep all worker flags `false`. `kel-billing-api` keeps `BILLING_INVOICE_ENABLED=true`.
- Worker Deployments (`kel-academic-worker`, `kel-billing-worker`) use `replicas: 1` and `strategy: Recreate` with no blocking PDB, ensuring the previous pod terminates before the replacement starts.
- Pause workers cleanly during incident triage by scaling `kel-academic-worker` or `kel-billing-worker` to `0`.

## 6. Operational Config Rollout & Secret Rotation (`KEL-100`, `KEL-101`, `KEL-102`)

Apply identity migration `000020_configuration_rollout_and_secrets.up.sql` (`schema_heads.identity: 20`) before enabling the new `kel-identity` and `kel-gateway` images.

- **Non-secret ConfigMap rollout & rollback:**
  ```bash
  python3 -B scripts/apply_config_rollout.py \
    --application academic \
    --environment production \
    --namespace kelolakelas-prod \
    --updates-json updates.json \
    --dry-run
  ```
  Validates cross-key invariants and `DB_MAX_CONNECTIONS` environment budgets (`<= 20` in budget `production`, `<= 100` in `production-ha`) before patching only specified keys, restarts APIs before `Recreate` workers, checks replica readiness, and automatically restores previous ConfigMap values and restarts affected Deployments on failure.
- **GCP Secret Manager + GKE CSI rotation:**
  ```bash
  printf '%s' "$NEW_SECRET" | python3 -B scripts/rotate_secret.py \
    --project-id <production-project-id> \
    --environment production \
    --namespace kelolakelas-prod \
    --secret-key jwt-secret \
    --dry-run
  ```
  Payload is read exclusively from `stdin` (no trailing `\n`/`\r`), added via `gcloud secrets versions add --data-file=-`, never placed in CLI arguments or audit JSON, and automatically disabled on rollback if any consumer Deployment fails readiness. For `jwt-secret` and `internal-service-credential`, set `JWT_SECRET_PREVIOUS` / `INTERNAL_SERVICE_CREDENTIAL_PREVIOUS` before rotating to keep active sessions and internal calls healthy during the rollout window.

## 7. Future Hardening & HA Scaling Reference (`KEL-312`)

When profit and traffic justify hardening or HA scaling, follow Linear **`KEL-312`**:

1. **Phase 1 (Initial Hardening):** Switch `node_spot = false` (On-Demand), raise `node_max_count_per_zone >= 2`, enable `deletion_protection = true`, scale `cloudflared` to `replicas: 2`, and upgrade Neon/Upstash to starter production tiers.
2. **Phase 2 (In-VPC HA Scaling, `~$1,159/month` reference):** Activate preserved `terraform/modules/data-services` (Cloud SQL PG 17 + Memorystore Redis 7.2 HA) and `terraform/modules/ingress` (GKE Gateway API Regional External ALB), run a blue-green cutover to a 3-zone regional GKE cluster, remove the `cloud-sql-proxy` removal patches in `k8s/overlays/production/kustomization.yaml`, run `scripts/bootstrap_db_roles.sql`, and use `scripts/restore_backup_drill.sh` to validate RPO/RTO.
