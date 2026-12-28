# KEL-240 Academic handoff

**Verified locally** on disposable PostgreSQL 18 and Redis in an isolated
network with synthetic data. [Gateway PR 31](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/pull/31)
merged as `fab8df0e07c09b7bee5daa7883395239d5ae8b8b`. The
[runner and fixture](https://github.com/kelolakelas/kelolakelas-api-gateway-rust/tree/fab8df0e07c09b7bee5daa7883395239d5ae8b8b/ops/local/academic)
use the Go Billing, Go and Rust Academic, Rust Identity and Rust Chat
revisions in `pins.json`. The local rerun built the merged Gateway and
the pinned peers from clean Git archives.

Both fresh and upgraded histories reached clean ledgers for Identity 17,
Academic 1790900007, Billing 20261006000000 and Chat 4. The upgrade
started two migrations earlier. Identity permissions were seeded twice.
Each history used a separate database reset and empty Redis.

| Check | Expected and observed in each history |
| --- | --- |
| Concurrent checkout | One winner for the final seat. Rust replay returned the original Go payment. |
| Private approval | Only the second of two proposed slots became a schedule. Approval replay returned the same payment. |
| Gateway callbacks | JSON and form delivery for each order produced two paid invoices, two active enrollments and two completed activations. |
| Sandbox provider | Two inquiries (VA and SP), zero ledger entries and zero tenant wallets. |
| Go readback | Attendance present, report score 85 and active enrollment after Rust shut down. |

The runner disables Academic workers for this handoff. The separate
[worker transfer and recovery tests](kel267-rust-academic-workers.md)
cover generation, WIB reminders and outbox delivery. The
[enrollment tests](kel263-rust-academic-enrollment-writes.md) and
[session tests](kel264-rust-academic-session-writes.md) cover the
underlying write contracts. This evidence applies to the local mixed stack.
