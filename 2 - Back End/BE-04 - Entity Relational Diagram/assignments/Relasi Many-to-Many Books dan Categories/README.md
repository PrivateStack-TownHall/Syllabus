# Assignment 3 - Relasi Many-to-Many Books dan Categories

## Gambaran Tugas

Sebuah buku dapat masuk ke beberapa kategori sekaligus (misalnya *Software Engineering* dan *JavaScript*), dan satu kategori menaungi banyak buku. Pada tugas ini kamu akan mengimplementasikan relasi **Many-to-Many (`M:M`)** menggunakan junction table `BookCategories` serta memanfaatkan helper otomatis Sequelize `book.setCategories(...)`.

## Prasyarat & Struktur Folder

Melanjutkan proyek dari Assignment 2 dengan tambahan:

```txt
book-relations-api/
├── migrations/
│   ├── 03-create-category.js
│   └── 04-create-book-category.js
└── models/
    ├── category.js
    └── bookcategory.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Tabel `Categories`**: Kolom `id` dan `name` (`STRING`, `allowNull: false`, `unique: true`).
2. **Langkah 2 — Buat Junction Table `BookCategories`**:
   - Kolom `bookId` (FK ke `Books.id`, `onDelete: "CASCADE"`) dan `categoryId` (FK ke `Categories.id`, `onDelete: "CASCADE"`).
   - Tambahkan constraint unik gabungan menggunakan `queryInterface.addConstraint` atau composite primary key agar pasangan `(bookId, categoryId)` tidak pernah terduplikasi.
3. **Langkah 3 — Pasang `belongsToMany`**:
   - `Book.belongsToMany(models.Category, { through: "BookCategories", foreignKey: "bookId", otherKey: "categoryId", as: "categories" })`
   - `Category.belongsToMany(models.Book, { through: "BookCategories", foreignKey: "categoryId", otherKey: "bookId", as: "books" })`
4. **Langkah 4 — Buat Endpoint**:
   - `GET /api/categories` & `POST /api/categories`
   - `PUT /api/books/:id/categories` menerima `{ "categoryIds": [1, 3] }`, memvalidasi semua ID kategori terdaftar di DB, lalu memanggil `await book.setCategories(categoryIds)`.
   - Perbarui `GET /api/books/:id` agar menyertakan `author` **dan** `categories` (gunakan `through: { attributes: [] }`).

## Spesifikasi Teknis & Contoh Input / Output

Contoh Request `PUT /api/books/1/categories`:

```json
{
  "categoryIds": [1, 2]
}
```

Contoh Response `GET /api/books/1`:

```json
{
  "data": {
    "id": 1,
    "title": "Clean Code",
    "author": { "id": 1, "name": "Robert C. Martin" },
    "categories": [
      { "id": 1, "name": "Software Engineering" },
      { "id": 2, "name": "Best Practices" }
    ]
  }
}
```

## Panduan Pengujian Mandiri

1. Panggil `PUT /api/books/1/categories` dengan `[1, 2]`, lalu cek `GET /api/books/1` — pastikan objek `BookCategories` tidak ikut mengotori elemen di dalam `categories`.
2. Panggil ulang `PUT /api/books/1/categories` dengan `[2]` — pastikan kategori `1` otomatis dilepas oleh `setCategories`.
3. Kirim `categoryIds: [999]` (tidak ada) — pastikan membalas `404` / `400` yang jelas.

## Checklist Pengumpulan

- [ ] Junction table `BookCategories` memiliki FK `CASCADE` dan proteksi duplikasi pasangan
- [ ] Output JSON `categories` bersih berkat `through: { attributes: [] }`
- [ ] Endpoint `PUT /api/books/:id/categories` memvalidasi keberadaan seluruh `categoryIds`

---

[← Kembali ke Daftar Assignment](../README.md)
