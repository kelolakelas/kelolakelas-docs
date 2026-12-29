## Background / Problem

Subtask implementasi KEL-236 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Port forwarding wire menggunakan Hyper/hyper-util/http-body-util dan pool dengan deadline exchange.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Socket tests lulus untuk streaming, cancellation dan signature fixture. Tidak ada POST/callback ganda saat upstream gagal.
- [ ] Header, status dan error envelope cocok dengan Go pada body limit dan upstream down.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-api-gateway-rust](https://github.com/kelolakelas/kelolakelas-api-gateway-rust). Sumber Go [kelolakelas-api-gateway](https://github.com/kelolakelas/kelolakelas-api-gateway). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-236.

### Urutan implementasi

1. Sumber Go internal/delivery/http/handler/proxy_handler.go, body_limit_middleware.go, docs ADR 0075. Pertahankan path rewrite Swagger, Host upstream, raw query/duplicate/form, forwarded metadata, hop-by-hop dan streaming status/header/body.
2. Uji 413 Content-Length dan chunked menurut baseline, 502/504, cancel caller dan deadline request yang mencakup response body. Jangan buffer CSV penuh dan jangan retry mutasi.
3. Gunakan Go upstream fixture menangkap bytes untuk signed Duitku dan CSV first-byte proof. Hindari dekompresi/redirect otomatis bila mengubah wire.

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
