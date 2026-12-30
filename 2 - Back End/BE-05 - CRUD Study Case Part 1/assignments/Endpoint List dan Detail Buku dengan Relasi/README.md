# Assignment 3 - Endpoint List dan Detail Buku dengan Relasi

## Gambaran Tugas

Sediakan seluruh endpoint **Read (`GET`)** untuk katalog **BookVault** agar pengguna dapat melihat daftar buku lengkap dengan penulis dan kategorinya, membaca detail 1 buku, serta mengambil master data `Authors` dan `Categories`.

## Prasyarat & Struktur Folder

```txt
bookvault-api/src/
├── controllers/
│   ├── author.controller.js
│   ├── category.controller.js
│   └── book.controller.js
└── routes/
    ├── index.js
    ├── author.routes.js
    ├── category.routes.js
    └── book.routes.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Endpoint Books**:
   - `GET /api/books`: kembalikan seluruh buku terurut `createdAt DESC` dengan eager loading `author` (`id`, `name`, `country`) dan `categories` (`id`, `name`, sembunyikan junction via `through: { attributes: [] }`).
   - `GET /api/books/:id`: kembalikan detail lengkap 1 buku (termasuk `summary` dan `bio` author). Kembalikan `400` jika `:id` bukan bilangan bulat positif, dan `404` jika buku tidak ditemukan.
2. **Langkah 2 — Endpoint Master Data**:
   - `GET /api/authors` & `GET /api/authors/:id` (sertakan daftar `books` milik author tersebut).
   - `GET /api/categories` (urutkan berdasarkan `name ASC`).
3. **Langkah 3 — Registrasi Router**: Hubungkan ketiga router di `src/routes/index.js`.

## Spesifikasi Teknis & Contoh Input / Output

| Method | Endpoint | Status | Isi `data` |
| --- | --- | --- | --- |
| `GET` | `/api/books` | `200` | Array buku + `author` + `categories` |
| `GET` | `/api/books/:id` | `200 / 400 / 404` | Object detail buku + `author` + `categories` |
| `GET` | `/api/authors` | `200` | Array semua author |
| `GET` | `/api/authors/:id` | `200 / 404` | Detail author + array `books` |
| `GET` | `/api/categories` | `200` | Array semua kategori urut A–Z |

Contoh Response `GET /api/books/1`:

```json
{
  "message": "Book detail retrieved",
  "data": {
    "id": 1,
    "title": "Designing Data-Intensive Applications",
    "isbn": "978-1449373320",
    "publishedYear": 2017,
    "stock": 9,
    "summary": "Panduan arsitektur sistem data modern.",
    "author": { "id": 1, "name": "Martin Kleppmann", "country": "UK" },
    "categories": [
      { "id": 1, "name": "Database" },
      { "id": 2, "name": "Software Architecture" }
    ]
  }
}
```

## Panduan Pengujian Mandiri

1. Uji kelima endpoint di Postman dan pastikan tidak ada properti `BookCategories` bocor di dalam array `categories`.
2. Uji `GET /api/books/abc` (`400`) dan `GET /api/books/999` (`404`).

## Checklist Pengumpulan

- [ ] Kelima endpoint `GET` mengembalikan struktur `{ message, data }` yang konsisten
- [ ] Relasi `author` dan `categories` termuat rapi tanpa bocoran junction table
- [ ] Validasi parameter `:id` dan kondisi `404` tertangani

---

[← Kembali ke Daftar Assignment](../README.md)
