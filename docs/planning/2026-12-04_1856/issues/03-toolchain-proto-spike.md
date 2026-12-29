## Background / Problem

Subtask implementasi KEL-235 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Buktikan crate kompatibel di macOS arm64 dan Linux serta satu sumber protobuf yang bisa dikonsumsi tanpa path checkout silang.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Perintah spike berhasil dengan peer Go, pin tool/reproducer dan descriptor parity tersimpan. Linux gate dan macOS lokal menyelesaikan build terkait.
- [ ] Setiap repo bisa build independen. Descriptor, crate family final, keputusan fitur dan risiko tersisa tercatat.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-identity-service-rust](https://github.com/kelolakelas/kelolakelas-identity-service-rust). Sumber Go [kelolakelas-identity-service](https://github.com/kelolakelas/kelolakelas-identity-service). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-235.

### Urutan implementasi

1. Pin Rust 1.100.1, Axum/Tower/Tokio/Hyper dan SQLx/Postgres; tambah Tonic/Prost/prost-types/tonic-health. Catat family versions dan feature flags tervalidasi; commit lockfile. Provision protoc dengan versi yang direproduksi CI.
2. Baca kelolakelas-identity-service/pkg/proto/tenant/tenant.pb.go dan internal/delivery/grpc. Reconstruct typed descriptor dan Struct FQNs, field tags, present/absent dan status. Pemilik source canonical Identity Rust, publish snapshot immutable/digest dan build konsumen offline dari input yang dipin.
3. Spike typed Tenant dan satu Struct RPC Go→Rust, Rust→Go, HTTP Axum dan query SQLx ke fixture. Uji gRPC health/cancellation/error. Cek reqwest rustls/Redis async dan cargo dependency audit pilihan.

## Edge Cases

- Fixture fresh dan legacy, absent/null/empty dan dependency timeout sesuai kontrak milik subtask.
- Retry, restart atau concurrent calls pada state yang relevan. Buktikan akses lintas tenant dan efek samping sesuai baseline.

## Testing / Validation

- [ ] Jalankan tes Go referensi dan Rust untuk contract IDs terkait dengan PG/Redis/simulator fixture sesuai kebutuhan.
- [ ] Jalankan cargo fmt --all -- --check, cargo clippy --locked --all-targets --all-features -- -D warnings, cargo test --locked dan cargo build --locked. Sertakan proof required gate dan command lokal.
- [ ] Catat state SQL/Redis atau output wire dan jumlah efek sink ketika relevan. Bila subtask read-only, buktikan tidak ada mutasi.

## Out of Scope

- Deployment hosting, provider sungguhan dan perubahan produk di luar paritas lokal.
- Route atau worker yang dimiliki subtask lain dalam parent KEL-235.
