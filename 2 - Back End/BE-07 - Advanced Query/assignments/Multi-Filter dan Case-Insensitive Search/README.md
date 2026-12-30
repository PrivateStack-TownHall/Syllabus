# Assignment 2 - Multi-Filter dan Case-Insensitive Search

## Gambaran Tugas

Pengguna aplikasi **BookVault** jarang menelusuri katalog halaman demi halaman secara manual ketika mencari buku tertentu. Mereka membutuhkan kotak pencarian kata kunci (berdasarkan judul atau ISBN), filter rentang tahun terbit, filter penulis tertentu, hingga toggle untuk hanya menampilkan buku yang stoknya masih tersedia.

Pada tugas ini, kamu akan memperluas endpoint `GET /api/books` dari Assignment 1 agar mampu merakit objek `where` Sequelize secara **dinamis** menggunakan operator `Op` (`Op.iLike`, `Op.or`, `Op.gte`, `Op.lte`, `Op.gt`). Seluruh filter bersifat opsional: dapat dikirim sendiri-sendiri maupun dikombinasikan sekaligus bersama pagination.

## Prasyarat & Struktur Folder

Tugas ini melanjutkan codebase **BookVault API** dari Assignment 1. Pastikan model `Book` memiliki kolom `title`, `isbn`, `publishedYear`, `stock`, dan `authorId`.

