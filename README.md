# Appweb Ekskul — Paket Fullstack Siap Deploy (V2.4.0)

Paket lengkap Frontend (HTML5/Tailwind/JS) + Backend (Google Apps Script + Google Sheets) dengan fitur **Presensi Siswa & Presensi Guru/Pembina** (lengkap dengan catatan pengganti, filter bulanan/semua bulan, serta Pratinjau & Cetak PDF A4).

## Struktur Folder
- `index.html` : Aplikasi web utama (Frontend SPA multi-peran)
- `js/config.js` : Konfigurasi URL Google Apps Script (`/exec`)
- `vercel.json` : Konfigurasi routing & header keamanan Vercel
- `backend-gas/Kode.gs` : Kode backend Google Apps Script terhubung Google Sheets (`Presensi` & `Presensi_Pembina`)
- `README.md` : Panduan setup & deploy

## Langkah Deploy Cepat
1. Buka Google Spreadsheet Anda -> **Ekstensi > Apps Script** -> tempel seluruh isi `backend-gas/Kode.gs` -> simpan.
2. Pilih fungsi `setupAppEnvironment` di toolbar lalu klik **Jalankan (Run)** (jika memakai Spreadsheet lama, sheet `Presensi_Pembina` juga akan dibuat otomatis saat sinkronisasi).
3. Klik **Terapkan (Deploy) > Deployment baru** (atau **Kelola deployment > Edit > Versi baru**) -> pastikan akses diatur ke **Siapa saja (*Anyone*)** -> salin URL `/exec`.
4. Tempel URL `/exec` ke `js/config.js`.
5. Upload ke **GitHub** & deploy ke **Vercel**.
6. Login awal Koordinator: username `koordinator`, password `123456`.
