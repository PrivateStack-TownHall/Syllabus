# Advanced Query, Pagination & Filtering

## Tujuan Pembelajaran

Setelah mempelajari materi ini, kamu diharapkan mampu:

- Mengimplementasikan **offset-based pagination** menggunakan `findAndCountAll` lengkap dengan pembatasan `limit` dan perhitungan metadata halaman (`meta`).
- Menyusun objek `where` secara dinamis untuk fitur **pencarian multi-kolom** (*case-insensitive*) dan **multi-filter** menggunakan Sequelize `Op`.
- Menerapkan **dynamic sorting** yang terlindungi dari error SQL menggunakan teknik *column whitelist*.
- Menjalankan **query agregasi** (`COUNT`, `SUM`, `AVG`, `GROUP BY`) langsung di level PostgreSQL tanpa membebani memori Node.js.

## Gambaran & Alur Konsep

Pada REST API berskala produksi, endpoint koleksi seperti `GET /api/books` tidak boleh mengembalikan seluruh baris tabel sekaligus. Setiap request harus melewati pipa sanitasi query parameter sebelum diterjemahkan menjadi query SQL yang aman dan terindeks.

```mermaid
flowchart LR
    Q["req.query<br/>(search, category, yearFrom, sortBy, page, limit)"] --> S["Sanitasi & Validasi<br/>(Cap limit <= 50, Whitelist sortBy)"]
    S --> W["Rakit Dynamic Query<br/>(where, include, order, limit, offset)"]
    W --> DB["PostgreSQL via Sequelize<br/>findAndCountAll({ distinct: true })"]
    DB --> RES["Response JSON<br/>{ data: rows, meta: { page, limit, total, totalPages } }"]
```

Empat pilar utama pengolahan query lanjutan di Express + Sequelize:

1. **Pagination**: membatasi jumlah baris yang dikirim per halaman (`LIMIT` & `OFFSET`).
2. **Dynamic Filtering & Search**: merakit kondisi `WHERE` hanya untuk filter yang benar-benar dikirim client.
3. **Safe Dynamic Sorting**: memetakan pilihan urutan pengguna ke daftar kolom yang diizinkan server.
4. **Database-Level Aggregation**: menyerahkan kalkulasi laporan statistik ke engine PostgreSQL.

## Pembahasan Materi Inti

### 1. Offset Pagination & Peran Penting `distinct: true`

Metode `Model.findAndCountAll()` menjalankan dua operasi sekaligus: `SELECT COUNT(*)` untuk menghitung total seluruh data yang cocok dengan filter, dan `SELECT ... LIMIT x OFFSET y` untuk mengambil potongan data halaman saat ini.

```js
const page = Math.max(1, Number.parseInt(req.query.page, 10) || 1);
const limit = Math.min(50, Math.max(1, Number.parseInt(req.query.limit, 10) || 10));
const offset = (page - 1) * limit;
```

> **Mengapa `distinct: true` wajib saat ada `include`?**
> Tanpa `distinct: true`, ketika 1 buku memiliki 3 kategori pada relasi `belongsToMany`, hasil `JOIN` SQL menghasilkan 3 baris untuk buku yang sama sehingga `count` terhitung `3`, padahal jumlah bukunya hanya `1`.

### 2. Dynamic Filtering & Case-Insensitive Search (`Sequelize.Op`)

Di PostgreSQL, operator `LIKE` bersifat *case-sensitive* (`"Clean"` tidak cocok dengan `"clean"`). Gunakan **`Op.iLike`** untuk pencarian teks yang ramah pengguna, dan bungkus di dalam **`Op.or`** jika pencarian mencakup lebih dari satu kolom:

```js
const { Op } = require("sequelize");

const where = {};

if (req.query.search?.trim()) {
  const keyword = `%${req.query.search.trim()}%`;
  where[Op.or] = [
    { title: { [Op.iLike]: keyword } },
    { isbn: { [Op.iLike]: keyword } },
  ];
}

if (req.query.yearFrom || req.query.yearTo) {
  where.publishedYear = {};
  if (req.query.yearFrom) where.publishedYear[Op.gte] = Number(req.query.yearFrom);
  if (req.query.yearTo) where.publishedYear[Op.lte] = Number(req.query.yearTo);
}

if (req.query.available === "true") {
  where.stock = { [Op.gt]: 0 };
}
```

### 3. Dynamic Sorting dengan Column Whitelist

Jangan pernah memasukkan `req.query.sortBy` langsung ke klausa `order` tanpa pemeriksaan. Buat `Set` berisi kolom yang sah, lalu tambahkan pengurutan sekunder `["id", "ASC"]` agar baris dengan nilai kembar tidak bertukar posisi antar halaman:

```js
const ALLOWED_SORT = new Set(["title", "publishedYear", "stock", "createdAt"]);

const rawSort = req.query.sortBy || "createdAt";
if (!ALLOWED_SORT.has(rawSort)) {
  throw new AppError("Kolom pengurutan tidak valid", 400);
}
const sortDir = req.query.order?.toUpperCase() === "ASC" ? "ASC" : "DESC";
const order = [[rawSort, sortDir], ["id", "ASC"]];
```

