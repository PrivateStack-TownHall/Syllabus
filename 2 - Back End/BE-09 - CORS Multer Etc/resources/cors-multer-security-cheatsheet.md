# Cheatsheet — CORS, Multer, Helmet & Rate Limiting

## 1. Instalasi Paket Keamanan & Upload

```bash
npm install cors multer helmet express-rate-limit
```

---

## 2. Urutan Pemasangan Middleware Global di `app.js`

```js
const path = require("node:path");
const express = require("express");
const helmet = require("helmet");
const cors = require("cors");

const app = express();

// 1. Security Headers
app.use(helmet({ crossOriginResourcePolicy: { policy: "cross-origin" } }));

// 2. CORS Allowlist
app.use(cors(corsOptions));

// 3. Body Parsers (dengan limit payload JSON agar aman dari DoS)
app.use(express.json({ limit: "100kb" }));
app.use(express.urlencoded({ extended: true, limit: "100kb" }));

// 4. Static Uploads
app.use("/uploads", express.static(path.join(process.cwd(), "uploads")));

// 5. Rate Limiter & API Routes
app.use("/api", apiLimiter, apiRoutes);
```

---

## 3. Referensi Method Upload Multer

| Method Multer | Properti Request | Kapan Dipakai |
| --- | --- | --- |
| `upload.single("avatar")` | `req.file` | 1 file pada 1 field |
| `upload.array("images", 5)` | `req.files` (Array) | Hingga 5 file pada field yang sama |
| `upload.fields([{ name: "cover", maxCount: 1 }, { name: "pdf", maxCount: 1 }])` | `req.files.cover`, `req.files.pdf` | Beberapa field file berbeda sekaligus |
| `upload.none()` | `req.body` saja | Form `multipart/form-data` teks tanpa file |

---

## 4. Helper Pembersih File Orphan

```js
const fs = require("node:fs/promises");

async function cleanupUploadedFiles(req) {
  const files = [];
  if (req.file) files.push(req.file);
  if (Array.isArray(req.files)) files.push(...req.files);

  await Promise.allSettled(
    files.map((f) => (f?.path ? fs.unlink(f.path) : Promise.resolve())),
  );
}
```

---

## 5. Kode `MulterError` & Penanganannya

| `err.code` | Penyebab | Pesan Response (`400`) |
| --- | --- | --- |
| `LIMIT_FILE_SIZE` | Ukuran file melebihi `limits.fileSize` | `"Ukuran file melebihi batas maksimum"` |
| `LIMIT_FILE_COUNT` | Jumlah file melebihi batas `array(name, max)` | `"Jumlah file melebihi batas maksimum"` |
| `LIMIT_UNEXPECTED_FILE` | Nama key `form-data` tidak cocok atau melebihi kuota | `"Nama field file tidak sesuai atau melebihi batas"` |

---

## 6. Konfigurasi `express-rate-limit`

```js
const rateLimit = require("express-rate-limit");

exports.authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 menit
  max: 10,                  // Maks 10 percobaan per IP
  standardHeaders: true,    // Kirim header RateLimit-*
  legacyHeaders: false,
  message: {
    message: "Terlalu banyak percobaan login, silakan coba lagi setelah 15 menit.",
  },
});
```

---

## 7. Debugging Cepat Error CORS di Chrome DevTools

| Gejala di Console Browser | Penyebab | Solusi di Backend Express |
| --- | --- | --- |
| `No 'Access-Control-Allow-Origin' header is present` | Origin frontend (mis. `http://localhost:5173`) belum ada di `CORS_ORIGINS` | Tambahkan origin persis (tanpa `/` di akhir) ke `.env` `CORS_ORIGINS` |
| `The value of the 'Access-Control-Allow-Origin' header must not be '*'` | Memakai `credentials: true` di frontend sementara backend memakai `origin: "*"` | Ganti `origin: "*"` dengan fungsi allowlist eksplisit + `credentials: true` |
| `Request header field authorization is not allowed` | Preflight `OPTIONS` tertahan middleware auth sebelum menyentuh `cors()` | Pastikan `app.use(cors(corsOptions))` dipasang **paling atas** sebelum semua route & `authenticate` |
| Gambar `/uploads/...` gagal tampil (`ERR_BLOCKED_BY_RESPONSE.NotSameOrigin`) | Header default `Cross-Origin-Resource-Policy: same-origin` dari `helmet()` | Set `helmet({ crossOriginResourcePolicy: { policy: "cross-origin" } })` |
