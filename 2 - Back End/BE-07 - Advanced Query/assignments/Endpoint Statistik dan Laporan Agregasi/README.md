# Assignment 4 - Endpoint Statistik dan Laporan Agregasi

## Gambaran Tugas

Admin perpustakaan **BookVault** membutuhkan halaman dashboard ringkasan inventaris: berapa total judul buku yang terdaftar, berapa total eksemplar fisik yang tersedia di gudang, rata-rata stok per judul, distribusi jumlah buku milik masing-masing penulis, serta daftar peringatan buku yang stoknya hampir habis (*low stock alert*).

Kesalahan klasik developer pemula adalah memanggil `Book.findAll()` untuk menarik puluhan ribu baris ke memori Node.js lalu menghitungnya menggunakan `.reduce()` atau `.filter()` di JavaScript. Pada tugas ini, kamu wajib menyerahkan seluruh perhitungan statistik tersebut langsung ke mesin **PostgreSQL** melalui fungsi agregasi Sequelize (`sequelize.fn`, `sequelize.col`, `GROUP BY`, `ORDER BY`, dan `LIMIT`).

## Prasyarat & Struktur Folder

Pastikan database **BookVault API** memiliki minimal 3 `Author` dan 10–12 `Book` dengan variasi nilai `stock` (termasuk beberapa buku dengan `stock` bernilai `0`, `1`, `2`, atau `3` agar daftar peringatan restock terisi).

```txt
bookvault-api/
├── models/
│   ├── index.js                 <-- mengekspor instance sequelize, Book, Author, Category
│   ├── author.js
│   └── book.js
├── src/
│   ├── controllers/
│   │   ├── bookController.js
│   │   └── bookStatsController.js
│   ├── routes/
│   │   └── bookRoutes.js        <-- daftarkan GET /stats SEBELUM GET /:id!
│   └── app.js
└── package.json
```

## Langkah Pengerjaan

1. **Langkah 1 — Perhatikan Urutan Pendaftaran Route di `bookRoutes.js`**
   Daftarkan `router.get("/stats", getBookStats)` **di atas** `router.get("/:id", getBookById)`. Jika diletakkan di bawah `/:id`, Express akan menganggap kata `"stats"` sebagai parameter `:id` dan memicu error pencarian ID buku!

2. **Langkah 2 — Hitung Ringkasan Global Inventaris (`summary`)**
   Gunakan `Book.findOne({ attributes: [...], raw: true })` dengan fungsi agregasi SQL:
   - `COUNT(id)` sebagai `totalTitles`
   - `COALESCE(SUM(stock), 0)` sebagai `totalCopies` (agar ketika tabel kosong hasilnya `0`, bukan `null`)
   - `ROUND(AVG(stock), 2)` sebagai `averageStock`
   Pastikan nilai numerik yang dikembalikan PostgreSQL (sering kali bertipe string pada driver `pg` untuk `COUNT`/`SUM` bigint) dikonversi menjadi `Number` di response JSON agar rapi dikonsumsi frontend.

3. **Langkah 3 — Hitung Distribusi Buku per Penulis (`booksPerAuthor`)**
   Jalankan query `GROUP BY` dari model `Author` (atau `Book` dengan `include: Author`):
   - Tampilkan `authorId`, `authorName`, `bookCount` (`COUNT(Book.id)`), dan `totalStock` (`COALESCE(SUM(Book.stock), 0)`).
   - Gunakan `group: ["Author.id"]` (sesuaikan alias modelmu) dan urutkan dari penulis dengan jumlah buku terbanyak (`order: [[sequelize.literal('"bookCount"'), "DESC"]]`).
   - Pastikan penulis yang belum memiliki buku tetap aman atau ditangani dengan rapi (`LEFT JOIN` via `include` dengan `attributes: []` pada relasi `books`).

