# CORS, Multer File Upload & API Hardening

## Tujuan Pembelajaran

- Memahami kebijakan **CORS** browser (*Same-Origin Policy* & *Preflight OPTIONS*) serta konfigurasi origin allowlist di Express
- Mampu menangani upload file (`multipart/form-data`) dengan **Multer** secara aman (validasi MIME, batas ukuran, penamaan unik, & pembersihan file gagal)
- Mampu memperkuat keamanan HTTP server menggunakan `helmet` dan `express-rate-limit`

## Gambaran & Alur Konsep

Saat API dihubungkan ke aplikasi Front End di browser dan mulai menerima unggahan file dari pengguna, permukaan serangan meningkat drastis. Modul ini melengkapi server Express dengan 4 pengaman penting: **Helmet** (security headers), **CORS Allowlist**, **Rate Limiting** anti-brute-force, dan **Multer** untuk upload gambar tervalidasi.

```mermaid
flowchart LR
    BR["Browser / Client"] --> H["helmet()"]
    H --> CO["cors(originAllowlist)"]
    CO --> RL["rateLimit()"]
    RL --> UP["multer (MIME + fileSize limit)"]
    UP --> CT["Controller (Simpan path ke DB)"]
    UP -. "Invalid MIME / Too Large" .-> EH["errorHandler (400)"]
```

## Pembahasan Materi Inti

### 1. Memahami CORS Tanpa Salah Paham

CORS diterapkan oleh **browser**, bukan Postman. Ketika React di `http://localhost:5173` memanggil API di `http://localhost:3000` dengan header `Authorization`, browser mengirim request *preflight* `OPTIONS` terlebih dahulu untuk memastikan origin tersebut diizinkan oleh header `Access-Control-Allow-Origin`.

### 2. Tiga Aturan Emas Upload File dengan Multer

1. **Jangan pernah gunakan `file.originalname` sebagai nama file di disk**: buat nama acak baru (`crypto.randomBytes`) agar aman dari karakter berbahaya dan penimpaan file.
2. **Batasi tipe MIME & ekstensi** (mis. hanya `.jpg`, `.jpeg`, `.png`, `.webp`) serta **ukuran file** (`limits: { fileSize: 2 * 1024 * 1024 }`).
3. **Bersihkan file yatim (*orphan file*)**: jika upload Multer sudah menulis file ke `uploads/` tetapi validasi database di controller gagal (mis. ID buku `404`), hapus file tersebut dengan `fs.unlink` di blok `catch`.

### 3. Security Headers (`helmet`) & Anti Brute-Force (`express-rate-limit`)

- Saat memakai `helmet()` bersama `express.static("/uploads")`, set `crossOriginResourcePolicy: { policy: "cross-origin" }` agar tag `<img>` di frontend beda domain tetap boleh memuat gambar dari `/uploads`.
- Pasang rate limiter ketat pada `/api/auth/login` untuk menahan percobaan tebak password massal.

## Contoh Implementasi Lengkap

```js
// src/middlewares/upload.js
const path = require("node:path");
const fs = require("node:fs");
const crypto = require("node:crypto");
const multer = require("multer");
const AppError = require("../utils/AppError");

const UPLOAD_DIR = path.join(process.cwd(), "uploads");
fs.mkdirSync(UPLOAD_DIR, { recursive: true });

const MIME_TO_EXT = {
  "image/jpeg": ".jpg",
  "image/png": ".png",
  "image/webp": ".webp",
};

const storage = multer.diskStorage({
  destination: (_req, _file, cb) => cb(null, UPLOAD_DIR),
  filename: (_req, file, cb) => {
    const ext = MIME_TO_EXT[file.mimetype] || ".bin";
    cb(null, `${Date.now()}-${crypto.randomBytes(8).toString("hex")}${ext}`);
  },
});

const uploadSingleImage = (fieldName) =>
  multer({
    storage,
    limits: { fileSize: 2 * 1024 * 1024 },
    fileFilter: (_req, file, cb) => {
      if (!MIME_TO_EXT[file.mimetype]) {
        return cb(new AppError("Only JPG, PNG, and WebP images are allowed", 400));
      }
      cb(null, true);
    },
  }).single(fieldName);

module.exports = { uploadSingleImage, UPLOAD_DIR };
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Folder `uploads/` belum ada saat Multer menyimpan file** → error `ENOENT`. *Solusi*: panggil `fs.mkdirSync(UPLOAD_DIR, { recursive: true })` saat startup.
- **Gambar dari `/uploads` diblokir browser (`ERR_BLOCKED_BY_RESPONSE.NotSameOrigin`)** setelah memasang `helmet()`. *Solusi*: atur `helmet({ crossOriginResourcePolicy: { policy: "cross-origin" } })`.
- **`MulterError: File too large` berakhir jadi status `500`**. *Solusi*: tangkap `err instanceof multer.MulterError` di `errorHandler.js` dan balas `400`.

## Checklist Pemahaman

- [ ] CORS membaca daftar origin dari variabel lingkungan `CORS_ORIGINS`
- [ ] Upload file memvalidasi MIME, ukuran maksimal, dan menghasilkan nama file acak aman
- [ ] `helmet` dan `express-rate-limit` aktif melindungi server

---

[← Kembali ke Daftar Lessons](../README.md)
