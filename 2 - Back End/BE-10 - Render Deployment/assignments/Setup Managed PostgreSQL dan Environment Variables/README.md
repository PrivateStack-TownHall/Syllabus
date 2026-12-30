# Assignment 2 - Setup Managed PostgreSQL dan Environment Variables

## Gambaran Tugas

Buat instance database PostgreSQL terkelola (*Managed PostgreSQL*) di cloud **Render**, uji koneksinya, dan siapkan dokumentasi seluruh variabel lingkungan yang diperlukan aplikasi di production.

## Prasyarat & Struktur Folder

- Akun GitHub & akun [Render](https://render.com/)
- Repository `bookvault-api` yang bersih dari file `.env`

## Langkah Pengerjaan

1. **Langkah 1 — Buat Render PostgreSQL**:
   - Masuk ke Dashboard Render → klik **New +** → pilih **PostgreSQL**.
   - Isi `Name: bookvault-db`, pilih **Region: Singapore (Southeast Asia)** agar latensi rendah dari Indonesia, pilih plan **Free**, lalu klik **Create Database**.
2. **Langkah 2 — Identifikasi Connection Strings**:
   - Tunggu status database menjadi **Available**.
   - Salin **Internal Database URL** untuk dipakai pada Web Service Render di Assignment 3.
3. **Langkah 3 — Siapkan Daftar Environment Variables**:
   - Buat nilai `JWT_SECRET` acak baru khusus production menggunakan perintah terminal:
     ```bash
     node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
     ```
   - Perbarui `.env.example` dan bagian *Environment Variables* di `README.md` proyekmu (tanpa pernah menuliskan secret aslinya!).

## Spesifikasi Teknis & Contoh Input / Output

| Variabel | Dipakai di Production | Keterangan |
| --- | :---: | --- |
| `NODE_ENV` | Wajib | Isi dengan `production` |
| `DATABASE_URL` | Wajib | Isi dengan *Internal Database URL* dari Render PostgreSQL |
| `JWT_SECRET` | Wajib | Hex acak minimal 64 karakter (32 bytes) |
| `JWT_EXPIRES_IN` | Opsional | Default `1d` |
| `CORS_ORIGINS` | Wajib | Domain frontend Vercel + `http://localhost:5173` untuk tes |

## Panduan Pengujian Mandiri

1. Opsional: uji koneksi dari lokal menggunakan *External Database URL* pada pgAdmin/DBeaver (aktifkan SSL mode `require`) untuk memastikan instance PostgreSQL cloud aktif.
2. Pastikan secret tidak tertulis di satu pun file dalam repository.

## Checklist Pengumpulan

- [ ] Instance PostgreSQL di Render berstatus **Available** di region Singapore
- [ ] `JWT_SECRET` production dibuat secara kriptografis (`crypto.randomBytes`)
- [ ] Tabel dokumentasi Environment Variables tertulis rapi di `README.md`

---

[← Kembali ke Daftar Assignment](../README.md)
