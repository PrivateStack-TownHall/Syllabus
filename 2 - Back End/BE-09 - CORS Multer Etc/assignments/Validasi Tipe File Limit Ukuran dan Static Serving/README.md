# Assignment 3 - Validasi Tipe File Limit Ukuran dan Static Serving

## Gambaran Tugas

Perketat endpoint upload gambar agar hanya menerima format gambar yang aman (`JPEG`, `PNG`, `WebP`) dengan ukuran maksimal **2 MB**, tangani error Multer secara ramah di `errorHandler.js`, dan sajikan folder `uploads/` agar URL `coverUrl` dapat langsung dibuka di browser.

## Prasyarat & Struktur Folder

```txt
bookvault-api/src/
├── app.js
├── middlewares/
│   ├── upload.js
│   └── errorHandler.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Pasang `fileFilter` & `limits` di `upload.js`**:
   - Batasi `limits: { fileSize: 2 * 1024 * 1024, files: 1 }`.
   - Tolak semua `file.mimetype` di luar `image/jpeg`, `image/png`, dan `image/webp` menggunakan `cb(new AppError("Only JPEG, PNG, and WebP images are allowed", 400))`.
2. **Langkah 2 — Tangani `MulterError` di `errorHandler.js`**:
   - `LIMIT_FILE_SIZE` → `400` `{ message: "File size exceeds the 2 MB limit" }`.
   - `LIMIT_UNEXPECTED_FILE` → `400` `{ message: "Unexpected upload field name" }`.
3. **Langkah 3 — Sajikan File Statis di `src/app.js`**:
   - Tambahkan `app.use("/uploads", express.static(path.join(process.cwd(), "uploads")))`.

## Spesifikasi Teknis & Contoh Input / Output

| Kasus Uji Upload | Status yang Diharapkan | Contoh Pesan |
| --- | --- | --- |
| Gambar `.png` ukuran `300 KB` | `200 OK` | `"Book cover updated"` |
| File dokumen `.pdf` / script `.js` | `400 Bad Request` | `"Only JPEG, PNG, and WebP images are allowed"` |
| Gambar resolusi tinggi `> 2 MB` | `400 Bad Request` | `"File size exceeds the 2 MB limit"` |
| Nama field salah (`image` bukan `cover`) | `400 Bad Request` | `"Unexpected upload field name"` |

## Panduan Pengujian Mandiri

1. Uji ketiga kasus negatif di tabel atas melalui Postman dan pastikan tidak ada satu pun yang membalas `500`.
2. Salin nilai `coverUrl` dari response sukses, lalu buka `http://localhost:3000/uploads/covers/<nama_file>` langsung di tab browser — gambar harus tampil.

## Checklist Pengumpulan

- [ ] Filter MIME dan batas 2 MB aktif pada konfigurasi Multer
- [ ] Seluruh kode `MulterError` diterjemahkan ke status `400` yang informatif
- [ ] Gambar yang diunggah dapat diakses melalui `GET /uploads/...` di browser

---

[← Kembali ke Daftar Assignment](../README.md)
