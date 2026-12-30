# Study Case: BookVault Library API (Part 1)

## Tujuan Pembelajaran

- Mampu menyusun arsitektur proyek REST API modular (`routes`, `controllers`, `middlewares`, `models`)
- Mampu membangun fondasi **BookVault Library API (Part 1)**: skema 4 tabel berelasi, seeder terstruktur, serta endpoint `GET` & `POST`
- Mampu menerapkan middleware validasi input dan format response JSON yang seragam

## Gambaran & Alur Konsep

Pada modul `BE-05` dan `BE-06`, kamu akan membangun studi kasus utuh bernama **BookVault Library API** — sistem backend katalog dan peminjaman perpustakaan digital. Di **Part 1** ini fokus kita adalah pondasi proyek yang bersih, migrasi 4 tabel berelasi (`Authors`, `Categories`, `Books`, `BookCategories`), serta operasi **Read (`GET`)** dan **Create (`POST`)** yang tervalidasi ketat.

```mermaid
flowchart LR
    CL["Client / Frontend"] --> RT["src/routes/*.routes.js"]
    RT --> MW["src/middlewares/validate*.js"]
    MW --> CT["src/controllers/*.controller.js"]
    CT --> MD["models/ (Author, Book, Category)"]
    MD --> PG[("PostgreSQL: bookvault_db")]
```

## Pembahasan Materi Inti

### 1. Pemisahan Tanggung Jawab (*Separation of Concerns*)

Hindari menumpuk validasi, query database, dan definisi URL di satu file `index.js`. Bagi kode berdasarkan tanggung jawabnya:

- **`src/app.js`** — konfigurasi Express (`express.json()`, pemasangan prefix router, 404 handler, dan global error handler). Tanpa `app.listen` agar mudah diuji!
- **`src/server.js`** — membaca `PORT` dari `.env` dan menjalankan `app.listen`.
- **`src/routes/`** — memetakan URL & HTTP method ke rangkaian middleware + controller.
- **`src/middlewares/`** — memeriksa kelengkapan/format `req.body` atau `req.params` sebelum menyentuh database.
- **`src/controllers/`** — menjalankan logika bisnis, memanggil Model Sequelize, dan mengirim response JSON.

### 2. Kontrak Response JSON Seragam

Frontend membutuhkan struktur JSON yang konsisten agar mudah diproses oleh Axios / TanStack Query:

```json
{
  "message": "Books retrieved successfully",
  "data": []
}
```

Dan untuk error:

```json
{
  "message": "Validation failed",
  "errors": ["isbn wajib diisi", "stock harus bilangan bulat >= 0"]
}
```

### 3. Verifikasi Foreign Key Sebelum Insert

Saat membuat buku baru yang menerima `authorId` dan `categoryIds`, periksa keberadaan `Author` dan seluruh `Categories` terlebih dahulu agar client menerima pesan `404 Author not found` atau `400 Some categoryIds do not exist` yang jelas, bukan error constraint SQL mentah.

## Contoh Implementasi Lengkap

```js
// src/controllers/book.controller.js
const { Op } = require("sequelize");
const { Book, Author, Category } = require("../../models");

const BOOK_INCLUDES = [
  { model: Author, as: "author", attributes: ["id", "name", "country"] },
  {
    model: Category,
    as: "categories",
    attributes: ["id", "name"],
    through: { attributes: [] },
  },
];

exports.createBook = async (req, res, next) => {
  try {
    const { title, isbn, publishedYear, stock = 0, authorId, categoryIds = [] } = req.body;

    const author = await Author.findByPk(authorId);
    if (!author) {
      return res.status(404).json({ message: "Author not found" });
    }

    if (categoryIds.length > 0) {
      const uniqueIds = [...new Set(categoryIds)];
      const foundCategories = await Category.count({
        where: { id: { [Op.in]: uniqueIds } },
      });
      if (foundCategories !== uniqueIds.length) {
        return res.status(400).json({ message: "One or more categoryIds are invalid" });
      }
    }

    const book = await Book.create({ title, isbn, publishedYear, stock, authorId });
    if (categoryIds.length > 0) {
      await book.setCategories([...new Set(categoryIds)]);
    }

    const fullBook = await Book.findByPk(book.id, { include: BOOK_INCLUDES });
    return res.status(201).json({ message: "Book created", data: fullBook });
  } catch (err) {
    next(err);
  }
};
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Duplikasi `categoryIds` pada request** (mis. `[1, 1]`) membuat pengecekan `count !== categoryIds.length` gagal atau memicu unique error di junction table → selalu deduplikasi dulu dengan `[...new Set(categoryIds)]`.
- **Mengembalikan `book` hasil `Book.create` langsung** tanpa query `include` ulang sehingga frontend tidak langsung menerima objek `author` dan `categories`.
- **Menyatukan `app.js` dan `server.js`** sehingga sulit diimpor saat pengujian.

## Checklist Pemahaman

- [ ] Struktur folder `src/{routes,controllers,middlewares}` terpisah bersih dari `app.js` & `server.js`
- [ ] Semua 4 tabel BookVault termigrasi dan ter-seed dengan rapi
- [ ] Endpoint `POST /api/books` memvalidasi `authorId` serta `categoryIds` dan mengembalikan buku beserta relasinya

---

[← Kembali ke Daftar Lessons](../README.md)
