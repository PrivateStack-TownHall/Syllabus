# Assignment 4 - Verifikasi Production Health Check CORS dan Dokumentasi

## Gambaran Tugas

Deployment belum selesai sebelum seluruh alur diuji di URL production dan didokumentasikan agar siap dipakai oleh developer Front End. Pada tugas ini kamu akan melakukan *smoke test* menyeluruh di Postman terhadap URL Render serta menyusun dokumentasi API yang rapi di `README.md`.

## Prasyarat & Struktur Folder

```txt
bookvault-api/
├── postman/
│   └── BookVault.postman_collection.json
└── README.md
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Environment Postman `Production`**: Buat variabel `{{baseUrl}} = https://<nama-service>.onrender.com/api` dan `{{token}}`.
2. **Langkah 2 — Jalankan End-to-End Smoke Test**:
   - `GET {{baseUrl}}/health` → `200`
   - `POST {{baseUrl}}/auth/register` & `POST {{baseUrl}}/auth/login` → simpan JWT
   - `POST {{baseUrl}}/books` menggunakan akun `admin` → `201`
   - `GET {{baseUrl}}/books?page=1&limit=5&search=...` → `200`
   - `POST {{baseUrl}}/loans` & `PATCH {{baseUrl}}/loans/:id/return` → verifikasi stok berubah atomik
   - Uji header `Origin` untuk memastikan CORS mengizinkan origin terdaftar dan menolak origin asing
   - Uji 1 error sengaja (mis. JSON rusak / route 404) dan pastikan **tidak ada** `stack` trace internal yang bocor di production.
3. **Langkah 3 — Ekspor Postman Collection & Lengkapi `README.md`**:
   - Simpan Postman Collection ke `postman/BookVault.postman_collection.json` (pastikan token rahasia dikosongkan sebelum disimpan!).
   - Tulis dokumentasi lengkap di `README.md`: Live Base URL, cara setup lokal, variabel `.env`, dan tabel ringkasan seluruh endpoint.

## Spesifikasi Teknis & Contoh Input / Output

Bagian wajib di `README.md`:

1. **Live Production URL** (`https://...onrender.com/api/health`)
2. **Tech Stack & Fitur Keamanan**
3. **Panduan Menjalankan di Lokal** (`git clone`, `npm install`, `.env`, `db:migrate`, `db:seed:all`, `npm run dev`)
4. **Ringkasan Endpoint API** (Method, Path, Auth/Role, Deskripsi)

## Panduan Pengujian Mandiri

1. Mintalah rekan sekelas (atau buka mode Incognito) mengakses Live URL `/api/books` untuk memastikan URL benar-benar publik.
2. Periksa file `BookVault.postman_collection.json` di text editor untuk memastikan tidak ada password/token asli yang ikut tersimpan.

## Checklist Pengumpulan

- [ ] Seluruh operasi Auth, RBAC, CRUD, Pagination, dan Transaction lulus smoke test di URL Render
- [ ] Response error di production bersih tanpa membocorkan stack trace
- [ ] `README.md` dan file Postman Collection lengkap dan bebas dari secret

---

[← Kembali ke Daftar Assignment](../README.md)