```txt
bookvault-api/
├── models/
│   ├── author.js
│   └── book.js
├── src/
│   ├── controllers/
│   │   └── bookController.js
│   ├── routes/
│   │   └── bookRoutes.js
│   ├── utils/
│   │   ├── pagination.js
│   │   └── buildBookFilter.js   <-- helper penyusun objek where dinamis
│   └── app.js
└── package.json
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Helper Penyusun Filter (`src/utils/buildBookFilter.js`)**
   Impor `{ Op }` dari `"sequelize"` lalu buat fungsi `buildBookFilter(query)` yang menginisialisasi `const where = {}`. Hanya tambahkan properti ke `where` apabila parameter query terkait benar-benar dikirim dan tidak kosong (`trim() !== ""`).

2. **Langkah 2 — Implementasikan Case-Insensitive Search (`?search=`)**
   Jika `query.search` ada:
   - Bersihkan spasi berlebih dengan `.trim()`.
   - Gunakan `where[Op.or]` dengan `Op.iLike` pada kolom `title` dan `isbn`:
     `{ [Op.iLike]: `%${keyword}%` }`.
   - Penggunaan `Op.iLike` (khusus PostgreSQL) memastikan pencarian `"clean"` tetap menemukan `"Clean Code"` maupun `"CLEAN ARCHITECTURE"`.

3. **Langkah 3 — Implementasikan Filter Rentang Tahun (`?yearFrom=` & `?yearTo=`)**
   - Validasi bahwa `yearFrom` dan `yearTo` (bila dikirim) adalah angka bulat yang valid. Jika `yearFrom > yearTo`, lempar error `400 Bad Request` agar pengguna tahu rentang tahunnya terbalik.
   - Jika keduanya dikirim, gunakan `where.publishedYear = { [Op.between]: [from, to] }` (atau kombinasi `[Op.gte]` dan `[Op.lte]`).
   - Jika hanya `yearFrom` yang dikirim, gunakan `{ [Op.gte]: from }`. Jika hanya `yearTo`, gunakan `{ [Op.lte]: to }`.

4. **Langkah 4 — Implementasikan Filter Ketersediaan Stok (`?available=`) & Author (`?authorId=`)**
   - Jika `query.available === "true"`, tambahkan `where.stock = { [Op.gt]: 0 }`. Jika `query.available === "false"`, kamu dapat menampilkan buku yang stoknya habis (`where.stock = 0`). Jika tidak dikirim, tampilkan semua buku.
   - Jika `query.authorId` dikirim, validasi tipe angkanya (atau UUID sesuai skema tabelmu) lalu tambahkan `where.authorId = parsedAuthorId`.

5. **Langkah 5 — Integrasikan dengan `Book.findAndCountAll`**
   Pasang objek `where` hasil `buildBookFilter(req.query)` ke dalam pemanggilan `Book.findAndCountAll({ where, limit, offset, distinct: true, ... })` pada `bookController.js`. Pastikan `meta.total` dan `meta.totalPages` otomatis menyesuaikan jumlah hasil yang lolos filter.

## Spesifikasi Teknis & Contoh Input / Output

| Query Param | Contoh Nilai | Operator Sequelize | Perilaku ketika Kosong |
| --- | --- | --- | --- |
| `search` | `javascript` | `Op.or` + `Op.iLike` (`title`, `isbn`) | Diabaikan (tidak memfilter kata kunci) |
| `yearFrom` | `2018` | `Op.gte` / `Op.between` pada `publishedYear` | Tidak ada batas tahun bawah |
| `yearTo` | `2024` | `Op.lte` / `Op.between` pada `publishedYear` | Tidak ada batas tahun atas |
| `available` | `true` / `false` | `Op.gt: 0` (jika `true`), `0` (jika `false`) | Menampilkan semua stok |
| `authorId` | `3` | Equality match pada `authorId` | Menampilkan semua author |

**Contoh Request Kombinasi Filter + Pagination:**

```http
GET /api/books?search=code&yearFrom=2008&yearTo=2022&available=true&page=1&limit=5
```

**Contoh Response Sukses (`200 OK`):**

```json
{
  "data": [
    {
      "id": 1,
      "title": "Clean Code",
      "isbn": "9780132350884",
      "publishedYear": 2008,
      "stock": 7,
      "authorId": 1,
      "author": {
        "id": 1,
        "name": "Robert C. Martin"
      }
    }
  ],
  "meta": {
    "page": 1,
    "limit": 5,
    "total": 1,
    "totalPages": 1
  }
}
```

**Contoh Response Error Rentang Tahun Terbalik (`400 Bad Request`):**

```json
{
  "status": "error",
  "message": "Parameter 'yearFrom' tidak boleh lebih besar daripada 'yearTo'"
}
```

## Panduan Pengujian Mandiri

1. **Uji pencarian huruf besar/kecil**: kirim `GET /api/books?search=CLEAN` lalu `GET /api/books?search=clean` — keduanya harus mengembalikan daftar buku yang identik.
2. **Uji pencarian berdasarkan ISBN**: kirim potongan 4–5 digit ISBN pada `?search=2350` dan pastikan buku terkait ditemukan.
3. **Uji rentang tahun parsial & penuh**: uji `?yearFrom=2020` saja, `?yearTo=2015` saja, dan `?yearFrom=2015&yearTo=2020`.
4. **Uji stok kosong**: set salah satu buku memiliki `stock = 0`, lalu bandingkan hasil `GET /api/books` vs `GET /api/books?available=true`.
5. **Uji parameter string kosong**: kirim `GET /api/books?search=&yearFrom=&available=` — pastikan tidak terjadi error SQL `invalid input syntax for type integer: ""`.

## Checklist Pengumpulan

- [ ] Pencarian `?search=` bersifat *case-insensitive* (`Op.iLike`) dan mencakup kolom `title` serta `isbn`
- [ ] Filter `?yearFrom=` dan `?yearTo=` bekerja baik saat dikirim salah satu maupun keduanya, serta menolak `yearFrom > yearTo` dengan `400`
- [ ] Filter `?available=true` hanya mengembalikan buku dengan `stock > 0`
- [ ] Filter `?authorId=` menyaring buku milik penulis tertentu dengan tepat
- [ ] Semua filter dapat dikombinasikan bersama `?page=` dan `?limit=` serta mengabaikan parameter bernilai kosong (`""`) tanpa error

---

[← Kembali ke Daftar Assignment](../README.md)
