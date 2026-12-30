# Assignment 2 - Insert dan Query Dasar Produk

## Gambaran Tugas

Setelah memahami cara mendefinisikan struktur tabel, langkah berikutnya bagi seorang Back-End Developer adalah mengisi data awal (*seeding*) dan mengambil data sesuai kebutuhan tampilan aplikasi menggunakan perintah **DML (*Data Manipulation Language*)** dan **DQL (*Data Query Language*)**.

Pada tugas ini, kamu akan merancang tabel `products` untuk katalog toko digital, memasukkan minimal **10 data produk realistis** dari berbagai kategori, serta menulis serangkaian query `SELECT` dengan proyeksi kolom tertentu, pengurutan (`ORDER BY`), dan pembatasan baris (`LIMIT`).

## Prasyarat & Struktur Folder

Gunakan database `vica_bootcamp` yang sudah dibuat pada Assignment 1. Tambahkan file kedua bernama `02-products-seed.sql` di dalam folder tugas SQL-mu:

```txt
sql-bootcamp-labs/
├── 01-setup-students.sql
└── 02-products-seed.sql
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Struktur Tabel `products`:**
   Di bagian atas `02-products-seed.sql`, tulis `DROP TABLE IF EXISTS products;` diikuti `CREATE TABLE products` dengan kolom `id`, `name`, `category`, `price`, `stock`, dan `created_at`. Tambahkan constraint `CHECK (price >= 0)` dan `CHECK (stock >= 0)` agar tidak ada harga atau stok bernilai negatif.
2. **Langkah 2 — Masukkan Minimal 10 Data Produk (`INSERT INTO`):**
   Gunakan satu perintah multi-row `INSERT INTO products (name, category, price, stock) VALUES ...` untuk memasukkan minimal **10 produk** yang tersebar di **minimal 3 kategori berbeda** (contoh: `'electronics'`, `'accessories'`, `'furniture'`, atau `'books'`) dengan variasi harga dari puluhan ribu hingga jutaan rupiah, serta variasi stok (sertakan setidaknya 1–2 produk dengan stok sedikit seperti `2` atau `3`).
3. **Langkah 3 — Tulis Query 1 (Seluruh Data Produk):**
   Tulis query `SELECT * FROM products ORDER BY id ASC;` untuk menampilkan seluruh kolom dari semua produk.
4. **Langkah 4 — Tulis Query 2 (Proyeksi Kolom Spesifik & Alias):**
   Tulis query yang hanya menampilkan kolom `name AS product_name`, `category`, dan `price` diurutkan berdasarkan nama produk sesuai abjad (`ORDER BY name ASC`).
5. **Langkah 5 — Tulis Query 3 (5 Produk Termurah):**
   Tulis query yang menampilkan `id`, `name`, `category`, dan `price` untuk **5 produk dengan harga paling rendah** menggunakan `ORDER BY price ASC LIMIT 5`.
6. **Langkah 6 — Tulis Query 4 (Daftar Kategori Unik):**
   Tulis query `SELECT DISTINCT category FROM products ORDER BY category ASC;` untuk melihat daftar kategori unik yang tersedia di katalog toko.

## Spesifikasi Teknis & Contoh Input / Output

**Spesifikasi Tabel `products`:**

| Kolom | Tipe Data | Constraint |
| --- | --- | --- |
| `id` | `SERIAL` | `PRIMARY KEY` |
| `name` | `VARCHAR(120)` | `NOT NULL` |
| `category` | `VARCHAR(50)` | `NOT NULL` |
| `price` | `INTEGER` | `NOT NULL CHECK (price >= 0)` |
| `stock` | `INTEGER` | `NOT NULL DEFAULT 0 CHECK (stock >= 0)` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` |

**Contoh Query & Output 5 Produk Termurah (`ORDER BY price ASC LIMIT 5`):**

```sql
SELECT id, name, category, price
FROM products
ORDER BY price ASC, id ASC
LIMIT 5;
```

```txt
 id |         name          |  category   | price
----+-----------------------+-------------+--------
  6 | USB-C Braided Cable   | accessories |  65000
  4 | Felt Desk Mat XL      | accessories | 120000
  9 | Laptop Aluminum Stand | accessories | 185000
  2 | Wireless Silent Mouse | electronics | 240000
  7 | Ergonomic Foot Rest   | furniture   | 290000
(5 rows)
```

## Panduan Pengujian Mandiri

1. Eksekusi file `02-products-seed.sql` menggunakan perintah:
   ```bash
   psql -U postgres -d vica_bootcamp -f 02-products-seed.sql
   ```
2. Pastikan jumlah baris hasil `INSERT` menunjukkan `INSERT 0 10` (atau lebih bila kamu menambahkan lebih dari 10 produk).
3. Periksa output `SELECT DISTINCT category FROM products;` dan pastikan terdapat minimal 3 baris kategori yang berbeda (perhatikan konsistensi penulisan huruf kecil pada nama kategori agar `'Electronics'` dan `'electronics'` tidak terpecah menjadi dua kategori berbeda).
4. Periksa output 5 produk termurah dan pastikan urutannya benar-benar naik dari harga terendah ke harga lebih tinggi serta hanya menampilkan maksimal 5 baris.

## Checklist Pengumpulan

- [ ] Tabel `products` memiliki constraint `PRIMARY KEY`, `NOT NULL`, `DEFAULT`, serta `CHECK` untuk `price` dan `stock`
- [ ] Minimal 10 produk realistis dari minimal 3 kategori berbeda dimasukkan lewat `02-products-seed.sql`
- [ ] Terdapat query untuk menampilkan seluruh produk, proyeksi kolom `name` & `price`, 5 produk termurah, serta daftar kategori unik
- [ ] Semua string literal di SQL menggunakan tanda kutip tunggal `'...'` sesuai standar PostgreSQL
- [ ] File `02-products-seed.sql` diberi komentar SQL (`-- Query 1: ...`) di atas tiap bagian query agar mudah dibaca

---

[← Kembali ke Daftar Assignment](../README.md)
