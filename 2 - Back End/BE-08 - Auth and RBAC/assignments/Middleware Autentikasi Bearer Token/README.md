# Assignment 2 - Middleware Autentikasi Bearer Token

## Gambaran Tugas

Setelah pengguna mendapatkan JWT dari endpoint login, server membutuhkan gerbang verifikasi untuk memeriksa keaslian token di setiap request terproteksi. Kamu akan membuat middleware `authenticate` dan endpoint profil `GET /api/auth/me`.

## Prasyarat & Struktur Folder

```txt
bookvault-api/src/
├── middlewares/
│   └── authenticate.js
├── controllers/
│   └── auth.controller.js
└── routes/
    └── auth.routes.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat `src/middlewares/authenticate.js`**:
   - Baca `req.headers.authorization`.
   - Jika tidak ada atau tidak diawali `"Bearer "`, lempar `new AppError("Authentication required", 401)`.
   - Ekstrak token setelah spasi, lalu verifikasi memakai `jwt.verify(token, process.env.JWT_SECRET)`.
   - Cek apakah user masih terdaftar di database (`await User.findByPk(decoded.id)`); jika akun sudah dihapus, tolak dengan `401`.
   - Simpan `req.user = user` lalu panggil `next()`.
2. **Langkah 2 — Buat Endpoint `GET /api/auth/me`**:
   - Pasang middleware `authenticate`.
   - Kembalikan `200 OK` berisi objek `req.user` (`id`, `name`, `email`, `role`, `createdAt`).

## Spesifikasi Teknis & Contoh Input / Output

| Skenario Request | Header `Authorization` | Status | Pesan Error |
| --- | --- | --- | --- |
| Tanpa token | *(kosong)* | `401` | `"Authentication required"` |
| Skema salah | `Basic abc123` | `401` | `"Authentication required"` |
| Token dimodifikasi / expired | `Bearer token_rusak` | `401` | `"Invalid or expired token"` |
| Token valid | `Bearer <jwt_asli>` | `200` | Mengembalikan profil user aktif |

## Panduan Pengujian Mandiri

1. Di Postman, buka tab **Authorization**, pilih **Bearer Token**, dan tempel `accessToken` hasil login → panggil `GET /api/auth/me` (`200`).
2. Ubah 1 huruf terakhir pada token → panggil ulang dan pastikan ditolak `401`.
3. Kosongkan token → pastikan ditolak `401`.

## Checklist Pengumpulan

- [ ] Middleware `authenticate` memvalidasi skema `Bearer`, tanda tangan JWT, dan keberadaan user di DB
- [ ] Endpoint `GET /api/auth/me` mengembalikan profil user terkini tanpa field `password`
- [ ] Semua kegagalan verifikasi token konsisten mengembalikan `401 Unauthorized`

---

[← Kembali ke Daftar Assignment](../README.md)
