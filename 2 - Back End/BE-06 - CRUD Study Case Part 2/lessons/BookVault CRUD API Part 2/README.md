# Study Case: BookVault Library API (Part 2)

## Tujuan Pembelajaran

- Mampu melengkapi siklus CRUD (**Update** `PUT`/`PATCH` & **Delete** / *Soft Delete* `paranoid: true`) pada BookVault API
- Mampu merancang `AppError` class dan *Centralized Error Handler* yang bersih tanpa duplikasi kode di controller
- Mampu menerapkan **Sequelize Managed Transaction** dengan *row-level locking* pada alur peminjaman dan pengembalian buku

## Gambaran & Alur Konsep

Di **Part 2** ini kita menuntaskan **BookVault Library API** hingga siap produksi: menambahkan fitur pembaruan buku, penghapusan aman berbasis **Soft Delete**, arsitektur error terpusat dengan `AppError`, serta fitur transaksi peminjaman buku (`Loans`) yang menjamin stok buku tidak pernah meleset ataupun bernilai negatif.

```mermaid
flowchart TD
    REQ["POST /api/loans (bookId, borrowerName)"] --> TX["Start Managed Transaction (t)"]
    TX --> LK["Book.findByPk(bookId, { transaction: t, lock: t.LOCK.UPDATE })"]
    LK --> CHK{"Buku ada & stock >= 1?"}
    CHK -- "Tidak" --> RB["Throw AppError -> Auto Rollback"]
    CHK -- "Ya" --> DEC["book.decrement('stock', { by: 1, transaction: t })"]
    DEC --> INS["Loan.create({ ... }, { transaction: t })"]
    INS --> CMT["Auto Commit -> 201 Created"]
```

## Pembahasan Materi Inti

### 1. `PUT` vs `PATCH`

- **`PUT /api/books/:id`** dipakai untuk memperbarui data buku secara menyeluruh (form Edit Buku lengkap termasuk mengganti `categoryIds`).
- **`PATCH /api/books/:id/stock`** dipakai untuk perubahan spesifik sebagian field (mis. penyesuaian stok gudang `{ delta: +5 }` atau `{ stock: 12 }`) tanpa perlu mengirim ulang judul, ISBN, dan ringkasan.

### 2. Soft Delete (`paranoid: true`)

Di sistem nyata, menghapus baris buku secara permanen (*hard delete*) akan merusak laporan histori peminjaman lama. Dengan menambahkan kolom `deletedAt` (`DATE`, nullable) dan mengaktifkan `paranoid: true` di Model Sequelize:

- `await book.destroy()` hanya mengisi `deletedAt = NOW()` (bukan `DELETE FROM`).
- `Book.findAll()` otomatis menyaring `WHERE "deletedAt" IS NULL`.
- Buku dapat dipulihkan kapan saja dengan `await Book.restore({ where: { id } })`.

### 3. Transaksi Atomik & Row Locking (`LOCK.UPDATE`)

Ketika dua orang meminjam buku terakhir yang `stock = 1` di detik yang bersamaan, pengecekan `if (book.stock < 1)` biasa tanpa kunci transaksi akan meloloskan keduanya (*race condition* → stok menjadi `-1`). Membungkus operasi di dalam `sequelize.transaction` disertai `lock: t.LOCK.UPDATE` (`SELECT ... FOR UPDATE` di PostgreSQL) memaksa transaksi kedua mengantre sampai transaksi pertama selesai!

## Contoh Implementasi Lengkap

```js
// src/utils/AppError.js
class AppError extends Error {
  constructor(message, statusCode = 500, errors = null) {
    super(message);
    this.statusCode = statusCode;
    this.errors = errors;
  }
}
module.exports = AppError;
```

```js
// src/controllers/loan.controller.js
const { sequelize, Book, Loan } = require("../../models");
const AppError = require("../utils/AppError");

exports.borrowBook = async (req, res, next) => {
  try {
    const { bookId, borrowerName, dueDate } = req.body;

    const loan = await sequelize.transaction(async (t) => {
      const book = await Book.findByPk(bookId, {
        transaction: t,
        lock: t.LOCK.UPDATE,
      });

      if (!book) throw new AppError("Book not found", 404);
      if (book.stock < 1) throw new AppError("Book is currently out of stock", 400);

      await book.decrement("stock", { by: 1, transaction: t });

      return Loan.create(
        {
          bookId: book.id,
          borrowerName: borrowerName.trim(),
          dueDate,
          status: "borrowed",
          borrowedAt: new Date(),
        },
        { transaction: t },
      );
    });

    res.status(201).json({ message: "Loan recorded", data: loan });
  } catch (err) {
    next(err);
  }
};
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Lupa meneruskan `{ transaction: t }` ke salah satu query**: query tersebut berjalan di luar transaksi sehingga tidak ikut ter-*rollback* saat gagal!
- **Memanggil `Book.update(..., { where: { id } })` tanpa mengecek jumlah baris terpengaruh**: jika ID tidak ada, Sequelize tidak melempar error, hanya mengembalikan `[0]`. Lebih bersih ambil instance via `findByPk` dulu → cek `404` → panggil `await book.update(...)`.
- **Menampilkan `err.stack` ke publik di production**: selalu sembunyikan detail internal ketika `process.env.NODE_ENV === "production"`.

## Checklist Pemahaman

- [ ] Dapat menjelaskan kapan memakai `PUT` vs `PATCH` dan Hard Delete vs Soft Delete
- [ ] Seluruh controller menggunakan `AppError` + `next(err)` yang bersih
- [ ] Semua query di dalam `sequelize.transaction` selalu menyertakan `{ transaction: t }`

---

[← Kembali ke Daftar Lessons](../README.md)
