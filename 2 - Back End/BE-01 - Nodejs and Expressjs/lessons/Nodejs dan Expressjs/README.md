# Node.js & Express.js

## Tujuan Pembelajaran

- Memahami arsitektur runtime **Node.js**, model *non-blocking I/O* berbasis Event Loop, serta pengelolaan paket menggunakan `npm` dan `package.json`
- Mampu membangun HTTP server dan RESTful API menggunakan **Express.js** lengkap dengan HTTP Method (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`)
- Mampu membaca data request dari `req.params`, `req.query`, `req.body`, dan `req.headers`, serta mengirim response JSON berstatus HTTP tepat
- Mampu merancang *custom middleware*, modular `express.Router()`, dan *centralized error handling middleware*

## Gambaran & Alur Konsep

Setiap permintaan HTTP dari client (seperti browser, aplikasi mobile, atau Postman) yang masuk ke aplikasi Express akan melewati **rantai middleware (*middleware pipeline*)** secara berurutan dari atas ke bawah hingga sebuah *route handler* mengirimkan response, atau diteruskan ke *error middleware* jika terjadi kegagalan.

```mermaid
flowchart LR
    C["Client HTTP Request"] --> APP["Express App"]
    APP --> M1["express.json Parser"]
    M1 --> M2["Custom Middleware: Logger & Validator"]
    M2 --> RT["Express Router & Controller"]
    RT --> RES["HTTP JSON Response"]
    M2 -. "next(err)" .-> ERR["Error Handler Middleware"]
    RT -. "next(err)" .-> ERR
    ERR --> RES
```

## Pembahasan Materi Inti

### 1. Runtime Node.js, Event Loop, dan Ekosistem `npm`

Di browser, JavaScript bertugas memanipulasi antarmuka halaman (`window`, `document`). **Node.js** membawa engine V8 keluar dari browser sehingga JavaScript dapat berjalan di server untuk mengakses sistem file (`fs`), jaringan (`http`), dan proses sistem operasi (`process.env`).

Keunggulan utama Node.js terletak pada arsitektur **Single-Threaded Non-Blocking Event Loop**. Saat menangani operasi I/O yang lambat (seperti membaca database atau memanggil API eksternal), Node.js tidak memblokir thread utama untuk menunggu, melainkan mendaftarkan *callback/promise* ke kernel OS dan langsung melayani request ribuan pengguna lain secara bersamaan.

Setiap proyek Node.js dikelola melalui file `package.json` yang mencatat daftar pustaka produksi (`dependencies`), perkakas pengembangan seperti `nodemon` (`devDependencies`), serta perintah eksekusi (`scripts`).

### 2. Routing Express.js dan Siklus `req` / `res`

**Express.js** menyederhanakan modul `http` bawaan Node.js yang verbose menjadi deklarasi routing yang ringkas: `app.METHOD(PATH, HANDLER)`. Setiap fungsi handler menerima objek `req` (*incoming request*) dan `res` (*outgoing response*).

```js
// Membaca Route Parameter (:id) dan Query String (?includeProfile=true)
app.get("/api/users/:id", (req, res) => {
  const userId = Number(req.params.id);
  const includeProfile = req.query.includeProfile === "true";

  if (Number.isNaN(userId)) {
    return res.status(400).json({ message: "User ID must be numeric" });
  }

  return res.status(200).json({
    data: { id: userId, includeProfile },
  });
});
```

Ingat bahwa semua nilai dari `req.params` dan `req.query` **selalu bertipe string**, sehingga kamu wajib melakukan konversi eksplisit (`Number(...)` atau perbandingan `=== "true"`) sebelum mengolahnya sebagai angka atau boolean.

### 3. Middleware Pipeline dan Centralized Error Handling

**Middleware** adalah fungsi bersignature `(req, res, next)` yang memiliki akses ke objek request dan response sebelum atau sesudah handler utama. Middleware harus melakukan salah satu dari dua hal:
1. Memanggil `next()` untuk meneruskan kontrol ke middleware/route berikutnya (atau `next(err)` bila terjadi kesalahan), **atau**
2. Mengakhiri siklus dengan mengirim response (`return res.status(...).json(...)`).

Untuk menangani error secara terpusat tanpa menduplikasi format response di setiap endpoint, Express menyediakan **Error-Handling Middleware** khusus yang wajib dideklarasikan dengan **4 parameter** `(err, req, res, next)` dan diletakkan paling akhir setelah semua route:

```js
function validateTodo(req, _res, next) {
  const { title } = req.body || {};
  if (typeof title !== "string" || title.trim().length < 3) {
    const err = new Error("Title must be at least 3 characters");
    err.statusCode = 400;
    return next(err);
  }
  req.body.title = title.trim();
  next();
}
```

### 4. Modularisasi Proyek dengan `express.Router()`

Saat jumlah endpoint bertambah puluhan, menumpuk seluruh kode di `index.js` akan membuat aplikasi sulit dirawat. Gunakan `express.Router()` untuk memecah fitur berdasarkan domain resource (misalnya `routes/todos.routes.js` dan `controllers/todos.controller.js`), lalu pasang ke aplikasi utama menggunakan `app.use("/api/todos", todoRoutes)`.

## Contoh Implementasi Lengkap

Berikut contoh server Express yang bersih, lengkap dengan parser JSON, logger middleware, validator, endpoint CRUD sederhana, fallback `404`, dan error handler terpusat:

```js
const express = require("express");
const app = express();
const PORT = process.env.PORT || 3000;

const todos = [{ id: 1, title: "Pelajari arsitektur Express", completed: false }];
let nextId = 2;

// 1. Global Built-in & Custom Middleware
app.use(express.json());
app.use((req, res, next) => {
  const start = Date.now();
  res.on("finish", () => {
    console.log(`[${new Date().toISOString()}] ${req.method} ${req.originalUrl} -> ${res.statusCode} (${Date.now() - start}ms)`);
  });
  next();
});

// 2. Route Handlers
app.get("/api/todos", (req, res) => {
  const { completed } = req.query;
  const result = completed === undefined
    ? todos
    : todos.filter((item) => String(item.completed) === completed);
  res.status(200).json({ total: result.length, data: result });
});

app.post("/api/todos", (req, res, next) => {
  const { title } = req.body || {};
  if (typeof title !== "string" || title.trim().length < 3) {
    const err = new Error("Field 'title' wajib minimal 3 karakter");
    err.statusCode = 400;
    return next(err);
  }
  const newTodo = { id: nextId++, title: title.trim(), completed: false };
  todos.push(newTodo);
  res.status(201).json({ message: "Todo created", data: newTodo });
});

// 3. 404 Fallback & Centralized Error Middleware (Wajib paling bawah)
app.use((req, res) => {
  res.status(404).json({ message: `Route ${req.method} ${req.originalUrl} not found` });
});

app.use((err, _req, res, _next) => {
  const statusCode = err.statusCode || 500;
  res.status(statusCode).json({
    message: err.message || "Internal Server Error",
  });
});

app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **`req.body` selalu bernilai `undefined` saat mengirim JSON di Postman:**
  *Penyebab:* Lupa memasang `app.use(express.json())` sebelum deklarasi route, atau lupa memilih tab `Body -> raw -> JSON` di Postman.
  *Solusi:* Pasang `app.use(express.json())` di baris paling atas setelah `const app = express()`.
- **Request menggantung (*loading* terus tanpa balasan):**
  *Penyebab:* Custom middleware tidak memanggil `next()` dan juga tidak mengirim `res.json(...)`.
  *Solusi:* Pastikan setiap cabang percabangan `if/else` di middleware berakhir dengan `next()` atau `return res.status(...).json(...)`.
- **Crash `Error [ERR_HTTP_HEADERS_SENT]: Cannot set headers after they are sent to the client`:**
  *Penyebab:* Menulis `res.status(400).json(...)` tanpa kata kunci `return`, sehingga baris kode di bawahnya tetap dieksekusi dan mencoba mengirim `res.status(200).json(...)` untuk kedua kalinya.
  *Solusi:* Biasakan selalu menulis `return res.status(...).json(...)` pada setiap percabangan keluar awal (*early return*).
- **Error middleware tidak pernah terpanggil:**
  *Penyebab:* Hanya menulis 3 parameter `(err, req, res)` atau meletakkan `app.use(errorHandler)` di atas `app.use("/api/...", router)`.
  *Solusi:* Gunakan tepat 4 parameter `(err, req, res, next)` dan letakkan di baris paling bawah sebelum `app.listen`.

## Checklist Pemahaman

- [ ] Dapat menjelaskan peran Event Loop dalam membuat Node.js sanggup menangani banyak request I/O secara bersamaan
- [ ] Mampu membedakan kapan menggunakan `req.params`, `req.query`, dan `req.body` dalam desain REST endpoint
- [ ] Memahami urutan eksekusi middleware global, middleware spesifik route, route handler, fallback `404`, hingga error handler
- [ ] Selalu menggunakan HTTP status code yang semantik (`200`, `201`, `400`, `404`, `500`) pada setiap response API

---

[← Kembali ke Daftar Lessons](../README.md)
