# Assignment 3 - Endpoint GET dan POST dengan Sequelize

## Gambaran Tugas

Setelah tabel `Books` dan data awal siap di PostgreSQL, hubungkan model `Book` ke REST API Express menggunakan arsitektur terpisah antara `routes` dan `controllers`. Kamu akan mengimplementasikan operasi baca daftar, baca detail berdasarkan ID, dan tambah buku baru.

## Prasyarat & Struktur Folder

```txt
sequelize-books-api/
├── models/
│   └── book.js
└── src/
    ├── app.js
    ├── server.js
    ├── controllers/
    │   └── book.controller.js
    └── routes/
        └── book.routes.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Controller `book.controller.js`**:
   - `getAllBooks`: memanggil `Book.findAll({ order: [["id", "ASC"]] })` dan mengembalikan status `200`.
   - `getBookById`: memeriksa apakah `req.params.id` adalah bilangan bulat positif; jika tidak, kembalikan `400`. Jika valid, panggil `Book.findByPk(id)` dan kembalikan `404` bila `null`.
   - `createBook`: mengambil `{ title, author, isbn, publishedYear, stock }` dari `req.body` (jangan pernah meneruskan `req.body` mentah!), menyimpan lewat `Book.create(...)`, dan membalas `201 Created`.
2. **Langkah 2 — Buat Router `book.routes.js`**: Daftarkan `GET /`, `GET /:id`, dan `POST /`, lalu mount di `src/app.js` pada prefix `/api/books`.
3. **Langkah 3 — Pasang `express.json()`**: Pastikan `app.use(express.json())` berada sebelum pendaftaran route agar body JSON terbaca.
4. **Langkah 4 — Teruskan Error dengan `next(err)`**: Bungkus setiap fungsi `async` controller dengan `try / catch` yang memanggil `next(err)`.

## Spesifikasi Teknis & Contoh Input / Output

| Method | Endpoint | Status Sukses | Status Gagal | Deskripsi |
| --- | --- | --- | --- | --- |
| `GET` | `/api/books` | `200` | `500` | Mengambil seluruh buku terurut `id ASC` |
| `GET` | `/api/books/:id` | `200` | `400 / 404` | Mengambil detail 1 buku berdasarkan ID |
| `POST` | `/api/books` | `201` | `400 / 409` | Menyimpan buku baru ke PostgreSQL |

Contoh Request `POST /api/books`:

```json
{
  "title": "Refactoring",
  "author": "Martin Fowler",
  "isbn": "978-0134757599",
  "publishedYear": 2018,
  "stock": 8
}
```

Contoh Response `201 Created`:

```json
{
  "message": "Book created successfully",
  "data": {
    "id": 7,
    "title": "Refactoring",
    "author": "Martin Fowler",
    "isbn": "978-0134757599",
    "publishedYear": 2018,
    "stock": 8,
    "updatedAt": "2026-12-29T08:00:00.000Z",
    "createdAt": "2026-12-29T08:00:00.000Z"
  }
}
```

## Panduan Pengujian Mandiri

1. Uji `GET /api/books` di Postman — pastikan 6 data dari seeder tampil.
2. Uji `POST /api/books` — pastikan status `201` dan data benar-benar bertambah ketika `GET /api/books` dipanggil ulang (bahkan setelah server di-restart!).
3. Uji `GET /api/books/9999` → harus `404`; uji `GET /api/books/abc` → harus `400`.

## Checklist Pengumpulan

- [ ] Kode terpisah rapi antara `book.routes.js` dan `book.controller.js`
- [ ] `POST /api/books` melakukan whitelist field dan mengembalikan `201 Created`
- [ ] `GET /api/books/:id` menangani ID non-angka (`400`) dan ID tidak ditemukan (`404`)

---

[← Kembali ke Daftar Assignment](../README.md)
