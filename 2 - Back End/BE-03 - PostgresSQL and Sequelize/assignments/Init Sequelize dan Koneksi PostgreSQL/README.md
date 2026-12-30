# Assignment 1 - Init Sequelize dan Koneksi PostgreSQL

## Gambaran Tugas

Pada tugas pertama ini kamu akan membangun kerangka dasar proyek Express.js yang terhubung ke PostgreSQL menggunakan **Sequelize ORM**. Konfigurasi database wajib menggunakan variabel lingkungan (`.env`) agar password PostgreSQL lokalmu aman dan tidak pernah ikut ter-commit ke repositori Git.

## Prasyarat & Struktur Folder

Pastikan service PostgreSQL sudah berjalan di komputermu, lalu susun struktur proyek berikut:

```txt
sequelize-books-api/
├── config/
│   └── config.js
├── migrations/
├── models/
│   └── index.js
├── seeders/
├── src/
│   ├── app.js
│   └── server.js
├── .env
├── .env.example
├── .gitignore
├── .sequelizerc
└── package.json
```

Perintah instalasi awal:

```bash
npm init -y
npm install express sequelize pg pg-hstore dotenv
npm install -D nodemon sequelize-cli
```

## Langkah Pengerjaan

1. **Langkah 1 — Konfigurasi `.sequelizerc`**: Buat file `.sequelizerc` di root proyek yang mengarahkan `config` ke `path.resolve("config", "config.js")` sehingga CLI membaca file JS dinamis, bukan JSON statis.
2. **Langkah 2 — Inisialisasi Sequelize**: Jalankan `npx sequelize-cli init`. Hapus `config/config.json` jika terbuat, lalu ganti dengan `config/config.js` yang memuat `dotenv` dan membaca `DB_USER`, `DB_PASS`, `DB_NAME`, `DB_HOST`, serta `DB_PORT`.
3. **Langkah 3 — Siapkan `.env` & `.gitignore`**: Isi `.env` dengan kredensial PostgreSQL lokalmu (`DB_NAME=vica_books_dev`), salin kunci kosongnya ke `.env.example`, dan pastikan `node_modules/` serta `.env` masuk ke `.gitignore`.
4. **Langkah 4 — Buat Database via CLI**: Jalankan `npx sequelize-cli db:create` dan pastikan muncul pesan database berhasil dibuat di terminal.
5. **Langkah 5 — Buat Endpoint Health Check Database**: Pada `src/app.js`, buat endpoint `GET /api/health/db` yang memanggil `await sequelize.authenticate()` dari `models/index.js`.

## Spesifikasi Teknis & Contoh Input / Output

| Method | Endpoint | Kondisi | Status | Contoh Response JSON |
| --- | --- | --- | --- | --- |
| `GET` | `/api/health/db` | PostgreSQL terkoneksi | `200` | `{ "status": "ok", "database": "connected" }` |
| `GET` | `/api/health/db` | PostgreSQL mati / salah password | `500` | `{ "status": "error", "message": "Database connection failed" }` |

Contoh isi `.env.example`:

```env
PORT=3000
DB_HOST=127.0.0.1
DB_PORT=5432
DB_NAME=vica_books_dev
DB_USER=postgres
DB_PASS=your_password_here
```

## Panduan Pengujian Mandiri

1. Jalankan `npm run dev` dan akses `GET http://localhost:3000/api/health/db` melalui Postman — pastikan status `200 OK`.
2. Uji skenario negatif: ubah `DB_PASS` di `.env` menjadi nilai salah sementara, restart server, dan pastikan endpoint mengembalikan `500` JSON rapi (kembalikan password yang benar setelah selesai).
3. Jalankan `git status` (jika sudah `git init`) untuk memastikan `.env` tidak terlacak.

## Checklist Pengumpulan

- [ ] File `.sequelizerc` dan `config/config.js` membaca variabel dari `.env`
- [ ] Perintah `npx sequelize-cli db:create` berjalan tanpa error
- [ ] Endpoint `GET /api/health/db` mengembalikan `200` saat koneksi sehat
- [ ] File `.env.example` dan `.gitignore` tersedia lengkap

---

[← Kembali ke Daftar Assignment](../README.md)
