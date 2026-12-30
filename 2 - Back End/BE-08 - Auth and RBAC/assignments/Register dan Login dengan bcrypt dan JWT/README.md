# Assignment 1 - Register dan Login dengan bcrypt dan JWT

## Gambaran Tugas

Tambahkan sistem pendaftaran pengguna (**Register**) dan masuk (**Login**) yang aman pada REST API-mu menggunakan `bcrypt` untuk password hashing dan `jsonwebtoken` untuk menerbitkan *access token* JWT.

## Prasyarat & Struktur Folder

```txt
bookvault-api/
├── migrations/
│   └── 07-create-users.js
├── models/
│   └── user.js
└── src/
    ├── controllers/
    │   └── auth.controller.js
    └── routes/
        └── auth.routes.js
```

Install package tambahan:

```bash
npm install bcrypt jsonwebtoken
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Migration & Model `User`**:
   - Kolom: `id (PK)`, `name (STRING, NOT NULL)`, `email (STRING, NOT NULL, UNIQUE)`, `password (STRING, NOT NULL)`, `role (ENUM: "admin", "member", default "member")`.
   - Pada `models/user.js`, atur `defaultScope` yang mengecualikan `password`, dan `scopes.withPassword` yang menyertakan seluruh atribut.
2. **Langkah 2 — Konfigurasi `.env`**: Tambahkan `JWT_SECRET` dan `JWT_EXPIRES_IN=1d` pada `.env` serta `.env.example`.
3. **Langkah 3 — Implementasikan `POST /api/auth/register`**:
   - Validasi `name` (min 2 karakter), `email` (format email valid, simpan dalam huruf kecil `.toLowerCase()`), dan `password` (minimal 8 karakter).
   - Cek duplikasi email (`409 Conflict`).
   - Hash password dengan `await bcrypt.hash(password, 10)`.
   - Paksa `role: "member"` (abaikan `req.body.role` jika dikirim client!).
   - Kembalikan `201 Created` berisi profil user tanpa `password`.
4. **Langkah 4 — Implementasikan `POST /api/auth/login`**:
   - Cari user via `User.scope("withPassword").findOne({ where: { email: email.toLowerCase() } })`.
   - Jika tidak ditemukan atau `!(await bcrypt.compare(password, user.password))`, kembalikan `401` `{ message: "Invalid email or password" }`.
   - Buat token dengan `jwt.sign({ id: user.id, email: user.email, role: user.role }, process.env.JWT_SECRET, { expiresIn: process.env.JWT_EXPIRES_IN })` dan kembalikan `200 OK`.

## Spesifikasi Teknis & Contoh Input / Output

Contoh Response `POST /api/auth/login` (`200 OK`):

```json
{
  "message": "Login successful",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": 2,
      "name": "Andi Pratama",
      "email": "andi@example.com",
      "role": "member"
    }
  }
}
```

## Panduan Pengujian Mandiri

1. Register user baru dengan mencoba menyelipkan `"role": "admin"` di body JSON — pastikan user yang terbuat tetap ber-role `"member"` dan field `password` tidak tampil di response.
2. Cek tabel `Users` di pgAdmin — pastikan kolom `password` diawali `$2b$10$...`.
3. Uji login dengan password benar (`200` + token) dan password salah (`401`).

## Checklist Pengumpulan

- [ ] Password tersimpan sebagai hash `bcrypt` dan tidak pernah bocor ke response JSON
- [ ] Registrasi publik mengunci `role` ke `"member"`
- [ ] Login membalas `401` dengan pesan seragam saat email/password keliru

---

[← Kembali ke Daftar Assignment](../README.md)
