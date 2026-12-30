# Assignment 1 - Konfigurasi CORS Origin Whitelist

## Gambaran Tugas

Konfigurasikan kebijakan **CORS** berbasis daftar origin yang diizinkan (*allowlist*) dari file `.env` sehingga API dapat diakses oleh aplikasi frontend resmimu (baik di `localhost:5173` maupun domain Vercel nantinya), namun tetap menolak website asing dari browser.

## Prasyarat & Struktur Folder

```txt
bookvault-api/
├── src/
│   ├── config/
│   │   └── corsOptions.js
│   └── app.js
├── .env
└── .env.example
```

Install package: `npm install cors`

## Langkah Pengerjaan

1. **Langkah 1 — Tambahkan `CORS_ORIGINS` di `.env`**: Contoh `CORS_ORIGINS=http://localhost:5173,http://localhost:3000`.
2. **Langkah 2 — Buat `src/config/corsOptions.js`**:
   - Parse `process.env.CORS_ORIGINS` menjadi array yang sudah di-`.trim()`.
   - Pada callback `origin(requestOrigin, cb)`: izinkan jika `!requestOrigin` (request server-to-server / Postman / curl) atau `allowedOrigins.includes(requestOrigin)`. Jika tidak cocok, panggil `cb(new AppError("Origin not allowed by CORS", 403))`.
   - Set `methods: ["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"]` dan `credentials: true`.
3. **Langkah 3 — Pasang di `src/app.js`**: Panggil `app.use(cors(corsOptions))` sebelum router API.

## Spesifikasi Teknis & Contoh Input / Output

| Header `Origin` pada Request | Hasil yang Diharapkan |
| --- | --- |
| `http://localhost:5173` | `200 OK` + Header `Access-Control-Allow-Origin: http://localhost:5173` |
| `https://evil-site.example` | `403 Forbidden` `{ "message": "Origin not allowed by CORS" }` |
| *(Tanpa header `Origin`)* | `200 OK` (Postman / curl tetap berfungsi) |

## Panduan Pengujian Mandiri

Simulasikan request browser di Postman dengan menambahkan header manual `Origin`:

1. Set header `Origin: http://localhost:5173` pada `GET /api/books` → cek tab **Headers** response, pastikan `Access-Control-Allow-Origin` muncul.
2. Set header `Origin: https://attacker.com` → pastikan ditolak `403`.

## Checklist Pengumpulan

- [ ] Daftar origin dibaca dinamis dari `CORS_ORIGINS` di `.env`
- [ ] Origin tidak terdaftar ditolak dengan `403` JSON yang bersih
- [ ] Request tanpa header `Origin` (Postman) tetap berjalan normal

---

[← Kembali ke Daftar Assignment](../README.md)
