# Cheatsheet — ERD & Sequelize Associations

## 1. Simbol Kardinalitas Mermaid `erDiagram`

| Notasi Mermaid | Arti |
| --- | --- |
| `A \|\|--\|\| B` | Tepat satu ke tepat satu (`1:1`) |
| `A \|\|--o\| B` | Satu ke nol-atau-satu (`1:0..1`) |
| `A \|\|--o{ B` | Satu ke nol-atau-banyak (`1:M`) |
| `A }o--o{ B` | Banyak ke banyak (`M:M` — butuh junction table di DB) |

---

## 2. Panduan Penempatan Foreign Key & `ON DELETE`

| Pola Relasi | Tabel Pemegang FK | Constraint Tambahan | Rekomendasi `onDelete` |
| --- | --- | --- | --- |
| `User` ↔ `Profile` (`1:1`) | `Profiles.userId` | `unique: true, allowNull: false` | `CASCADE` |
| `Author` → `Books` (`1:M`) | `Books.authorId` | `allowNull: false` | `RESTRICT` |
| `Post` → `Comments` (`1:M`) | `Comments.postId` | `allowNull: false` | `CASCADE` |
| `Book` ↔ `Category` (`M:M`) | `BookCategories` (`bookId`, `categoryId`) | Composite unique `(bookId, categoryId)` | `CASCADE` |

---

## 3. Template Migration Foreign Key & Junction Table

```js
// Migration 1:M (mis. kolom authorId di tabel Books)
authorId: {
  type: Sequelize.INTEGER,
  allowNull: false,
  references: {
    model: "Authors", // Nama TABEL di PostgreSQL (jamak, case-sensitive!)
    key: "id",
  },
  onUpdate: "CASCADE",
  onDelete: "RESTRICT",
}

// Migration Junction Table M:M + Composite Unique Constraint
await queryInterface.createTable("BookCategories", {
  id: { allowNull: false, autoIncrement: true, primaryKey: true, type: Sequelize.INTEGER },
  bookId: {
    type: Sequelize.INTEGER,
    allowNull: false,
    references: { model: "Books", key: "id" },
    onUpdate: "CASCADE",
    onDelete: "CASCADE",
  },
  categoryId: {
    type: Sequelize.INTEGER,
    allowNull: false,
    references: { model: "Categories", key: "id" },
    onUpdate: "CASCADE",
    onDelete: "CASCADE",
  },
  createdAt: { allowNull: false, type: Sequelize.DATE },
  updatedAt: { allowNull: false, type: Sequelize.DATE },
});

await queryInterface.addConstraint("BookCategories", {
  fields: ["bookId", "categoryId"],
  type: "unique",
  name: "unique_book_category_pair",
});
```

---

## 4. Definisi `associate(models)` Lengkap

```js
// 1:1
User.hasOne(models.Profile, { foreignKey: "userId", as: "profile" });
Profile.belongsTo(models.User, { foreignKey: "userId", as: "user" });

// 1:M
Author.hasMany(models.Book, { foreignKey: "authorId", as: "books" });
Book.belongsTo(models.Author, { foreignKey: "authorId", as: "author" });

// M:M
Book.belongsToMany(models.Category, {
  through: "BookCategories",
  foreignKey: "bookId",
  otherKey: "categoryId",
  as: "categories",
});
Category.belongsToMany(models.Book, {
  through: "BookCategories",
  foreignKey: "categoryId",
  otherKey: "bookId",
  as: "books",
});
```

---

## 5. Special Mixin Methods Otomatis dari Sequelize

Ketika `Book.belongsToMany(Category, { as: "categories" })` didefinisikan, setiap instance `book` otomatis mendapatkan helper method berikut:

| Method Otomatis | Kegunaan |
| --- | --- |
| `await book.getCategories()` | Mengambil daftar kategori milik buku tersebut |
| `await book.setCategories([1, 2])` | Mengganti seluruh relasi kategori buku dengan daftar ID baru |
| `await book.addCategory(3)` | Menambahkan 1 kategori tanpa menghapus yang lama |
| `await book.removeCategory(1)` | Melepas 1 kategori dari buku |
| `await book.countCategories()` | Menghitung jumlah kategori buku |

---

## 6. Nested Eager Loading & Ordering Relasi

```js
const course = await Course.findByPk(courseId, {
  include: [
    {
      model: User,
      as: "instructor",
      attributes: ["id", "name"],
      include: [{ model: Profile, as: "profile", attributes: ["headline", "avatarUrl"] }],
    },
    {
      model: Lesson,
      as: "lessons",
      attributes: ["id", "orderIndex", "title", "durationMinutes"],
    },
  ],
  order: [[{ model: Lesson, as: "lessons" }, "orderIndex", "ASC"]],
});
```
