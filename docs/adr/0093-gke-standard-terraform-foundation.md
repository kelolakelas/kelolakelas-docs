# ADR 0093: GKE Standard Terraform foundation in private `kelolakelas-infra`

## Status

Accepted (implemented offline in `kelolakelas-infra`; live `terraform apply` pending GCP project assignment).

## Context

Deploying the five KelolaKelas Rust servers (`kel-gateway`, `identity-server`, `academic-server`, `billing-server`, `chat-server`) and the `kel-db` CLI without any Go binary requires durable infrastructure-as-code, isolated staging and production state, and CI federation without long-lived service account keys.

## Decision

1. **Dedicated private repository:** Store Terraform modules, environment roots, Kubernetes manifests, release automation, and operational harnesses in `kelolakelas/kelolakelas-infra` (private).
2. **Region:** Deploy staging and production to `asia-southeast2` (Jakarta) to minimize latency for Indonesian users and payment/education partners.
3. **Cluster mode:** Use **GKE Standard** (VPC-native, private nodes, Workload Identity Federation, Shielded Nodes, `REGULAR` release channel, Gateway API `CHANNEL_STANDARD`, Secret Manager CSI add-on, Calico NetworkPolicy) for explicit node pool sizing, autoscaling, and upgrade control over Autopilot.
4. **State & federation:** Store Terraform state in a versioned GCS bucket with uniform bucket-level access, enforced public access prevention, `prevent_destroy = true`, and IAM-condition prefix isolation (`kelolakelas/staging/` vs `kelolakelas/production/`). Authenticate GitHub Actions via Workload Identity Federation (OIDC) scoped to `kelolakelas`.

## Consequences

- Operators manage explicit node pools (`e2-standard-4`, 1 node staging / 3-zone HA production) and predictable baseline costs (~USD 428/month staging, ~USD 1,159/month production on-demand estimates; recalibrate after live load testing).
- Live Terraform apply is gated to staging via `.github/workflows/terraform-staging.yml` with manual approval; production apply is intentionally excluded from automated workflows.
- Because `kelolakelas-infra` is private on GitHub Free, server-side branch protection returns HTTP 403. Mitigation: require PRs + passing `CI/gate` checks procedurally before merging; revisit GitHub Pro/Team when available.
