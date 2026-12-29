## Background / Problem

Billing mengelola Duitku, invoice dan lifecycle enrollment, saldo/ledger serta worker dengan efek kepada pengguna dan penyedia.

## Goal

Billing Rust menjadi satu owner penulisan, callback dan job setelah kontrak provider serta rekonsiliasi disahkan.

## Requirements

- Port mutasi dan semua route Billing yang belum dialihkan. Kelompokkan PR menjadi invoice/checkout dan payment recovery, callback/rekonsiliasi, voucher/refund, wallet/withdrawal, serta worker email, expiry dan renewal. Pertahankan endpoint callback, validasi signature/form, referensi provider, fee snapshot dan akurasi nominal.
- Buktikan VA/QRIS/card, transaksi in-flight dan legacy NQ, retry/replay/out-of-order, voucher/refund/withdrawal atomik dan lifecycle enrollment dengan Academic Go dan Rust.
- Latih stop-claim, drain, pengalihan write/callback, aktivasi worker dan rollback dalam urutan yang terdokumentasi. Verifikasi provider retry/replay dan rekonsiliasi selama jeda. Billing Go saat ini menyalakan worker email invoice privat dalam proses.

## Acceptance Criteria

- [ ] Simulator Duitku lokal menghasilkan callback/signature dan transisi invoice yang setara pada Go dan Rust. Duplicate/late/out-of-order dan crash resume tidak menggandakan invoice, kredit, refund, withdrawal atau email.
- [ ] Rekonsiliasi per tenant/currency cocok antara ledger, wallet, invoice, provider dan enrollment, termasuk transaksi dimulai Go dan diselesaikan Rust serta arah sebaliknya.
- [ ] Setelah switch dan rollback yang dilatih, endpoint callback tetap stabil, event tertunda dapat diproses, dan Go melanjutkan klaim atas database existing. Tidak ada overlap pemilik mutasi/callback/worker saat pergantian runtime lokal.
- [ ] Profil seluruh Rust dapat dijalankan dari checkout bersih. Migrasi/seed/admin tooling tersedia dan smoke test Next.js mencakup login, katalog, checkout, callback lokal, enrollment dan chat.

## Technical Notes

Risiko financial correctness dan efek eksternal ganda. Area billing cmd/server/main.go dan routes.go, pkg/duitku, transaction_usecase.go, repository refund/voucher/reconciliation, serta docs ADR 0075. Seluruh test callback dan worker menggunakan simulator, email sink dan database fixture lokal. Perbarui dokumentasi komponen dan evidence operasi saat perilaku atau instruksi deploy berubah.

### Urutan implementasi

1. Inventaris seluruh route yang tersisa dan semua worker aktif dari main. Port invoice internal, cancel, private recovery, fee snapshot, voucher reservation dan payment channel. Pertahankan merchant order ID, intent key, amount/currency dan keputusan provider untuk transaksi existing termasuk NQ. Uji VA, QRIS, card dan masih pending dari runtime lain.
2. Port callback `POST /api/v1/billing/webhooks/duitku`, kontrak body/form, signature, status HTTP, mapping event, transaksi state dan billing-to-academic lifecycle. Pakai simulator untuk signature, delayed/reordered/duplicate callback dan failure setelah provider menerima request. Jangan gunakan network provider riil selama suite lokal.
3. Port voucher CRUD/reserve/release, refund cleanup, payout account/primary invariant, withdrawal hold/cancel dan platform paid/reject. Pastikan ledger/wallet, audit dan fee snapshot ditulis dengan atomisitas yang sama pada integritas saldo maupun tenant/currency.
4. Port worker renewal/dunning, expiry, reconciliation/refund cleanup dan private invoice email. Pertahankan ordering lock, claim lease, `SKIP LOCKED`, crash/retry dan idempotency setiap keluarga worker. Worker email Go dimulai oleh main. Pastikan proses Go yang melayani kelompok read selama test tidak menjalankan pekerjaan itu bersamaan dengan Rust.
5. Uji handoff lokal. Catat state dan hentikan claim Go, drain, alihkan owner write dan callback ke Rust pada endpoint lokal yang stabil, aktifkan worker, replay callback tertunda, lalu rekonsiliasi. Lakukan urutan sebaliknya dengan DB fixture yang sama dan transaksi dimulai Rust. Cocokkan response dan transaksi yang sudah dibayar tanpa mengulang efek.
6. Setelah semua route dan pekerja ported, jalankan seluruh Rust bersama Next.js, migrasi fresh/legacy dan smoke checkout group/private sampai enrollment/notification. Dokumentasikan runtime flags dan prosedur rollback lokal.

### Sumber kode

- `kelolakelas-billing-service/cmd/server/main.go`, `cmd/server/routes.go`, `pkg/duitku/client.go`, `pkg/academic/client.go`, `internal/delivery/http/handler/transaction_handler.go`, `internal/usecase/transaction_usecase.go`.
- `kelolakelas-billing-service/internal/repository/payment_reconciliation_repository.go`, `refund_repository.go`, `voucher_reservation.go`, `withdrawal_repository.go`, `private_payment_email.go` di direktori repository.
- `kelolakelas-billing-service/internal/usecase/reconciliation_worker.go`, `subscription_worker.go`, `transaction_expiry_worker.go`, `kelolakelas-docs/docs/adr/0075-checkout-timeout-budget.md`.

### Matriks uji wajib

Jalankan empat kombinasi panggilan Academic/Billing: Go/Go sebagai baseline, Rust/Go, Go/Rust dan Rust/Rust. Uji duplicate/late/invalid signature, amount/currency mismatch, provider timeout setelah menerima invoice, callback saat switch, race voucher, refund parsial, saldo dan hold withdrawal, email lease recovery, expiry/grace/renewal dan pengulangan lifecycle enrollment. Rekam per fixture jumlah invoice/ledger/audit/callback/email, saldo akhir, enrollment dan outstanding claim. Gate lokal lulus saat tidak ada selisih uang/data serta efek ganda.

## Edge Cases

- Callback paid saat handoff, status ambigu setelah timeout provider, duplicate payment, renewal/grace/expiry bersamaan, voucher berkompetisi, stale claim dan refund cleanup gagal parsial.

## Testing / Validation

- [ ] Jalankan test PostgreSQL concurrency, simulator Duitku lokal, mixed-stack dua arah, simulasi callback saat drain/rollback dan audit saldo/ledger end-to-end.
- [ ] Cargo fmt/clippy/check/test, build --locked dan required CI gate. Rekam 0 selisih data/uang dan hasil uji restart/drain lokal.

## Out of Scope

- Ganti provider, perubahan formula fee, rekonsiliasi massal data historis, atau penghentian artefak Go dan verifikasi provider riil.
