# Assignment 3 - Request Logger dan Validator Middleware

## Gambaran Tugas

Salah satu kekuatan terbesar Express.js adalah arsitektur **Middleware Pipeline**, di mana setiap HTTP request dapat melewati serangkaian fungsi pemroses sebelum menyentuh logika bisnis utama. Di aplikasi produksi, middleware digunakan untuk mencatat log aktivitas trafik, memvalidasi format payload dari client, mengecek autentikasi, hingga menangkap route yang tidak ditemukan.

Pada tugas ini, kamu akan memisahkan tanggung jawab (*separation of concerns*) dengan membuat custom middleware di folder tersendiri: **Request Logger Middleware** untuk mengukur waktu eksekusi tiap request, **Validator Middleware** untuk menolak input produk yang cacat sebelum masuk ke handler penyimpanan, serta **404 Fallback Middleware**.

## Prasyarat & Struktur Folder

Siapkan proyek Express baru dengan struktur modular berikut:

```bash
mkdir express-middlewares-lab
cd express-middlewares-lab
npm init -y
npm install express
npm install -D nodemon
```

Susun file dan direktori proyek seperti di bawah ini:

```txt
express-middlewares-lab/
├── .gitignore
├── index.js
├── middlewares/
│   ├── logger.js
│   ├── notFound.js
│   └── validateProduct.js
└── package.json
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Request Logger Middleware (`middlewares/logger.js`):**
   - Catat waktu awal saat request masuk menggunakan `const start = Date.now()`.
   - Pasang event listener `res.on("finish", () => { ... })` agar log tercetak tepat setelah response selesai dikirim ke client.
   - Hitung selisih durasi `const duration = Date.now() - start`, lalu cetak ke terminal dengan format: `[ISO_TIMESTAMP] METHOD ORIGINAL_URL -> STATUS_CODE (DURATIONms)`.
   - Jangan lupa memanggil `next()` di akhir fungsi middleware agar request tidak menggantung (*hang*).
2. **Langkah 2 — Buat Product Validator Middleware (`middlewares/validateProduct.js`):**
   - Baca `{ name, category, price, stock }` dari `req.body` (pastikan aman walau `req.body` kosong dengan `const body = req.body || {}`).
   - Kumpulkan seluruh pesan kesalahan ke dalam array `const errors = []`:
     - `name`: wajib bertipe `string` dan setelah `.trim()` memiliki panjang minimal 3 karakter.
     - `category`: wajib bertipe `string` dan tidak kosong setelah `.trim()`.
     - `price`: wajib bertipe `number` (bukan string angka) dan bernilai `> 0`.
     - `stock`: opsional, namun jika dikirim wajib bilangan bulat (`Number.isInteger(stock)`) dan `>= 0`.
   - Jika `errors.length > 0`, **wajib menggunakan `return`** saat memanggil `return res.status(400).json({ message: "Validation failed", errors })` agar eksekusi berhenti dan tidak memicu *double response*.
   - Jika tidak ada error, rapikan `req.body.name = name.trim()` lalu panggil `next()`.
3. **Langkah 3 — Buat 404 Fallback Middleware (`middlewares/notFound.js`):**
   Buat middleware `(req, res) => { res.status(404).json({ message: ... }); }` yang mencantumkan `req.method` dan `req.originalUrl`.
4. **Langkah 4 — Rangkai Urutan Middleware & Endpoint di `index.js`:**
   - Pasang `app.use(express.json())` dan `app.use(logger)` secara global di bagian atas sebelum route.
   - Siapkan array `products` in-memory, buat `GET /products` untuk melihat daftar produk, dan pasang `validateProduct` secara spesifik hanya pada route `POST /products`: `app.post("/products", validateProduct, (req, res) => { ... })` yang menyimpan produk baru dan membalas `201 Created`.
   - Pasang `app.use(notFound)` paling bawah setelah seluruh definisi route.

## Spesifikasi Teknis & Contoh Input / Output

| Method | Endpoint | Middleware Aktif | Status | Deskripsi |
| --- | --- | --- | --- | --- |
| `GET` | `/products` | `logger` | `200` | Mengambil seluruh daftar produk |
| `POST` | `/products` | `logger`, `validateProduct` | `201 / 400` | Menambahkan produk baru setelah lolos validasi |
| `ANY` | `/*` | `logger`, `notFound` | `404` | Menangani seluruh URL yang tidak terdaftar |

**Contoh Output Log di Terminal:**

```txt
[2026-03-15T09:10:01.120Z] GET /products -> 200 (3ms)
[2026-03-15T09:10:15.442Z] POST /products -> 400 (1ms)
[2026-03-15T09:10:28.890Z] POST /products -> 201 (2ms)
```

**Contoh Request Body Tidak Valid (`POST /products`):**

```json
{
  "name": "HP",
  "category": "",
  "price": -5000,
  "stock": -1
}
```

**Contoh Response Gagal Validasi (`400 Bad Request`):**

```json
{
  "message": "Validation failed",
  "errors": [
    "name must be a string with at least 3 characters",
    "category is required",
    "price must be a positive number greater than 0",
    "stock must be an integer greater than or equal to 0"
  ]
}
```

**Contoh Response Sukses (`201 Created`):**

```json
{
  "message": "Product created successfully",
  "data": {
    "id": 1,
    "name": "Mechanical Keyboard",
    "category": "electronics",
    "price": 650000,
    "stock": 10
  }
}
```

## Panduan Pengujian Mandiri

1. Jalankan `npm run dev`, lalu kirim `POST /products` dengan body kosong `{}` di Postman. Pastikan kamu menerima status `400 Bad Request` beserta daftar seluruh field wajib di dalam array `errors`, dan pastikan tidak muncul error `ERR_HTTP_HEADERS_SENT` di terminal.
2. Kirim `POST /products` dengan `"price": "650000"` (bertipe string). Pastikan validator menolaknya karena `price` wajib bertipe angka JSON murni.
3. Kirim `POST /products` dengan payload valid, pastikan status `201 Created` kembali, lalu cek `GET /products` untuk memastikan produk tersimpan.
4. Perhatikan jendela terminal dan pastikan setiap request (`200`, `201`, `400`, hingga `404`) tercatat lengkap beserta durasi milidetiknya.

## Checklist Pengumpulan

- [ ] Ketiga middleware (`logger.js`, `validateProduct.js`, `notFound.js`) dipisah rapi di dalam folder `middlewares/`
- [ ] Logger mencetak timestamp, HTTP method, URL, status code akhir, dan durasi dalam `ms`
- [ ] Validator mengumpulkan seluruh pesan kesalahan sekaligus ke dalam array `errors` dan mengembalikan `400`
- [ ] Tidak terjadi *double response* (`ERR_HTTP_HEADERS_SENT`) pada kondisi validasi gagal maupun sukses
- [ ] Urutan pemasangan middleware di `index.js` tepat (`express.json` → `logger` → routes → `notFound`)

---

[← Kembali ke Daftar Assignment](../README.md)
