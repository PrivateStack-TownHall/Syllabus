# Cheatsheet — Sequelize Advanced Query & Pagination

## 1. Perintah CLI & Debug Query SQL

```bash
# Menjalankan migrasi dan seeder data uji pagination
npx sequelize-cli db:migrate
npx sequelize-cli db:seed:all

# Undo seeder terakhir jika ingin mereset data uji
npx sequelize-cli db:seed:undo:all
```

Tips melihat SQL asli yang dihasilkan Sequelize di `.env` development:

```env
NODE_ENV=development
DB_LOGGING=true
```

```js
// config/config.js
logging: process.env.DB_LOGGING === "true" ? console.log : false
```

---

## 2. Tabel Referensi Operator `Sequelize.Op`

```js
const { Op } = require("sequelize");
```

| Operator | Contoh Penggunaan | Ekuivalen SQL PostgreSQL | Kegunaan Utama |
| --- | --- | --- | --- |
| `Op.eq` | `{ authorId: { [Op.eq]: 3 } }` | `= 3` | Pencocokan nilai persis |
| `Op.ne` | `{ status: { [Op.ne]: "archived" } }` | `!= 'archived'` | Mengecualikan nilai tertentu |
| `Op.gt` / `Op.gte` | `{ stock: { [Op.gt]: 0 } }` | `> 0` / `>= 0` | Filter stok tersedia / batas bawah |
| `Op.lt` / `Op.lte` | `{ stock: { [Op.lte]: 3 } }` | `< 3` / `<= 3` | Filter *low stock* / batas atas |
| `Op.between` | `{ publishedYear: { [Op.between]: [2015, 2024] } }` | `BETWEEN 2015 AND 2024` | Rentang tahun, harga, atau tanggal inklusif |
| `Op.in` | `{ status: { [Op.in]: ["published", "featured"] } }` | `IN ('published', 'featured')` | Filter banyak pilihan status/kategori |
| `Op.iLike` | `{ title: { [Op.iLike]: "%node%" } }` | `ILIKE '%node%'` | Pencarian teks *case-insensitive* (khusus Postgres) |
| `Op.or` | `{ [Op.or]: [{ title: ... }, { isbn: ... }] }` | `(title ... OR isbn ...)` | Search kata kunci di banyak kolom sekaligus |
| `Op.and` | `{ [Op.and]: [condA, condB] }` | `(condA AND condB)` | Menggabungkan beberapa ekspresi kompleks |

---

## 3. Template Helper Pagination & Sort Whitelist Produksi

```js
// src/utils/queryHelper.js
const AppError = require("./AppError");

function parsePagination(query, { defaultLimit = 10, maxLimit = 50 } = {}) {
  const page = Number.parseInt(query.page ?? "1", 10);
  const rawLimit = Number.parseInt(query.limit ?? String(defaultLimit), 10);

  if (Number.isNaN(page) || page < 1) {
    throw new AppError("Query 'page' harus angka bulat >= 1", 400);
  }
  if (Number.isNaN(rawLimit) || rawLimit < 1) {
    throw new AppError("Query 'limit' harus angka bulat >= 1", 400);
  }

  const limit = Math.min(maxLimit, rawLimit);
  const offset = (page - 1) * limit;
  return { page, limit, offset };
}

function parseSort(query, allowedFields, defaultField = "createdAt") {
  const sortBy = query.sortBy || defaultField;
  if (!allowedFields.includes(sortBy)) {
    throw new AppError(
      `Kolom sortBy '${sortBy}' tidak diizinkan. Pilihan: ${allowedFields.join(", ")}`,
      400,
    );
  }
  const rawOrder = (query.order || "DESC").toUpperCase();
  if (rawOrder !== "ASC" && rawOrder !== "DESC") {
    throw new AppError("Parameter 'order' hanya menerima 'asc' atau 'desc'", 400);
  }
  return [[sortBy, rawOrder], ["id", "ASC"]];
}

module.exports = { parsePagination, parseSort };
```

