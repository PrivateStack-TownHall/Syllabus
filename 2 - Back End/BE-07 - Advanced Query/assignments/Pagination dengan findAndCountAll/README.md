# Assignment 1 - Pagination dengan findAndCountAll

## Gambaran Tugas

Ketika katalog aplikasi **BookVault** baru memiliki 5–10 buku, memanggil `Book.findAll()` tanpa batas masih terasa cepat. Namun di dunia produksi, tabel katalog bisa menampung puluhan ribu baris data. Mengirim seluruh isi tabel dalam satu HTTP response akan menguras RAM server Node.js, memperbesar payload JSON, dan membuat tampilan frontend membeku.

Pada tugas ini, kamu akan memperbarui endpoint `GET /api/books` agar mendukung **offset-based pagination** menggunakan `Book.findAndCountAll()`. Kamu juga akan menstandarkan struktur response JSON agar memiliki properti `data` dan `meta` (`page`, `limit`, `total`, `totalPages`), serta menjaga keakuratan jumlah total data meskipun query menyertakan relasi `include`.

## Prasyarat & Struktur Folder

Pastikan proyek Express + Sequelize **BookVault API** sudah terhubung ke PostgreSQL dan memiliki minimal **12 data buku** di database (gunakan seeder agar pengujian beberapa halaman terlihat nyata).

```bash
npm install express sequelize pg pg-hstore dotenv
npx sequelize-cli db:migrate
npx sequelize-cli db:seed:all
```

Struktur folder kerja yang direkomendasikan:

```txt
bookvault-api/
├── config/
│   └── config.js
├── migrations/
├── models/
│   ├── index.js
│   ├── author.js
│   ├── book.js
│   └── category.js
├── seeders/
├── src/
│   ├── controllers/
│   │   └── bookController.js
│   ├── middlewares/
│   │   └── errorHandler.js
│   ├── routes/
│   │   └── bookRoutes.js
│   ├── utils/
│   │   └── pagination.js
│   ├── app.js
│   └── server.js
├── .env
└── package.json
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Helper Parsing Pagination (`src/utils/pagination.js`)**
   Buat fungsi utilitas `parsePagination(query)` yang membaca `query.page` dan `query.limit`.
   - Jika `page` tidak dikirim, gunakan nilai default `1`.
   - Jika `limit` tidak dikirim, gunakan nilai default `10`.
   - Validasi input: jika `page` atau `limit` bernilai bukan angka bulat positif (misalnya `0`, `-3`, atau `"abc"`), kembalikan error `400 Bad Request` dengan pesan jelas, atau batasi maksimum `limit` ke `50` (`Math.min(50, parsedLimit)`) agar client tidak bisa meminta `limit=100000`.
   - Hitung `offset = (page - 1) * limit`.

2. **Langkah 2 — Gunakan `findAndCountAll` di `bookController.js`**
   Ubah handler `getAllBooks` pada `GET /api/books` dari `Book.findAll()` menjadi `Book.findAndCountAll()`:
   - Sertakan `limit` dan `offset` hasil perhitungan langkah sebelumnya.
   - Sertakan `include` ke model `Author` (mis. `attributes: ["id", "name"]`) dan `Category` jika sudah ada.
   - **Penting:** Tambahkan opsi `distinct: true` pada `findAndCountAll` supaya nilai `count` menghitung jumlah baris unik `Book`, bukan jumlah baris hasil `JOIN` yang terduplikasi karena relasi `belongsToMany`.

3. **Langkah 3 — Hitung Metadata Halaman (`meta`)**
   Hitung total halaman menggunakan rumus `const totalPages = Math.ceil(count / limit)`.
   - Jika database kosong (`count === 0`), pastikan `totalPages` bernilai `0` dan `data` berupa array kosong `[]` tanpa memicu error pembagian nol.
   - Urutkan data secara konsisten (mis. `order: [["createdAt", "DESC"], ["id", "ASC"]]`) agar urutan buku antar halaman tidak melompat atau berulang.

4. **Langkah 4 — Kembalikan Format Response Terstandar**
   Kirimkan status `200 OK` dengan objek `{ data: rows, meta: { page, limit, total: count, totalPages } }`.

## Spesifikasi Teknis & Contoh Input / Output

| Parameter Query | Tipe | Default | Aturan Validasi |
| --- | --- | --- | --- |
| `page` | Integer | `1` | Wajib angka bulat `>= 1` (tolak `<= 0` atau non-angka dengan `400`) |
| `limit` | Integer | `10` | Angka bulat `>= 1`, otomatis dibatasi maksimum `50` |

**Contoh Request Sukses:**

```http
GET /api/books?page=2&limit=5
```

**Contoh Response Sukses (`200 OK`):**

```json
{
  "data": [
    {
      "id": 6,
      "title": "Designing Data-Intensive Applications",
      "isbn": "9781449373320",
      "publishedYear": 2017,
      "stock": 4,
      "author": {
        "id": 2,
        "name": "Martin Kleppmann"
      }
    }
  ],
  "meta": {
    "page": 2,
    "limit": 5,
    "total": 12,
    "totalPages": 3
  }
}
```

**Contoh Response Error Parameter Tidak Valid (`400 Bad Request`):**

```json
{
  "status": "error",
  "message": "Query parameter 'page' harus berupa angka bulat minimal 1"
}
```

## Panduan Pengujian Mandiri

Buka **Postman** dan jalankan skenario pengujian berikut satu per satu:

1. **Tanpa query parameter (`GET /api/books`)**: pastikan `meta.page` bernilai `1`, `meta.limit` bernilai `10`, dan `data.length <= 10`.
2. **Halaman 1 vs Halaman 2 (`?page=1&limit=5` lalu `?page=2&limit=5`)**: pastikan 5 buku di halaman kedua berbeda dari halaman pertama (tidak ada ID buku yang kembar antar halaman).
3. **Halaman terakhir (`?page=3&limit=5` untuk total 12 buku)**: pastikan `data` berisi sisa 2 buku dan `meta.totalPages` tetap `3`.
4. **Halaman melebihi batas (`?page=99&limit=5`)**: pastikan server tidak crash dan mengembalikan `200 OK` dengan `data: []` serta `meta.total: 12`.
5. **Batas maksimum limit (`?page=1&limit=999`)**: pastikan `meta.limit` terpotong menjadi `50`.
6. **Input tidak valid (`?page=-1` atau `?limit=abc`)**: pastikan server mengembalikan status `400 Bad Request`.

## Checklist Pengumpulan

- [ ] Endpoint `GET /api/books` menggunakan `Book.findAndCountAll` dengan `limit`, `offset`, dan `distinct: true`
- [ ] Nilai default `page = 1`, default `limit = 10`, dan batas atas `limit <= 50` berfungsi sesuai spesifikasi
- [ ] Struktur JSON mengembalikan `{ data, meta: { page, limit, total, totalPages } }`
- [ ] Nilai `meta.total` akurat (tidak membengkak akibat `include` relasi)
- [ ] Input `page` atau `limit` yang tidak valid ditangani dengan rapi tanpa memicu `500 Internal Server Error`

---

[← Kembali ke Daftar Assignment](../README.md)
