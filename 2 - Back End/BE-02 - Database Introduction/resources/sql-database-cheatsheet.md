# Cheatsheet — PostgreSQL & SQL Dasar

## 1. Perintah Terminal `psql` & Meta-Commands

```bash
psql -U postgres                                    # Masuk ke shell interaktif PostgreSQL sebagai user postgres
psql -U postgres -h localhost -p 5432 -d app_db     # Masuk langsung ke database tertentu
psql -U postgres -d app_db -f schema.sql            # Jalankan seluruh isi file .sql ke database target
```

**Meta-Command di Dalam Shell `psql`:**

| Perintah | Kegunaan |
| --- | --- |
| `\l` | Menampilkan daftar seluruh database di server PostgreSQL |
| `\c <nama_db>` | Berpindah koneksi aktif ke database `<nama_db>` |
| `\dt` | Menampilkan daftar seluruh tabel di schema aktif (`public`) |
| `\d <nama_tabel>` | Menampilkan detail kolom, tipe data, index, dan constraint tabel |
| `\du` | Menampilkan daftar user/role PostgreSQL beserta hak aksesnya |
| `\i <path/file.sql>` | Mengeksekusi file SQL eksternal dari dalam sesi `psql` |
| `\x` | Mengaktifkan/mematikan tampilan vertikal (*expanded display*) untuk tabel lebar |
| `\timing` | Menampilkan durasi eksekusi setiap query dalam satuan milidetik |
| `\q` | Keluar dari shell `psql` |

---

## 2. Referensi Tipe Data PostgreSQL yang Paling Sering Dipakai

| Kategori | Tipe Data PostgreSQL | Kapan Digunakan |
| --- | --- | --- |
| Auto-Increment ID | `SERIAL` / `BIGSERIAL` | Primary Key integer yang bertambah otomatis (`1, 2, 3, ...`) |
| UUID | `UUID` (`DEFAULT gen_random_uuid()`) | Primary Key unik terdistribusi yang tidak mudah ditebak urutannya |
| Teks Pendek | `VARCHAR(n)` | Teks dengan batas panjang maksimum jelas (email, SKU, nomor telepon) |
| Teks Panjang | `TEXT` | Deskripsi artikel, alamat lengkap, atau isi catatan tanpa batas kaku |
| Bilangan Bulat | `INTEGER` / `BIGINT` | Stok barang, tahun terbit, harga dalam satuan terkecil (Rupiah utuh) |
| Desimal Presisi | `NUMERIC(precision, scale)` | Nilai uang pecahan/pajak presisi tinggi (mis. `NUMERIC(12, 2)`), hindari `FLOAT` |
| Boolean | `BOOLEAN` | Flag benar/salah (`TRUE`, `FALSE`) seperti `is_active`, `is_published` |
| Waktu & Tanggal | `DATE`, `TIMESTAMPTZ` | `DATE` untuk tanggal lahir; `TIMESTAMPTZ` (*timestamp with time zone*) untuk `created_at` |
| Data Semi-Terstruktur | `JSONB` | Menyimpan metadata dinamis berformat JSON yang tetap bisa di-index |

---

## 3. DDL (Data Definition Language) — Struktur Tabel & Constraint

```sql
-- Membuat & menghapus database
CREATE DATABASE store_db;
DROP DATABASE IF EXISTS store_db;

-- Membuat tabel lengkap dengan berbagai constraint
CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  sku VARCHAR(40) UNIQUE NOT NULL,
  name VARCHAR(120) NOT NULL,
  category VARCHAR(50) NOT NULL,
  price INTEGER NOT NULL CHECK (price >= 0),
  stock INTEGER NOT NULL DEFAULT 0 CHECK (stock >= 0),
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Memodifikasi tabel yang sudah ada (ALTER TABLE)
ALTER TABLE products ADD COLUMN discount_percent INTEGER NOT NULL DEFAULT 0;
ALTER TABLE products ADD CONSTRAINT chk_discount_range CHECK (discount_percent BETWEEN 0 AND 100);
ALTER TABLE products RENAME COLUMN is_active TO is_available;
ALTER TABLE products ALTER COLUMN category SET DEFAULT 'general';
ALTER TABLE products DROP COLUMN IF EXISTS legacy_notes;

-- Membuat index untuk mempercepat pencarian WHERE / ORDER BY
CREATE INDEX idx_products_category ON products (category);

-- Menghapus seluruh isi tabel + reset urutan SERIAL (hati-hati!)
TRUNCATE TABLE products RESTART IDENTITY CASCADE;
```

---

## 4. Operator Filtering (`WHERE`) di PostgreSQL