---

## 4. Pattern `findAndCountAll` dengan Filter Relasi (`include`)

```js
const { rows, count } = await Book.findAndCountAll({
  where,
  include: [
    {
      model: Author,
      as: "author",
      attributes: ["id", "name"],
    },
    {
      model: Category,
      as: "categories",
      attributes: ["id", "name"],
      through: { attributes: [] }, // sembunyikan baris tabel pivot BookCategories
      ...(req.query.category && {
        where: { name: { [Op.iLike]: req.query.category.trim() } },
        required: true, // INNER JOIN hanya saat filter kategori aktif
      }),
    },
  ],
  order,
  limit,
  offset,
  distinct: true, // WAJIB agar count menghitung ID Book unik
});

const response = {
  data: rows,
  meta: {
    page,
    limit,
    total: count,
    totalPages: Math.ceil(count / limit),
  },
};
```

---

## 5. Pola Query Agregasi (`COUNT`, `SUM`, `AVG`, `GROUP BY`, `HAVING`)

```js
// A. Ringkasan 1 baris (Global Summary)
const rawSummary = await Book.findOne({
  attributes: [
    [sequelize.fn("COUNT", sequelize.col("id")), "totalTitles"],
    [sequelize.fn("COALESCE", sequelize.fn("SUM", sequelize.col("stock")), 0), "totalCopies"],
    [sequelize.fn("ROUND", sequelize.fn("AVG", sequelize.col("stock")), 2), "avgStock"],
  ],
  raw: true,
});

const summary = {
  totalTitles: Number(rawSummary.totalTitles),
  totalCopies: Number(rawSummary.totalCopies),
  avgStock: Number(rawSummary.avgStock || 0),
};

// B. Agregasi per grup + filter HAVING
const busyAuthors = await Book.findAll({
  attributes: [
    "authorId",
    [sequelize.fn("COUNT", sequelize.col("Book.id")), "bookCount"],
    [sequelize.fn("SUM", sequelize.col("Book.stock")), "totalStock"],
  ],
  include: [{ model: Author, as: "author", attributes: ["id", "name"] }],
  group: ["Book.authorId", "author.id"],
  having: sequelize.where(sequelize.fn("COUNT", sequelize.col("Book.id")), { [Op.gte]: 1 }),
  order: [[sequelize.literal('"bookCount"'), "DESC"]],
});
```

---

## 6. Tabel HTTP Status & Troubleshooting Error Query

| Gejala / Pesan Error | Penyebab Umum | Solusi Cepat |
| --- | --- | --- |
| `column "xyz" does not exist` (`500`) | `sortBy` tidak divalidasi whitelist atau salah nama kolom | Pasang validasi `allowedFields.includes(sortBy)` → balas `400` |
| `invalid input syntax for type integer: ""` | Query kosong `?authorId=` langsung dimasukkan ke `where` | Cek `if (req.query.authorId?.trim())` dan validasi `Number.isInteger` |
| `column "author.id" must appear in the GROUP BY clause` | Memakai `include` bersama `group` tanpa mencantumkan PK relasi | Tambahkan `"author.id"` ke array `group` |
| Nilai `COUNT` / `SUM` di JSON berupa string `"15"` | Driver `pg` mengembalikan `BIGINT` PostgreSQL sebagai string JS | Bungkus dengan `Number(row.total)` atau `::int` (`CAST`) |
| `GET /api/books/stats` masuk ke `getBookById` | Route `/:id` didefinisikan lebih dulu daripada `/stats` | Pindahkan `router.get("/stats", ...)` ke atas `router.get("/:id", ...)` |
| Query pencarian makin lambat di tabel besar | Pencarian `ILIKE` dan filter sering berjalan tanpa index | Tambahkan B-Tree index di kolom FK/`publishedYear` atau GIN `pg_trgm` untuk `title` |
