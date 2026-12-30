# Assignment 3 - Role-Based Access Control Middleware

## Gambaran Tugas

Tidak semua pengguna yang sudah login memiliki hak yang sama. Pada tugas ini kamu akan membuat middleware factory `authorize(...allowedRoles)` dan menerapkannya pada seluruh route **BookVault** sehingga hanya `admin` yang dapat mengubah master katalog buku, sementara `member` tetap dapat meminjam buku.

## Prasyarat & Struktur Folder

```txt
bookvault-api/
├── seeders/
│   └── 04-seed-users.js
└── src/
    ├── middlewares/
    │   ├── authenticate.js
    │   └── authorize.js
    └── routes/
        ├── book.routes.js
        ├── author.routes.js
        ├── category.routes.js
        └── loan.routes.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat `src/middlewares/authorize.js`**:
   - Menerima daftar role `(...allowedRoles)` dan mengembalikan fungsi middleware `(req, _res, next)`.
   - Jika `!req.user`, kembalikan `401`.
   - Jika `!allowedRoles.includes(req.user.role)`, kembalikan `403 Forbidden` `{ message: "Forbidden: insufficient permissions" }`.
2. **Langkah 2 — Buat Seeder Akun Demo**: Tambahkan `seeders/04-seed-users.js` yang membuat 1 akun `admin` (`admin@bookvault.test`) dan 1 akun `member` (`member@bookvault.test`) dengan password ter-hash `bcrypt`.
3. **Langkah 3 — Terapkan Matriks RBAC pada Seluruh Router**: Sesuaikan route sesuai tabel spesifikasi di bawah.

## Spesifikasi Teknis & Contoh Input / Output

| Kelompok Endpoint | Public (Tanpa Login) | `member` | `admin` |
| --- | :---: | :---: | :---: |
| `GET /api/books`, `GET /api/books/:id`, `GET /api/authors`, `GET /api/categories` | ✅ | ✅ | ✅ |
| `POST /api/loans` | ❌ (`401`) | ✅ | ✅ |
| `POST / PUT / PATCH / DELETE /api/books*` | ❌ (`401`) | ❌ (`403`) | ✅ |
| `GET /api/books/archived` & `PATCH /api/books/:id/restore` | ❌ (`401`) | ❌ (`403`) | ✅ |
| `POST / DELETE /api/authors*` & `/api/categories*` | ❌ (`401`) | ❌ (`403`) | ✅ |

## Panduan Pengujian Mandiri

1. Tanpa token, akses `GET /api/books` → harus tetap `200 OK`.
2. Login sebagai `member@bookvault.test`, lalu coba `POST /api/books` dan `DELETE /api/books/1` → keduanya wajib ditolak `403 Forbidden`.
3. Login sebagai `admin@bookvault.test`, lalu ulangi `POST /api/books` → wajib berhasil `201 Created`.

## Checklist Pengumpulan

- [ ] Middleware `authorize(...roles)` fleksibel untuk 1 maupun beberapa role sekaligus
- [ ] Seeder menyediakan akun demo `admin` dan `member` dengan password ter-hash
- [ ] Matriks akses publik, `member`, dan `admin` berjalan sesuai spesifikasi

---

[← Kembali ke Daftar Assignment](../README.md)
