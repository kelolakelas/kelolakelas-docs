# ADR 0090: Rust Chat REST uses the existing Go-owned schema

- Status: Accepted for local parity only (KEL-246)
- Evidence: [Chat REST parity](../evidence/kel246-rust-chat-rest.md)

## Context

The local Rust rewrite must preserve persisted conversations, read watermarks, message identity and retry behavior when changing executable owners. The existing Go schema already defines the conversation and message uniqueness keys, nullable system senders and the legacy migration sequence.

## Decision

Port only the six assigned REST routes to the Rust Chat leaf. Use the existing migrated PostgreSQL schema directly, without Rust-owned migrations or a second data copy. Resolve actor scope from verified JWT claims and the pinned Go Identity/Academic peer contracts. For a new message, insert and advance the room timestamp within one transaction; for a conflicting client-message key, read and return the already persisted row without updating the timestamp. Preserve monotonic read watermarks in SQL. Keep the Go oracle, Gateway routing, web and non-owned Chat routes unchanged.

Use independent fixture resets for Go and Rust, measured semantic SQL/DTO comparison, and actual process switches over persisted state in both directions. Do not require identical random UUIDs or wall-clock timestamps between independent arms; validate those relationally and within observed time windows before normalization.

## Consequences

Cross-runtime retry does not require a new storage namespace or dual-write synchronization. Go migrations remain the prerequisite for the local Rust executable. The alternative of introducing new schema or separate tables would require a data migration and reconciliation protocol without solving an assigned parity requirement. This decision does not authorize deployment, concurrent active Chat owners, internal writes, ticket/WS fan-out or an aggregate cutover. Those need separate coverage and operational gates.
