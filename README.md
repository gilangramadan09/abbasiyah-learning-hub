# Abbasiyah Learning Hub

*Menjelajahi Sejarah, Menghidupkan Peradaban.*

Platform pembelajaran **Sejarah Peradaban Islam: Era Dinasti Abbasiyah** untuk guru dan siswa kelas VIII SMP.

## Isi repositori ini

Repositori ini memuat **rancangan Tahap 1** dalam bentuk situs statis (HTML + CSS, tanpa build):

| Berkas | Isi |
|---|---|
| `index.html` | Halaman depan, tautan ke semua papan |
| `papan/konsep-desain.html` | Logo, prinsip desain, palet warna, tipografi, komponen |
| `papan/audit-sumber.html` | Timeline vs artikel utama, cakupan tiap bab, klaim yang perlu ditinjau |
| `papan/sitemap.html` | Struktur halaman publik, guru, dan siswa |
| `papan/user-flow.html` | Alur guru dan siswa beserta lajur sistem |
| `papan/dashboard-guru.html` | Rancangan dashboard guru |
| `papan/dashboard-siswa.html` | Rancangan dashboard siswa (desktop) |
| `papan/dashboard-siswa-ponsel.html` | Rancangan dashboard siswa (ponsel) |
| `papan/teknologi-database.html` | Stack, rute, skema tabel, kebijakan akses |
| `vercel.json` | Alamat tanpa akhiran `.html` di Vercel |

> **Catatan:** ini pratinjau rancangan, belum platform yang berfungsi. Tombol di papan dashboard masih statis dan angkanya data contoh.

## Melihat di komputer

Buka `index.html` langsung di peramban. Tidak perlu instalasi.

## Hosting di Vercel

1. Masuk ke Vercel dengan akun GitHub.
2. Tambah proyek baru, lalu impor repositori ini.
3. Pilih Framework Preset **Other**. Build Command dan Output Directory dibiarkan kosong.
4. Deploy. Setiap `git push` ke `main` akan memperbarui situs secara otomatis.

## Rencana berikutnya

| Tahap | Isi |
|---|---|
| 1 · Arsitektur informasi | Repositori ini |
| 2 · Desain UI/UX | Landing, login, registrasi, Learning Center, timeline, peta, kuis, game |
| 3 · Prototipe interaktif | Layar bisa diklik; kuis dan game berjalan dengan data lokal |
| 4 · Implementasi | Next.js + Tailwind + Supabase (Auth, PostgreSQL, RLS) |
| 5 · Quality assurance | Uji navigasi, isi vs sumber, hak akses, responsif |

Pada Tahap 4, isi repositori ini diganti dengan aplikasi Next.js. Papan rancangan dapat dipindah ke folder `docs/`.

## Sumber materi

- Sumber utama: [“Sejarah Peradaban Islam: Dinasti Abbasiyah”](https://irmaalhanaah.wordpress.com/2017/03/11/sejarah-peradaban-islam-dinasti-abbasiyah/) (makalah Pascasarjana UIN Alauddin Makassar, 2016).
- Sumber pendukung: *Sejarah Dinasti Abbasiyah.pdf* (menyusul).
