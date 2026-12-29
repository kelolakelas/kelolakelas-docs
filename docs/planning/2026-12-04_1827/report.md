# Rencana pengerjaan lokal untuk migrasi Rust

Scope lokal mencakup API Gateway, Identity, Academic, Billing dan Chat. Hasil planning adalah [satu project](projects/backend-rust.md) dan [delapan draft](backlog.md) di workspace. Usulan implementasi memakai Docker Compose untuk dependency dan proses Go/Rust yang dapat dipilih per service. [Discovery](discovery.md)

## Setup lokal

1. **Infrastruktur.** Buat profil Compose untuk PostgreSQL dan Redis yang hanya dipublikasikan ke loopback, simulator HTTP Duitku dan penampung email. Siapkan database per service, fixture sintetis, env contoh lokal, migrate/seed dan teardown. Konfigurasi Go dan Rust lintas runtime harus eksplisit menggunakan database lokal. Jalankan migrasi dengan runner existing terlebih dahulu.
2. **Baseline seluruh Go.** Jalankan Identity HTTP/gRPC, Billing, Academic, Chat, Gateway, lalu web dengan readiness checks. Gunakan port aplikasi yang sudah dipakai web, yaitu Gateway `8000`, web `3000`, Identity HTTP `8080` dan gRPC `50051`, Academic `8081`, Billing `8082`, dan Chat `8083`. Jika port bentrok, override melalui konfigurasi dev dan pertahankan URL yang sama sepanjang uji Go/Rust. Pertahankan startup dan shutdown yang bisa diulang. [Jalur lokal saat ini](../../../../LOCAL_DEVELOPMENT.md)
3. **Pergantian runtime.** Untuk tiap fase, jalankan Rust dengan peer Go yang sama. Mutasi, callback dan worker memiliki satu pemilik pada satu waktu. Ganti proses yang diuji pada alamat lokal yang sama, tunggu readiness, jalankan suite, lalu kembali ke Go memakai database fixture yang sama untuk menguji kompatibilitas.
4. **Seluruh Rust.** Setelah Billing selesai, nyalakan semua backend dengan profil Rust. Uji migrasi fresh, upgrade fixture legacy dan tooling seed/admin. Rekam instruksi bootstrap dan kesetaraan hasil terhadap seluruh Go. Cakup login/pindah tenant, katalog, jadwal, checkout grup/private, callback lokal, enrollment dan chat.

## Urutan implementasi

| Fase | Bukti lokal |
| --- | --- |
| Fondasi | Docker Compose, fixture Go, spike Rust HTTP/gRPC/PostgreSQL, inventaris kontrak dan pemilik worker. |
| Gateway | Rust Gateway ke semua backend Go. Auth, CORS, rate limit Redis, body/status proxy, CSV, callback dan WebSocket lulus. |
| Chat dan Identity | Chat lulus pesan, reconnect dan revokasi akses. Identity lulus password/TOTP/JWT lama, tenant switch, Redis dan semua client gRPC Go/Rust. |
| Academic | Port read core dahulu, lalu class/schedule, checkout, private request, attendance/report/enrollment dan worker. Billing Go memproses invoice dan lifecycle selama pengujian fase ini. |
| Billing | Port query/report dahulu, lalu invoice, callback, rekonsiliasi, voucher, refund, wallet, withdrawal dan worker. Simulator menguji late/duplicate/out-of-order, signature, timeout dan retry. Jalankan replay dua arah dengan Academic Go/Rust. |

## Drill lokal

- Berhentikan penerimaan claim lama dan uji drain. Catat pekerjaan in-flight, ganti runtime dan hidupkan worker baru setelah lease lama beres. Untuk Chat, ganti REST, mint/upgrade WS dan produsen internal ke satu proses aktif, lalu uji reconnect dengan ticket baru.
- Setelah Rust menulis, kembali ke Go dengan state fixture yang sama. Cocokkan invoice, saldo/ledger, enrollment, outbox, pesan dan email sink. Uji timeout dan restart dengan callback dan retry yang sama untuk menemukan efek ganda.
- CLI Rust dan Docker Compose tersedia dan daemon Docker dapat diakses saat discovery. Belum ada build backend Rust atau cold boot Compose yang diuji dalam pekerjaan planning. Pin versi Rust dan image dependency setelah spike. Estimasi L adalah ukuran relatif, tuntas per milestone dengan PR yang lebih kecil.
- Deployment Railway, rollout produksi dan penghapusan artefak Go ditunda dari scope lokal. Pengujian provider memakai simulator lokal, sehingga perilaku provider riil masih memerlukan bukti bila deployment dilanjutkan. Issue diterbitkan ke Linear setelah persetujuan pengguna.

## Pemeriksaan draft

Satu project dan delapan draft issue lengkap sesuai template. Metadata, 49 tautan lokal dan urutan dependency sudah diperiksa. Dependency menunjuk draft sebelumnya dan tidak membentuk siklus.

## Hasil sinkronisasi Linear

[Project P-KEL-35](https://linear.app/farid-zamani/project/migrasi-backend-kelolakelas-ke-rust-secara-lokal-6bf8d993c076) berisi KEL-235 hingga KEL-242. Kedelapan issue berada di Backlog dengan prioritas High dan estimasi 3 poin. Deskripsi, label, keanggotaan project dan 10 relasi native blockedBy sudah diverifikasi lewat pembacaan ulang. [Pemetaan ID](linear-sync.json)
