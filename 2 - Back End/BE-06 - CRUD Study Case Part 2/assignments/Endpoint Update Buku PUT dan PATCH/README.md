# Assignment 1 - Endpoint Update Buku PUT dan PATCH

## Gambaran Tugas

Tambahkan kemampuan memperbarui informasi buku pada **BookVault Library API**. Kamu akan membuat dua endpoint berbeda: `PUT /api/books/:id` untuk pembaruan data buku lengkap (termasuk mengganti relasi kategori) dan `PATCH /api/books/:id/stock` untuk pembaruan stok cepat.

## Prasyarat & Struktur Folder

Melanjutkan proyek `bookvault-api` dari modul `BE-05`:

```txt
bookvault-api/src/
├── controllers/
│   └── book.controller.js
├── middlewares/
│   └── validateBook.js
└── routes/
    └── book.routes.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Implementasikan `PUT /api/books/:id`**:
   - Validasi parameter `:id` dan body menggunakan `validateBook`.
   - Cari buku dengan `Book.findByPk(id)`; kembalikan `404` jika tidak ada.
   - Verifikasi `authorId` dan `categoryIds` (jika dikirim) valid di database.
   - Di dalam `sequelize.transaction`, jalankan `await book.update({ title, isbn, publishedYear, stock, summary, authorId })` dan `await book.setCategories(uniqueCategoryIds)`.
   - Kembalikan `200 OK` beserta data terbaru lengkap dengan `author` dan `categories`.
2. **Langkah 2 — Implementasikan `PATCH /api/books/:id/stock`**:
   - Terima body `{ "stock": 15 }` (wajib integer `>= 0`).
   - Perbarui hanya kolom `stock` pada buku tersebut dan kembalikan `200 OK`.

## Spesifikasi Teknis & Contoh Input / Output

| Method | Endpoint | Body | Status |
| --- | --- | --- | --- |
| `PUT` | `/api/books/:id` | `title, isbn, publishedYear, stock, summary, authorId, categoryIds` | `200 / 400 / 404 / 409` |
| `PATCH` | `/api/books/:id/stock` | `{ "stock": 15 }` | `200 / 400 / 404` |

Contoh Request `PATCH /api/books/1/stock`:

```json
{
  "stock": 20
}
```

## Panduan Pengujian Mandiri

1. Uji `PUT /api/books/1` dengan mengubah judul dan daftar `categoryIds` — pastikan kategori lama tergantikan dengan yang baru.
2. Uji `PUT /api/books/1` memakai `isbn` milik buku nomor 2 — pastikan tertolak `409 Conflict`.
3. Uji `PATCH /api/books/1/stock` dengan `{ "stock": -2 }` — pastikan tertolak `400 Bad Request`.

## Checklist Pengumpulan

- [ ] `PUT /api/books/:id` memperbarui atribut buku sekaligus relasi `categories` dalam transaksi
- [ ] `PATCH /api/books/:id/stock` menolak nilai non-integer atau negatif
- [ ] Mengembalikan `404` ketika ID buku tidak ditemukan

---

[← Kembali ke Daftar Assignment](../README.md)
