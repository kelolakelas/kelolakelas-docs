## Background / Problem

Subtask implementasi KEL-238 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Port surface platform serta CLI yang digunakan pada stack lokal.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Policy write, readback via gRPC, Creator race/retry dan status error cocok dengan Go.
- [ ] Migration/seed/admin tercatat dan bisa dijalankan ulang, tanpa perubahan ledger/data tak terpetakan.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-identity-service-rust](https://github.com/kelolakelas/kelolakelas-identity-service-rust). Sumber Go [kelolakelas-identity-service](https://github.com/kelolakelas/kelolakelas-identity-service). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-238.

### Urutan implementasi

1. Sumber cmd/server/main.go, internal/usecase/{public_catalog_policy,configuration_catalog}.go, repositories policy dan cmd/platform-admin/main.go. Inventaris me, configuration/history/report, registration/catalog/fee policies dan Creator review/decision.
2. Samakan desired/applied snapshots, audit, guard factor version dan platform JWT semantics. Buktikan Academic/Billing Go membaca kebijakan Rust dan sebaliknya.
3. Gunakan runner golang-migrate/seed yang tercatat. Port/admin wrapper hanya bila ledger dan audit state kompatibel. Uji CLI grant di fixture.

## Edge Cases

- Fixture fresh dan legacy, absent/null/empty dan dependency timeout sesuai kontrak milik subtask.
- Retry, restart atau concurrent calls pada state yang relevan. Buktikan akses lintas tenant dan efek samping sesuai baseline.

## Testing / Validation

- [ ] Jalankan tes Go referensi dan Rust untuk contract IDs terkait dengan PG/Redis/simulator fixture sesuai kebutuhan.
- [ ] Jalankan cargo fmt --all -- --check, cargo clippy --locked --all-targets --all-features -- -D warnings, cargo test --locked dan cargo build --locked. Sertakan proof required gate dan command lokal.
- [ ] Catat state SQL/Redis atau output wire dan jumlah efek sink ketika relevan. Bila subtask read-only, buktikan tidak ada mutasi.

## Out of Scope

- Deployment hosting, provider sungguhan dan perubahan produk di luar paritas lokal.
- Route atau worker yang dimiliki subtask lain dalam parent KEL-238.
