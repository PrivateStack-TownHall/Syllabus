# Assignment 3 - Deploy Express API ke Render dan Jalankan Migration

## Gambaran Tugas

Hubungkan repository GitHub **BookVault API** ke **Render Web Service**, jalankan migrasi dan seeder pada database cloud, serta pastikan layanan berstatus **Live** dengan health check hijau.

## Prasyarat & Struktur Folder

- Repository GitHub `bookvault-api` sudah terbaru
- Instance Render PostgreSQL dari Assignment 2 sudah aktif

## Langkah Pengerjaan

1. **Langkah 1 — Buat Web Service di Render**:
   - Klik **New +** → **Web Service** → hubungkan ke repo GitHub `bookvault-api`.
   - Pilih **Region: Singapore** (wajib sama dengan region PostgreSQL agar *Internal Database URL* berfungsi!).
2. **Langkah 2 — Konfigurasi Build & Start**:
   - **Build Command**: `npm install`
   - **Start Command**: `npm run db:migrate:prod && npm start`
   - Pada bagian **Advanced → Health Check Path**, isi `/api/health`.
3. **Langkah 3 — Masukkan Environment Variables**:
   - Tambahkan `NODE_ENV=production`, `DATABASE_URL` (*Internal Database URL*), `JWT_SECRET`, dan `CORS_ORIGINS`.
4. **Langkah 4 — Pantau Deploy Logs & Jalankan Seeder Awal**:
   - Klik **Deploy Web Service** dan amati log hingga tampak `== Migrated ==` dan `BookVault API listening...`.
   - Jika ingin mengisi data demo awal sekali saja, jalankan seeder production (melalui Render Shell atau sementara dari lokal ke *External Database URL*: `DATABASE_URL="<external_url>" npm run db:seed:prod`).

## Spesifikasi Teknis & Contoh Input / Output

Contoh Response `GET https://<nama-service>.onrender.com/api/health`:

```json
{
  "status": "ok",
  "environment": "production",
  "database": "connected"
}
```

## Panduan Pengujian Mandiri

1. Buka `https://<nama-service>.onrender.com/api/health` di browser → pastikan status `200` dan `"database": "connected"`.
2. Buka `https://<nama-service>.onrender.com/api/books` → pastikan data katalog dari PostgreSQL cloud tampil.

## Checklist Pengumpulan

- [ ] Web Service Render berada di region yang sama dengan PostgreSQL dan berstatus **Live**
- [ ] Migration berjalan otomatis saat startup tanpa error
- [ ] URL publik `/api/health` dan `/api/books` merespons `200 OK`

---

[← Kembali ke Daftar Assignment](../README.md)
