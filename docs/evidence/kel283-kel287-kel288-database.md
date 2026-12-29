# Rust database preparation and stack verification

## KEL-283 — Migration ownership and operating procedure

**Verified locally** on PostgreSQL 18.7 with an isolated Unix socket and disposable databases. The Rust CLI embeds 61 forward SQL files. Source paths are relative to each original repository's `migrations/` directory. The exact revisions and files are recorded in `kelolakelas-api-gateway-rust/ops/database/SOURCES.md`.

| Database | Source repository | SQL files | Clean target |
| --- | --- | ---: | ---: |
| Identity | kelolakelas-identity-service | 18 | 17 |
| Academic | kelolakelas-academic-service | 19 | 1790900007 |
| Billing | kelolakelas-billing-service | 20 | 20261006000000 |
| Chat | kelolakelas-chat-service | 4 | 4 |

Build with `cargo build --locked --release` in `kelolakelas-api-gateway-rust/ops/database`. Supply a per-database `DATABASE_URL` through a secret. For example, call `kel-db migrate identity kelolakelas_identity` with the URL naming that exact database. Repeat for academic, billing and chat using their own names and credentials. Verify the target mapping before creating empty schemas. Use a direct PostgreSQL session, with `sslmode=verify-full` for remote connections or `sslmode=disable` for a local Unix socket or loopback proxy. Do not share a migration credential with runtime pods.

Stop the release on a nonzero exit. Query `SELECT version, dirty FROM public.schema_migrations` on the affected database. A failed SQL statement rolls back with the ledger update. Resolve the underlying error before rerunning. If the previous tool left a dirty ledger, or a commit result is uncertain, compare the actual schema with a verified backup and the corresponding SQL before recovery. A busy lock requires waiting for the other session to finish. Never blindly clear dirty status.

**Evidence** in `ops/database/tests/migrations.py` covers all four clean heads, repeat runs, wrong database, wrong schema, dirty and unknown versions, and lock contention. A case-folding conflict stopped Identity at version 10. A rejected ledger write rolled back the version 12 index and retained version 11. Both reached version 17 after correction. See [KEL-283 PR](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/34) and [ADR 0092](../adr/0092-rust-database-cli.md).

An independent upgrade check restored synthetic PostgreSQL backups at Identity 15, Academic 1790900005, Billing 20261002030000 and Chat 2. Each applied exactly two migrations. A custom-role membership, a category, a wallet balance of 1234 and a conversation survived the upgrade. The 61 source files matched byte for byte.

## KEL-287 — Identity bootstrap

**Verified locally** using `kel-db seed identity kelolakelas_identity` after migration with the same secret-backed URL. Run it for first-time bootstrap. It requires the clean Identity target version. The default catalog is embedded in `ops/database/src/identity_seed.sql`, with source provenance in `SOURCES.md`. The CLI takes the same session lock as migrations, locks the role table and commits all catalog entries and role grants together.

The comparison against `kelolakelas-identity-service/seeders/000001_default_permissions_and_roles.sql` matched all 49 names and descriptions and all 64 system grants. Creator receives 49 entries and Teacher receives 15 schedule, attendance, student note and report entries. Existing descriptions, system grants and tenant roles are preserved. Only newly created system roles receive grants, limited to the default catalog. Duplicate system roles stop bootstrap. Review any customized grants before enabling access.

The disposable PostgreSQL suite `ops/database/tests/seed.py` passed fresh bootstrap, repeat invocation, legacy tenant roles, parallel contention, duplicate-role rejection and rollback after a failed grant. A retry after correction created exactly two system roles and 64 grants. The restored Identity database retained its role IDs and grant assignments. See [KEL-287 PR](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/35).

## KEL-288 — Five-server compatibility

**Verified locally** on Linux with PostgreSQL 18.7, Redis and Docker. The compatibility check ran with native PostgreSQL tools and with the PostgreSQL 18.6 Alpine container for dump and restore. The fixtures are synthetic. The prior images were built from pinned Rust commits for this check. No production image or database was used.

Run the commands from `kelolakelas-api-gateway-rust/ops/database/README.md` in an isolated environment. The Linux `gate` in `.github/workflows/ci.yml` builds the Gateway and CLI with Cargo, runs the migration and seed tests and checks out the pinned service sources. Run `python3 -B tests/previous_images.py` followed by `python3 -B tests/compatibility.py`. The latter runs both histories with the current binaries and then with the previous images against the same databases.

| History | Database result | Current binaries | Previous images |
| --- | --- | --- | --- |
| Fresh | All four clean heads, repeat migration and seed unchanged | Passed | Passed |
| Restored legacy | Two upgrades per service, matching clean heads, existing membership, category, wallet and conversation preserved | Passed | Passed |

For the comparison, psql executes the reviewed SQL independently of the CLI. Both legacy paths restore the same snapshot before upgrading, since restore can rewrite equivalent PostgreSQL expressions. Schema dumps compare columns, indexes, constraints, triggers and functions, excluding owner, ACL, per-dump keys and physical column versions. Identity grants are checked separately. The failure scenario introduced case-folded duplicate emails, stopped the release at version 10 and succeeded after correction.

Each stack passed five HTTP health checks, four readiness checks, the Identity tenant, membership and gRPC health probe, and Gateway login with a Creator wallet request returning 200 and a Teacher request returning 403. Chat exposes only health. The check uses the KEL-235 service revisions listed in the repository snapshot and prior Gateway `06c8228cc3cd98cf0f48a4cff35e8ab7d469f4f8`. The previous images are local test artifacts. This verifies startup and scoped access, with worker execution disabled. See [KEL-288 PR](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/36).

**CI qualification** Gateway Rust merged KEL-283 at `17e7f43e5658e6fb997449ac646b10e5bc744e7c`, KEL-287 at `48e2d38eb2ba15ff0dd9488758b3044e7686dc5c` and KEL-288 at `49fa47a14ef36c903ea94c0375c24dd242a52705`. PR #34 passed Linux and macOS after a runner retry. PR #35 passed the required Linux gate. Its optional macOS job was cancelled twice before execution due to hosted ARM64 runner capacity. GitHub branch protection required only `gate` with strict freshness and zero required reviewers.

[PR #36 CI](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/actions/runs/52467742609) passed both Linux and macOS. The Linux job ran the full five-server compatibility check, including both histories and prior images.
