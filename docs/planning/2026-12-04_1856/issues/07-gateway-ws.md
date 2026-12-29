## Background / Problem

Subtask implementasi KEL-236 pada rewrite lokal. Repo Go menyediakan executable baseline untuk jalur di bawah. Jadikan golden test yang dipin SHA sebagai acuan perilaku dan data.

## Goal

Selesaikan WebSocket path Gateway dan smoke all-Go downstream.

## Requirements

- Tulis perubahan di repo Rust target dan perbarui manifest/parity fixture pusat pada contract IDs yang dimiliki subtask.
- Pertahankan kode Go, SQL existing dan Next.js sebagai acuan kompatibilitas pada fase lokal. Koordinasikan kontrak lintas repo melalui native blockers.
- Buat satu PR atau beberapa PR kecil yang bisa dibuktikan dengan peer Go yang dipin. Dokumentasikan setiap delta yang benar-benar disetujui.

## Acceptance Criteria

- [ ] Parity WS dan HTTP E2E lulus dengan peer Go serta live browser smoke lokal.
- [ ] Bukti gate KEL-236 mencakup seluruh manifest dan switch kembali ke listener Go.
- [ ] Setiap contract ID milik subtask mencatat SHA Go/Rust, fixture, expected/actual dan hasil. Required CI gate lulus.

## Technical Notes

Target [kelolakelas-api-gateway-rust](https://github.com/kelolakelas/kelolakelas-api-gateway-rust). Sumber Go [kelolakelas-api-gateway](https://github.com/kelolakelas/kelolakelas-api-gateway). Satu harness di repo Gateway Rust, kontrak protobuf dipin dari Identity Rust. Ikuti AGENTS.md dan parent KEL-236.

### Urutan implementasi

1. POST /api/v1/chat/ws-tickets memakai auth. GET /api/v1/chat/ws memakai ticket; Origin nonempty berbeda ditolak sesuai Go. Gunakan upgrade HTTP/1.1 lintas socket dan timeout handshake/lifecycle yang terpisah.
2. Uji bidirectional close/cancel, backpressure, frame relay dan koneksi existing selama drain. Sanitasi query ticket. Test Chat configured/unconfigured.
3. Arahkan Next.js ke Gateway Go lalu Rust pada port yang sama, downstream tetap Go. Ulangi rollback dan cek callback tidak dikirim ulang.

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
