# Cheatsheet — Node.js & Express.js

## 1. Perintah CLI & Manajemen Proyek (`npm`)

```bash
npm init -y                           # Buat package.json dengan konfigurasi default
npm install express dotenv cors       # Install runtime dependencies (masuk ke "dependencies")
npm install -D nodemon                # Install perkakas development (masuk ke "devDependencies")
npm uninstall cors                    # Hapus paket dari proyek
node index.js                         # Jalankan aplikasi sekali (mode produksi)
npx nodemon index.js                  # Jalankan aplikasi dengan auto-restart saat file berubah
npm run dev                           # Jalankan custom script "dev" dari package.json
```

**Boilerplate `package.json` & `.gitignore` Standar:**

```json
{
  "name": "express-starter-api",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js"
  }
}
```

```gitignore
node_modules/
.env
npm-debug.log*
.DS_Store
```

---

## 2. Boilerplate Konfigurasi Express App (`src/app.js` & `index.js`)

Memisahkan `app.js` (konfigurasi Express) dari `index.js` (pembuka port jaringan) memudahkan pengujian otomatis dan menjaga kode tetap bersih:

```js
// src/app.js
const express = require("express");
const itemRoutes = require("./routes/item.routes");
const errorHandler = require("./middlewares/errorHandler");

const app = express();

// Built-in parsers
app.use(express.json({ limit: "1mb" }));
app.use(express.urlencoded({ extended: true }));

// Health check
app.get("/health", (_req, res) => {
  res.status(200).json({ status: "ok", timestamp: new Date().toISOString() });
});

// Modular routes
app.use("/api/items", itemRoutes);

// 404 Fallback
app.use((req, res) => {
  res.status(404).json({ message: `Route ${req.method} ${req.originalUrl} not found` });
});

// Centralized Error Handler (wajib 4 parameter)
app.use(errorHandler);

module.exports = app;
```

```js
// index.js
require("dotenv").config();
const app = require("./src/app");

const PORT = Number(process.env.PORT) || 3000;
app.listen(PORT, () => {
  console.log(`Server listening on http://localhost:${PORT}`);
});
```

---

## 3. Referensi Pembacaan Input Request (`req`) & Pengiriman Response (`res`)

| Properti `req` | Contoh Request Client | Cara Akses di Express | Tipe Data Awal |
| --- | --- | --- | --- |
| `req.params` | `GET /api/books/42` (route `/api/books/:id`) | `req.params.id` | `string` (`"42"`) |
| `req.query` | `GET /api/books?page=2&available=true` | `req.query.page`, `req.query.available` | `string` / `undefined` |
| `req.body` | `POST /api/books` dengan JSON `{ "stock": 5 }` | `req.body.stock` | Sesuai tipe JSON (butuh `express.json()`) |
| `req.headers` | Header `Authorization: Bearer abc123` | `req.headers.authorization` atau `req.get("authorization")` | `string` (huruf kecil untuk kunci objek) |
| `req.method` | `POST /api/books` | `req.method` | `string` (`"POST"`) |
| `req.originalUrl` | `GET /api/books?page=2` | `req.originalUrl` | `string` (`"/api/books?page=2"`) |

| Method `res` | Kegunaan | Contoh Pemakaian |
| --- | --- | --- |
| `res.status(code)` | Mengatur HTTP status code sebelum mengirim body | `res.status(201).json({ data })` |
| `res.json(payload)` | Mengirim JSON & otomatis set `Content-Type: application/json` | `return res.status(200).json({ message: "OK" })` |
| `res.sendStatus(code)` | Mengirim status tanpa body JSON (mis. `204 No Content`) | `return res.status(204).send()` |
| `res.set(key, val)` | Menambahkan custom HTTP response header | `res.set("X-Request-Id", reqId)` |

---

## 4. Pola Express Router, Validator, dan Error Handling Produksi

```js
// src/utils/AppError.js
class AppError extends Error {
  constructor(message, statusCode = 500, errors = null) {
    super(message);
    this.statusCode = statusCode;
    this.errors = errors;
  }
}
module.exports = AppError;
```

```js
// src/routes/item.routes.js
const router = require("express").Router();
const controller = require("../controllers/item.controller");
const validateItem = require("../middlewares/validateItem");

