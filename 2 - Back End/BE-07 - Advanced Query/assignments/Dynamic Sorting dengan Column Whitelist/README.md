# Assignment 3 - Dynamic Sorting dengan Column Whitelist

## Gambaran Tugas

Pada halaman katalog aplikasi web, pengguna biasanya memilih urutan tampilan melalui komponen *dropdown*: **Terbaru**, **Judul (A–Z)**, **Tahun Terbit**, atau **Stok Terbanyak**. Namun meneruskan `req.query.sortBy` mentah langsung ke `order: [[req.query.sortBy, req.query.order]]` di Sequelize sangat berbahaya — nama kolom yang tidak ada (misalnya `?sortBy=harga` atau `?sortBy=DROP_TABLE`) akan menyebabkan PostgreSQL melempar error `column does not exist` (`500 Internal Server Error`).

Selain dynamic sorting yang terproteksi **column whitelist**, kamu juga akan menambahkan kemampuan memfilter buku berdasarkan nama kategori pada relasi Many-to-Many (`?category=JavaScript`) tanpa merusak perhitungan `count` pagination.

## Prasyarat & Struktur Folder

Pastikan relasi Many-to-Many antara `Book` dan `Category` (melalui tabel pivot `BookCategories`) sudah berjalan di proyek **BookVault API** milikmu, lengkap dengan beberapa data kategori hasil seeder (mis. `JavaScript`, `Database`, `Software Architecture`).

```txt
bookvault-api/
├── models/
│   ├── author.js
│   ├── book.js
│   ├── bookcategory.js
│   └── category.js
├── src/
│   ├── controllers/
│   │   └── bookController.js
│   ├── utils/
│   │   ├── buildBookFilter.js
│   │   ├── pagination.js
│   │   └── parseSort.js         <-- helper validasi whitelist sorting
│   └── app.js
└── package.json
```

## Langkah Pengerjaan

1. **Langkah 1 — Definisikan Whitelist Kolom & Arah Sorting (`src/utils/parseSort.js`)**
   Buat daftar kolom yang diizinkan untuk diurutkan:
   `const ALLOWED_SORT_FIELDS = ["title", "publishedYear", "stock", "createdAt"];`
   serta arah urutan yang sah: `["ASC", "DESC"]`.

2. **Langkah 2 — Pilih Strategi Validasi yang Konsisten**
   - Jika `sortBy` tidak dikirim oleh client, gunakan default `"createdAt"`.
   - Jika `order` tidak dikirim oleh client, gunakan default `"DESC"`.
   - Jika client mengirim `sortBy` yang **tidak termasuk** di `ALLOWED_SORT_FIELDS` (mis. `?sortBy=DROP_TABLE`) atau `order` selain `asc`/`desc`, kembalikan error `400 Bad Request` yang menjelaskan daftar kolom valid (kamu juga boleh memilih strategi *safe fallback* ke `"createdAt"` / `"DESC"`, asalkan konsisten dan terdokumentasi; mengembalikan `400 Bad Request` lebih disarankan agar frontend cepat menyadari typo parameter).
   - Tambahkan secondary sort `["id", "ASC"]` (`order: [[sortBy, sortDir], ["id", "ASC"]]`) supaya urutan data yang memiliki nilai `publishedYear` atau `stock` kembar tetap deterministik di setiap halaman.

3. **Langkah 3 — Tambahkan Filter Relasi Many-to-Many (`?category=`)**
   Pada konfigurasi `include` untuk model `Category` di `Book.findAndCountAll`:
   - Ketika `?category=` **tidak dikirim**, tetap tampilkan kategori tiap buku (`required: false`, `through: { attributes: [] }`).
   - Ketika `?category=JavaScript` **dikirim**, tambahkan kondisi `where: { name: { [Op.iLike]: req.query.category.trim() } }` dan `required: true` pada objek `include` milik `Category` agar hanya buku yang memiliki kategori tersebut yang dikembalikan.

