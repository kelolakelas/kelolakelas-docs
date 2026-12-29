# ADR 0095: OIDC Artifact Registry publishing, Gateway API ingress, and migration-before-rollout

## Status

Accepted (workflows, manifests, and release scripts implemented and CI-verified offline; live GKE execution pending).

## Context

Production-grade releases to GKE must eliminate Go binaries, prevent mutable tag drift, expose only the API Gateway publicly over HTTPS/WSS, trust only verified load balancer proxy CIDRs for rate limiting, and stop immediately if any database migration fails.

## Decision

1. **Immutable images via OIDC (`KEL-290`):** Package `kel-db` in `kelolakelas-api-gateway-rust/ops/database/Dockerfile` (Distroless `cc-debian13:nonroot`, `USER 65532:65532`, zero Go binaries or fixtures). Add `.github/workflows/publish-images.yml` across all five Rust repositories triggered after `CI` succeeds on `main` (or manual dispatch), authenticating via GitHub OIDC WIF and uploading immutable `@sha256:` digest JSON artifacts.
2. **Hardened Kubernetes manifests (`KEL-292`):** Run every container as non-root `65532:65532` with `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, dropped capabilities, `RuntimeDefault` seccomp, explicit requests/limits, `/health` liveness, `/ready` readiness, and gRPC startup probe on Identity `:50051`. Validate rendered overlays with `kubeconform -strict` and Python policy scripts in `CI/gate`.
3. **Gateway-only HTTPS/WSS exposure (`KEL-294`):** Expose only `kel-gateway:8000` through GKE Gateway API (`gke-l7-regional-external-managed`), redirecting HTTP to HTTPS (301), configuring `GCPBackendPolicy` (`timeoutSec: 3600`, `drainingTimeoutSec: 30`) for WebSockets, and `HealthCheckPolicy` on `/ready`. Pair `TRUSTED_PROXY_CIDRS` (`130.211.0.0/22,35.191.0.0/16` plus proxy-only subnet CIDR) with `TRUSTED_CLIENT_IP_HEADER=X-Forwarded-For` exclusively on `kel-gateway-config`.
4. **Migration-before-rollout (`KEL-295`):** Orchestrate staging releases via `scripts/release_staging.{py,sh}` and `.github/workflows/release-staging.yml` (`concurrency: release-gke-staging`, `dry_run: true` default). Apply non-workload config, execute sequential `kel-db` migrate Jobs (`identity` → `academic` → `billing` → `chat`, `backoffLimit: 0`) aborting immediately on failure, optionally run Identity bootstrap seed (`--bootstrap-seed`), roll out Deployments in dependency order (`identity` → `academic-api`/`billing-api`/`chat` → workers → `gateway`), and emit a JSON audit record.

## Consequences

- Only immutable digests can enter staging or production manifests.
- Internal services (`identity`, `academic`, `billing`, `chat`) remain `ClusterIP` behind default-deny NetworkPolicies.
- Failed migrations never trigger application rollouts, and concurrent staging releases are serialized.
