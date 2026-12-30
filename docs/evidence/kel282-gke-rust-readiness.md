# KEL-282 GKE Rust Deployment Readiness & Offline Verification Evidence

**Status (updated 2026-12-30):** All Wave 1–7 artifacts were implemented and CI-verified offline. By decision in [ADR 0099](../adr/0099-single-budget-production-environment.md) ([`kelolakelas-infra#16`](https://github.com/kelolakelas/kelolakelas-infra/pull/16), `eea93a0`), `dev-budget`, `staging`, and `production` were consolidated into a **single budget `production` environment** (~USD 26.7/month) while preserving `terraform/modules/data-services` and `terraform/modules/ingress` for future scaling. The 12 remaining staging issues (`KEL-282`, `KEL-285`, `KEL-286`, `KEL-290`–`KEL-298`) were canceled/superseded in Linear, and deferred initial hardening & HA scaling are tracked in Backlog **`KEL-312`**.

## Merged Pull Requests & Verified Revisions

| Wave | Issue | Repository | PR | Merge SHA on `main` | CI `gate` Verification |
| --- | --- | --- | --- | --- | --- |
| Wave 1 | KEL-285 | `kelolakelas-infra` | [#1](https://github.com/kelolakelas/kelolakelas-infra/pull/1) | `2b2f7fc` | `CI/gate` + `Terraform Staging/staging-plan` passed |
| Wave 2A | KEL-286 | `kelolakelas-infra` | [#2](https://github.com/kelolakelas/kelolakelas-infra/pull/2) | `6b7f42c` | `CI/gate` + `Terraform Staging/staging-plan` passed |
| Wave 2B | KEL-290 | `kelolakelas-api-gateway-rust` | [#38](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/38) | `fd007cde10b8dc0a199c67b96809c0740d58350b` | `CI/gate` passed (`kel-db` Docker image layout, 4 fresh DB migrations, idempotency, Identity seed 49/64, 5-server compat, `cargo-audit`) |
| Wave 2B | KEL-290 | `kelolakelas-identity-service-rust` | [#14](https://github.com/kelolakelas/kelolakelas-identity-service-rust/pull/14) | `cbc498bf9c584755cff0e7aeae58781fb90f58aa` | `CI/gate` passed |
| Wave 2B | KEL-290 | `kelolakelas-academic-service-rust` | [#12](https://github.com/kelolakelas/kelolakelas-academic-service-rust/pull/12) | `2b8ac6aa1e43390aa5ecfa570a1f79fe19560959` | `CI/gate` passed |
| Wave 2B | KEL-290 | `kelolakelas-billing-service-rust` | [#13](https://github.com/kelolakelas/kelolakelas-billing-service-rust/pull/13) | `5991c34c30d97ecb2b6b9276501f9bc6f39a9716` | `CI/gate` passed |
| Wave 2B | KEL-290 | `kelolakelas-chat-service-rust` | [#10](https://github.com/kelolakelas/kelolakelas-chat-service-rust/pull/10) | `aad214112f2135ed7654de830946519435239d4e` | `CI/gate` passed |
| Wave 3 | KEL-291 | `kelolakelas-infra` | [#3](https://github.com/kelolakelas/kelolakelas-infra/pull/3) | `f2cc195` | `CI/gate` passed (`kustomize`, pool budget 774/1200 stg, 1074/2000 prod) |
| Wave 4 | KEL-292 | `kelolakelas-infra` | [#4](https://github.com/kelolakelas/kelolakelas-infra/pull/4) | `dd2189f` | `CI/gate` passed (`verify_manifests.py`, `kubeconform -strict`) |
| Wave 5A | KEL-293 | `kelolakelas-infra` | [#5](https://github.com/kelolakelas/kelolakelas-infra/pull/5) | `b4151f9` | `CI/gate` passed (`verify_worker_isolation.py`) |
| Wave 5B | KEL-294 | `kelolakelas-infra` | [#6](https://github.com/kelolakelas/kelolakelas-infra/pull/6) | `2e9dd02` | `CI/gate` + `Terraform Staging/staging-plan` passed (`verify_ingress_exposure.py`) |
| Wave 6 | KEL-295 | `kelolakelas-infra` | [#7](https://github.com/kelolakelas/kelolakelas-infra/pull/7) | `2147621` | `CI/gate` passed (`test_release_staging.py`) |
| Wave 7A | KEL-296 | `kelolakelas-infra` | [#8](https://github.com/kelolakelas/kelolakelas-infra/pull/8) | `9636bd0` | `CI/gate` passed (`test_e2e_harness.py`) |
| Wave 7B | KEL-297 | `kelolakelas-infra` | [#9](https://github.com/kelolakelas/kelolakelas-infra/pull/9) | `058cf5e` | `CI/gate` passed (`test_capacity_resilience.py`) |
| Wave 7C | KEL-298 | `kelolakelas-infra` | [#10](https://github.com/kelolakelas/kelolakelas-infra/pull/10) | `d3452e3` | `CI/gate` passed (`test_rollback_and_dr.py`) |
| Dev Budget | — | `kelolakelas-infra` | [#11](https://github.com/kelolakelas/kelolakelas-infra/pull/11) | `7298393` | `CI/gate` + `Terraform Staging/staging-plan` passed across `dev-budget`, `staging`, `production` |
| Consolidation | — | `kelolakelas-infra` | [#16](https://github.com/kelolakelas/kelolakelas-infra/pull/16) | `eea93a0` | `CI/gate` + `Terraform Production/production-plan` passed (single budget `production`, preserved `data-services` & `ingress` modules) |

## Decisions & Documentation

- [ADR 0093: GKE Standard Terraform foundation](../adr/0093-gke-standard-terraform-foundation.md)
- [ADR 0094: Private data services, Cloud SQL Auth Proxy native sidecar, and worker isolation](../adr/0094-gke-data-services-and-worker-isolation.md)
- [ADR 0095: OIDC Artifact Registry publishing, Gateway API ingress, and migration-before-rollout](../adr/0095-gke-gateway-ingress-and-staging-release-pipeline.md)
- [ADR 0099: Consolidate infrastructure to a single budget `production` environment](../adr/0099-single-budget-production-environment.md)
- [GKE Rust staging operations runbook](../runbooks/gke-rust-staging-operations.md)

## Cost & Capacity Baseline (`asia-southeast2`, Estimate Only)

- **`dev-budget`:** ~USD 26.7/month (target <= USD 40/month GCP credit; zonal GKE Free Tier `asia-southeast2-a`, 1× `e2-standard-2` Spot + 30 GB disk, 1 public IPv4, Cloudflare Tunnel, external Neon + Upstash free tiers, minimal AR/Secret Manager/logs).
- **Staging:** ~USD 428/month (1× `e2-standard-4`, zonal Cloud SQL PG 17 `db-custom-2-7680` with `max_connections=1200`, Memorystore Basic 1 GB, NAT + Gateway LB).
- **Production (3-zone HA):** ~USD 1,159/month (3× `e2-standard-4`, regional Cloud SQL PG 17 `db-custom-4-15360` with `max_connections=2000`, Memorystore Standard HA 2 GB, NAT + Gateway LB).

## Known Gaps & Risks

1. **GitHub Free branch protection on private `kelolakelas-infra`:** GitHub returned HTTP 403 (`Upgrade to GitHub Pro or make this repository public to enable this feature.`). The repository remains private per decision; all 11 PRs passed `CI/gate` prior to merge manually.
2. **Rust compiled-in DB pool sizes:** Identity (`100`), Academic (`100` API + `25` worker), Billing (`100`), and Chat (`16`) require elevated Cloud SQL `max_connections` (`1200` staging / `2000` prod). Making pool sizes env-configurable is recommended before scaling replicas.
3. **Single-replica Chat WebSocket hub:** Chat stays at `replicas: 1` (`Recreate`) until a shared pub/sub hub is added.
4. **Rust server PostgreSQL TLS for Neon (`dev-budget`):** `kel-db` includes `tls-rustls-ring-native-roots` and Gateway/Identity include Redis TLS (`tokio-rustls-comp`) for Upstash, but the four Rust servers (`identity`, `academic`, `billing`, `chat`) compile `sqlx` without TLS features. Enabling `tls-rustls-ring-native-roots` (and ideally configurable `DB_MAX_CONNECTIONS`) is required before connecting `dev-budget` workloads to Neon.

## Pending Live GCP Execution Checklist

- [ ] Provision GCS state bucket, staging GKE Standard cluster, Cloud SQL, Memorystore Redis, Secret Manager shells, and static IP/cert (`KEL-285`, `KEL-286`, `KEL-294`).
- [ ] Populate DB roles (`scripts/bootstrap_db_roles.sql`) and Secret Manager values outside Terraform (`KEL-286`, `KEL-291`).
- [ ] Configure GitHub OIDC variables and publish immutable `@sha256:` image digests from all five Rust repos (`KEL-290`).
- [ ] Replace placeholder values in `k8s/overlays/staging/` and `releases/staging/digests.yaml` (`KEL-291`–`KEL-295`).
- [ ] Execute live staging release with `kel-db` migrations + optional seed (`KEL-295`).
- [ ] Execute Wave 7 live slots sequentially: E2E/Duitku sandbox/WS rollout (`KEL-296`) → load/fault injection/log scan (`KEL-297`) → rollback & isolated Cloud SQL restore drill measuring RPO/RTO (`KEL-298`).
- [ ] Reconcile evidence, final production sizing/cost, and go/no-go decision before closing `KEL-282`.