4. **Langkah 4 — Pastikan Kompatibilitas Pagination pada Relasi M:M**
   Pastikan `distinct: true` tetap aktif pada `Book.findAndCountAll`. Uji apakah `limit` memotong jumlah `Book` secara akurat ketika sebuah buku memiliki lebih dari satu kategori (jika di versi Sequelize milikmu `limit` terpotong pada level subquery yang bermasalah dengan `required: true`, gunakan pola `subQuery: false` atau filter ID buku terlebih dahulu agar jumlah item per halaman tetap akurat).

## Spesifikasi Teknis & Contoh Input / Output

| Query Param | Nilai yang Diizinkan | Default | Respons bila Nilai Ilegal |
| --- | --- | --- | --- |
| `sortBy` | `title`, `publishedYear`, `stock`, `createdAt` | `createdAt` | `400 Bad Request` (atau fallback aman konsisten) |
| `order` | `asc`, `desc` (case-insensitive) | `desc` | `400 Bad Request` (atau fallback ke `DESC`) |
| `category` | Nama kategori (mis. `JavaScript`) | *(kosong)* | `200 OK` dengan `data: []` jika kategori tidak punya buku |

**Contoh Request Sukses:**

```http
GET /api/books?category=JavaScript&sortBy=title&order=asc&page=1&limit=5
```

**Contoh Response Sukses (`200 OK`):**

```json
{
  "data": [
    {
      "id": 3,
      "title": "Eloquent JavaScript",
      "isbn": "9781593279509",
      "publishedYear": 2018,
      "stock": 9,
      "author": { "id": 4, "name": "Marijn Haverbeke" },
      "categories": [
        { "id": 1, "name": "JavaScript" }
      ]
    },
    {
      "id": 5,
      "title": "You Don't Know JS Yet",
      "isbn": "9798602477429",
      "publishedYear": 2020,
      "stock": 6,
      "author": { "id": 5, "name": "Kyle Simpson" },
      "categories": [
        { "id": 1, "name": "JavaScript" }
      ]
    }
  ],
  "meta": {
    "page": 1,
    "limit": 5,
    "total": 2,
    "totalPages": 1
  }
}
```

**Contoh Response Error Kolom Sorting Tidak Diizinkan (`400 Bad Request`):**

```json
{
  "status": "error",
  "message": "Kolom sortBy tidak valid. Pilihan yang diizinkan: title, publishedYear, stock, createdAt"
}
```

## Panduan Pengujian Mandiri

1. **Uji semua kolom whitelist**: panggil `?sortBy=title&order=asc`, `?sortBy=stock&order=desc`, dan `?sortBy=publishedYear&order=desc`, lalu periksa urutan array `data`.
2. **Uji keamanan injeksi/kolom ilegal**: panggil `GET /api/books?sortBy=DROP_TABLE` dan `GET /api/books?sortBy=password&order=INVALID`. Pastikan server **tidak pernah** mengembalikan `500` atau pesan error mentah dari PostgreSQL.
3. **Uji filter kategori M:M**: panggil `GET /api/books?category=javascript` (huruf kecil) dan pastikan buku berkategori `"JavaScript"` muncul dengan `meta.total` yang benar.
4. **Uji gabungan lengkap**: gabungkan `?search=js&category=JavaScript&available=true&sortBy=publishedYear&order=desc&page=1&limit=5`.

## Checklist Pengumpulan

- [ ] Parameter `sortBy` divalidasi ketat terhadap whitelist (`title`, `publishedYear`, `stock`, `createdAt`)
- [ ] Parameter `order` mendukung `asc` maupun `desc` secara *case-insensitive*
- [ ] Input berbahaya seperti `?sortBy=DROP_TABLE` tidak pernah memicu SQL error / status `500`
- [ ] Filter relasi Many-to-Many `?category=` menyaring buku berdasarkan nama kategori secara *case-insensitive*
- [ ] Metadata pagination (`total` dan `totalPages`) tetap akurat saat filter kategori dan sorting aktif bersamaan

---

[← Kembali ke Daftar Assignment](../README.md)
