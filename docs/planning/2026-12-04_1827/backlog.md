# Backlog migrasi backend ke Rust

Project `backend-rust` · [Migrasi backend KelolaKelas ke Rust](projects/backend-rust.md) · prioritas usulan High. Metadata di bawah adalah draft lokal. Dependency berbasis draft key disalin ke relasi native `blockedBy` saat issue terkait disetujui dan dikirim ke Linear.

| Urutan | Draft key | Judul | Project | Type | Priority | Estimate | Complexity | Label repo | Blocked by |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `fondasi-kontrak-rust` | [Bangun fondasi kontrak dan stack lokal Rust](issues/01-fondasi-kontrak-rust.md) | backend-rust | Refactor | High | L | very-high | api-gateway, identity, academic, billing, chat | - |
| 2 | `gateway-rust` | [Alihkan API Gateway ke Rust](issues/02-gateway-rust.md) | backend-rust | Refactor | High | L | critical | api-gateway | `fondasi-kontrak-rust` |
| 3 | `chat-rust` | [Alihkan Chat REST dan WebSocket ke Rust](issues/03-chat-rust.md) | backend-rust | Refactor | High | L | very-high | chat | `gateway-rust` |
| 4 | `identity-rust` | [Alihkan Identity HTTP dan gRPC ke Rust](issues/04-identity-rust.md) | backend-rust | Refactor | High | L | critical | identity | `gateway-rust` |
| 5 | `academic-read-rust` | [Alihkan pembacaan inti Academic ke Rust](issues/05-academic-read-rust.md) | backend-rust | Refactor | High | L | very-high | academic | `gateway-rust` |
| 6 | `academic-write-rust` | [Alihkan mutasi dan worker Academic ke Rust](issues/06-academic-write-rust.md) | backend-rust | Refactor | High | L | critical | academic, billing, chat, identity | `academic-read-rust`, `chat-rust`, `identity-rust` |
| 7 | `billing-read-rust` | [Alihkan pembacaan dan laporan Billing ke Rust](issues/07-billing-read-rust.md) | backend-rust | Refactor | High | L | very-high | billing | `gateway-rust` |
| 8 | `billing-write-rust` | [Alihkan mutasi, callback, dan worker Billing ke Rust](issues/08-billing-write-rust.md) | backend-rust | Refactor | High | L | critical | billing, academic, api-gateway | `billing-read-rust`, `academic-write-rust` |

Urutan penggantian runtime lokal mengikuti [milestone project](projects/backend-rust.md#milestone). Dependency di tabel adalah prasyarat langsung. Implementasi dan tes lokal dapat berjalan paralel setelah blocker terkait selesai.

Milestone terakhir menjalankan seluruh stack Rust secara lokal setelah delapan item selesai. Prosedurnya ada di [rencana setup lokal](report.md#setup-lokal).
