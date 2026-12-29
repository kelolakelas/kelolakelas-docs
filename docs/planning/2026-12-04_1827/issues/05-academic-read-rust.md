## Background / Problem

Katalog, detail kelas, jadwal dan pembacaan administrasi memiliki variasi tenant, policy dan representasi legacy.

## Goal

Kelompok GET Academic yang diinventaris bebas efek tulis bisnis dapat dialihkan ke Rust atas skema existing.

## Requirements

- Mulai dari katalog publik dan detail, lalu cakup read-only kelas, jadwal dan entitas terkait sesuai inventaris. Validasi semua route yang akan dialihkan secara lokal secara eksplisit.
- Pertahankan policy visibility dan permission gRPC, pagination, query, sort, JSON dan perilaku atas data jadwal legacy/NULL serta tanggal WIB.
- Sediakan profil Rust read lokal dengan worker/non-read entrypoint terisolasi dan routing balik per kelompok GET.

## Acceptance Criteria

- [ ] Golden dan smoke test membaca fixture sama dari Go dan Rust. Perbedaan semantik response, ordering dan keputusan akses diselesaikan sebelum penggantian read lokal.
- [ ] Katalog menyembunyikan data saat policy tidak bisa diverifikasi sesuai baseline. GET dengan autentikasi tidak memperluas scope tenant/parent.
- [ ] Perpindahan read dan rollback tidak mengubah data bisnis. Pengukuran p95 dan query plan terburuk tercatat.

## Technical Notes

Area academic cmd/server/routes.go, pkg/grpcclient serta repository query. Klasifikasi route berdasarkan efek yang benar-benar diamati. Bisa dikerjakan paralel dengan Chat/Identity setelah Gateway. Perbarui dokumentasi komponen dan evidence operasi saat perilaku atau instruksi deploy berubah.

### Urutan implementasi

1. Buat allowlist berdasarkan `cmd/server/routes.go` dan `attendance_report_routes.go`. Mulai dari katalog list/detail/reviews, lalu read kelas/kategori/jadwal dan proyeksi editor khusus. Tambahkan route baca student, enrollment, schedule request, session/attendees dan progress bila read-only telah dibuktikan. Cantumkan semua defer ke issue mutasi pada inventaris.
2. Port query dan DTO, termasuk tenant scope, public policy, UUID, nullable data legacy, ordering yang deterministik, paginator dan status error exact. Pertahankan compound permission di `/classes/:id/schedules`, bypass izin untuk parent hanya di route yang memang mengizinkan dan validasi ownership dalam handler.
3. Dukung read Rust pada listener dev terpisah atau harness allowlist dari fondasi. Pertahankan Go untuk write dan worker. Buktikan Rust read-only pada skema existing, misalnya membandingkan state fixture atau memakai akun DB read-only yang sesuai.
4. Bandingkan query plan terburuk dengan PostgreSQL lokal dan jumlah query/latensi dengan baseline. Usulkan perubahan query hanya dengan evidence kesetaraan. Jalankan smoke Next.js katalog, editor kelas dan read parent.

### Sumber kode dan fixture

- `kelolakelas-academic-service/cmd/server/routes.go`, `cmd/server/attendance_report_routes.go`, `internal/usecase/catalog_usecase.go`, `internal/usecase/catalog_policy.go`, `internal/repository/catalog_repository.go`, `pkg/grpcclient/catalog_policy_client.go`.
- `kelolakelas-docs/docs/evidence/kel227-class-editor-performance.md`, `kelolakelas-docs/docs/adr/0087-private-approved-slot-selection.md`. Fixture minimum dua tenant, dua parent, kelas publik/private, enrollment legacy dan baru, jadwal tanggal batas WIB, serta collection cukup untuk dua halaman.

### Matriks uji wajib

Katalog visible/hidden, policy unavailable, tenant A/B, permission satu dari dua untuk jadwal kelas, child owned/unowned, not found, invalid UUID/query, nol hasil, last page, tie pada sort, fields null/omitted dan batas hari WIB. Simpan paritas envelope dan urutan serta bukti database bebas mutasi untuk allowlist.

## Edge Cases

- Read dengan dependency outage, pagination boundaries, class legacy private, timezone hari berubah dan hasil kosong.

## Testing / Validation

- [ ] Jalankan DB fixture lama/fresh, payload/pagination/access tests, EXPLAIN query berat di database fixture lokal dan test browser katalog/admin.
- [ ] Cargo fmt/clippy/check/test, build --locked dan required CI gate.

## Out of Scope

- Transfer mutasi, endpoint internal dengan efek bisnis dan worker Academic.
