# Assignment 2 - Endpoint Delete dan Soft Delete Buku

## Gambaran Tugas

Agar riwayat buku di perpustakaan aman dari penghapusan tidak sengaja dan tidak merusak relasi peminjaman, ubah mekanisme penghapusan buku pada **BookVault API** menjadi **Soft Delete** (`paranoid: true`) serta sediakan fitur pemulihan (*restore*).

## Prasyarat & Struktur Folder

```txt
bookvault-api/
├── migrations/
│   └── 05-add-deleted-at-to-books.js
├── models/
│   └── book.js
└── src/
    ├── controllers/book.controller.js
    └── routes/book.routes.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Migration Kolom `deletedAt`**:
   - Jalankan `npx sequelize-cli migration:generate --name add-deleted-at-to-books`.
   - Pada `up`: `await queryInterface.addColumn("Books", "deletedAt", { type: Sequelize.DATE, allowNull: true })`.
   - Pada `down`: `await queryInterface.removeColumn("Books", "deletedAt")`.
   - Jalankan `npx sequelize-cli db:migrate`.
2. **Langkah 2 — Aktifkan `paranoid: true` di `models/book.js`**: Tambahkan `paranoid: true` pada opsi `Book.init(..., { sequelize, modelName: "Book", paranoid: true })`.
3. **Langkah 3 — Buat 3 Endpoint Penghapusan & Arsip**:
   - `DELETE /api/books/:id` → soft delete buku (`await book.destroy()`), kembalikan `200` `{ message: "Book archived (soft deleted)" }`.
   - `GET /api/books/archived` → menampilkan khusus buku yang sudah di-soft-delete (`Book.findAll({ paranoid: false, where: { deletedAt: { [Op.ne]: null } } })`). *(Ingat: daftarkan route `/archived` **sebelum** `/:id` di `book.routes.js`!)*
   - `PATCH /api/books/:id/restore` → mencari buku dengan `{ paranoid: false }`, jika ditemukan dan sudah terhapus jalankan `await book.restore()`, lalu kembalikan `200` beserta data buku.

## Spesifikasi Teknis & Contoh Input / Output

| Method | Endpoint | Perilaku |
| --- | --- | --- |
| `DELETE` | `/api/books/:id` | Mengisi `deletedAt` tanpa menghapus baris dari PostgreSQL |
| `GET` | `/api/books/archived` | Menampilkan daftar buku yang sedang berstatus terarsip |
| `PATCH` | `/api/books/:id/restore` | Mengosongkan kembali `deletedAt` sehingga aktif di katalog |

## Panduan Pengujian Mandiri

1. Panggil `DELETE /api/books/2`.
2. Panggil `GET /api/books` dan `GET /api/books/2` — buku ID 2 harus **tidak muncul** (`404` pada detail).
3. Panggil `GET /api/books/archived` — buku ID 2 harus muncul di daftar arsip.
4. Panggil `PATCH /api/books/2/restore`, lalu cek `GET /api/books/2` — buku kembali aktif!

## Checklist Pengumpulan

- [ ] Migration `addColumn` & `removeColumn` untuk `deletedAt` berjalan bersih
- [ ] Route `GET /api/books/archived` diletakkan sebelum `GET /api/books/:id`
- [ ] Soft delete dan restore berfungsi penuh tanpa kehilangan relasi kategori buku

---

[← Kembali ke Daftar Assignment](../README.md)
