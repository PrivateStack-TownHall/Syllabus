# Entity Relational Diagram (ERD) & Relasi Sequelize

## Tujuan Pembelajaran

- Mampu merancang ERD lengkap dengan entitas, atribut, Primary Key, Foreign Key, serta kardinalitas `1:1`, `1:M`, dan `M:M`
- Mampu menerjemahkan ERD ke dalam migration Sequelize lengkap dengan `references`, `onUpdate`, dan `onDelete`
- Mampu mendefinisikan relasi Sequelize (`hasOne`, `hasMany`, `belongsTo`, `belongsToMany`) dan melakukan query `include`

## Gambaran & Alur Konsep

Aplikasi nyata jarang berdiri dengan satu tabel saja. **ERD (*Entity Relational Diagram*)** membantu tim menyepakati struktur data dan hubungan antar entitas sebelum menulis satu baris pun kode migration.

```mermaid
erDiagram
    USERS ||--|| PROFILES : has_one
    AUTHORS ||--o{ BOOKS : writes
    BOOKS }o--o{ CATEGORIES : tagged_with
    BOOKS ||--o{ BOOK_CATEGORIES : join_book
    CATEGORIES ||--o{ BOOK_CATEGORIES : join_category
    AUTHORS {
        int id PK
        string name
    }
    BOOKS {
        int id PK
        int authorId FK
        string title
    }
    CATEGORIES {
        int id PK
        string name UK
    }
    BOOK_CATEGORIES {
        int bookId PK,FK
        int categoryId PK,FK
    }
```

## Pembahasan Materi Inti

### 1. Tiga Jenis Kardinalitas & Penempatan Foreign Key

| Kardinalitas | Contoh Kasus | Di Mana Letak Foreign Key? | Pasangan Method Sequelize |
| --- | --- | --- | --- |
| **One-to-One (`1:1`)** | `User` ↔ `Profile` | Di tabel anak (`Profiles.userId`) dengan `unique: true` | `hasOne` + `belongsTo` |
| **One-to-Many (`1:M`)** | `Author` → `Books` | Selalu di sisi **Many** (`Books.authorId`) | `hasMany` + `belongsTo` |
| **Many-to-Many (`M:M`)** | `Books` ↔ `Categories` | Di **Junction Table** baru (`BookCategories`) | `belongsToMany` di kedua model |

### 2. Kebijakan `ON DELETE` pada Foreign Key

Saat membuat kolom Foreign Key di migration, tentukan apa yang harus terjadi bila data induk dihapus:

- **`RESTRICT`**: menolak penghapusan induk jika masih memiliki data anak (aman untuk `Author` → `Books` atau `User` → `Invoices`).
- **`CASCADE`**: otomatis menghapus data anak ketika induk dihapus (cocok untuk `User` → `Profile` atau `Book` → `BookCategories`).
- **`SET NULL`**: mengubah FK di anak menjadi `NULL` ketika induk dihapus (kolom FK wajib `allowNull: true`).

### 3. Konsistensi Alias (`as`) pada Association & `include`

Jika kamu mendefinisikan `as: "author"` di `Book.associate`, maka setiap pemanggilan `include` di controller **wajib** menuliskan `as: "author"` yang sama persis.

## Contoh Implementasi Lengkap

```js
// 1. Kolom FK di migrations/xxxx-create-book.js
authorId: {
  type: Sequelize.INTEGER,
  allowNull: false,
  references: { model: "Authors", key: "id" },
  onUpdate: "CASCADE",
  onDelete: "RESTRICT",
}

// 2. Association di models/book.js
static associate(models) {
  Book.belongsTo(models.Author, { foreignKey: "authorId", as: "author" });
  Book.belongsToMany(models.Category, {
    through: "BookCategories",
    foreignKey: "bookId",
    otherKey: "categoryId",
    as: "categories",
  });
}

// 3. Query Eager Loading + Helper Method M:M di Controller
const book = await Book.create({ title, isbn, authorId });
if (Array.isArray(categoryIds) && categoryIds.length > 0) {
  await book.setCategories(categoryIds);
}

const detail = await Book.findByPk(book.id, {
  include: [
    { model: Author, as: "author", attributes: ["id", "name"] },
    {
      model: Category,
      as: "categories",
      attributes: ["id", "name"],
      through: { attributes: [] }, // Sembunyikan metadata junction table
    },
  ],
});
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Urutan file migration salah**: migration `Books` yang mereferensikan `Authors` dijalankan sebelum migration `Authors`. *Solusi*: pastikan timestamp migration tabel induk lebih awal daripada tabel anak.
- **Alias `as` tidak cocok**: memicu `SequelizeEagerLoadingError`. *Solusi*: selalu tulis `{ model: Author, as: "author" }` sesuai definisi di `associate()`.
- **Duplikasi di junction table**: lupa memasang composite unique constraint `(bookId, categoryId)` pada migration junction table.

## Checklist Pemahaman

- [ ] Dapat menentukan posisi Foreign Key untuk relasi `1:1`, `1:M`, dan `M:M` tanpa ragu
- [ ] Memahami kapan memakai `RESTRICT`, `CASCADE`, dan `SET NULL`
- [ ] Mampu menampilkan data berelasi dengan `include` yang rapi tanpa bocoran kolom junction

---

[← Kembali ke Daftar Lessons](../README.md)
