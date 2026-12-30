# Cheatsheet — PostgreSQL & Sequelize ORM

## 1. Instalasi & Setup Awal

```bash
npm install express sequelize pg pg-hstore dotenv
npm install -D nodemon sequelize-cli
npx sequelize-cli init
```

Contoh `.sequelizerc` (agar memakai `config/config.js`):

```js
const path = require("node:path");

module.exports = {
  config: path.resolve("config", "config.js"),
  "models-path": path.resolve("models"),
  "seeders-path": path.resolve("seeders"),
  "migrations-path": path.resolve("migrations"),
};
```

---

## 2. Perintah Lengkap `sequelize-cli`

| Perintah | Kegunaan |
| --- | --- |
| `npx sequelize-cli db:create` | Membuat database sesuai konfigurasi `NODE_ENV` |
| `npx sequelize-cli db:drop` | Menghapus database *(hati-hati!)* |
| `npx sequelize-cli model:generate --name Book --attributes title:string,stock:integer` | Membuat pasangan Model + Migration |
| `npx sequelize-cli migration:generate --name add-isbn-to-books` | Membuat migration kosong untuk perubahan kolom |
| `npx sequelize-cli db:migrate` | Menjalankan semua migration yang belum tereksekusi |
| `npx sequelize-cli db:migrate:status` | Melihat status migration (`up` / `down`) |
| `npx sequelize-cli db:migrate:undo` | Membatalkan 1 migration terakhir |
| `npx sequelize-cli db:migrate:undo:all` | Membatalkan seluruh migration |
| `npx sequelize-cli seed:generate --name demo-books` | Membuat kerangka file seeder |
| `npx sequelize-cli db:seed:all` | Menjalankan semua seeder |
| `npx sequelize-cli db:seed:undo:all` | Menghapus seluruh data seeder |

---

## 3. Tipe Data Umum Sequelize → PostgreSQL

| Sequelize `DataTypes` | Tipe PostgreSQL | Catatan |
| --- | --- | --- |
| `DataTypes.STRING` | `VARCHAR(255)` | Gunakan `DataTypes.STRING(100)` untuk batas khusus |
| `DataTypes.TEXT` | `TEXT` | Untuk deskripsi panjang / artikel |
| `DataTypes.INTEGER` | `INTEGER` | Bilangan bulat standar |
| `DataTypes.DECIMAL(10, 2)` | `NUMERIC(10,2)` | Nilai uang/desimal presisi |
| `DataTypes.BOOLEAN` | `BOOLEAN` | `true` / `false` |
| `DataTypes.DATE` | `TIMESTAMPTZ` | Tanggal + jam + zona waktu |
| `DataTypes.DATEONLY` | `DATE` | Tanggal saja (`YYYY-MM-DD`) |
| `DataTypes.UUID` | `UUID` | Pasangkan dengan `defaultValue: DataTypes.UUIDV4` |
| `DataTypes.ENUM("a", "b")` | `ENUM` | Nilai terbatas pada daftar pilihan |

---

## 4. Operasi CRUD Model Sequelize

```js
// CREATE
const book = await Book.create({ title: "Clean Code", author: "Uncle Bob", isbn: "978-0132350884", stock: 5 });

// READ — Semua baris
const books = await Book.findAll({
  attributes: ["id", "title", "author", "stock"],
  order: [["createdAt", "DESC"]],
});

// READ — Berdasarkan Primary Key
const one = await Book.findByPk(id);

// READ — Berdasarkan kondisi unik
const byIsbn = await Book.findOne({ where: { isbn: "978-0132350884" } });

// UPDATE (pada instance agar hook & validasi jalan)
const target = await Book.findByPk(id);
await target.update({ stock: 10 });

// DELETE
await target.destroy();
```

---

## 5. Daftar Validator Bawaan Model Sequelize

```js
validate: {
  notNull: { msg: "Field wajib ada" },
  notEmpty: { msg: "Field tidak boleh string kosong" },
  len: { args: [3, 120], msg: "Panjang 3–120 karakter" },
  isEmail: { msg: "Format email tidak valid" },
  isUrl: { msg: "Format URL tidak valid" },
  isInt: { msg: "Harus berupa bilangan bulat" },
  min: { args: [0], msg: "Nilai minimal 0" },
  max: { args: [100], msg: "Nilai maksimal 100" },
  isIn: { args: [["active", "archived"]], msg: "Status tidak valid" },
}
```

---

## 6. Template Centralized Error Handler Sequelize

```js
module.exports = function errorHandler(err, _req, res, _next) {
  if (err.name === "SequelizeValidationError") {
    return res.status(400).json({
      message: "Validation error",
      errors: err.errors.map((e) => e.message),
    });
  }

  if (err.name === "SequelizeUniqueConstraintError") {
    return res.status(409).json({
      message: "Duplicate data",
      errors: err.errors.map((e) => `${e.path} already exists`),
    });
  }

  if (err.name === "SequelizeForeignKeyConstraintError") {
    return res.status(400).json({
      message: "Referenced relation does not exist or is still in use",
    });
  }

  console.error(err);
  return res.status(err.statusCode || 500).json({
    message: err.statusCode ? err.message : "Internal server error",
  });
};
```
