# Assignment 4 - Resource Ownership Check dan Change Password

## Gambaran Tugas

Sempurnakan keamanan aplikasi dengan mencegah celah **IDOR (*Insecure Direct Object Reference*)** pada data peminjaman buku serta menyediakan fitur **Ubah Password** yang memverifikasi password lama terlebih dahulu.

## Prasyarat & Struktur Folder

```txt
bookvault-api/
├── migrations/
│   └── 08-add-user-id-to-loans.js
└── src/
    ├── controllers/
    │   ├── auth.controller.js
    │   └── loan.controller.js
    └── routes/
        ├── auth.routes.js
        └── loan.routes.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Kaitkan `Loans` dengan `Users`**:
   - Buat migration menambahkan kolom `userId` (FK ke `Users.id`, `onDelete: "RESTRICT"`) pada tabel `Loans`.
   - Saat `POST /api/loans`, ambil `userId` langsung dari `req.user.id` (bukan dari `req.body`!).
2. **Langkah 2 — Terapkan Ownership Check di `loan.controller.js`**:
   - `GET /api/loans`: jika `req.user.role === "admin"`, tampilkan semua pinjaman; jika `"member"`, filter otomatis `where: { userId: req.user.id }`.
   - `GET /api/loans/:id` dan `PATCH /api/loans/:id/return`: izinkan hanya jika `loan.userId === req.user.id || req.user.role === "admin"`. Jika bukan pemilik dan bukan admin, tolak dengan `403 Forbidden`.
3. **Langkah 3 — Buat `PATCH /api/auth/change-password`**:
   - Terproteksi `authenticate`, menerima `{ currentPassword, newPassword }`.
   - Validasi `newPassword` minimal 8 karakter dan berbeda dari `currentPassword`.
   - Verifikasi `currentPassword` memakai `bcrypt.compare` terhadap user di DB (`scope("withPassword")`); jika salah, balas `401` `{ message: "Current password is incorrect" }`.
   - Simpan hash password baru dan balas `200 OK`.

## Spesifikasi Teknis & Contoh Input / Output

Contoh Request `PATCH /api/auth/change-password`:

```json
{
  "currentPassword": "OldPassword123",
  "newPassword": "NewSecurePassword456"
}
```

## Panduan Pengujian Mandiri

1. Buat 2 akun member (Member A dan Member B).
2. Member A meminjam buku (`POST /api/loans` → mis. `loan.id = 5`).
3. Login sebagai Member B, lalu akses `GET /api/loans/5` dan `PATCH /api/loans/5/return` → keduanya wajib ditolak `403 Forbidden`.
4. Login sebagai `admin`, akses `GET /api/loans/5` → berhasil `200 OK`.
5. Uji `PATCH /api/auth/change-password`, lalu coba login dengan password lama (`401`) dan password baru (`200`).

## Checklist Pengumpulan

- [ ] `userId` pada peminjaman diisi otomatis dari `req.user.id`
- [ ] Member tidak dapat melihat atau mengembalikan pinjaman milik member lain (`403`)
- [ ] Fitur `change-password` memvalidasi password lama dan meng-hash password baru

---

[← Kembali ke Daftar Assignment](../README.md)
