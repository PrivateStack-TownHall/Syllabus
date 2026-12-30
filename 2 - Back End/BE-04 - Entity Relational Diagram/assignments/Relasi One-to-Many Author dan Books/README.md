# Assignment 2 - Relasi One-to-Many Author dan Books

## Gambaran Tugas

Pada tugas ini kamu akan mengimplementasikan relasi **One-to-Many (`1:M`)** nyata di PostgreSQL dan Sequelize antara `Authors` (penulis) dan `Books` (buku), lalu menyediakan endpoint dua arah: melihat buku beserta penulisnya dan melihat penulis beserta daftar karya bukunya.

## Prasyarat & Struktur Folder

```txt
book-relations-api/
├── migrations/
│   ├── 01-create-author.js
│   └── 02-create-book.js
├── models/
│   ├── author.js
│   └── book.js
├── seeders/
└── src/
    ├── controllers/
    │   ├── author.controller.js
    │   └── book.controller.js
    └── routes/
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Migration & Model `Author`**: Atribut `name` (`STRING`, wajib), `country` (`STRING`), dan `bio` (`TEXT`). Pastikan timestamp file migration `Author` berada **sebelum** `Book`.
2. **Langkah 2 — Tambahkan FK `authorId` pada Migration `Books`**: Pasang `references: { model: "Authors", key: "id" }`, `onUpdate: "CASCADE"`, dan `onDelete: "RESTRICT"`.
3. **Langkah 3 — Definisikan `associate()`**:
   - Di `Author`: `Author.hasMany(models.Book, { foreignKey: "authorId", as: "books" })`
   - Di `Book`: `Book.belongsTo(models.Author, { foreignKey: "authorId", as: "author" })`
4. **Langkah 4 — Buat Seeder Berurutan**: Seed minimal 3 `Authors` terlebih dahulu, lalu seed minimal 6 `Books` yang merujuk ke `authorId` valid.
5. **Langkah 5 — Buat Endpoint API**:
   - `GET /api/authors` & `GET /api/authors/:id` (menyertakan `include: [{ model: Book, as: "books" }]`)
   - `POST /api/authors` & `DELETE /api/authors/:id` (tangani penolakan `RESTRICT` dengan status `400/409` ramah jika author masih punya buku!)
   - `GET /api/books` (menyertakan `author` hanya `id` & `name`).

## Spesifikasi Teknis & Contoh Input / Output

Contoh Response `GET /api/authors/1`:

```json
{
  "data": {
    "id": 1,
    "name": "Robert C. Martin",
    "country": "USA",
    "books": [
      { "id": 1, "title": "Clean Code", "isbn": "978-0132350884", "stock": 10 },
      { "id": 2, "title": "Clean Architecture", "isbn": "978-0134494166", "stock": 6 }
    ]
  }
}
```

## Panduan Pengujian Mandiri

1. Jalankan `npx sequelize-cli db:migrate` dan `db:seed:all` dari kondisi database bersih.
2. Panggil `GET /api/authors/1` dan `GET /api/books` di Postman — pastikan objek relasi muncul.
3. Coba `DELETE /api/authors/1` (yang masih memiliki buku) — pastikan data buku aman dan API membalas pesan jelas bahwa author masih memiliki buku terdaftar.

## Checklist Pengumpulan

- [ ] Urutan migration `Authors` → `Books` berjalan lancar dari nol
- [ ] Eager loading `include` berfungsi dua arah (`Author -> books` dan `Book -> author`)
- [ ] Penghapusan author yang masih punya buku ditolak secara aman (`RESTRICT`)

---

[← Kembali ke Daftar Assignment](../README.md)
