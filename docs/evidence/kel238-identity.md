# KEL-238 Identity integration

**Verified locally.** The [runner](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/f7499a65a58ade47235fc8bd60c3f798f0cc92b9/ops/local/identity/README.md), [peer pins](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/f7499a65a58ade47235fc8bd60c3f798f0cc92b9/ops/local/identity/pins.json)
and [evidence](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/f7499a65a58ade47235fc8bd60c3f798f0cc92b9/ops/local/identity/evidence.json) cover the pinned Go Identity
`b38991a1c95295262061973f97867901958c135c` and Rust `97e688ccb1d4dfed8e7ffe46c05c827d71a7c94c`.
[Identity PR 10](https://github.com/kelolakelas/kelolakelas-identity-service-rust/pull/10)
added the tenant Creator routes (KEL-279).
[Identity PR 11](https://github.com/kelolakelas/kelolakelas-identity-service-rust/pull/11)
aligned the existing-account invitation response (KEL-280).
[Gateway PR 29](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/29) records the integration.

## HTTP and storage

The two histories yielded 148 matching entries across 53 HTTP contracts,
seven RPCs, ten runtime checks and four operator and caller checks.
The HTTP comparisons covered 292 paired calls. The public routes went
through Rust Gateway. The internal session check ran directly on Identity.
The comparator retained status and body shape, normalized dynamic identifiers
and times, and compared role and permission sets by name. The Go role
repository orders roles by creation time and leaves permission order
unspecified. The concurrent Creator decision had one winner.

The tenant fixture switched runtimes with existing accounts, roles,
memberships, invitations and Redis keys. An active Creator submitted a
request for an email or user ID. A duplicate pending request and a target
already holding the Creator role returned 409. The other tenant could
submit independently. The opposite peer read pending rows newest first.
The tenant routes use `src/auth/tenant/creator.rs`. The platform queue and
decisions remain in `src/auth/platform/creator.rs`.

The existing Teacher invitation handler in `src/auth/tenant/invitations.rs`
returned `Cache-Control: no-store` and omitted the data key on errors.
A revoked token, an expired invitation, a different account and a removed
membership were rejected. Replaying an accepted invitation returned the
same membership. The teacher had two memberships and a single wallet.
Changing a role removed the cached grant and denied further access.

The login fixture verified password hashes, tenant switching, TOTP enrollment
and challenge replay, token expiry, reset and the session boundary. The
other runtime accepted signed sessions and read persisted factors. A token
issued one second before the boundary failed and a token at the boundary
passed. Registration and reset used a local mail sink. A stale platform
factor was rejected through Gateway. A failed Redis connection degraded
readiness and the login fixture still succeeded.

## RPC and operations

The seven RPC paths and types appear in the evidence descriptor. The Go
Academic, Billing and Chat probes compared valid, missing, invalid and
foreign scopes. The Rust peers exercised real HTTP requests against both
Identity listeners. An authorized lookup of a missing class returned 404,
wallet and chat returned 200. Revocation returned 403 in all three. When
Identity was unavailable each caller returned 503.

The runtime probe exercised both ports, occupied listeners, invalid
configuration, partial request timeout, idle timeout, shutdown and gRPC
health. The runner tested fresh PostgreSQL 18 and an upgrade from migration
15 with a synthetic user. Both histories reached migration 17 with a clean
ledger. The Go migration and RBAC seed commands ran twice. The platform
admin commands granted access twice, with factor version 2. The platform
fixture exercised the applied fee and catalog snapshots through Go clients.

For a local switch, use the pinned Go migration and seed commands on the
disposable database. Stop both Identity listeners before starting the
other binary with the same database, Redis namespace, JWT secret and factor
key. Check HTTP readiness and gRPC health before restarting callers. The
same sequence restores Go. A new platform grant resets the factor and
invalidates existing platform sessions. Go remains the deployed owner.
