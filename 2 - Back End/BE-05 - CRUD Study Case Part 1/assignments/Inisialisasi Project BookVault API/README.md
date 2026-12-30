# Assignment 1 - Inisialisasi Project BookVault API

## Gambaran Tugas

Mulai proyek studi kasus **BookVault Library API** dari nol dengan arsitektur modular standar industri. Proyek yang kamu bangun di tugas ini akan terus dikembangkan hingga akhir modul `BE-06` ( dan dapat dipakai kembali pada latihan `BE-07` s/d `BE-10`).

## Prasyarat & Struktur Folder

Buat proyek baru `bookvault-api/` dengan susunan folder persis berikut:

```txt
bookvault-api/
├── config/
│   └── config.js
├── migrations/
├── models/
│   └── index.js
├── seeders/
├── src/
│   ├── app.js
│   ├── server.js
│   ├── controllers/
│   ├── middlewares/
│   │   └── errorHandler.js
│   └── routes/
│       └── index.js
├── .env
├── .env.example
├── .gitignore
├── .sequelizerc
└── package.json
```

## Langkah Pengerjaan

1. **Langkah 1 — Setup Dependencies & Scripts**: Install `express`, `sequelize`, `pg`, `pg-hstore`, `dotenv`, serta devDependencies `nodemon` dan `sequelize-cli`. Tambahkan script di `package.json`:
   - `"dev": "nodemon src/server.js"`
   - `"start": "node src/server.js"`
   - `"db:setup": "npx sequelize-cli db:create && npx sequelize-cli db:migrate && npx sequelize-cli db:seed:all"`
2. **Langkah 2 — Pisahkan `app.js` dan `server.js`**:
   - `src/app.js` mengatur `express.json()`, me-mount `/api` ke `src/routes/index.js`, menangani fallback 404, dan memasang `errorHandler`.
   - `src/server.js` memuat `dotenv` dan menjalankan `app.listen(PORT)`.
3. **Langkah 3 — Buat Endpoint Health Check**: Di `src/routes/index.js`, sediakan `GET /api/health` yang mengecek `await sequelize.authenticate()`.
4. **Langkah 4 — Buat Database**: Set `DB_NAME=bookvault_dev` di `.env` lalu jalankan `npx sequelize-cli db:create`.

## Spesifikasi Teknis & Contoh Input / Output

Contoh Response `GET /api/health` (`200 OK`):

```json
{
  "status": "ok",
  "service": "bookvault-api",
  "database": "connected"
}
```

## Panduan Pengujian Mandiri

1. Jalankan `npm run dev` dan panggil `GET http://localhost:3000/api/health`.
2. Panggil URL tidak dikenal `GET http://localhost:3000/api/tidak-ada` dan pastikan membalas `404` JSON `{ "message": "Endpoint not found" }`.

## Checklist Pengumpulan

- [ ] Pemisahan `src/app.js` dan `src/server.js` diterapkan
- [ ] Database `bookvault_dev` berhasil dibuat dan terkoneksi lewat `.env`
- [ ] Endpoint `GET /api/health` dan fallback 404 berjalan sesuai spesifikasi

---

[← Kembali ke Daftar Assignment](../README.md)
