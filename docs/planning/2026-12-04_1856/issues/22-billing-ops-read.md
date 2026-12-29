## Background / Problem

Subtask implementasi KEL-241 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Cakup sisa read-only dengan guard sesuai caller.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Read-only yang ditugaskan teruji dan route internal tidak keluar ke Gateway publik.
- [ ] Tidak ada perubahan state, provider hits atau workers dalam mode Rust read.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-billing-service-rust](https://github.com/kelolakelas/kelolakelas-billing-service-rust). Sumber Go [kelolakelas-billing-service](https://github.com/kelolakelas/kelolakelas-billing-service). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-241.

### Urutan implementasi

1. Sumber cmd/server/routes.go, repo voucher/withdrawal/bank account dan middleware. Cakup bank masking, voucher query, withdrawals tenant/platform, reconciliations/subscription-lifecycle internal.
2. Masukkan POST read-only /internal/billing/vouchers/preview dan /private-request-invoice sebagai kontrak eksplisit di manifest. Preview dan private payment proof di-port bersama handler invoice KEL-242 agar satu pemilik; fixture baca wajib menangkap perilaku Go.
3. Tes signed platform factor active/revoked, tenant/parent ownership, masked outputs, wrong credential dan diagnostics paging.

## Edge Cases

- Fixture fresh dan legacy, absent/null/empty dan dependency timeout sesuai kontrak milik subtask.
- Retry, restart atau concurrent calls pada state yang relevan. Buktikan akses lintas tenant dan efek samping sesuai baseline.

## Testing / Validation

- [ ] Jalankan tes Go referensi dan Rust untuk contract IDs terkait dengan PG/Redis/simulator fixture sesuai kebutuhan.
- [ ] Jalankan cargo fmt --all -- --check, cargo clippy --locked --all-targets --all-features -- -D warnings, cargo test --locked dan cargo build --locked. Sertakan proof required gate dan command lokal.
- [ ] Catat state SQL/Redis atau output wire dan jumlah efek sink ketika relevan. Bila subtask read-only, buktikan tidak ada mutasi.

## Out of Scope

- Deployment hosting, provider sungguhan dan perubahan produk di luar paritas lokal.
- Route atau worker yang dimiliki subtask lain dalam parent KEL-241.
