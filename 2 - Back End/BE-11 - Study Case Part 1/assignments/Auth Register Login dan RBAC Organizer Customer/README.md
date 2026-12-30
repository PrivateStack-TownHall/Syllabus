# Assignment 2 - Auth Register Login dan RBAC Organizer Customer

## Gambaran Tugas

Implementasikan autentikasi JWT dan otorisasi 3 role pada **KarcisKu API** lengkap dengan pembatasan percobaan login (*rate limiting*). Berbeda dengan sistem biasa, registrasi KarcisKu mengizinkan pendaftar memilih mendaftar sebagai pembeli tiket (`customer`) atau penyelenggara acara (`organizer`), namun tetap menolak keras pendaftaran sebagai `admin`.

## Prasyarat & Struktur Folder

```txt
karcisku-api/src/
├── controllers/
│   └── auth.controller.js
├── middlewares/
│   ├── authenticate.js
│   ├── authorize.js
│   └── rateLimiters.js
└── routes/
    └── auth.routes.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Implementasikan `POST /api/auth/register`**:
   - Terima `{ name, email, password, role }`.
   - Jika `role` tidak dikirim, default ke `"customer"`.
   - Jika `role` dikirim selain `"customer"` atau `"organizer"` (mis. `"admin"`), tolak dengan `400 Bad Request` `{ message: "Role must be either customer or organizer" }`!
   - Hash password dengan `bcrypt` dan kembalikan `201 Created` tanpa field `password`.
2. **Langkah 2 — Implementasikan `POST /api/auth/login` + Rate Limiter**:
   - Pasang `authLimiter` (maks 10 request / 15 menit).
   - Verifikasi email & password, lalu terbitkan JWT berisi `{ id, email, role }`.
3. **Langkah 3 — Implementasikan `GET /api/auth/me`**:
   - Terproteksi `authenticate`, mengembalikan profil user aktif.

## Spesifikasi Teknis & Contoh Input / Output

| Endpoint | Method | Role | Status Sukses / Gagal |
| --- | --- | --- | --- |
| `/api/auth/register` | `POST` | Public (`customer` / `organizer`) | `201 / 400 / 409` |
| `/api/auth/login` | `POST` | Public (Rate-limited) | `200 / 401 / 429` |
| `/api/auth/me` | `GET` | Authenticated | `200 / 401` |

## Panduan Pengujian Mandiri

1. Coba register dengan `"role": "admin"` → wajib ditolak `400`.
2. Register 1 akun `organizer` dan 1 akun `customer` → login keduanya dan verifikasi `GET /api/auth/me` mengembalikan role yang sesuai.

## Checklist Pengumpulan

- [ ] Registrasi mendukung `customer` & `organizer` tetapi memblokir `admin`
- [ ] Password tersembunyi lewat `defaultScope` di seluruh endpoint
- [ ] `authLimiter`, `authenticate`, dan `authorize` berfungsi sesuai spesifikasi

---

[← Kembali ke Daftar Assignment](../README.md)
