# Assignment 4 - Endpoint Create Buku dan Kategori dengan Validasi

## Gambaran Tugas

Lengkapi **BookVault Part 1** dengan fitur penambahan data (**Create / `POST`**) untuk Author, Category, dan Book. Kamu wajib membuat middleware validasi request agar data kotor tertolak sejak awal dan memastikan relasi `authorId` maupun `categoryIds` benar-benar valid sebelum disimpan.

## Prasyarat & Struktur Folder

```txt
bookvault-api/src/
├── middlewares/
│   ├── validateBook.js
│   └── errorHandler.js
├── controllers/
│   ├── author.controller.js
│   ├── category.controller.js
│   └── book.controller.js
└── routes/
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat `POST /api/authors` & `POST /api/categories`**:
   - Trim spasi berlebih pada `name`.
   - Tolak nama kategori duplikat dengan `409 Conflict`.
2. **Langkah 2 — Buat Middleware `validateBook.js`**:
   - Kumpulkan seluruh kesalahan input ke dalam array `errors`:
     - `title`: wajib string, setelah `.trim()` panjang 3–150 karakter.
     - `isbn`: wajib string, minimal 10 karakter.
     - `authorId`: wajib integer positif.
     - `stock`: opsional, tetapi jika dikirim wajib integer `>= 0`.
     - `publishedYear`: opsional, jika dikirim wajib integer `1900–2100`.
     - `categoryIds`: opsional, jika dikirim wajib berupa `Array` berisi integer positif.
   - Jika `errors.length > 0`, hentikan request dengan `400 Bad Request` `{ message: "Validation failed", errors }`.
3. **Langkah 3 — Implementasikan `POST /api/books`**:
   - Cek apakah `Author.findByPk(authorId)` ada; jika tidak, balas `404` `{ message: "Author not found" }`.
   - Deduplikasi `categoryIds` (`[...new Set(categoryIds)]`) dan pastikan seluruh ID ditemukan di tabel `Categories`; jika ada yang tidak ditemukan, balas `400` `{ message: "One or more categoryIds do not exist" }`.
   - Simpan buku dan hubungkan kategorinya di dalam `sequelize.transaction` agar jika `setCategories` gagal, buku tidak tersimpan setengah jalan.
   - Query ulang buku yang baru dibuat beserta `author` & `categories`, lalu kembalikan `201 Created`.

## Spesifikasi Teknis & Contoh Input / Output

Contoh Request `POST /api/books`:

```json
{
  "title": "Pragmatic Programmer",
  "isbn": "978-0135957059",
  "publishedYear": 2019,
  "stock": 7,
  "summary": "Perjalanan menuju penguasaan rekayasa perangkat lunak.",
  "authorId": 2,
  "categoryIds": [2, 3]
}
```

Contoh Response Gagal `400 Bad Request`:

```json
{
  "message": "Validation failed",
  "errors": [
    "title minimal 3 karakter",
    "stock harus berupa bilangan bulat >= 0"
  ]
}
```

## Panduan Pengujian Mandiri

1. Uji `POST /api/categories` dua kali dengan nama sama → kedua harus `409 Conflict`.
2. Uji `POST /api/books` dengan `authorId: 999` → harus `404`.
3. Uji `POST /api/books` dengan `categoryIds: [1, 999]` → harus `400` dan pastikan buku **tidak** masuk ke tabel `Books`.
4. Uji `POST /api/books` dengan payload valid → harus `201` dan mengembalikan objek lengkap beserta `author` dan `categories`.

## Checklist Pengumpulan

- [ ] `POST /api/authors`, `POST /api/categories`, dan `POST /api/books` berjalan sesuai spesifikasi
- [ ] Middleware `validateBook.js` memvalidasi tipe dan batas seluruh field sebelum query DB
- [ ] Pembuatan buku + `setCategories` dibungkus transaksi sehingga tidak pernah meninggalkan data parsial

---

[← Kembali ke Daftar Assignment](../README.md)
