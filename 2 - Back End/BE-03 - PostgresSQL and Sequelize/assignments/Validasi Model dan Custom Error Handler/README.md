# Assignment 4 - Validasi Model dan Custom Error Handler

## Gambaran Tugas

REST API profesional tidak boleh membalas `500 Internal Server Error` ketika pengguna salah mengisi form atau memasukkan ISBN yang sudah terdaftar. Pada tugas ini kamu akan memasang aturan validasi lengkap pada model `Book` dan membuat **Centralized Error Handler Middleware** yang mengubah error internal Sequelize menjadi respons JSON yang bersih dan terstandar.

## Prasyarat & Struktur Folder

```txt
sequelize-books-api/
├── models/
│   └── book.js
└── src/
    ├── app.js
    ├── controllers/
    │   └── book.controller.js
    └── middlewares/
        └── errorHandler.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Tambahkan Validasi pada `models/book.js`**:
   - `title`: wajib diisi, tidak boleh string kosong/spasi saja, panjang `3–150` karakter.
   - `author`: wajib diisi, minimal `2` karakter.
   - `isbn`: wajib diisi, panjang `10–30` karakter.
   - `publishedYear`: bilangan bulat antara `1900` sampai tahun berjalan + 1.
   - `stock`: bilangan bulat (`isInt`), minimal `0` (`min: 0`).
2. **Langkah 2 — Buat `src/middlewares/errorHandler.js`**:
   - Ingat: error middleware Express **wajib** memiliki 4 parameter `(err, req, res, next)`.
   - Petakan jenis error sesuai tabel spesifikasi di bawah.
3. **Langkah 3 — Tambahkan 404 Route Fallback & Pasang Error Handler**: Di `src/app.js`, letakkan fallback 404 setelah seluruh route, dan letakkan `app.use(errorHandler)` paling akhir.

## Spesifikasi Teknis & Contoh Input / Output

| Jenis Error (`err.name`) | HTTP Status | Format Pesan Response |
| --- | --- | --- |
| `SequelizeValidationError` | `400` | `{ "message": "Validation error", "errors": ["..."] }` |
| `SequelizeUniqueConstraintError` | `409` | `{ "message": "Duplicate data", "errors": ["isbn already exists"] }` |
| `SequelizeDatabaseError` (mis. tipe salah) | `400` | `{ "message": "Invalid data format" }` |
| Route tidak dikenal | `404` | `{ "message": "Endpoint not found" }` |
| Error tak terduga lainnya | `500` | `{ "message": "Internal server error" }` |

Contoh Response `400 Bad Request` ketika `title: ""` dan `stock: -5`:

```json
{
  "message": "Validation error",
  "errors": [
    "Judul buku tidak boleh kosong",
    "Judul buku harus 3–150 karakter",
    "Stok buku minimal 0"
  ]
}
```

## Panduan Pengujian Mandiri

Lakukan 4 pengujian negatif di Postman pada `POST /api/books`:

1. Kirim body kosong `{}` → harus membalas `400` berisi daftar field wajib yang kurang.
2. Kirim `stock: -3` dan `publishedYear: 1500` → harus membalas `400`.
3. Kirim `isbn` yang sama persis dengan buku di seeder → harus membalas `409 Conflict`.
4. Akses `GET /api/unknown-route` → harus membalas `404`.

## Checklist Pengumpulan

- [ ] Seluruh aturan validasi terpasang di `models/book.js` dengan pesan Bahasa Indonesia yang jelas
- [ ] `errorHandler.js` memiliki 4 parameter dan membedakan `400`, `409`, dan `500`
- [ ] Tidak ada stack trace internal bocor di body JSON response

---

[← Kembali ke Daftar Assignment](../README.md)
