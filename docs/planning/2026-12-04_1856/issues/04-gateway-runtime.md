## Background / Problem

Subtask implementasi KEL-236 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Implementasikan startup Axum dan manifest route dengan listener yang kompatibel.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Golden route/config/health matches pada Go dan Rust untuk semua baris inventory.
- [ ] Bind error dan SIGTERM teruji dengan live listener serta startup menunjuk peer Go.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-api-gateway-rust](https://github.com/kelolakelas/kelolakelas-api-gateway-rust). Sumber Go [kelolakelas-api-gateway](https://github.com/kelolakelas/kelolakelas-api-gateway). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-236.

### Urutan implementasi

1. Sumber Go internal/delivery/http/router.go, readiness.go, cmd/server/lifecycle.go dan config loader. Catat env defaults/validation, endpoint dan mount Swagger.
2. Samakan metode, precedence static/param, trailing slash, 404/405/HEAD/OPTIONS, required/optional upstream dan mapping readiness timeout. Bilamana Chat kosong, probe skip dan route yang mengarah ke Chat tetap unavailable seperti Go.
3. Gunakan stop-accept/drain, graceful signal dan config yang gagal sebelum listener aktif. Route yang belum diport hanya terekspos lewat fixture/dispatcher terkontrol sampai gate lengkap.

## Edge Cases

- Fixture fresh dan legacy, absent/null/empty dan dependency timeout sesuai kontrak milik subtask.
- Retry, restart atau concurrent calls pada state yang relevan. Buktikan akses lintas tenant dan efek samping sesuai baseline.

## Testing / Validation

- [ ] Jalankan tes Go referensi dan Rust untuk contract IDs terkait dengan PG/Redis/simulator fixture sesuai kebutuhan.
- [ ] Jalankan cargo fmt --all -- --check, cargo clippy --locked --all-targets --all-features -- -D warnings, cargo test --locked dan cargo build --locked. Sertakan proof required gate dan command lokal.
- [ ] Catat state SQL/Redis atau output wire dan jumlah efek sink ketika relevan. Bila subtask read-only, buktikan tidak ada mutasi.

## Out of Scope

- Deployment hosting, provider sungguhan dan perubahan produk di luar paritas lokal.
- Route atau worker yang dimiliki subtask lain dalam parent KEL-236.
