# Assignment 2 - Migration Model dan Seeder BookVault

## Gambaran Tugas

Bangun skema database inti **BookVault** yang terdiri dari 4 tabel berelasi (`Authors`, `Categories`, `Books`, dan junction table `BookCategories`) lengkap dengan aturan validasi model dan data seeder yang realistis.

## Prasyarat & Struktur Folder

```txt
bookvault-api/
├── migrations/
│   ├── 01-create-authors.js
│   ├── 02-create-categories.js
│   ├── 03-create-books.js
│   └── 04-create-book-categories.js
├── models/
│   ├── author.js
│   ├── category.js
│   ├── book.js
│   └── bookcategory.js
└── seeders/
    ├── 01-seed-authors.js
    ├── 02-seed-categories.js
    └── 03-seed-books-and-categories.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat 4 Migration Berurutan**: Gunakan spesifikasi kolom pada tabel di bawah. Pastikan `Books.authorId` memakai `onDelete: "RESTRICT"`, sedangkan FK di `BookCategories` memakai `onDelete: "CASCADE"` + composite unique constraint `(bookId, categoryId)`.
2. **Langkah 2 — Definisikan Model & Associations**:
   - `Author.hasMany(Book, { foreignKey: "authorId", as: "books" })`
   - `Book.belongsTo(Author, { foreignKey: "authorId", as: "author" })`
   - `Book` ↔ `Category` dengan `belongsToMany` melalui `BookCategories` (`as: "categories"` dan `as: "books"`).
3. **Langkah 3 — Tulis 3 Seeder**:
   - Minimal **4 Author** (lengkap dengan `country` dan `bio`).
   - Minimal **5 Category** (mis. *Software Architecture*, *JavaScript*, *Database*, *DevOps*, *Web Design*).
   - Minimal **8 Book** beserta pemetaan kategorinya di `BookCategories` (setiap buku minimal punya 1–2 kategori).

## Spesifikasi Teknis & Contoh Input / Output

| Tabel | Kolom Utama & Constraint |
| --- | --- |
| `Authors` | `id (PK)`, `name (STRING, NOT NULL)`, `country (STRING)`, `bio (TEXT)` |
| `Categories` | `id (PK)`, `name (STRING, NOT NULL, UNIQUE)` |
| `Books` | `id (PK)`, `title (STRING, NOT NULL)`, `isbn (STRING, NOT NULL, UNIQUE)`, `publishedYear (INT)`, `stock (INT, NOT NULL, DEFAULT 0)`, `summary (TEXT)`, `authorId (FK -> Authors.id, RESTRICT)` |
| `BookCategories` | `id (PK)`, `bookId (FK -> Books.id, CASCADE)`, `categoryId (FK -> Categories.id, CASCADE)`, `UNIQUE(bookId, categoryId)` |

## Panduan Pengujian Mandiri

1. Jalankan `npx sequelize-cli db:migrate:undo:all` (jika sudah ada tabel), lalu jalankan `npx sequelize-cli db:migrate` dan `npx sequelize-cli db:seed:all`.
2. Cek di pgAdmin / `psql` bahwa keempat tabel terisi penuh dan relasi FK terdaftar.

## Checklist Pengumpulan

- [ ] Keempat migration berjalan berurutan tanpa error dari database kosong
- [ ] Seluruh relasi (`1:M` dan `M:M`) didefinisikan konsisten dengan alias `as`
- [ ] Seeder mengisi minimal 4 author, 5 kategori, dan 8 buku berelasi

---

[← Kembali ke Daftar Assignment](../README.md)