4. **Langkah 4 — Ambil Daftar Peringatan Restock (`lowStockBooks`)**
   Jalankan query terpisah untuk mengambil maksimal **5 buku** yang memiliki `stock <= 3`:
   - Gunakan `where: { stock: { [Op.lte]: 3 } }`.
   - Urutkan berdasarkan `stock ASC`, lalu `title ASC` (buku yang stoknya `0` muncul paling atas).
   - Batasi `limit: 5` dan sertakan informasi ringkas `author` (`id`, `name`).

5. **Langkah 5 — Eksekusi Paralel dengan `Promise.all`**
   Karena ketiga query di atas bersifat *read-only* dan saling independen, jalankan ketiganya secara paralel menggunakan `await Promise.all([summaryPromise, perAuthorPromise, lowStockPromise])` untuk memangkas waktu tunggu response API.

## Spesifikasi Teknis & Contoh Input / Output

| Endpoint | Method | Query Params | Deskripsi |
| --- | --- | --- | --- |
| `/api/books/stats` | `GET` | *(tidak ada / opsional `threshold` default `3`)* | Mengembalikan ringkasan agregasi inventaris dari PostgreSQL |

**Contoh Request:**

```http
GET /api/books/stats
```

**Contoh Response Sukses (`200 OK`):**

```json
{
  "data": {
    "summary": {
      "totalTitles": 12,
      "totalCopies": 64,
      "averageStock": 5.33
    },
    "booksPerAuthor": [
      {
        "authorId": 1,
        "name": "Robert C. Martin",
        "bookCount": 4,
        "totalStock": 22
      },
      {
        "authorId": 2,
        "name": "Martin Kleppmann",
        "bookCount": 2,
        "totalStock": 9
      }
    ],
    "lowStockBooks": [
      {
        "id": 8,
        "title": "Refactoring",
        "isbn": "9780134757599",
        "stock": 0,
        "author": {
          "id": 3,
          "name": "Martin Fowler"
        }
      },
      {
        "id": 11,
        "title": "Domain-Driven Design",
        "isbn": "9780321125217",
        "stock": 2,
        "author": {
          "id": 6,
          "name": "Eric Evans"
        }
      }
    ]
  }
}
```

## Panduan Pengujian Mandiri

1. **Verifikasi urutan route**: panggil `GET /api/books/stats` di Postman dan pastikan tidak tertangkap oleh handler `GET /api/books/:id` (tidak muncul error `invalid input syntax for type integer: "stats"`).
2. **Cek log SQL di terminal**: aktifkan sementara `logging: console.log` pada konfigurasi Sequelize development, lalu pastikan muncul query SQL dengan `COUNT`, `SUM`, `AVG`, dan `GROUP BY` — bukan `SELECT * FROM "Books"`.
3. **Verifikasi tipe data JSON**: pastikan `totalTitles`, `totalCopies`, dan `bookCount` bertipe angka (`12`), bukan string (`"12"`).
4. **Uji perubahan stok**: ubah stok salah satu buku menjadi `1`, panggil ulang `GET /api/books/stats`, dan pastikan buku tersebut langsung masuk ke `lowStockBooks` serta `totalCopies` ikut berubah.

## Checklist Pengumpulan

- [ ] Route `GET /api/books/stats` ditempatkan sebelum `GET /api/books/:id` sehingga dapat diakses tanpa bentrok
- [ ] Perhitungan `totalTitles`, `totalCopies`, dan `averageStock` dieksekusi di level PostgreSQL (`COUNT`, `SUM`, `AVG`), bukan loop manual `.reduce()` di JavaScript
- [ ] Laporan `booksPerAuthor` menggunakan `GROUP BY` di Sequelize dan diurutkan berdasarkan jumlah buku
- [ ] Daftar `lowStockBooks` memfilter `stock <= 3`, diurutkan dari stok terkecil, dan dibatasi maksimal 5 item (`limit: 5`)
- [ ] Ketiga query dijalankan efisien dengan `Promise.all` dan seluruh angka agregasi dikonversi ke tipe `Number`

---

[← Kembali ke Daftar Assignment](../README.md)
