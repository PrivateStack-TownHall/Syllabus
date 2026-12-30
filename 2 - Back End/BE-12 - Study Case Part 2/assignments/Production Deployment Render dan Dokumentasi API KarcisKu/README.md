# Assignment 4 - Production Deployment Render dan Dokumentasi API KarcisKu

## Gambaran Tugas

Inilah tahap penutup program Back End: publikasikan **KarcisKu Event Ticketing REST API** secara live ke cloud **Render** lengkap dengan Managed PostgreSQL, keamanan HTTP penuh, Postman Collection siap uji, dan dokumentasi `README.md` berstandar portofolio profesional.

## Prasyarat & Struktur Folder

```txt
karcisku-api/
├── config/config.js
├── docs/erd.md
├── postman/
│   └── KarcisKu.postman_collection.json
├── src/
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

## Langkah Pengerjaan

1. **Langkah 1 — Final Security & Production Audit**:
   - Pastikan `helmet`, `cors` allowlist, `authLimiter`, `apiLimiter`, `app.set("trust proxy", 1)`, dan `GET /api/health` terpasang rapi.
   - Pastikan `errorHandler` menyembunyikan detail internal pada `NODE_ENV=production`.
2. **Langkah 2 — Deploy ke Render**:
   - Buat database PostgreSQL `karcisku-db` dan Web Service `karcisku-api` di region Singapore.
   - Jalankan migration dan seeder akun demo (`admin`, `organizer`, `customer`) beserta contoh event `published`.
3. **Langkah 3 — Smoke Test End-to-End di URL Production**:
   - Uji seluruh alur dari Register/Login → Create Event + Ticket Tiers + Upload Poster → Public Explore Filter/Pagination → Customer Checkout Order → Cancel Order → Organizer Sales Summary.
4. **Langkah 4 — Tulis Dokumentasi Portofolio di `README.md`**:
   - Deskripsi proyek & **Live Base URL** Render
   - Diagram ERD Mermaid
   - Cara instalasi & menjalankan secara lokal
   - Tabel lengkap seluruh API Endpoints beserta contoh request/response utama
   - Kredensial akun demo seeder (`admin`, `organizer`, `customer`) agar mentor dapat langsung menguji.

## Spesifikasi Teknis & Contoh Input / Output

Checklist uji wajib di URL `https://<karcisku-app>.onrender.com`:

| Endpoint Uji | Status |
| --- | :---: |
| `GET /api/health` | `200 OK` |
| `GET /api/events?page=1&limit=5` | `200 OK` |
| `POST /api/auth/login` | `200 OK` |
| `POST /api/orders` | `201 Created` |
| `GET /api/organizer/summary` | `200 OK` |

## Panduan Pengujian Mandiri

1. Ekspor Postman Collection ke `postman/KarcisKu.postman_collection.json` menggunakan variabel `{{baseUrl}}` yang mengarah ke URL Render-mu, lalu jalankan seluruh folder request dari awal sampai akhir.
2. Periksa kembali repository GitHub-mu untuk memastikan tidak ada `.env` atau token rahasia yang ikut terunggah.

## Checklist Pengumpulan

- [ ] URL live Render aktif dan terhubung ke Managed PostgreSQL
- [ ] Seluruh fitur KarcisKu Part 1 & Part 2 berjalan tanpa error di production
- [ ] `README.md`, ERD, dan Postman Collection terdokumentasi lengkap

---

[← Kembali ke Daftar Assignment](../README.md)
