# Cheatsheet — Arsitektur CRUD REST API (Part 1)

## 1. Struktur Proyek Express + Sequelize Modular

```txt
bookvault-api/
├── config/config.js             # Konfigurasi DB berbasis dotenv
├── migrations/                  # Riwayat DDL skema tabel
├── models/                      # Definisi Model & associate()
├── seeders/                     # Data awal pengujian
├── src/
│   ├── app.js                   # Setup Express, middlewares, routes, error handler
│   ├── server.js                # Entry point app.listen(PORT)
│   ├── routes/                  # Definisi URL endpoint
│   ├── controllers/             # Handler bisnis & query Model
│   └── middlewares/             # Validasi input & errorHandler
├── .env.example
└── package.json
```

---

## 2. Pemisahan `app.js` dan `server.js`

```js
// src/app.js
const express = require("express");
const apiRoutes = require("./routes");
const errorHandler = require("./middlewares/errorHandler");

const app = express();
app.use(express.json());

app.use("/api", apiRoutes);

app.use((_req, res) => {
  res.status(404).json({ message: "Endpoint not found" });
});

app.use(errorHandler);

module.exports = app;
```

```js
// src/server.js
require("dotenv").config();
const app = require("./app");

const PORT = Number(process.env.PORT) || 3000;
app.listen(PORT, () => {
  console.log(`BookVault API listening on http://localhost:${PORT}`);
});
```

---

## 3. Pattern Validator Middleware Bersih

```js
// src/middlewares/validateBook.js
module.exports = function validateBook(req, res, next) {
  const errors = [];
  const { title, isbn, authorId, stock, publishedYear, categoryIds } = req.body ?? {};

  if (typeof title !== "string" || title.trim().length < 3) {
    errors.push("title wajib diisi minimal 3 karakter");
  }
  if (typeof isbn !== "string" || isbn.trim().length < 10) {
    errors.push("isbn wajib diisi minimal 10 karakter");
  }
  if (!Number.isInteger(Number(authorId)) || Number(authorId) <= 0) {
    errors.push("authorId harus bilangan bulat positif");
  }
  if (stock !== undefined && (!Number.isInteger(Number(stock)) || Number(stock) < 0)) {
    errors.push("stock harus bilangan bulat >= 0");
  }
  if (
    publishedYear !== undefined &&
    (!Number.isInteger(Number(publishedYear)) || publishedYear < 1900 || publishedYear > 2100)
  ) {
    errors.push("publishedYear harus antara 1900 dan 2100");
  }
  if (
    categoryIds !== undefined &&
    (!Array.isArray(categoryIds) ||
      categoryIds.some((id) => !Number.isInteger(Number(id)) || Number(id) <= 0))
  ) {
    errors.push("categoryIds harus berupa array bilangan bulat positif");
  }

  if (errors.length > 0) {
    return res.status(400).json({ message: "Validation failed", errors });
  }

  next();
};
```

---

## 4. Helper Validasi Parameter `:id`

```js
function parsePositiveInt(value) {
  const num = Number(value);
  return Number.isInteger(num) && num > 0 ? num : null;
}

// Pemakaian di controller:
const id = parsePositiveInt(req.params.id);
if (!id) {
  return res.status(400).json({ message: "Invalid ID parameter" });
}
```

---

## 5. Standar HTTP Method & Status Code CRUD

| Operasi | HTTP Method | Path | Sukses | Gagal Umum |
| --- | --- | --- | --- | --- |
| List | `GET` | `/api/books` | `200 OK` | `500` |
| Detail | `GET` | `/api/books/:id` | `200 OK` | `400` (ID invalid), `404` (tidak ada) |
| Create | `POST` | `/api/books` | `201 Created` | `400` (validasi), `404` (FK tidak ada), `409` (ISBN duplikat) |
| Replace | `PUT` | `/api/books/:id` | `200 OK` | `400`, `404`, `409` |
| Partial Update | `PATCH` | `/api/books/:id/stock` | `200 OK` | `400`, `404` |
| Delete | `DELETE` | `/api/books/:id` | `200 OK` / `204` | `404`, `409` (masih direferensikan) |
