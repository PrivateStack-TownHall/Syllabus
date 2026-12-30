# Cheatsheet — Update, Soft Delete, AppError & Transaction

## 1. Perbandingan `PUT` vs `PATCH`

| Aspek | `PUT /api/books/:id` | `PATCH /api/books/:id/stock` |
| --- | --- | --- |
| Tujuan | Mengganti data resource secara menyeluruh | Memperbarui sebagian atribut spesifik |
| Payload | Seluruh field utama resource | Hanya field yang ingin diubah |
| Idempoten | Ya (dipanggil berkali-kali hasilnya sama) | Ya (jika mengeset nilai, mis. `{ stock: 10 }`) |

---

## 2. Soft Delete (`paranoid: true`) Lengkap

```js
// 1. Migration menambah kolom deletedAt
await queryInterface.addColumn("Books", "deletedAt", {
  type: Sequelize.DATE,
  allowNull: true,
});

// 2. Aktifkan di Model
Book.init(attributes, {
  sequelize,
  modelName: "Book",
  paranoid: true, // Otomatis memakai kolom deletedAt
});

// 3. Operasi sehari-hari
await book.destroy();                                // Soft delete (set deletedAt = NOW)
await book.destroy({ force: true });                 // Hard delete permanen!
await Book.findAll();                                // Hanya yang aktif (deletedAt IS NULL)
await Book.findAll({ paranoid: false });             // Semua data termasuk yang terhapus
await Book.restore({ where: { id: req.params.id } }); // Pulihkan data
```

> **Penting di Express Router**: Letakkan route statis seperti `router.get("/archived", ...)` **di atas** route dinamis `router.get("/:id", ...)` agar kata `"archived"` tidak dianggap sebagai parameter `:id`!

---

## 3. Custom `AppError` & Async Wrapper

```js
// src/utils/AppError.js
class AppError extends Error {
  constructor(message, statusCode = 500, errors = null) {
    super(message);
    this.statusCode = statusCode;
    this.errors = errors;
  }
}

// src/utils/asyncHandler.js (opsional penghilang boilerplate try/catch)
const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);
```

---

## 4. Sequelize Managed Transaction + Row Lock

```js
const result = await sequelize.transaction(async (t) => {
  // 1. Kunci baris yang akan dimodifikasi stok/saldonya
  const book = await Book.findByPk(bookId, {
    transaction: t,
    lock: t.LOCK.UPDATE,
  });

  if (!book) throw new AppError("Book not found", 404);
  if (book.stock < qty) throw new AppError("Insufficient stock", 400);

  // 2. Teruskan { transaction: t } ke SETIAP operasi tulis/baca di dalam callback!
  await book.decrement("stock", { by: qty, transaction: t });

  const loan = await Loan.create(
    { bookId: book.id, borrowerName, status: "borrowed" },
    { transaction: t },
  );

  return loan; // Otomatis COMMIT saat callback return normal
});
// Otomatis ROLLBACK jika ada error yang di-throw di dalam callback
```

---

## 5. Penanganan Malformed JSON di `errorHandler.js`

```js
if (err instanceof SyntaxError && "body" in err) {
  return res.status(400).json({ message: "Invalid JSON payload" });
}

if (err instanceof AppError) {
  return res.status(err.statusCode).json({
    message: err.message,
    ...(err.errors ? { errors: err.errors } : {}),
  });
}
```
