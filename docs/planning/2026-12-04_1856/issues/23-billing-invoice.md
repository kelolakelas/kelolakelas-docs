## Background / Problem

Subtask implementasi KEL-242 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Port jalur create/cancel/recovery invoice dan provider adapter lokal.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Provider simulator menerima payload/status semantik yang sama dan invoice/retry tidak terduplikasi.
- [ ] POST preview dan private invoice proof tidak mengubah state serta tetap credential scoped.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-billing-service-rust](https://github.com/kelolakelas/kelolakelas-billing-service-rust). Sumber Go [kelolakelas-billing-service](https://github.com/kelolakelas/kelolakelas-billing-service). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-242.

### Urutan implementasi

1. Sumber pkg/duitku/client.go, internal/usecase/{transaction_usecase,voucher_checkout}.go, internal/repository/private_invoice.go dan payment method tests. Cakup internal transaction generation/cancel, read-only preview/proof, fee snapshot dan voucher reservation.
2. Pertahankan merchant order / intent key, amount integer, existing provider NQ, channel VA/QRIS/card, state pending dan timeout/retry identity policy. Gunakan simulator, no provider live.
3. Tes parallel replay, context timeout ambigu, invoice dibuat Go dibaca Rust dan sebaliknya, redemption state dan lookup scope.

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