| Operator | Contoh Ekspresi `WHERE` | Penjelasan |
| --- | --- | --- |
| `=`, `<>` / `!=` | `category = 'electronics'` | Persamaan atau ketidaksamaan eksak |
| `<`, `<=`, `>`, `>=` | `price >= 100000 AND stock > 0` | Perbandingan numerik atau tanggal |
| `BETWEEN ... AND ...` | `price BETWEEN 100000 AND 500000` | Rentang inklusif (setara `>= 100000 AND <= 500000`) |
| `IN (...)` / `NOT IN` | `category IN ('books', 'electronics')` | Mencocokkan nilai terhadap daftar pilihan |
| `LIKE` | `sku LIKE 'KB-%'` | Pencarian pola *case-sensitive* (`%` = banyak karakter, `_` = 1 karakter) |
| `ILIKE` | `name ILIKE '%keyboard%'` | Pencarian pola **case-insensitive** khas PostgreSQL |
| `IS NULL` / `IS NOT NULL` | `deleted_at IS NULL` | Memeriksa apakah kolom bernilai `NULL` (jangan pernah tulis `= NULL`) |

---

## 5. Pola DML, Pagination, dan Agregasi Produksi

```sql
-- 1. INSERT satu atau banyak baris sekaligus + RETURNING
INSERT INTO products (sku, name, category, price, stock)
VALUES
  ('KB-01', 'Mechanical Keyboard', 'electronics', 750000, 12),
  ('MS-01', 'Wireless Mouse', 'electronics', 250000, 30)
RETURNING id, sku, name;

-- 2. UPSERT (Insert atau Update otomatis jika terjadi duplikasi UNIQUE constraint)
INSERT INTO products (sku, name, category, price, stock)
VALUES ('KB-01', 'Mechanical Keyboard V2', 'electronics', 790000, 20)
ON CONFLICT (sku)
DO UPDATE SET
  price = EXCLUDED.price,
  stock = products.stock + EXCLUDED.stock
RETURNING *;

-- 3. SELECT dengan Pagination (Halaman ke-2, 10 data per halaman -> OFFSET (2 - 1) * 10 = 10)
SELECT id, sku, name, price, stock
FROM products
WHERE is_available = TRUE AND stock > 0
ORDER BY created_at DESC, id DESC
LIMIT 10 OFFSET 10;

-- 4. UPDATE & DELETE aman menggunakan transaksi manual bila menguji di console
BEGIN;
UPDATE products SET price = ROUND(price * 1.10)::INTEGER WHERE category = 'electronics' RETURNING id, name, price;
-- Periksa hasil output di layar: jalankan COMMIT; jika sudah tepat, atau ROLLBACK; jika salah target!
COMMIT;

-- 5. Agregasi Laporan dengan GROUP BY, HAVING, dan COALESCE
SELECT
  category,
  COUNT(*) AS total_items,
  COALESCE(SUM(stock), 0) AS total_stock,
  MIN(price) AS cheapest_price,
  MAX(price) AS highest_price,
  ROUND(AVG(price), 0)::INTEGER AS average_price
FROM products
WHERE is_available = TRUE
GROUP BY category
HAVING COUNT(*) >= 2
ORDER BY total_items DESC;
```

---

## 6. Lookup Error PostgreSQL Umum & Solusinya

| Kode SQLSTATE | Pesan Error PostgreSQL | Penyebab & Solusi |
| --- | --- | --- |
| `42703` | `column "..." does not exist` | Salah eja nama kolom, atau tidak sengaja membungkus nilai teks dengan kutip ganda `"teks"` alih-alih `'teks'` |
| `23505` | `duplicate key value violates unique constraint` | Mencoba menyimpan nilai kembar pada kolom ber-constraint `PRIMARY KEY` atau `UNIQUE` |
| `23502` | `null value in column "..." violates not-null constraint` | Kolom wajib (`NOT NULL` tanpa `DEFAULT`) tidak disertakan pada perintah `INSERT` |
| `23514` | `new row for relation "..." violates check constraint` | Nilai melanggar aturan `CHECK` (misalnya mengisi harga negatif atau diskon `120`) |
| `23503` | `insert or update on table "..." violates foreign key constraint` | Nilai Foreign Key merujuk pada ID tabel induk yang tidak ada (atau mencoba menghapus induk yang masih dipakai) |
| `42803` | `column "..." must appear in the GROUP BY clause` | Menuliskan kolom non-agregat di `SELECT` tanpa mendaftarkannya di dalam `GROUP BY` |

---

[← Kembali ke Daftar Resources](./README.md)
