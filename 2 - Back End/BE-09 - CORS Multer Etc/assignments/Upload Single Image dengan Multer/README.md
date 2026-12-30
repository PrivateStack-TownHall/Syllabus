# Assignment 2 - Upload Single Image dengan Multer

## Gambaran Tugas

Tambahkan fitur unggah gambar sampul buku (`coverUrl`) pada **BookVault API** menggunakan **Multer**. File disimpan dengan nama acak unik di folder `uploads/covers/` dan path-nya dicatat ke database PostgreSQL.

## Prasyarat & Struktur Folder

```txt
bookvault-api/
├── migrations/
│   └── 09-add-cover-url-to-books.js
├── uploads/
│   └── covers/
└── src/
    ├── middlewares/
    │   └── upload.js
    ├── controllers/
    │   └── book.controller.js
    └── routes/
        └── book.routes.js
```

Install package: `npm install multer`

## Langkah Pengerjaan

1. **Langkah 1 — Tambahkan Kolom `coverUrl`**: Buat migration untuk menambahkan kolom `coverUrl` (`STRING`, nullable) ke tabel `Books` dan perbarui `models/book.js`.
2. **Langkah 2 — Abaikan File Upload di Git**: Tambahkan `uploads/*` dan `!uploads/.gitkeep` ke `.gitignore`.
3. **Langkah 3 — Buat Middleware `upload.js`**: Gunakan `multer.diskStorage` yang otomatis membuat folder `uploads/covers/` dan memberi nama file `${Date.now()}-${randomHex}.${ext}`.
4. **Langkah 4 — Buat Endpoint `PATCH /api/books/:id/cover`**:
   - Terproteksi `authenticate` dan `authorize("admin")`.
   - Menerima field form-data bernama `cover`.
   - Jika `!req.file`, kembalikan `400` `{ message: "Cover image file is required" }`.
   - Jika buku tidak ditemukan (`404`), **hapus file yang terlanjur terunggah** dengan `await fs.promises.unlink(req.file.path)` sebelum melempar `404`.
   - Jika buku sebelumnya sudah punya `coverUrl` lama di disk, hapus file lama tersebut agar tidak menumpuk sampah, lalu simpan `/uploads/covers/${req.file.filename}`.

## Spesifikasi Teknis & Contoh Input / Output

Contoh Response `PATCH /api/books/1/cover` (`200 OK`):

```json
{
  "message": "Book cover updated",
  "data": {
    "id": 1,
    "title": "Clean Code",
    "coverUrl": "/uploads/covers/1735459200000-a1b2c3d4e5f6.jpg"
  }
}
```

## Panduan Pengujian Mandiri

1. Di Postman, pilih `PATCH http://localhost:3000/api/books/1/cover`, set Bearer Token `admin`, buka tab **Body → form-data**, isi key `cover` (ubah tipe key dari *Text* ke *File*), lalu pilih gambar `.jpg`.
2. Cek folder `uploads/covers/` — pastikan file muncul dengan nama acak.
3. Ulangi upload gambar kedua pada buku yang sama — pastikan gambar pertama terhapus otomatis dan digantikan gambar kedua.

## Checklist Pengumpulan

- [ ] Kolom `coverUrl` ditambahkan lewat migration dan `uploads/` masuk `.gitignore`
- [ ] Nama file di disk dibuat acak (tidak memakai `originalname` mentah)
- [ ] File orphan dibersihkan jika ID buku `404` atau saat sampul lama diganti

---

[← Kembali ke Daftar Assignment](../README.md)
