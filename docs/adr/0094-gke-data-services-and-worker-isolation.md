# ADR 0094: Private data services, Cloud SQL Auth Proxy native sidecar, and worker isolation

## Status

Accepted (implemented offline in `kelolakelas-infra`; live provisioning pending GCP project assignment).

## Context

The four stateful Rust services (`identity`, `academic`, `billing`, `chat`) use SQLx without compiled-in PostgreSQL TLS features and currently fix their `max_connections` pools in code (Identity `100`, Academic `100` API + `25` worker, Billing `100`, Chat `16`). Academic and Billing also run in-process background workers without distributed leader election.

## Decision

1. **Private data services (`KEL-286`):** Provision Cloud SQL PostgreSQL 17 with private IP only, `ENCRYPTED_ONLY` SSL mode, automated daily backups, PITR, and deletion protection across four separate databases (`kelolakelas_identity`, `kelolakelas_academic`, `kelolakelas_billing`, `kelolakelas_chat`). Provision Memorystore Redis 7.2 via Private Service Access with `auth_enabled = true` and `SERVER_AUTHENTICATION` TLS. Create **Secret Manager secret shells only** in Terraform; populate and rotate values outside Terraform.
2. **Encrypted DB access (`KEL-291`):** Inject `cloud-sql-proxy:2.14.2` as a Kubernetes **native sidecar** (`initContainers` with `restartPolicy: Always`, `--private-ip`) on stateful Deployments and finite `kel-db` Jobs. Services and `kel-db` connect over loopback `127.0.0.1:5432` with `sslmode=disable` while the proxy handles encrypted Cloud SQL transport via Workload Identity. Native sidecars allow finite `kel-db` Jobs to terminate cleanly.
3. **Connection budget:** Size Cloud SQL `max_connections` to `1200` (staging; 774 worst-case) and `2000` (production; 1,074 worst-case), verified automatically by `scripts/validate_pool_budget.py`.
4. **Worker isolation (`KEL-293`):** Split Academic and Billing into separate `deployment-api.yaml` (`kelolakelas.dev/role=api`, matched by `ClusterIP` Service, all worker flags `false`, `BILLING_INVOICE_ENABLED=true`) and `deployment-worker.yaml` (`kelolakelas.dev/role=worker`, `replicas: 1`, `strategy: Recreate`, worker flags `true`, excluded from API `Service` and PDBs). Keep Chat at `replicas: 1` with `strategy: Recreate` while its WebSocket hub remains process-local.

## Consequences

- No database or Redis instance is publicly reachable, and no plaintext secret values enter Terraform state or Git.
- Rollouts and rollbacks cannot double-run Academic/Billing workers or split Chat WebSocket fan-out across replicas.
- Follow-up: expose `DB_MAX_CONNECTIONS` as an environment variable in Identity, Academic, and Billing Rust services to tighten Cloud SQL sizing.
