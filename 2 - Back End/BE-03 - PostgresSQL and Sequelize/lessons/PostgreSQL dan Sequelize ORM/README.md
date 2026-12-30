# PostgreSQL & Sequelize ORM

## Tujuan Pembelajaran

- Mampu menghubungkan aplikasi Express.js ke database PostgreSQL menggunakan Sequelize ORM dan driver `pg`
- Mampu mengelola riwayat skema database secara terstruktur menggunakan `sequelize-cli` (migrations & seeders)
- Mampu mengimplementasikan operasi CRUD asynchronous serta memetakan validasi Sequelize ke HTTP status code yang tepat

## Gambaran & Alur Konsep

**ORM (*Object-Relational Mapping*)** seperti **Sequelize** menjembatani kode JavaScript berorientasi objek dengan tabel relasional di PostgreSQL. Alih-alih merangkai string SQL manual di setiap endpoint, kita berinteraksi melalui **Model** yang dilengkapi validasi, tipe data, dan proteksi otomatis terhadap *SQL Injection* melalui *parameterized queries*.

```mermaid
flowchart LR
    REQ["HTTP Request"] --> CTL["Express Controller"]
    CTL --> MOD["Sequelize Model (Book)"]
    MOD --> PG["Driver pg (Parameterized SQL)"]
    PG --> DB[("PostgreSQL Database")]
    CLI["sequelize-cli"] --> MIG["Migrations (Struktur Tabel)"]
    CLI --> SED["Seeders (Data Awal)"]
    MIG --> DB
    SED --> DB
```

## Pembahasan Materi Inti

### 1. Perbedaan Migration, Model, dan Seeder

Banyak pemula mengira mengubah file `models/book.js` otomatis mengubah kolom di PostgreSQL — padahal **tidak**. Ketiga komponen memiliki tugas berbeda:

| Komponen | Lokasi Folder | Fungsi Utama |
| --- | --- | --- |
| **Migration** | `migrations/` | Mengubah struktur tabel di PostgreSQL (`createTable`, `addColumn`, `dropTable`) dengan fungsi `up` dan `down` |
| **Model** | `models/` | Representasi tabel di JavaScript untuk query (`findAll`, `create`), validasi aplikasi, dan definisi relasi |
| **Seeder** | `seeders/` | Mengisi data awal/master atau data dummy pengujian agar tim memiliki data seragam |

### 2. Konfigurasi Dinamis Berbasis `.env`

Secara bawaan, `npx sequelize-cli init` membuat `config/config.json` statis. Ubahlah menjadi `config/config.js` (dan sesuaikan `.sequelizerc`) agar password database tidak pernah masuk ke Git:

```js
require("dotenv").config();

module.exports = {
  development: {
    username: process.env.DB_USER || "postgres",
    password: process.env.DB_PASS || "",
    database: process.env.DB_NAME || "vica_books_dev",
    host: process.env.DB_HOST || "127.0.0.1",
    port: Number(process.env.DB_PORT) || 5432,
    dialect: "postgres",
  },
};
```

### 3. Validasi Model vs Constraint Database

- **Constraint Database** (di file *Migration*, seperti `allowNull: false`, `unique: true`) adalah benteng terakhir di level PostgreSQL.
- **Validasi Model** (di file *Model*, seperti `validate: { notEmpty: true, min: 0 }`) berjalan di level Node.js sebelum SQL dikirim sehingga kita bisa memberikan pesan error yang ramah bagi pengguna.

```js
title: {
  type: DataTypes.STRING,
  allowNull: false,
  validate: {
    notNull: { msg: "Judul buku wajib diisi" },
    notEmpty: { msg: "Judul buku tidak boleh kosong" },
    len: { args: [3, 150], msg: "Judul buku harus 3–150 karakter" },
  },
}
```

## Contoh Implementasi Lengkap

Berikut contoh controller Express yang menggunakan Sequelize secara aman dengan *field whitelisting* dan penanganan error terpusat:

```js
// src/controllers/book.controller.js
const { Book } = require("../../models");

exports.getAllBooks = async (_req, res, next) => {
  try {
    const books = await Book.findAll({
      order: [["createdAt", "DESC"]],
    });
    res.status(200).json({ message: "OK", data: books });
  } catch (err) {
    next(err);
  }
};

exports.getBookById = async (req, res, next) => {
  try {
    const book = await Book.findByPk(req.params.id);
    if (!book) {
      return res.status(404).json({ message: "Book not found" });
    }
    res.status(200).json({ message: "OK", data: book });
  } catch (err) {
    next(err);
  }
};

exports.createBook = async (req, res, next) => {
  try {
    const { title, author, isbn, publishedYear, stock } = req.body;
    const created = await Book.create({
      title,
      author,
      isbn,
      publishedYear,
      stock,
    });
    res.status(201).json({ message: "Book created", data: created });
  } catch (err) {
    next(err);
  }
};
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

| Kesalahan Umum | Gejala Error | Solusi |
| --- | --- | --- |
| Lupa install `pg` & `pg-hstore` | `Please install pg package manually` | Jalankan `npm install pg pg-hstore` |
| Edit `models/book.js` tanpa migration | `column "..." of relation "Books" does not exist` | Buat migration baru dengan `migration:generate` lalu `db:migrate` |
| Mass assignment `Book.create(req.body)` | User dapat menyisipkan kolom `id` atau field terlarang | Ambil hanya field yang diizinkan via destructuring |
| Error validasi tidak dipetakan | Semua input salah membalas `500 Internal Server Error` | Tangkap `SequelizeValidationError` (`400`) dan `SequelizeUniqueConstraintError` (`409`) |

## Checklist Pemahaman

- [ ] Memahami perbedaan peran Migration, Model, dan Seeder
- [ ] Koneksi PostgreSQL membaca konfigurasi sepenuhnya dari `.env`
- [ ] Dapat menjalankan `db:create`, `db:migrate`, `db:seed:all`, serta rollback `undo` tanpa error
- [ ] Controller Express memetakan error validasi Sequelize ke status `400` dan `409`

---

[← Kembali ke Daftar Lessons](../README.md)
