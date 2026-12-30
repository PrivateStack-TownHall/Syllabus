# Assignment 1 - Upload Poster Event dengan Multer dan Validasi

## Gambaran Tugas

Tambahkan fitur unggah gambar poster pada setiap acara di **KarcisKu API** menggunakan **Multer** agar halaman katalog acara memiliki visual menarik. Hanya organizer pemilik event (atau `admin`) yang berhak mengganti poster acaranya.

## Prasyarat & Struktur Folder

```txt
karcisku-api/
├── uploads/posters/
└── src/
    ├── middlewares/upload.js
    ├── controllers/organizerEvent.controller.js
    └── routes/event.routes.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Konfigurasi Multer Poster**: Siapkan penyimpanan `uploads/posters/` dengan nama file acak unik, filter hanya `image/jpeg`, `image/png`, dan `image/webp`, serta batas ukuran **2 MB**.
2. **Langkah 2 — Buat Endpoint `PATCH /api/events/:id/poster`**:
   - Terproteksi `authenticate`, `authorize("organizer", "admin")`, dan `uploadSingleImage("poster")`.
   - Verifikasi kepemilikan event; jika event `404` atau `403` (bukan pemilik), **hapus segera file baru yang terlanjur disimpan Multer** sebelum melempar error!
   - Hapus file poster lama jika sebelumnya event sudah memiliki `posterUrl`, lalu simpan path `/uploads/posters/<filename>`.
3. **Langkah 3 — Static Serving**: Pastikan `/uploads` disajikan lewat `express.static` dan kompatibel dengan `helmet`.

## Spesifikasi Teknis & Contoh Input / Output

Contoh Response `PATCH /api/events/6/poster` (`200 OK`):

```json
{
  "message": "Event poster uploaded",
  "data": {
    "id": 6,
    "title": "JavaScript Conf Indonesia 2027",
    "posterUrl": "/uploads/posters/1735461000000-9f8e7d6c.webp"
  }
}
```

## Panduan Pengujian Mandiri

1. Upload poster menggunakan akun pemilik event → sukses `200` dan URL poster bisa dibuka di browser.
2. Coba upload poster ke event yang sama menggunakan akun organizer lain → wajib ditolak `403` dan pastikan file ilegal tersebut **tidak tertinggal** di folder `uploads/posters/`.

## Checklist Pengumpulan

- [ ] Validasi tipe gambar, batas 2 MB, dan penamaan acak aktif
- [ ] Pengecekan kepemilikan menghapus file orphan bila ditolak `403` atau `404`
- [ ] Poster lama dibersihkan saat diganti poster baru

---

[← Kembali ke Daftar Assignment](../README.md)
