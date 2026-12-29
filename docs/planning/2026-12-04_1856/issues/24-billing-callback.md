## Background / Problem

Subtask implementasi KEL-242 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Port transisi callback dan efek enrollment yang dipicu callback.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Callback yang sama menghasilkan status unit pembayaran/enrollment dan ledger yang konsisten, tanpa kredit ganda.
- [ ] Fixture signature invalid, out-of-order, stale lease dan restart saat callback terverifikasi.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-billing-service-rust](https://github.com/kelolakelas/kelolakelas-billing-service-rust). Sumber Go [kelolakelas-billing-service](https://github.com/kelolakelas/kelolakelas-billing-service). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-242.

### Urutan implementasi

1. Sumber cmd/server/routes.go, pkg/duitku/client.go, internal/delivery/http/handler/transaction_handler.go, transaction_usecase.go dan payment_reconciliation_repository.go. Samakan URL, JSON/form, HMAC dan per-field signed bytes, kode respon dan idempotency.
2. Validasi invoice/amount/currency/merchant reference dan callback pending/duplicate/late/out-of-order. Jaga state transition dan entri rekonsiliasi yang diproses Academic setelah timeout.
3. Latih endpoint tunggal menuju Go atau Rust, drain dan replay callback sintetis. Uji Academic Go/Go, Rust/Go, Go/Rust dan Rust/Rust ketika peer tersedia.

## Edge Cases

- Fixture fresh dan legacy, absent/null/empty dan dependency timeout sesuai kontrak milik subtask.
- Retry, restart atau concurrent calls pada state yang relevan. Buktikan akses lintas tenant dan efek samping sesuai baseline.

## Testing / Validation

- [ ] Jalankan tes Go referensi dan Rust untuk contract IDs terkait dengan PG/Redis/simulator fixture sesuai kebutuhan.
- [ ] Jalankan cargo fmt --all -- --check, cargo clippy --locked --all-targets --all-features -- -D warnings, cargo test --locked dan cargo build --locked. Sertakan proof required gate dan command lokal.
- [ ] Catat state SQL/Redis atau output wire dan jumlah efek sink ketika relevan. Bila subtask read-only, buktikan tidak ada mutasi.

## Out of Scope

- Deployment hosting, provider sungguhan dan perubahan produk di luar paritas lokal.
- Route atau worker yang dimiliki subtask lain dalam parent KEL-242.
