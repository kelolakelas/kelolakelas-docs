# ADR 0092 — Rust database CLI for the four service schemas

## Context

KEL-235 uses separate PostgreSQL databases and existing migration ledgers. A deployment must accept both empty databases and the single-row `schema_migrations` history left by the previous migration tooling. A Kubernetes Job must be able to run from a single executable.

## Decision

KEL-283 places a standalone Rust package at `kelolakelas-api-gateway-rust/ops/database`, alongside the stack tooling. The CLI owns the forward SQL for the four services. The runtime services retain ownership of their data. The gateway process has no migration privileges. Pin the original SQL and record its provenance in `SOURCES.md`.

Require an explicit service, database name and connection URL. Serialize operations on one direct PostgreSQL session with the standard public-schema advisory lock. Commit each migration and its clean ledger entry together. Reject legacy dirty ledgers, unknown versions and incompatible schemas. Keep the Identity bootstrap a separate operator action after migration.

## Consequences

An interrupted transaction can be retried from the last committed version. A lost commit response requires a ledger check. Operators must verify database mapping before initializing an empty database and halt rollout on failure. A schema rollback requires a verified backup. Application rollback should first check compatibility with the migrated schema.

A new SQLx ledger would lose the legacy version contract. Running migrations during service startup would give every replica DDL authority. Keeping the CLI independent lets operators grant the Job narrower, time-limited access and deploy its artifact independently of the servers.
