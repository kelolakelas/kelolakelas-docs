## Background / Problem

Subtask implementasi KEL-238 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Port auth HTTP dan format sesi/auth persisted sebelum mutasi tenant.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Go menerima token dan decrypt data fixture yang ditulis Rust, dan sebaliknya. Revocation timestamp boundary dan password/session update atomic lulus.
- [ ] Web login dan switch tenant memakai URL/session cookie existing.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-identity-service-rust](https://github.com/kelolakelas/kelolakelas-identity-service-rust). Sumber Go [kelolakelas-identity-service](https://github.com/kelolakelas/kelolakelas-identity-service). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-238.

### Urutan implementasi

1. Sumber pkg/jwt/jwt.go, pkg/hash/hash.go, internal/repository/{password_reset_repository,platform_factor}.go, internal/usecase/platform_factor.go, tenant_session.go. Preserve JWT HS256 signing dan acceptance sesuai Go, canonical email, zero UUID/omitted, token exp/iat/jti bila ada.
2. Pertahankan bcrypt legacy, lease/reset expiry, atomic monotonic session_valid_after, TOTP HMAC-SHA1 enam digit/counter window dan cipher AES-GCM nonce+ciphertext/tag existing. Jangan ubah crypto defaults diam-diam.
3. Uji parent, tenant, platform pending/verified/revoked, login throttle, challenge replay, invitation transition yang berkaitan, Redis/DB down dan token baru/legacy dua arah.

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
