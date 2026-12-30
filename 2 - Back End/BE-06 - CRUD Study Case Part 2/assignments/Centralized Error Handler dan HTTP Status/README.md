# Assignment 3 - Centralized Error Handler dan HTTP Status

## Gambaran Tugas

Seiring bertambahnya jumlah controller di **BookVault**, menulis blok respons error manual di setiap fungsi membuat kode berulang dan tidak konsisten. Pada tugas ini kamu akan merapikan seluruh arsitektur error menggunakan custom class `AppError` dan satu pintu `errorHandler.js`.

## Prasyarat & Struktur Folder

```txt
bookvault-api/src/
├── utils/
│   └── AppError.js
├── middlewares/
│   └── errorHandler.js
└── controllers/
    ├── author.controller.js
    ├── category.controller.js
    └── book.controller.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat `src/utils/AppError.js`**: Turunkan dari `Error` bawaan JavaScript dengan `constructor(message, statusCode = 500, errors = null)` serta properti `isOperational = true`.
2. **Langkah 2 — Sempurnakan `src/middlewares/errorHandler.js`**:
   - Tangani instance `AppError` sesuai `err.statusCode` dan sertakan `errors` bila ada.
   - Tangani `SequelizeValidationError` (`400`), `SequelizeUniqueConstraintError` (`409`), `SequelizeForeignKeyConstraintError` (`400` / `409`), dan JSON syntax error dari `express.json()` (`err instanceof SyntaxError && "body" in err` → `400 Invalid JSON payload`).
   - Untuk error `500`, log detail ke server console tetapi kirim pesan aman `"Internal server error"` ke client ketika `NODE_ENV === "production"`.
3. **Langkah 3 — Refactor Seluruh Controller**: Ganti seluruh `return res.status(4xx).json(...)` di `author`, `category`, dan `book` controller menjadi `throw new AppError("...", 404)` yang ditangkap `catch (err) { next(err); }`.

## Spesifikasi Teknis & Contoh Input / Output

Contoh Response ketika client mengirim JSON rusak `{ "title": "Broken JSON" ` (kurang kurung tutup):

```json
{
  "message": "Invalid JSON payload"
}
```

Contoh Response `AppError` `404`:

```json
{
  "message": "Book with ID 99 not found"
}
```

## Panduan Pengujian Mandiri

1. Kirim raw body JSON yang sengaja rusak di Postman → pastikan membalas `400 Invalid JSON payload`, bukan HTML error bawaan Express.
2. Coba hapus Author yang masih memiliki buku (`DELETE /api/authors/1`) → pastikan `SequelizeForeignKeyConstraintError` tertangkap rapi dengan pesan JSON yang jelas.

## Checklist Pengumpulan

- [ ] Class `AppError` digunakan secara konsisten di seluruh controller BookVault
- [ ] Malformed JSON body dari client ditangani dengan `400` JSON (bukan halaman HTML)
- [ ] Mode `NODE_ENV=production` menyembunyikan detail error internal `500`

---

[← Kembali ke Daftar Assignment](../README.md)
