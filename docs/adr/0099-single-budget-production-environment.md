# ADR 0099: Consolidate Infrastructure to a Single Budget `production` Environment

- **Status:** Accepted (2026-12-30)
- **Evidence:** [`kelolakelas-infra#16`](https://github.com/kelolakelas/kelolakelas-infra/pull/16) (`eea93a0`)
- **Related Linear issues:** Supersedes canceled staging issues `KEL-282` (`KEL-285`, `KEL-286`, `KEL-290`–`KEL-298`); deferred hardening & scaling tracked in Backlog **`KEL-312`**.

## Context

Previously, `kelolakelas-infra` maintained three separate environments (`dev-budget`, `staging`, and `production`). Running a full `staging` (~USD 428/month) plus `production-ha` (~USD 1,159/month) stack before revenue and traffic scale introduces unnecessary cloud spend and operational overhead. The existing live cluster ran under the low-cost `dev-budget` profile (`~$26.7/month`).

## Decision

1. **Single `production` environment (budget profile):**
   - Remove `terraform/environments/{dev-budget,staging}`, `k8s/overlays/{dev-budget,staging}`, and `releases/{dev-budget,staging}`.
   - Configure `terraform/environments/production`, `k8s/overlays/production`, and `releases/production/digests.yaml` with the current low-cost profile:
     - GKE Zonal Free Tier (`asia-southeast2-a`, `$0` control plane fee for the first zonal cluster per billing account), 1× `e2-standard-2` Spot node (30 GB disk), public node (no Cloud NAT).
     - Cloudflare Tunnel (`cloudflared`, `replicas: 1`) exposing only `kel-gateway:8000` (`TRUSTED_CLIENT_IP_HEADER: CF-Connecting-IP`, `TRUSTED_PROXY_CIDRS: 10.50.0.0/14`).
     - External Neon PostgreSQL (`DB_SSLMODE=require`, per-service `DB_MAX_CONNECTIONS <= 20`, worst-case `87/100`) and Upstash Redis (`REDIS_TLS=true`).
     - Production Duitku endpoint (`https://passport.duitku.com/webapi/api/merchant`) and `https://api.kelolakelas.com/api/v1/billing/webhooks/duitku` callback URL.
     - Remote Terraform state isolated under `kelolakelas/production/`.
2. **Preserve scaling modules:**
   - Keep `terraform/modules/data-services` (Cloud SQL PG 17 + Memorystore Redis) and `terraform/modules/ingress` (GKE Gateway API Regional External ALB) intact and continuously validated by `CI/gate` so they can be activated later without rebuilding IaC.
3. **Rename release/rollback tooling and workflows:**
   - Replace `staging` workflows/scripts with `release-production.yml`, `terraform-production.yml`, `scripts/release_production.{py,sh}`, and `scripts/rollback_production.{py,sh}`.
4. **Linear tracking:**
   - Cancel the 12 remaining In-Progress GKE staging issues (`KEL-282`, `KEL-285`, `KEL-286`, `KEL-290`–`KEL-298`) as superseded/done.
   - Defer initial production hardening (`node_spot = false`, `deletion_protection = true`, `cloudflared` 2 replicas, paid Neon/Upstash tiers) and Phase 2 HA scaling to Backlog issue **`KEL-312`**, executed only once revenue and traffic grow.

## Consequences

- **Positive:** Immediate cost savings (~USD 26.7/month estimate), single operational path, lower maintenance burden, and preserved HA scaling modules.
- **Trade-offs (tracked in `KEL-312`):** Single Spot node can experience brief preemption restarts; `cloudflared` runs 1 replica; free-tier Neon/Upstash have cold-start/quota limits; Jakarta ↔ Singapore external DB adds ~10–20 ms RTT; moving from zonal GKE to regional 3-zone HA requires a blue-green cluster cutover rather than an in-place upgrade.
- **Live cutover note:** Existing live `kelolakelas-dev-gke` / `kelolakelas-dev` resources are not automatically renamed by `kelolakelas-infra#16`. Any live migration to `production` / `kelolakelas-prod` naming should be executed deliberately as a separate operator action (creating the `cloudflared-tunnel-secret` and Secret Manager `production-*` entries before cutover).
