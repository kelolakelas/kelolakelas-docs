## Background / Problem

Subtask implementasi KEL-236 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Reproduksi middleware yang mengatur scope pemanggil dan rate-limit.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Go/Rust verdict sama pada scope matrix dan dependency outage. Redis shared key/TTL teruji silang proses.
- [ ] Logs fixture tidak memuat token, tiket, raw query atau internal credential.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-api-gateway-rust](https://github.com/kelolakelas/kelolakelas-api-gateway-rust). Sumber Go [kelolakelas-api-gateway](https://github.com/kelolakelas/kelolakelas-api-gateway). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-236.

### Urutan implementasi

1. Sumber Go middleware auth/rate_limit/access_log, router.go. Petakan public, platform, parent, member dan credential-only route. Strip context headers inbound dan set tenant hanya dari JWT yang valid.
2. Panggil Identity /api/v1/internal/session/check pada jalur protected sesuai Go. Bedakan invalid/revoked versus outage, status platform factor dan tenantless. Cek trusted proxy dan effective IP.
3. Pertahankan order Request-ID/CORS/limiter, fixed window Redis key/method/path/TTL, 429, behavior Redis outage dan sanitasi log header/query.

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
