## Background / Problem

Subtask implementasi KEL-242 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Port seluruh scheduled/durable background job dan tutup kepemilikan worker lokal.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Renewal/grace/expiry/refund cleanup, delivery count dan ledger/enrollment match dengan Go. Tidak ada job hilang pada handoff.
- [ ] Sediakan log/metrics fixture untuk gate KEL-242 all-Rust + browser, empat kombinasi Academic/Billing dan rekonsiliasi final.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-billing-service-rust](https://github.com/kelolakelas/kelolakelas-billing-service-rust). Sumber Go [kelolakelas-billing-service](https://github.com/kelolakelas/kelolakelas-billing-service). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-242.

### Urutan implementasi

1. Sumber cmd/server/main.go, internal/usecase/{subscription_worker,transaction_expiry_worker,reconciliation_worker,private_payment_email}.go dan repository claim/lease. Pertahankan schedules, dunning/grace, requeue, refund cleanup, expired vouchers dan status invoice email.
2. Nonaktifkan workers pada Rust candidate read/test. Worker private email Go dimulai oleh main; jangan jalankan dua owner pada fixture yang sama. Catat claim/lease/stop/drain dan sink count.
3. Latih switch dan restart pada job pertengahan, callback tertunda, invoice renewal, expired invoice, email sesudah send/sebelum ack, dan failed Academic lifecycle call.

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
