## Background / Problem

Subtask implementasi KEL-242 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Port transaksi finance selain invoice/callback dengan audit dan nominal yang presisi.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Per transaksi, saldo/ledger/hold/refund/audit cocok dengan Go. Duplikat dan race tidak menambah efek.
- [ ] Semua route finance write punya owner dan scope guard, dengan round-trip data Go/Rust.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-billing-service-rust](https://github.com/kelolakelas/kelolakelas-billing-service-rust). Sumber Go [kelolakelas-billing-service](https://github.com/kelolakelas/kelolakelas-billing-service). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-242.

### Urutan implementasi

1. Sumber cmd/server/routes.go dan internal/repository/{voucher_reservation,refund_repository,withdrawal_repository}.go. Cakup CRUD voucher, bank account mutations/set-primary, refund, withdrawal hold/cancel dan platform paid/reject.
2. Jaga checked integer units, single-primary, locks/constraints transaksi, audit, currency dan tenant scope. Pertahankan cleanup state dan effect ordering terhadap Academic.
3. Uji parallel voucher use, insufficient balance, wrong permission, cancel-versus-pay, repeated refund/decision serta race primary account dengan Postgres nyata.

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
