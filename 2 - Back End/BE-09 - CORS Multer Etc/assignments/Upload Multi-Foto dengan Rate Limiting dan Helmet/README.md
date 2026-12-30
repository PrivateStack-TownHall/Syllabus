# Assignment 4 - Upload Multi-Foto dengan Rate Limiting dan Helmet

## Gambaran Tugas

Lengkapi lapisan keamanan HTTP server menggunakan **Helmet** dan **Express Rate Limit**, sekaligus tambahkan fitur unggah galeri multi-foto (hingga 5 foto dalam satu request) yang atomik dan bersih dari file sampah ketika gagal.

## Prasyarat & Struktur Folder

```txt
bookvault-api/
├── migrations/
│   └── 10-create-book-images.js
├── models/
│   └── bookimage.js
└── src/
    ├── middlewares/
    │   ├── rateLimiters.js
    │   └── upload.js
    └── app.js
```

Install package: `npm install helmet express-rate-limit`

## Langkah Pengerjaan

1. **Langkah 1 — Pasang `helmet` di `src/app.js`**: Gunakan `app.use(helmet({ crossOriginResourcePolicy: { policy: "cross-origin" } }))` agar header keamanan aktif namun gambar `/uploads` tetap bisa dimuat oleh frontend.
2. **Langkah 2 — Buat `src/middlewares/rateLimiters.js`**:
   - `apiLimiter`: umum untuk `/api` (mis. `100` request / `15 menit`).
   - `authLimiter`: ketat untuk `POST /api/auth/login` (`10` request / `15 menit`, `standardHeaders: true`, `legacyHeaders: false`, pesan JSON `429 Too Many Requests`).
3. **Langkah 3 — Buat Tabel `BookImages` & Upload Multi-Foto**:
   - Tabel `BookImages`: `id (PK)`, `bookId (FK -> Books.id, CASCADE)`, `imageUrl (STRING, NOT NULL)`, `sortOrder (INT, default 0)`.
   - Endpoint `POST /api/books/:id/images` memakai `upload.array("images", 5)` (maksimal 5 gambar, masing-masing maks 2 MB).
   - Simpan seluruh baris `BookImage.bulkCreate(...)` di dalam `sequelize.transaction`. Jika buku `404` atau transaksi gagal, hapus **semua** file di `req.files` memakai `Promise.allSettled(req.files.map(f => fs.promises.unlink(f.path)))`.

## Spesifikasi Teknis & Contoh Input / Output

Contoh Response `429 Too Many Requests` saat melampaui batas login:

```json
{
  "message": "Too many login attempts from this IP, please try again after 15 minutes"
}
```

## Panduan Pengujian Mandiri

1. Cek tab **Headers** di Postman pada response apa pun — pastikan header `X-Content-Type-Options: nosniff` dari Helmet muncul.
2. Kirim `POST /api/auth/login` dengan password salah sebanyak 11 kali berturut-turut — request ke-11 wajib membalas `429 Too Many Requests`.
3. Kirim 3 gambar sekaligus pada `POST /api/books/1/images` (key `images` dipilih 3 file di Postman) → pastikan ketiganya tersimpan dan muncul di `GET /api/books/1`.

## Checklist Pengumpulan

- [ ] `helmet` aktif tanpa memblokir akses silang ke `/uploads`
- [ ] Rate limiter melindungi `/api/auth/login` dengan status `429`
- [ ] Upload multi-foto menyimpan ke `BookImages` secara transaksional dan membersihkan semua file bila gagal

---

[← Kembali ke Daftar Assignment](../README.md)
