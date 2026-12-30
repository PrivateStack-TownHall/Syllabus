# Assignment 2 - Migration dan Seeder Tabel Books

## Gambaran Tugas

Di dunia kerja, developer tidak pernah membuat tabel secara klik manual di pgAdmin karena anggota tim lain tidak akan mendapatkan perubahan skema yang sama. Pada tugas ini kamu akan membuat tabel `Books` beserta data awalnya menggunakan **Sequelize Migration** dan **Seeder**, lalu membuktikan proses *rollback* (`undo`) berjalan bersih.

## Prasyarat & Struktur Folder

Melanjutkan proyek dari Assignment 1:

```txt
sequelize-books-api/
├── migrations/
│   └── YYYYMMDDHHMMSS-create-book.js
├── models/
│   ├── index.js
│   └── book.js
└── seeders/
    └── YYYYMMDDHHMMSS-demo-books.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Generate Model & Migration**: Jalankan perintah `npx sequelize-cli model:generate --name Book --attributes title:string,author:string,isbn:string,publishedYear:integer,stock:integer`.
2. **Langkah 2 — Perketat Constraint di File Migration**: Buka file migration yang terbentuk di `migrations/`, lalu tambahkan constraint database berikut sebelum menjalankan migrate:
   - `title`: `allowNull: false`
   - `author`: `allowNull: false`
   - `isbn`: `allowNull: false`, `unique: true`
   - `publishedYear`: `allowNull: true`
   - `stock`: `allowNull: false`, `defaultValue: 0`
3. **Langkah 3 — Jalankan Migration**: Eksekusi `npx sequelize-cli db:migrate` dan cek struktur tabel `Books` di pgAdmin atau `psql` (`\d "Books"`).
4. **Langkah 4 — Buat File Seeder**: Jalankan `npx sequelize-cli seed:generate --name demo-books`. Isi fungsi `up` dengan `queryInterface.bulkInsert("Books", [...])` berisi **minimal 6 buku pemrograman** lengkap dengan `createdAt: new Date()` dan `updatedAt: new Date()`.
5. **Langkah 5 — Lengkapi Fungsi `down` Seeder**: Pastikan fungsi `down` menjalankan `await queryInterface.bulkDelete("Books", null, {})`.
6. **Langkah 6 — Uji Siklus Migrate, Seed, dan Undo**: Jalankan `db:seed:all`, lalu uji `db:seed:undo:all`, `db:migrate:undo`, dan jalankan kembali `db:migrate` serta `db:seed:all`.

## Spesifikasi Teknis & Contoh Input / Output

| Kolom | Tipe Sequelize | Constraint Migration | Contoh Nilai |
| --- | --- | --- | --- |
| `id` | `INTEGER` | `primaryKey: true, autoIncrement: true` | `1` |
| `title` | `STRING(150)` | `allowNull: false` | `"Clean Architecture"` |
| `author` | `STRING(100)` | `allowNull: false` | `"Robert C. Martin"` |
| `isbn` | `STRING(30)` | `allowNull: false, unique: true` | `"978-0134494166"` |
| `publishedYear` | `INTEGER` | `allowNull: true` | `2017` |
| `stock` | `INTEGER` | `allowNull: false, defaultValue: 0` | `12` |

## Panduan Pengujian Mandiri

1. Buka `psql` atau Query Tool di pgAdmin pada database `vica_books_dev`, lalu jalankan `SELECT id, title, isbn, stock FROM "Books";` — pastikan 6 buku tampil.
2. Coba jalankan `INSERT INTO "Books" (title, author, isbn, "createdAt", "updatedAt") VALUES ('Test', 'A', '978-0134494166', NOW(), NOW());` — PostgreSQL harus menolak karena `isbn` bersifat `UNIQUE`.

## Checklist Pengumpulan

- [ ] File migration memasang `allowNull: false`, `unique: true` pada `isbn`, dan `defaultValue: 0` pada `stock`
- [ ] File seeder mengisi minimal 6 buku dengan `createdAt` dan `updatedAt` valid
- [ ] Siklus `db:seed:undo:all` → `db:migrate:undo` → `db:migrate` → `db:seed:all` berjalan tanpa error

---

[← Kembali ke Daftar Assignment](../README.md)
