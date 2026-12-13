# ADR 0089: Stream Rust Gateway HTTP exchanges with one deadline

## Status

Implemented for local proxy parity in KEL-250; not deployed.

## Context

The existing Rust Gateway buffered representative API and service Swagger responses. That prevented a CSV consumer from processing early rows and did not preserve the Go behavior when the upstream failed after committing its response. This leaf ports HTTP transport for explicitly mounted routes; the Go deadline and error envelope remain the reference ([ADR 0021](0021-bounded-gateway-proxy-and-error-envelope.md)).

## Decision

Use one shared Hyper connection pool for the HTTP proxy. Forward body frames under a per-exchange deadline, enforce declared size before dispatch and limit streamed request bodies as they are read. The downstream response owns the upstream body, so dropping it cancels the exchange without a detached producer. Reject failures before headers with the existing `413`, `502`, or `504` envelope. After headers, end the partial stream without writing an envelope or changing status. Keep raw callback bytes, keep the authorization and tenant boundary in front of the relay, and leave signature verification and callback processing with Billing. Do not follow upstream redirects or replay failed mutations.

## Alternatives and consequences

Whole-response buffering made the error easy to replace but broke incremental delivery and made relay memory scale with full response size. A response-header timeout alone would leave an interrupted body unbounded. Incremental transfer means clients may get a committed status and only a prefix on interruption; a fixed-length response stays incomplete rather than becoming a complete success. The change adds no environment keys and does not change the coordinated checkout budget described in [ADR 0075](0075-checkout-timeout-budget.md).

The [measured evidence](../evidence/kel250-rust-gateway-proxy.md) covers local Go parity for the mounted HTTP transports. It does not establish complete route coverage, WebSocket relay or production/provider readiness.
