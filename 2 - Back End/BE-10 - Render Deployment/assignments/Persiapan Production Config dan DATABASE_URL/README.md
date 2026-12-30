# Assignment 1 - Persiapan Production Config dan DATABASE_URL

## Gambaran Tugas

Sebelum men-deploy ke server cloud, pastikan kode **BookVault API** sudah memenuhi seluruh persyaratan *production readiness*: mendukung `DATABASE_URL` ber-SSL, `trust proxy`, `process.env.PORT`, serta script migrasi dan start production.

## Prasyarat & Struktur Folder

```txt
bookvault-api/
├── config/
│   └── config.js
├── src/
│   ├── app.js
│   └── server.js
├── .env.example
└── package.json
```

## Langkah Pengerjaan

1. **Langkah 1 — Lengkapi `config/config.js`**: Tambahkan blok `production` dengan `use_env_variable: "DATABASE_URL"`, `logging: false`, dan `dialectOptions.ssl` (`require: true, rejectUnauthorized: false`).
2. **Langkah 2 — Tambahkan `trust proxy` & Graceful Port**:
   - Di `src/app.js`, tambahkan `app.set("trust proxy", 1)`.
   - Di `src/server.js`, pastikan `const PORT = Number(process.env.PORT) || 3000`.
3. **Langkah 3 — Rapikan `package.json`**:
   - Pastikan `engines: { "node": ">=20.0.0" }` tertulis jelas.
   - Pastikan `sequelize-cli` berada di `dependencies` (atau gunakan build command yang menyertakannya) dan tambahkan script:
     - `"start": "node src/server.js"`
     - `"db:migrate:prod": "npx sequelize-cli db:migrate --env production"`
     - `"db:seed:prod": "npx sequelize-cli db:seed:all --env production"`
4. **Langkah 4 — Audit Keamanan Git**: Jalankan `git status` dan `git log -p -n 2` untuk memastikan tidak ada file `.env` atau folder `uploads/` yang ikut ter-commit.

## Spesifikasi Teknis & Contoh Input / Output

Contoh bagian `scripts` dan `engines` di `package.json`:

```json
{
  "engines": {
    "node": ">=20.0.0"
  },
  "scripts": {
    "dev": "nodemon src/server.js",
    "start": "node src/server.js",
    "db:migrate": "npx sequelize-cli db:migrate",
    "db:migrate:prod": "npx sequelize-cli db:migrate --env production",
    "db:seed:prod": "npx sequelize-cli db:seed:all --env production"
  }
}
```

## Panduan Pengujian Mandiri

1. Jalankan server secara lokal memakai `npm start` (bukan `npm run dev`) untuk memastikan aplikasi berjalan murni dengan Node tanpa `nodemon`.
2. Cek `GET /api/health` dan pastikan membalas `200 OK`.

## Checklist Pengumpulan

- [ ] `config/config.js` memiliki konfigurasi `development` dan `production` (SSL + `DATABASE_URL`)
- [ ] `app.set("trust proxy", 1)` terpasang di `src/app.js`
- [ ] Script `start` dan `db:migrate:prod` tersedia di `package.json`

---

[← Kembali ke Daftar Assignment](../README.md)