router.get("/", controller.listItems);
router.get("/:id", controller.getItemById);
router.post("/", validateItem, controller.createItem);
router.put("/:id", validateItem, controller.updateItem);
router.delete("/:id", controller.deleteItem);

module.exports = router;
```

```js
// src/middlewares/errorHandler.js
module.exports = (err, _req, res, _next) => {
  // Tangani JSON body yang rusak/malformed dari express.json()
  if (err instanceof SyntaxError && err.status === 400 && "body" in err) {
    return res.status(400).json({ message: "Invalid JSON payload format", errors: null });
  }

  const statusCode = err.statusCode || 500;
  return res.status(statusCode).json({
    message: statusCode === 500 && process.env.NODE_ENV === "production"
      ? "Internal Server Error"
      : err.message,
    errors: err.errors || null,
  });
};
```

---

## 5. Tabel Lookup HTTP Method & Status Code REST API

| HTTP Method | Sifat Idempotent | Status Sukses Umum | Kegunaan Semantik REST |
| --- | --- | --- | --- |
| `GET` | Ya (dan *Safe*) | `200 OK` | Membaca daftar atau detail resource tanpa mengubah state server |
| `POST` | Tidak | `201 Created` | Membuat resource baru atau memicu aksi transaksi baru |
| `PUT` | Ya | `200 OK` | Mengganti seluruh atribut sebuah resource berdasarkan ID |
| `PATCH` | Tidak selalu (bisa Ya) | `200 OK` | Memperbarui sebagian field spesifik pada resource |
| `DELETE` | Ya | `200 OK` / `204 No Content` | Menghapus resource berdasarkan ID |

| Status Code | Nama Resmi | Kapan Harus Digunakan |
| --- | --- | --- |
| `200` | OK | Request `GET`, `PUT`, `PATCH`, atau `DELETE` berhasil dengan body JSON |
| `201` | Created | Resource baru berhasil dibuat via `POST` |
| `204` | No Content | Operasi berhasil tetapi server sengaja tidak mengembalikan body |
| `400` | Bad Request | Validasi field gagal, parameter angka tidak valid, atau JSON rusak |
| `401` | Unauthorized | Client belum menyertakan kredensial/token login yang sah |
| `403` | Forbidden | Client sudah terautentikasi tetapi tidak berhak mengakses resource tersebut |
| `404` | Not Found | Endpoint tidak terdaftar atau data dengan `:id` tersebut tidak ditemukan |
| `409` | Conflict | Konflik state bisnis, seperti duplikasi email/ISBN unik |
| `422` | Unprocessable Entity | Format JSON sah namun gagal aturan semantik bisnis |
| `500` | Internal Server Error | Kegagalan tak terduga di sisi server (bug kode / gangguan infrastruktur) |

---

## 6. Tips Debugging Cepat Express.js

1. **`EADDRINUSE: address already in use :::3000`**: Port `3000` masih dipakai terminal lain yang belum dimatikan. Tutup proses Node lama atau ubah `PORT=3001` di `.env`.
2. **Route statis tertangkap oleh route dinamis `/:id`**: Jika kamu punya `GET /products/featured` dan `GET /products/:id`, selalu letakkan route spesifik `/featured` **di atas** `/:id` agar kata `"featured"` tidak dianggap sebagai nilai `req.params.id`.
3. **Cek header `Content-Type` saat `req.body` kosong**: Pastikan client mengirim header `Content-Type: application/json` dan `app.use(express.json())` dipanggil sebelum router didaftarkan.

---

[← Kembali ke Daftar Resources](./README.md)
