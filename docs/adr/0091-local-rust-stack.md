# ADR 0091: Switch the local backend as one stack

Status: Accepted for KEL-235 local verification.

## Context

The services share payment and enrollment state. A retry can cross a runtime
boundary, and concurrent workers could claim the same job. A second listener
or a fallback to Go would obscure which implementation answered a request.

## Decision

Run a single owner per service and worker family. The isolated launcher takes
an explicit all-Go or all-Rust mode. It checks the Rust binary manifest before
starting, verifies listener ownership, drains the current processes and starts
the next set on the same ports. The existing Go migration tools prepare the
database before server startup. Both runtimes use the same schema. The Rust
profile serves pinned Swagger snapshots from Gateway and uses the existing
Next.js application.

The alternative was to route individual requests between both stacks. That
would require independent controls for worker ownership, callback routing and
in-flight retries. The local switch instead accepts a short interruption.

## Consequences

Rollback uses the existing database and Redis state. The operator verifies
outstanding payments and worker claims and supplies the original idempotency
key for any explicit retry. Reset destroys the disposable fixture and is a
separate test operation. The [runbook](../03-local-development.md) and
[measurements](../evidence/kel235-local-stack.md) cover local verification.
