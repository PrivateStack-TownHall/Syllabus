# Assignment 4 - Alur Peminjaman Buku dengan Sequelize Transaction

## Gambaran Tugas

Tuntaskan **BookVault Library API** dengan membangun fitur inti perpustakaan: **Peminjaman (`borrow`)** dan **Pengembalian (`return`)** buku. Karena setiap peminjaman harus mengubah dua tabel sekaligus (membuat catatan `Loans` dan mengurangi `Books.stock`), seluruh proses wajib dibungkus dalam **Sequelize Transaction** dengan penguncian baris (`LOCK.UPDATE`).

## Prasyarat & Struktur Folder

```txt
bookvault-api/
├── migrations/
│   └── 06-create-loans.js
├── models/
│   └── loan.js
└── src/
    ├── controllers/
    │   └── loan.controller.js
    └── routes/
        └── loan.routes.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Migration & Model `Loan`**:
   - Kolom: `id (PK)`, `bookId (FK -> Books.id, RESTRICT)`, `borrowerName (STRING, NOT NULL)`, `borrowerEmail (STRING, NOT NULL)`, `borrowedAt (DATE, NOT NULL)`, `dueDate (DATEONLY, NOT NULL)`, `returnedAt (DATE, nullable)`, `status (ENUM: "borrowed", "returned", default "borrowed")`.
   - Relasikan `Book.hasMany(Loan, { foreignKey: "bookId", as: "loans" })` dan `Loan.belongsTo(Book, { foreignKey: "bookId", as: "book" })`.
2. **Langkah 2 — Buat `POST /api/loans` (Pinjam Buku — Managed Transaction)**:
   - Validasi `bookId`, `borrowerName`, `borrowerEmail` (format email), dan `dueDate`.
   - Di dalam `sequelize.transaction(async (t) => { ... })`:
     - Ambil buku dengan `{ transaction: t, lock: t.LOCK.UPDATE }`.
     - Jika buku tidak ada → `throw new AppError("Book not found", 404)`.
     - Jika `book.stock < 1` → `throw new AppError("Book is out of stock", 400)`.
     - Kurangi stok: `await book.decrement("stock", { by: 1, transaction: t })`.
     - Buat record `Loan` dengan `{ transaction: t }`.
3. **Langkah 3 — Buat `PATCH /api/loans/:id/return` (Kembalikan Buku — Managed Transaction)**:
   - Di dalam `sequelize.transaction(async (t) => { ... })`:
     - Ambil `Loan` dengan `{ transaction: t, lock: t.LOCK.UPDATE }`; lempar `404` jika tidak ada.
     - Jika `loan.status === "returned"`, lempar `new AppError("Loan has already been returned", 400)` (mencegah stok bertambah dua kali!).
     - Update `loan` menjadi `status: "returned"` & `returnedAt: new Date()`.
     - Tambahkan kembali stok buku (`Book.increment("stock", { by: 1, where: { id: loan.bookId }, paranoid: false, transaction: t })`).
4. **Langkah 4 — Buat `GET /api/loans`**: Menampilkan riwayat peminjaman (mendukung filter opsional `?status=borrowed|returned`) beserta informasi judul & ISBN buku.

## Spesifikasi Teknis & Contoh Input / Output

Contoh Request `POST /api/loans`:

```json
{
  "bookId": 1,
  "borrowerName": "Rina Wijaya",
  "borrowerEmail": "rina@example.com",
  "dueDate": "2027-01-12"
}
```

Contoh Response `201 Created`:

```json
{
  "message": "Book borrowed successfully",
  "data": {
    "id": 1,
    "bookId": 1,
    "borrowerName": "Rina Wijaya",
    "borrowerEmail": "rina@example.com",
    "dueDate": "2027-01-12",
    "status": "borrowed",
    "borrowedAt": "2026-12-29T09:00:00.000Z",
    "returnedAt": null
  }
}
```

## Panduan Pengujian Mandiri

1. Set stok buku ID 3 menjadi `1` lewat `PATCH /api/books/3/stock`.
2. Pinjam buku ID 3 lewat `POST /api/loans` → sukses `201`, cek `GET /api/books/3` stok menjadi `0`.
3. Coba pinjam lagi buku ID 3 saat stok `0` → wajib tertolak `400 Book is out of stock`.
4. Kembalikan pinjaman lewat `PATCH /api/loans/1/return` → sukses `200`, stok kembali menjadi `1`.
5. Panggil sekali lagi `PATCH /api/loans/1/return` pada ID yang sama → wajib tertolak `400 Loan has already been returned` dan stok tetap `1`.

## Checklist Pengumpulan

- [ ] Tabel `Loans` termigrasi dan berelasi dengan `Books`
- [ ] `POST /api/loans` mengurangi stok secara atomik dengan `lock: t.LOCK.UPDATE`
- [ ] `PATCH /api/loans/:id/return` bersifat idempoten-aman (menolak pengembalian ganda)
- [ ] `GET /api/loans` menampilkan daftar peminjaman beserta detail ringkas buku

---

[← Kembali ke Daftar Assignment](../README.md)
