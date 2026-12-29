## Background / Problem

Subtask implementasi KEL-238 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Dual listener Identity dengan RPC Go-compatible dan readiness sesuai baseline.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Seluruh FQN, wire fields, gRPC codes, data dan health match. Go clients tidak butuh perubahan untuk memakai Rust.
- [ ] Bind/timeout/stop satu listener tidak meninggalkan proses setengah aktif.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-identity-service-rust](https://github.com/kelolakelas/kelolakelas-identity-service-rust). Sumber Go [kelolakelas-identity-service](https://github.com/kelolakelas/kelolakelas-identity-service). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-238.

### Urutan implementasi

1. Sumber Go cmd/server/main.go, internal/delivery/grpc, pkg/proto/tenant. Bind kedua socket sebelum accept dan drain HTTP/gRPC dengan batas. Readiness PG mandatory, Redis optional sesuai config existing.
2. Gunakan descriptor foundation untuk Tenant, Permission, Membership, CatalogPolicy, FeePolicy, PlatformAdmin dan health. Petakan missing/empty/false/zero dan live membership. Preserve PERMISSION_REQUIRE_TENANT_ID.
3. Uji Go Academic/Billing/Chat clients terhadap Rust pada scope/lifecycle fixtures. Terbitkan descriptor dan pin konsumen.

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
