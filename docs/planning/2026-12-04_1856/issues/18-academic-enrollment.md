## Background / Problem

Subtask implementasi KEL-240 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Port alur request/pembayaran dan integrasi Billing dengan ownership state yang jelas.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Race seat terakhir, subset/approval race, timeout setelah commit dan replay menghasilkan transaksi/seat/invoice yang sama.
- [ ] Callback lokal Billing Go mengaktifkan enrollment Rust dan rollback Go memproses state persisted.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-academic-service-rust](https://github.com/kelolakelas/kelolakelas-academic-service-rust). Sumber Go [kelolakelas-academic-service](https://github.com/kelolakelas/kelolakelas-academic-service). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-240.

### Urutan implementasi

1. Sumber routes.go, internal/usecase/{enrollment_usecase,private_schedule_request_usecase}.go, pkg/billing/client.go. Cakup group checkout/voucher preview/cancel/review dan private request approve/reject/recommendation/payment link serta assignment jadwal.
2. Pertahankan original vs approved slots, limit legacy/NULL, stable enrollment key, seat lock, invoice setelah commit sesuai Go, timeout budget serta retry konvergen.
3. Port credential-only activate/release/suspend/resume/end. Uji Rust Academic dengan Billing Go dan legacy records yang dibuat kedua runtime.

## Edge Cases

- Fixture fresh dan legacy, absent/null/empty dan dependency timeout sesuai kontrak milik subtask.
- Retry, restart atau concurrent calls pada state yang relevan. Buktikan akses lintas tenant dan efek samping sesuai baseline.

## Testing / Validation

- [ ] Jalankan tes Go referensi dan Rust untuk contract IDs terkait dengan PG/Redis/simulator fixture sesuai kebutuhan.
- [ ] Jalankan cargo fmt --all -- --check, cargo clippy --locked --all-targets --all-features -- -D warnings, cargo test --locked dan cargo build --locked. Sertakan proof required gate dan command lokal.
- [ ] Catat state SQL/Redis atau output wire dan jumlah efek sink ketika relevan. Bila subtask read-only, buktikan tidak ada mutasi.

## Out of Scope

- Deployment hosting, provider sungguhan dan perubahan produk di luar paritas lokal.
- Route atau worker yang dimiliki subtask lain dalam parent KEL-240.
