# KEL-242 Billing handoff and rollback

**Verified locally** on disposable PostgreSQL 18 with Redis, a loopback
Duitku simulator and a local mail sink. The [test instructions](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/9b1f94fef564d816adb0dcd3ca7c97fa4ed32b20/ops/local/billing/GATE.md),
[revisions](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/9b1f94fef564d816adb0dcd3ca7c97fa4ed32b20/ops/local/billing/gate-pins.json)
and [observed results](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/blob/9b1f94fef564d816adb0dcd3ca7c97fa4ed32b20/ops/local/billing/gate-evidence.json)
are in [Gateway Rust PR 30](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/30).
The rollback binary includes [Billing Go PR 45](https://github.com/kelolakelas/kelolakelas-billing-service/pull/45).
The deployment retains its existing owner.

## Test histories

Each history started from clean source. Both reached clean migration ledgers
for Identity 17, Billing 20261006000000, Academic 1790900007 and Chat 4.
The upgraded history started Identity and Billing two migrations earlier
with an existing user and unrelated wallet. The harness used the Go migration
and seed tools before starting the Rust servers. The platform fixture granted
the synthetic administrator twice and verified the resulting assignment.

The report maps 32 business routes and seven worker contracts. All 308 read
requests matched, including raw CSV and errors. Both histories matched the
12 finance write contracts, including the last voucher use, concurrent
refunds, withdrawal decisions, account changes and cross-runtime readback.
The checkout fixture checked the private invoice proof, cancellation, voucher
preview, timeout, retry and channel preservation.

## Ownership transfer

The gateway stayed on the same address. The runner stopped each owner and
waited for exit before starting the next one. Go starts its private email
worker in-process. Rust used the writable invoice and worker flags. During
each listener gap the signed callback returned HTTP 502. Replaying it after
startup succeeded. The provider simulator verified request signatures and
references. The test repeated paid callbacks after rollback.

| Academic | Issued by Go, paid by Rust | Issued by Rust, paid by Go | Cumulative paid invoices | Cumulative IDR wallet and ledger |
| --- | --- | --- | ---: | ---: |
| Go | VA and legacy NQ | SP and VC | 4 | 40000 |
| Rust | VA and legacy NQ | SP and VC | 8 | 80000 |

Each history produced eight inquiries, eight emails, eight ledger credits
and eight active enrollments. The loopback URL exercises the credit path.
The separate sandbox fixture suppressed credit as expected. All four peer
combinations passed signed form and JSON callbacks, late payment, invalid
signatures, replay, parallel delivery, stale claims and manual requeue.

## Worker recovery

The [earlier run](kel241-kel268-billing.md) observed an extra resume call.
The Go claim returned the original nanosecond timestamp. PostgreSQL stored
microseconds, so completion could leave the job processing. The regression
failed on the old code. Go now uses the timestamp returned by the database.
Both directions recorded one failed resume and one successful retry, ending
active after two calls. The worker fixture used an Academic sink.

The mail sender was killed after acceptance. The other runtime respected
the live lease, then retried with the same key after simulated expiry.
Both directions produced two attempts and one stored acknowledgement.
The local test measured idempotency keys. Actual delivery depends on the
email provider's retention window.

## Next.js

Chromium logged in as a parent, opened the catalogue, selected a student
and schedule, and submitted a VA checkout. After two signed callbacks, the
parent saw the active enrollment and a chat notification. Each history
produced one paid invoice and one IDR 10000 credit. The smoke used Next.js
in development mode with all five Rust servers on loopback.
