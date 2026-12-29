## Background / Problem

Academic memiliki transaksi retry-sensitive dan worker yang mematerialisasi jadwal serta pengiriman notifikasi. Billing dan Academic saling memanggil.

## Goal

Academic Rust memiliki seluruh endpoint write, internal lifecycle dan worker, serta lulus alur checkout dengan Billing Go.

## Requirements

- Port mutasi dan semua route Academic yang belum dialihkan. Kelompokkan PR menjadi class/schedule, enrollment/checkout/private request, session/attendance/report, internal lifecycle, lalu worker generation, reminder WIB, notifikasi dan private chat outbox.
- Pertahankan kapasitas atomik, kunci retry dan transaksi, pemilihan subset slot, snapshot legacy, otorisasi dan idempotency lintas versi.
- Validasi Academic Rust dengan Billing Go untuk invoice dan lifecycle enrollment. Tetapkan pemilik tunggal claim per worker dan protokol drain/recovery.

## Acceptance Criteria

- [ ] CRUD, enrollment group/private, approval subset, payment activation/suspend/resume/end dan attendance/report menghasilkan state yang sama sesuai baseline. Retry berubah runtime tetap tidak memesan ulang seat/invoice.
- [ ] Handoff generation/reminder/outbox mempertahankan claim, lease, urutan dan idempotensi. Crash dan timeout tidak membuang event, menggandakan efek, atau membuat reminder keluar dari window WIB.
- [ ] Rollback Go melanjutkan transaksi, jadwal, enrollment dan outbox yang ditulis Rust. Billing Go tetap dapat menjalankan panggilan lifecycle enrollment selama pengujian lokal.

## Technical Notes

Risiko korupsi enrollment/jadwal dan notifikasi ganda. Area routes.go, usecase/private_schedule_request_usecase.go, repository/class_creation_store.go, private_chat_outbox.go dan cmd/server/main.go. Validasi dua arah dengan Billing Rust distabilkan di fase Billing. Perbarui dokumentasi komponen dan evidence operasi saat perilaku atau instruksi deploy berubah.

### Urutan implementasi

1. Tutup semua route Academic yang belum masuk read-only, termasuk endpoint internal. Port kategori/kelas/publikasi/jadwal/siswa. Untuk create-with-category dan class wizard, pertahankan persisted idempotency key, validasi payload yang sama, locking dan transaksi atomic.
2. Port checkout grup dan private schedule request, termasuk voucher preview/cancel/review, recommendation, approval/reject serta send payment link. Rekam original slots terpisah dari approved slots. Materialisasikan hanya subset terpilih dan invoice sesudah commit mengikuti Go. Gunakan billing client dengan deadline hierarchy dan jangan ciptakan ulang invoice/materialization saat retry.
3. Port attendance/report dan session reschedule/substitute tutor, verifikasi active membership, jadwal WIB, serta lifecycle internal activate/release/suspend/resume/end. Endpoint Chat context dan diagnostics/requeue mempertahankan guard internal berbeda dari auth user.
4. Port generation, WIB reminders, parent notification dan private request chat outbox. Pertahankan schema, retry/idempotency dan transactional intent, urutan events, `SKIP LOCKED`, lease/barrier sebagaimana tiap repository Go. Jalankan hanya satu pemilik aktif per keluarga worker saat switch.
5. Jalankan Rust Academic melawan Go Billing. Lakukan Go→Rust dan Rust→Go untuk request/record in-flight dengan Chat/Identity Rust maupun peer Go sebagai baseline. Uji alternate client Billing Go/Rust lengkap pada issue Billing mutasi. Latih SIGTERM, readiness dan reset fixture lokal.

### Sumber kode

- `kelolakelas-academic-service/cmd/server/routes.go`, `cmd/server/attendance_report_routes.go`, `cmd/server/main.go`, `internal/repository/class_creation_store.go`, `internal/usecase/private_schedule_request_usecase.go`, `pkg/billing/client.go`, `internal/repository/private_chat_outbox.go`.
- `kelolakelas-academic-service/internal/repository/parent_notification_repository.go`, `session_generation_repository.go` dan `session_reminder_repository.go` dalam direktori repository.
- `kelolakelas-docs/docs/adr/0087-private-approved-slot-selection.md`, `kelolakelas-docs/docs/adr/0082-durable-private-request-chat-events.md`, `kelolakelas-docs/docs/adr/0075-checkout-timeout-budget.md`.

### Matriks uji wajib

Dua pembeli seat terakhir, retry setelah response lost, approval subset dan payload legacy, batas slot baru versus NULL lama, race persetujuan, rollback mutasi invalid, pembayaran diterima setelah timeout, refund/lifecycle update dari Billing, membership tutor revoked, notification lease expired/crash setelah efek, dan WIB melewati tengah malam. Assert row count, ID invoice/seat yang sama, scope tenant, status state machine dan jumlah efek eksternal di sink.

## Edge Cases

- Checkout race di seat terakhir, approval bersamaan, payment terlambat, stale lease dan retry lintas runtime, jadwal sebelum/sesudah tengah malam WIB.

## Testing / Validation

- [ ] Jalankan real PostgreSQL concurrency/replay + mixed-stack E2E, API/worker timeout dan SIGTERM, provider test sink serta drill rollback atas data Rust.
- [ ] Cargo fmt/clippy/check/test, build --locked dan required CI gate.

## Out of Scope

- Perubahan alur bisnis checkout, redesign scheduling dan pemindahan ownership Billing.
