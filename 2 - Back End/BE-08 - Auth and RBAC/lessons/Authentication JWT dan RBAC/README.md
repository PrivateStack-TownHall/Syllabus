# Authentication (JWT + bcrypt) & Role-Based Access Control

## Tujuan Pembelajaran

- Memahami perbedaan **Authentication** (verifikasi identitas) dan **Authorization / RBAC** (kontrol hak akses)
- Mampu menerapkan password hashing aman menggunakan `bcrypt` serta penerbitan & verifikasi token dengan `jsonwebtoken` (JWT)
- Mampu membangun middleware `authenticate`, `authorize(...roles)`, serta proteksi kepemilikan data (*ownership check* / anti-IDOR)

## Gambaran & Alur Konsep

Hampir seluruh aplikasi produksi membedakan siapa yang boleh membaca data publik, siapa yang sudah masuk (*authenticated*), dan siapa yang memiliki wewenang khusus (*admin / organizer*). Di REST API *stateless*, standar yang paling umum adalah kombinasi **`bcrypt`** untuk menyimpan hash password dan **JWT (*JSON Web Token*)** untuk membawa identitas terverifikasi di setiap request.

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Express API
    participant DB as PostgreSQL
    C->>API: POST /api/auth/login { email, password }
    API->>DB: User.findOne({ where: { email } })
    API->>API: bcrypt.compare(password, user.password)
    API-->>C: 200 OK { accessToken }
    C->>API: DELETE /api/books/10 (Authorization: Bearer token)
    API->>API: authenticate -> jwt.verify -> req.user
    API->>API: authorize("admin") -> cek req.user.role
    API-->>C: 200 OK / 403 Forbidden
```

## Pembahasan Materi Inti

### 1. Password Hashing dengan `bcrypt` (Bukan Enkripsi!)

Hashing bersifat **satu arah** (*one-way*). Sekalipun database bocor, penyerang tidak bisa membalikkan hash `bcrypt` kembali ke password asli karena setiap hash sudah disertai *random salt* unik.

- Saat **Register / Change Password**: `const hash = await bcrypt.hash(plainPassword, 10);`
- Saat **Login**: `const match = await bcrypt.compare(plainPassword, user.password);`

### 2. Anatomi JWT & HTTP Status `401` vs `403`

JWT terdiri dari 3 bagian dipisahkan titik (`Header.Payload.Signature`). Payload **hanya di-encode Base64Url (bukan dienkripsi!)**, sehingga jangan pernah menaruh password atau data rahasia di dalam payload JWT!

| Kondisi | HTTP Status | Arti |
| --- | --- | --- |
| Header `Authorization` kosong, format bukan `Bearer ...`, atau token expired/palsu | `401 Unauthorized` | Identitas pengguna belum terverifikasi |
| Token valid, tetapi `req.user.role` tidak diizinkan atau bukan pemilik data | `403 Forbidden` | Identitas diketahui, tetapi tidak punya izin akses |

### 3. Role-Based Access Control (RBAC) vs Ownership Check (Anti-IDOR)

RBAC memeriksa *peran* secara umum (mis. hanya `admin` yang boleh menambah buku). Namun untuk data pribadi seperti pinjaman atau pesanan, dua pengguna sama-sama memiliki role `member` — di sinilah wajib ada **Ownership Check** (`loan.userId === req.user.id || req.user.role === "admin"`) agar Member A tidak bisa mengintip atau membatalkan pinjaman milik Member B (*Insecure Direct Object Reference / IDOR*).

## Contoh Implementasi Lengkap

```js
// src/middlewares/auth.js
const jwt = require("jsonwebtoken");
const AppError = require("../utils/AppError");

exports.authenticate = (req, _res, next) => {
  const header = req.headers.authorization;
  if (!header || !header.startsWith("Bearer ")) {
    return next(new AppError("Authentication token is required", 401));
  }

  const token = header.slice(7).trim();
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = { id: decoded.id, email: decoded.email, role: decoded.role };
    next();
  } catch {
    next(new AppError("Invalid or expired authentication token", 401));
  }
};

exports.authorize = (...allowedRoles) => (req, _res, next) => {
  if (!req.user) {
    return next(new AppError("Authentication token is required", 401));
  }
  if (!allowedRoles.includes(req.user.role)) {
    return next(new AppError("You do not have permission to perform this action", 403));
  }
  next();
};
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Menerima `role` langsung dari `req.body` saat registrasi publik**: celah fatal karena siapa pun bisa mendaftar sebagai `"role": "admin"`! Selalu kunci `role: "member"` di endpoint registrasi publik.
- **Field `password` ikut terkirim di JSON response**: pasang `defaultScope: { attributes: { exclude: ["password"] } }` pada model `User` dan buat `scopes: { withPassword: { attributes: {} } }` khusus untuk proses login.
- **Pesan login terlalu spesifik** (*"Email tidak terdaftar"* vs *"Password salah"*): gunakan satu pesan seragam `"Invalid email or password"` (`401`) untuk mencegah *user enumeration*.

## Checklist Pemahaman

- [ ] Password selalu di-hash dengan `bcrypt` dan tidak pernah muncul di JSON response
- [ ] `JWT_SECRET` disimpan di `.env` (minimal 32 karakter acak)
- [ ] Membedakan penggunaan `401 Unauthorized`, `403 Forbidden`, dan pengecekan kepemilikan resource

---

[← Kembali ke Daftar Lessons](../README.md)
