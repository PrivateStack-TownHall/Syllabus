# Assignment 2 - Routing Query dan Params

## Gambaran Tugas

Dalam membangun REST API katalog produk, client sering kali membutuhkan dua cara berbeda untuk mengambil data: menyaring daftar produk menggunakan **Query String** (seperti mencari berdasarkan kategori, kata kunci nama, atau batas harga) dan mengambil satu produk spesifik menggunakan **Route Parameter** (`:id`).

Pada tugas ini, kamu akan membangun API katalog produk berbasis array *in-memory* untuk menguasai pembacaan `req.query` dan `req.params`, konversi tipe data dari URL yang selalu berupa string, serta kombinasi beberapa filter sekaligus secara aman dan bersih.

## Prasyarat & Struktur Folder

Inisialisasi proyek Express baru atau buat folder khusus untuk tugas ini dengan perintah berikut:

```bash
mkdir express-product-catalog
cd express-product-catalog
npm init -y
npm install express
npm install -D nodemon
```

Gunakan struktur folder berikut agar data dummy terpisah dari konfigurasi server:

```txt
express-product-catalog/
├── .gitignore
├── data/
│   └── products.js
├── index.js
└── package.json
```

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan Data Produk di `data/products.js`:**
   Buat array berisi minimal **8 objek produk** dengan properti `id` (number), `name` (string), `category` (string, gunakan minimal 3 kategori seperti `"electronics"`, `"accessories"`, `"furniture"`), `price` (number), dan `stock` (number). Export array tersebut menggunakan `module.exports = products`.
2. **Langkah 2 — Buat Server Dasar di `index.js`:**
   Setup aplikasi Express dengan `express.json()` dan import data `products` dari `./data/products`. Tambahkan script `"dev": "nodemon index.js"` pada `package.json`.
3. **Langkah 3 — Implementasikan Endpoint `GET /products` dengan Multi-Filter (`req.query`):**
   Ambil parameter query opsional `{ category, minPrice, maxPrice, search }` dari `req.query`.
   - Mulai dari salinan array `let result = [...products]`.
   - Jika `category` dikirim, filter produk yang `category.toLowerCase() === category.toLowerCase()`.
   - Jika `search` dikirim, filter produk yang `name.toLowerCase().includes(search.toLowerCase())`.
   - Jika `minPrice` atau `maxPrice` dikirim, konversi ke `Number()`. Apabila nilainya `Number.isNaN(...)`, kembalikan `400 Bad Request` dengan pesan jelas. Jika valid, saring produk berdasarkan rentang harga tersebut.
   - Kembalikan response `200 OK` berisi `{ total: result.length, data: result }`.
4. **Langkah 4 — Implementasikan Endpoint Detail `GET /products/:id` (`req.params`):**
   - Konversi `req.params.id` menjadi angka menggunakan `const productId = Number(req.params.id)`.
   - Jika `Number.isNaN(productId)`, langsung kembalikan status `400 Bad Request` dengan `{ message: "Product ID must be a valid number" }`.
   - Cari produk menggunakan `products.find((item) => item.id === productId)`.
   - Jika tidak ditemukan, kembalikan status `404 Not Found` dengan `{ message: "Product not found" }`. Jika ditemukan, kembalikan status `200 OK` dengan `{ data: product }`.

## Spesifikasi Teknis & Contoh Input / Output

| Method | Endpoint | Query / Params | Status | Deskripsi |
| --- | --- | --- | --- | --- |
| `GET` | `/products` | `?category=&minPrice=&maxPrice=&search=` | `200 / 400` | Menampilkan daftar produk (seluruh query bersifat opsional dan bisa digabung) |
| `GET` | `/products/:id` | `:id` (integer) | `200 / 400 / 404` | Menampilkan detail 1 produk berdasarkan `id` numerik |

**Contoh Request & Response Sukses Filter Kombinasi:**

`GET http://localhost:3000/products?category=electronics&minPrice=300000&search=mouse` (`200 OK`)

```json
{
  "total": 1,
  "data": [
    {
      "id": 2,
      "name": "Wireless Gaming Mouse",
      "category": "electronics",
      "price": 350000,
      "stock": 25
    }
  ]
}
```

**Contoh Response Query Harga Tidak Valid:**

`GET http://localhost:3000/products?minPrice=murah` (`400 Bad Request`)

```json
{
  "message": "minPrice must be a valid number"
}
```

**Contoh Response Produk Tidak Ditemukan:**

`GET http://localhost:3000/products/999` (`404 Not Found`)

```json
{
  "message": "Product not found"
}
```

## Panduan Pengujian Mandiri

1. Jalankan server dengan `npm run dev` dan uji `GET /products` tanpa query parameter di Postman. Pastikan seluruh minimal 8 produk tampil dan nilai `total` sesuai panjang array.
2. Uji filter tunggal satu per satu: `?category=Electronics` (uji huruf besar/kecil), `?search=key`, `?minPrice=200000`, dan `?maxPrice=500000`.
3. Uji gabungan beberapa query sekaligus, misalnya `?category=electronics&minPrice=200000&maxPrice=800000`.
4. Uji skenario negatif:
   - `GET /products?minPrice=abc` harus menghasilkan `400 Bad Request`.
   - `GET /products/abc` harus menghasilkan `400 Bad Request`.
   - `GET /products/999` harus menghasilkan `404 Not Found`.

## Checklist Pengumpulan

- [ ] Tersedia minimal 8 data produk dengan minimal 3 variasi kategori di `data/products.js`
- [ ] Filter `category` dan `search` bekerja secara *case-insensitive*
- [ ] Filter `minPrice` dan `maxPrice` menangani input non-angka dengan status `400`
- [ ] Seluruh query parameter pada `GET /products` bersifat opsional dan dapat dikombinasikan
- [ ] `GET /products/:id` mengembalikan `200` saat ditemukan, `400` saat `:id` bukan angka, dan `404` saat ID tidak ada

---

[← Kembali ke Daftar Assignment](../README.md)
