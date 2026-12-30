# Assignment 4 - Skema Katalog Toko dan Agregasi SQL

## Gambaran Tugas

Selain melakukan operasi CRUD per baris, backend developer sering diminta menyediakan endpoint analitik atau laporan ringkasan (*dashboard summary*) untuk tim bisnis—seperti menghitung total produk, jumlah unit stok gudang, rata-rata harga per kategori, hingga menghitung harga jual akhir setelah potongan diskon.

Pada tugas ini, kamu akan memodifikasi skema tabel yang sudah ada tanpa menghapus datanya menggunakan `ALTER TABLE`, menambahkan data diskon yang bervariasi, menyusun laporan agregasi menggunakan `GROUP BY` dan `HAVING`, serta menghitung kolom turunan (*computed column*) `final_price` di dalam SQL.

## Prasyarat & Struktur Folder

Pastikan tabel `products` dari tugas sebelumnya sudah tersedia di database `vica_bootcamp` (jalankan kembali `02-products-seed.sql` terlebih dahulu jika kamu ingin memulai dari 10+ produk awal yang bersih). Buat file keempat bernama `04-catalog-aggregation.sql`:

```txt
sql-bootcamp-labs/
├── 01-setup-students.sql
├── 02-products-seed.sql
├── 03-filter-update-delete.sql
└── 04-catalog-aggregation.sql
```

## Langkah Pengerjaan

1. **Langkah 1 — Evolusi Skema dengan `ALTER TABLE`:**
   Tambahkan kolom `discount_percent` pada tabel `products` menggunakan `ALTER TABLE products ADD COLUMN IF NOT EXISTS discount_percent INTEGER NOT NULL DEFAULT 0 CHECK (discount_percent BETWEEN 0 AND 100);`. Constraint `CHECK` ini menjamin tidak akan pernah ada diskon minus atau di atas `100%`.
2. **Langkah 2 — Berikan Variasi Diskon pada Beberapa Produk:**
   Tulis 2–3 perintah `UPDATE products SET discount_percent = ... WHERE ...;` untuk memberikan diskon (misalnya `10%`, `15%`, dan `25%`) pada beberapa produk terpilih agar perhitungan harga akhir nantinya dapat diuji dengan nyata.
3. **Langkah 3 — Buat Query Laporan Inventaris per Kategori (`GROUP BY` & `HAVING`):**
   Tulis query agregasi pada tabel `products` (hanya untuk produk aktif yang memiliki `stock > 0` menggunakan `WHERE stock > 0`) yang mengelompokkan baris berdasarkan `category` dan menampilkan:
   - `category`
   - `total_products` (`COUNT(*)`)
   - `total_stock` (`SUM(stock)`)
   - `min_price` (`MIN(price)`)
   - `max_price` (`MAX(price)`)
   - `avg_price` (`ROUND(AVG(price), 0)::INTEGER`)
   - `inventory_value` (`SUM(price * stock)` — total nilai aset stok pada kategori tersebut)
   Saring hasil kelompok dengan `HAVING COUNT(*) >= 2` sehingga hanya kategori yang memiliki minimal 2 produk aktif yang masuk ke laporan, lalu urutkan berdasarkan `inventory_value DESC`.
4. **Langkah 4 — Buat Query Katalog Harga Akhir Setelah Diskon (`final_price`):**
   Tulis query `SELECT` yang menampilkan `id`, `name`, `category`, `price AS original_price`, `discount_percent`, dan perhitungan `ROUND(price * (100 - discount_percent) / 100.0)::INTEGER AS final_price`, diurutkan dari `final_price DESC`.

## Spesifikasi Teknis & Contoh Input / Output

**Aturan Kolom Baru & Rumus Perhitungan:**

| Elemen | Spesifikasi SQL | Penjelasan |
| --- | --- | --- |
| `discount_percent` | `INTEGER NOT NULL DEFAULT 0 CHECK (discount_percent BETWEEN 0 AND 100)` | Persentase diskon dalam bilangan bulat `0` s/d `100` |
| Filter pra-agregasi | `WHERE stock > 0` | Menyaring baris produk yang masih tersedia sebelum dikelompokkan |
| Filter pasca-agregasi | `HAVING COUNT(*) >= 2` | Menyaring kelompok kategori yang memiliki minimal 2 item |
| Rumus `final_price` | `ROUND(price * (100 - discount_percent) / 100.0)::INTEGER` | Menghitung harga bersih setelah dikurangi persentase diskon |

**Contoh Output Query Laporan Agregasi per Kategori:**

```txt
  category   | total_products | total_stock | min_price | max_price | avg_price | inventory_value
-------------+----------------+-------------+-----------+-----------+-----------+-----------------
 electronics |              4 |          62 |    240000 |   2500000 |    960000 |        41850000
 furniture   |              3 |          24 |    290000 |   1850000 |   1030000 |        21460000
 accessories |              3 |          95 |     65000 |    185000 |    123333 |        10725000
(3 rows)
```

**Contoh Output Query Harga Akhir Setelah Diskon (`final_price`):**

```txt
 id |         name          |  category   | original_price | discount_percent | final_price
----+-----------------------+-------------+----------------+------------------+-------------
  5 | 27-Inch IPS Monitor   | electronics |        2500000 |               10 |     2250000
  8 | Ergonomic Mesh Chair  | furniture   |        1850000 |               20 |     1480000
  1 | Mechanical Keyboard   | electronics |         750000 |               15 |      637500
  4 | Felt Desk Mat XL      | accessories |         120000 |                0 |      120000
```

## Panduan Pengujian Mandiri

1. Jalankan `02-products-seed.sql` diikuti `04-catalog-aggregation.sql` pada database `vica_bootcamp`.
2. Uji constraint `CHECK` secara manual di console `psql`/pgAdmin:
   ```sql
   UPDATE products SET discount_percent = 150 WHERE id = 1;
   ```
   Pastikan PostgreSQL menolak perubahan tersebut dengan error `violates check constraint`.
3. Untuk menguji klausa `HAVING COUNT(*) >= 2`, tambahkan sementara 1 produk dengan kategori unik baru (misal `'stationery'`), jalankan ulang query laporan agregasi, dan pastikan kategori `'stationery'` yang baru berisi 1 produk tersebut **tidak muncul** di tabel laporan.
4. Cek setidaknya dua baris pada output `final_price`: pastikan produk berdiskon `0%` memiliki `final_price = original_price`, dan produk berdiskon `10%` berkurang tepat sepersepuluh dari harga aslinya.

## Checklist Pengumpulan

- [ ] Kolom `discount_percent` ditambahkan menggunakan `ALTER TABLE` lengkap dengan `DEFAULT 0` dan `CHECK (discount_percent BETWEEN 0 AND 100)`
- [ ] Terdapat update pemberian diskon pada beberapa produk untuk menguji rumus diskon
- [ ] Query agregasi memakai `WHERE` (sebelum `GROUP BY`) dan `HAVING COUNT(*) >= 2` (sesudah `GROUP BY`) dengan benar
- [ ] Seluruh fungsi agregat (`COUNT`, `SUM`, `MIN`, `MAX`, `AVG`) memiliki alias kolom (`AS ...`) yang rapi dan deskriptif
- [ ] Perhitungan `final_price` akurat tanpa kesalahan pembagian bilangan bulat (*integer division truncation*) dan diurutkan `DESC`

---

[← Kembali ke Daftar Assignment](../README.md)
