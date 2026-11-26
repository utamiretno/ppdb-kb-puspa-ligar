# PPDB KB Puspa Ligar — Tahap 1

Implementasi Next.js App Router + TypeScript strict, Tailwind CSS, Supabase PostgreSQL/Storage privat. Autentikasi menggunakan tabel users dan bcrypt, bukan Supabase Auth.

## Cakupan

Tahap 1 menyediakan migrasi sepuluh tabel bisnis, fungsi transaksi untuk tahap berikutnya, registrasi, login tiga peran, logout, reset password, sesi tidak aktif 15 menit, beranda informasi publik, pengaturan periode/informasi, dan pengelolaan akun internal Admin/Kepala Sekolah.

Formulir anak, unggah, verifikasi, bukti PDF, email perubahan status, laporan dan integrasi akhir belum termasuk antarmuka Tahap 1. Dashboard peran hanya menampilkan informasi yang sudah tersedia. Lihat docs/RENCANA_DAN_KEPUTUSAN.md.

## Mulai di Windows

1. Ekstrak paket ke folder baru. Di VS Code pilih File → Open Folder, pilih folder yang berisi package.json ini.
2. Pasang Node.js 24, buka Terminal → New Terminal (PowerShell).
3. Jalankan:

```powershell
node --version
npm ci
Copy-Item .env.example .env.local
node -e "process.stdout.write(require('crypto').randomBytes(48).toString('hex'))"
```

4. Buka .env.local. Isi SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY, SESSION_SECRET hasil perintah terakhir, DATABASE_URL, APP_URL, RESEND_API_KEY dan EMAIL_FROM. Isi ADMIN_NAME, ADMIN_EMAIL, ADMIN_PHONE dan ADMIN_PASSWORD untuk akun Admin pertama. Gunakan data akun yang dikuasai tim; password minimal 8 karakter dan maksimal 72 byte UTF-8.
5. DATABASE_URL adalah koneksi PostgreSQL Supabase **session pooler**, bukan URL API. Ambil connection string proyek sendiri dan isi password database yang benar. Jangan salin kunci ke chat, kode client, atau GitHub. EMAIL_FROM memakai domain pengirim yang telah diverifikasi pada Resend. APP_URL harus sama dengan origin aplikasi; saat lokal http://localhost:3000.
6. Gunakan proyek Supabase baru/kosong untuk migrasi awal. Bila proyek sudah berisi data atau tabel bernama sama, periksa dahulu bersama tim. Jangan menghapus tabel demi menjalankan migrasi.
7. Jalankan berurutan:

```powershell
npm run db:migrate
npm run seed:admin
npm run lint
npm run typecheck
npm run test:validation
npm run test:db
npm run build
npm run dev
```

8. Buka http://localhost:3000. Masuk dengan Admin hasil seed, buka Periode & informasi, buat periode dan lengkapi tujuh bagian informasi sekolah. Buat akun Kepala Sekolah melalui Kelola akun internal.

Seed menolak membuat Admin pertama lagi jika sudah ada Admin aktif. Migrasi mencatat checksum dan melewati file yang sudah diterapkan. Jangan mengubah isi migrasi yang sudah dijalankan; buat file migrasi baru untuk perubahan selanjutnya.

Alternatif SQL Editor: jalankan tiga file supabase/migrations secara berurutan, masing-masing sekali pada proyek kosong, kemudian jalankan seed melalui terminal. Jangan mencampur metode SQL Editor dan runner migrasi pada proyek yang sama tanpa merekonsiliasi catatan migrasi.

## Pemeriksaan

Lihat docs/PENGUJIAN_TAHAP_1.md untuk hasil pengujian dan skenario manual. Test database memakai PGlite/PostgreSQL sementara di memori, tidak mengubah Supabase milik tim. Pengiriman email sungguhan dan izin layanan Supabase asli perlu diverifikasi menggunakan konfigurasi proyek tim.

## Repository

Lihat docs/PANDUAN_GITHUB.md. File rahasia .env.local tidak boleh di-commit. Untuk deployment dan modul lain, lanjutkan Tahap 2 kemudian Tahap 3 sesuai urutan yang disetujui.

## Isi dokumentasi

- docs/STRUKTUR_DAN_PERUBAHAN.md: daftar seluruh file baru/diubah.
- docs/KODE_LENGKAP_TAHAP_1.md: kode lengkap dengan path di atas setiap blok.
- docs/RENCANA_DAN_KEPUTUSAN.md: route, sesi, versi, keputusan dan konflik SDD.
- docs/PENGUJIAN_TAHAP_1.md: hasil pemeriksaan dan checklist manual.
- docs/PANDUAN_GITHUB.md: panduan commit/push ke repository yang sudah ada.
