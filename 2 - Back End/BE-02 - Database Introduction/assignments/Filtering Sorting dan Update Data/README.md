# Assignment 3 - Filtering Sorting dan Update Data

## Gambaran Tugas

Di lingkungan operasional e-commerce sehari-hari, database tidak hanya dibaca secara keseluruhan, melainkan terus-menerus disaring berdasarkan kata kunci pencarian pelanggan, difilter berdasarkan rentang harga dan ketersediaan stok, disesuaikan harganya ketika ada penyesuaian tarif kategori, serta dibersihkan dari item uji coba yang sudah tidak memiliki stok.

Pada tugas ini, kamu akan melatih ketelitian menulis klausa `WHERE` menggunakan operator pencarian teks *case-insensitive* (`ILIKE`), rentang nilai (`BETWEEN`), operator logika (`AND` / `IN`), serta mutasi data yang aman menggunakan `UPDATE ... WHERE ... RETURNING *` dan `DELETE ... WHERE ... RETURNING *`.

## Prasyarat & Struktur Folder

Pastikan tabel `products` dari `02-products-seed.sql` sudah terisi minimal 10 produk di database `vica_bootcamp`. Buat file baru bernama `03-filter-update-delete.sql`:

```txt
sql-bootcamp-labs/
├── 01-setup-students.sql
├── 02-products-seed.sql
└── 03-filter-update-delete.sql
```

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan Produk Uji Coba Stok Kosong:**
   Di awal `03-filter-update-delete.sql`, tambahkan 1 produk baru yang memiliki `stock = 0` (misalnya `'Discontinued Webcam'`, kategori `'electronics'`, harga `195000`, `stock = 0`) menggunakan `INSERT INTO ... RETURNING *;` agar kamu memiliki target data aman untuk skenario penghapusan nanti.
2. **Langkah 2 — Pencarian Nama Produk Case-Insensitive (`ILIKE`):**
   Tulis query `SELECT` yang mencari seluruh produk yang namanya mengandung kata tertentu (misalnya `'%mouse%'` atau `'%desk%'` menyesuaikan data produkmu) menggunakan operator `ILIKE` agar pencarian tetap cocok baik huruf besar maupun kecil. Urutkan hasilnya dari harga termurah.
3. **Langkah 3 — Filter Rentang Harga & Ketersediaan Stok (`BETWEEN` + `AND`):**
   Tulis query `SELECT id, name, category, price, stock` yang menampilkan produk dengan `price BETWEEN 100000 AND 500000` **dan** `stock > 0`, diurutkan dari harga tertinggi (`ORDER BY price DESC`).
4. **Langkah 4 — Penyesuaian Kenaikan Harga `10%` pada Satu Kategori (`UPDATE ... WHERE`):**
   Tulis perintah `UPDATE` untuk menaikkan harga sebesar `10%` (`price = ROUND(price * 1.10)::INTEGER`) khusus untuk satu kategori pilihanmu (misalnya `WHERE category = 'electronics'`). Sertakan klausa `RETURNING id, name, category, price AS updated_price;` agar baris yang berubah langsung terlihat.
5. **Langkah 5 — Pembersihan Produk Stok Habis (`DELETE ... WHERE`):**
   Tulis perintah `DELETE FROM products WHERE stock = 0 RETURNING id, name, stock;` untuk menghapus produk yang stoknya habis.

## Spesifikasi Teknis & Contoh Input / Output

| No | Operasi SQL | Klausa Wajib | Tujuan Bisnis |
| --- | --- | --- | --- |
| 1 | `INSERT` | `stock = 0`, `RETURNING *` | Menyiapkan data produk habis stok untuk diuji |
| 2 | `SELECT` | `WHERE name ILIKE '%...%'` | Pencarian produk berdasarkan kata kunci tanpa peduli huruf besar/kecil |
| 3 | `SELECT` | `WHERE price BETWEEN 100000 AND 500000 AND stock > 0` | Menampilkan produk siap jual pada rentang harga menengah |
| 4 | `UPDATE` | `SET price = ... WHERE category = '...' RETURNING *` | Menaikkan harga seluruh produk di satu kategori sebesar 10% |
| 5 | `DELETE` | `WHERE stock = 0 RETURNING *` | Menghapus produk yang stoknya kosong tanpa menyentuh produk lain |

**Contoh Query & Hasil `UPDATE` Kenaikan Harga 10%:**

```sql
-- Tips aman: jalankan SELECT dengan WHERE yang sama terlebih dahulu sebelum UPDATE
SELECT id, name, price FROM products WHERE category = 'electronics';

UPDATE products
SET price = ROUND(price * 1.10)::INTEGER
WHERE category = 'electronics'
RETURNING id, name, category, price AS updated_price;
```

```txt
 id |          name          |  category   | updated_price
----+------------------------+-------------+---------------
  1 | Mechanical Keyboard    | electronics |        825000
  2 | Wireless Silent Mouse  | electronics |        264000
  5 | 27-Inch IPS Monitor    | electronics |       2750000
 11 | Discontinued Webcam    | electronics |        214500
(4 rows)
```

**Contoh Query & Hasil `DELETE` Produk Stok 0:**

```sql
DELETE FROM products
WHERE stock = 0
RETURNING id, name, stock;
```

```txt
 id |        name         | stock
----+---------------------+-------
 11 | Discontinued Webcam |     0
(1 row)
```

## Panduan Pengujian Mandiri

1. Sebelum menjalankan `03-filter-update-delete.sql`, jalankan ulang `02-products-seed.sql` agar harga dan isi tabel kembali ke kondisi awal yang bersih.
2. Jalankan `psql -U postgres -d vica_bootcamp -f 03-filter-update-delete.sql` dan amati output setiap blok perintah:
   - Pastikan query `ILIKE` berhasil menemukan produk meskipun pola pencarian ditulis dengan huruf kapital acak (misal `'%MoUsE%'`).
   - Pastikan produk `stock = 0` **tidak ikut tampil** pada query Langkah 3 meskipun harganya berada di antara `100000` dan `500000`.
   - Hitung manual satu sampel harga pada kategori yang di-update (misal `750000 * 1.10 = 825000`) untuk memverifikasi perhitungan `10%`.
   - Pastikan setelah `DELETE`, produk lain yang memiliki `stock > 0` masih utuh di tabel `products`.

## Checklist Pengumpulan

- [ ] Pencarian teks menggunakan `ILIKE` dan berfungsi secara *case-insensitive*
- [ ] Filter rentang harga menggunakan `BETWEEN 100000 AND 500000` dikombinasikan dengan `AND stock > 0`
- [ ] Perintah `UPDATE` menaikkan harga `10%` hanya pada satu kategori spesifik (memiliki klausa `WHERE`) dan menyertakan `RETURNING`
- [ ] Perintah `DELETE` hanya menghapus baris yang memenuhi `WHERE stock = 0` dan menyertakan `RETURNING`
- [ ] Tidak ada perintah `UPDATE` atau `DELETE` tanpa klausa `WHERE` di dalam file SQL

---

[← Kembali ke Daftar Assignment](../README.md)