### 4. Query Agregasi dengan `sequelize.fn` & `GROUP BY`

Untuk membuat endpoint dashboard/laporan, gunakan `sequelize.fn` dan `sequelize.col` agar PostgreSQL yang menghitung hasilnya:

```js
const perAuthor = await Book.findAll({
  attributes: [
    "authorId",
    [sequelize.fn("COUNT", sequelize.col("Book.id")), "bookCount"],
    [sequelize.fn("COALESCE", sequelize.fn("SUM", sequelize.col("stock")), 0), "totalStock"],
  ],
  include: [{ model: Author, as: "author", attributes: ["id", "name"] }],
  group: ["Book.authorId", "author.id"],
  order: [[sequelize.literal('"bookCount"'), "DESC"]],
});
```

## Contoh Implementasi Lengkap

Berikut contoh controller `listBooks` produksi yang menggabungkan pagination, pencarian, filter relasi, dan whitelist sorting secara utuh:

```js
const { Op } = require("sequelize");
const { Book, Author, Category } = require("../models");
const AppError = require("../utils/AppError");

const ALLOWED_SORT = new Set(["title", "publishedYear", "stock", "createdAt"]);

exports.listBooks = async (req, res, next) => {
  try {
    const page = Number.parseInt(req.query.page ?? "1", 10);
    const rawLimit = Number.parseInt(req.query.limit ?? "10", 10);
    if (Number.isNaN(page) || page < 1 || Number.isNaN(rawLimit) || rawLimit < 1) {
      throw new AppError("Parameter page dan limit harus berupa angka bulat positif", 400);
    }
    const limit = Math.min(50, rawLimit);
    const offset = (page - 1) * limit;

    const where = {};
    if (req.query.search?.trim()) {
      const q = `%${req.query.search.trim()}%`;
      where[Op.or] = [{ title: { [Op.iLike]: q } }, { isbn: { [Op.iLike]: q } }];
    }
    if (req.query.available === "true") {
      where.stock = { [Op.gt]: 0 };
    }

    const sortBy = req.query.sortBy || "createdAt";
    if (!ALLOWED_SORT.has(sortBy)) {
      throw new AppError(`sortBy tidak valid. Gunakan: ${[...ALLOWED_SORT].join(", ")}`, 400);
    }
    const sortDir = req.query.order?.toUpperCase() === "ASC" ? "ASC" : "DESC";

    const categoryInclude = {
      model: Category,
      as: "categories",
      attributes: ["id", "name"],
      through: { attributes: [] },
    };
    if (req.query.category?.trim()) {
      categoryInclude.where = { name: { [Op.iLike]: req.query.category.trim() } };
      categoryInclude.required = true;
    }

    const { rows, count } = await Book.findAndCountAll({
      where,
      include: [
        { model: Author, as: "author", attributes: ["id", "name"] },
        categoryInclude,
      ],
      order: [[sortBy, sortDir], ["id", "ASC"]],
      limit,
      offset,
      distinct: true,
    });

    res.status(200).json({
      data: rows,
      meta: {
        page,
        limit,
        total: count,
        totalPages: Math.ceil(count / limit),
      },
    });
  } catch (err) {
    next(err);
  }
};
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

| Kesalahan Umum | Dampak yang Terjadi | Solusi yang Benar |
| --- | --- | --- |
| Lupa `distinct: true` pada `findAndCountAll` saat ada `include` 1:M / M:M | Nilai `meta.total` lebih besar daripada jumlah record asli | Selalu pasang `distinct: true` ketika memakai `include` relasi |
| Memakai `Op.like` di PostgreSQL untuk kotak pencarian | Pencarian menjadi *case-sensitive* sehingga hasil tidak ditemukan | Gunakan `Op.iLike` untuk PostgreSQL |
| Tidak membatasi nilai maksimum `limit` | Client mengirim `?limit=9999999` dan membuat memori server habis (DoS) | Batasi dengan `Math.min(50, rawLimit)` |
| Menaruh route `GET /books/stats` di bawah `GET /books/:id` | Kata `"stats"` dibaca sebagai `:id` dan memicu error tipe integer/UUID | Daftarkan seluruh route statis (`/stats`) sebelum route dinamis (`/:id`) |
| Tidak mengikutsertakan kolom non-agregat ke dalam `group` | PostgreSQL menolak query dengan error `must appear in the GROUP BY clause` | Masukkan primary key model utama & model `include` ke array `group` |

## Checklist Pemahaman

- [ ] Saya memahami rumus `offset = (page - 1) * limit` dan `totalPages = Math.ceil(total / limit)`
- [ ] Saya dapat menyusun filter opsional yang aman meskipun sebagian query parameter kosong
- [ ] Saya memahami alasan keamanan di balik penggunaan *column whitelist* pada fitur dynamic sorting
- [ ] Saya mampu menulis query agregasi `COUNT` dan `SUM` menggunakan `sequelize.fn` tanpa menarik seluruh tabel ke memori

---

[← Kembali ke Daftar Lessons](../README.md)
