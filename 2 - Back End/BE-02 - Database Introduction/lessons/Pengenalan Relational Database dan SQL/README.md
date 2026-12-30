# Pengenalan Relational Database & SQL Dasar

## Tujuan Pembelajaran

- Memahami peran database persisten, perbedaan mendasar RDBMS (SQL) vs NoSQL, serta anatomi tabel, baris (*row*), kolom (*column*), **Primary Key**, **Foreign Key**, dan **Constraint**
- Mampu menulis perintah **DDL (*Data Definition Language*)** di PostgreSQL (`CREATE DATABASE`, `CREATE TABLE`, `ALTER TABLE`, `DROP TABLE`) dengan tipe data yang tepat
- Mampu menjalankan operasi **DML (*Data Manipulation Language*)** dan **DQL (*Data Query Language*)** (`INSERT`, `SELECT`, `UPDATE`, `DELETE`) secara aman
- Mampu menyusun query analitik menggunakan `WHERE`, `ILIKE`, `BETWEEN`, `ORDER BY`, `LIMIT` / `OFFSET`, serta fungsi agregasi (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING`)

## Gambaran & Alur Konsep

**SQL (*Structured Query Language*)** adalah bahasa standar untuk berinteraksi dengan database relasional seperti **PostgreSQL**. Perintah SQL dikelompokkan berdasarkan fungsinya, sementara mesin pencari query (*query planner*) mengevaluasi sebuah klausa `SELECT` dengan urutan logis yang ketat dari pembacaan sumber tabel hingga pemotongan jumlah baris hasil.

```mermaid
flowchart LR
    subgraph Kategori_SQL["Kelompok Perintah SQL"]
        DDL["DDL (Struktur): CREATE, ALTER, DROP"]
        DML["DML (Mutasi Data): INSERT, UPDATE, DELETE"]
        DQL["DQL (Pembacaan): SELECT"]
    end
    F["1. FROM"] --> W["2. WHERE"]
    W --> G["3. GROUP BY"]
    G --> H["4. HAVING"]
    H --> S["5. SELECT"]
    S --> O["6. ORDER BY"]
    O --> L["7. LIMIT & OFFSET"]
```

## Pembahasan Materi Inti

### 1. RDBMS, Kunci Tabel, dan Constraint Integritas Data

Dalam **Relational Database Management System (RDBMS)** seperti PostgreSQL, data disimpan dalam tabel-tabel terstruktur yang saling terhubung agar tidak terjadi duplikasi data (*redundancy*). Setiap tabel tersusun atas:
- **Kolom (*Column / Attribute*)**: mendefinisikan nama field dan tipe data yang seragam (misalnya `VARCHAR(120)`, `INTEGER`, `BOOLEAN`, `TIMESTAMPTZ`).
- **Baris (*Row / Record / Tuple*)**: satu entri data utuh di dalam tabel.
- **Primary Key (`PRIMARY KEY`)**: identitas unik sebuah baris yang otomatis menerapkan aturan `UNIQUE` sekaligus `NOT NULL` (contoh: `id SERIAL PRIMARY KEY`).
- **Foreign Key (`REFERENCES`)**: kolom penunjuk yang merujuk ke Primary Key tabel lain untuk menjaga konsistensi relasi antar-tabel (*referential integrity*).

Selain kunci, PostgreSQL menegakkan **Constraint** langsung di lapisan penyimpanan: `NOT NULL` (wajib diisi), `UNIQUE` (menolak duplikasi seperti email/ISBN), `DEFAULT` (mengisi nilai bawaan otomatis), dan `CHECK` (memvalidasi ekspresi logika seperti `CHECK (price >= 0)`).

### 2. Data Definition Language (DDL) — Mengelola Struktur Skema

DDL digunakan saat membuat atau memodifikasi kerangka tabel:

```sql
CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  sku VARCHAR(30) UNIQUE NOT NULL,
  name VARCHAR(120) NOT NULL,
  category VARCHAR(50) NOT NULL,
  price INTEGER NOT NULL CHECK (price >= 0),
  stock INTEGER NOT NULL DEFAULT 0 CHECK (stock >= 0),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Menambah kolom baru pada tabel yang sudah berisi data tanpa menghapus isinya
ALTER TABLE products
ADD COLUMN discount_percent INTEGER NOT NULL DEFAULT 0
CHECK (discount_percent BETWEEN 0 AND 100);
```

### 3. Data Manipulation & Query Language (DML & DQL)

Setelah tabel terbentuk, kita memanipulasi baris data dengan `INSERT`, `SELECT`, `UPDATE`, dan `DELETE`. Di PostgreSQL, klausa `RETURNING *` sangat berguna karena langsung mengembalikan baris yang baru saja ditambahkan, diubah, atau dihapus dalam satu kali eksekusi tanpa perlu melakukan `SELECT` tambahan:

```sql
-- Menambahkan data dan langsung membaca ID yang ter-generate
INSERT INTO products (sku, name, category, price, stock)
VALUES ('KB-001', 'Mechanical Keyboard 75%', 'electronics', 750000, 15)
RETURNING id, sku, name, created_at;

-- Memperbarui stok dengan klausa WHERE yang spesifik
UPDATE products
SET stock = stock - 1
WHERE sku = 'KB-001' AND stock > 0
RETURNING id, sku, stock;
```

### 4. Filtering, Pagination, dan Agregasi (`WHERE` vs `HAVING`)

Saat mengambil data dengan `SELECT`, pahami perbedaan tajam antara `WHERE` dan `HAVING`:
- **`WHERE`** menyaring **baris individu sebelum** pengelompokan `GROUP BY` dilakukan (tidak boleh berisi fungsi agregat seperti `COUNT(*)`).
- **`HAVING`** menyaring **kelompok hasil agregasi sesudah** `GROUP BY` selesai dihitung.

Untuk kebutuhan halaman katalog (*pagination*), kombinasikan `ORDER BY`, `LIMIT` (jumlah item per halaman), dan `OFFSET` (`(page - 1) * limit`).

## Contoh Implementasi Lengkap

Berikut skrip SQL end-to-end yang mendemonstrasikan pembuatan skema katalog toko, pengisian multi-baris, pembaruan aman, pencarian berfilter, dan laporan agregasi inventaris per kategori:

```sql
DROP TABLE IF EXISTS products;

CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name VARCHAR(120) NOT NULL,
  category VARCHAR(50) NOT NULL,
  price INTEGER NOT NULL CHECK (price >= 0),
  stock INTEGER NOT NULL DEFAULT 0 CHECK (stock >= 0),
  discount_percent INTEGER NOT NULL DEFAULT 0 CHECK (discount_percent BETWEEN 0 AND 100),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

INSERT INTO products (name, category, price, stock, discount_percent)
VALUES
  ('Mechanical Keyboard', 'electronics', 750000, 15, 10),
  ('Wireless Gaming Mouse', 'electronics', 350000, 30, 0),
  ('27-Inch 4K Monitor', 'electronics', 4200000, 8, 15),
  ('Felt Desk Mat XL', 'accessories', 120000, 50, 0),
  ('USB-C Hub 7-in-1', 'accessories', 280000, 22, 5),
  ('Ergonomic Office Chair', 'furniture', 1950000, 6, 20);

-- 1. Pencarian produk case-insensitive beserta perhitungan harga setelah diskon
SELECT
  id,
  name,
  category,
  price AS original_price,
  discount_percent,
  ROUND(price * (100 - discount_percent) / 100.0)::INTEGER AS final_price
FROM products
WHERE name ILIKE '%mouse%' OR category = 'electronics'
ORDER BY final_price ASC;

-- 2. Laporan ringkasan inventaris per kategori (hanya kategori dengan >= 2 produk aktif)
SELECT
  category,
  COUNT(*) AS total_products,
  SUM(stock) AS total_units,
  ROUND(AVG(price), 0)::INTEGER AS avg_price,
  SUM(price * stock) AS total_asset_value
FROM products
WHERE stock > 0
GROUP BY category
HAVING COUNT(*) >= 2
ORDER BY total_asset_value DESC;
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Menjalankan `UPDATE` atau `DELETE` tanpa klausa `WHERE`:**
  *Penyebab:* Langsung mengeksekusi `UPDATE products SET price = 100000;` sehingga seluruh ribuan produk di tabel berubah harganya menjadi sama.
  *Solusi:* Biasakan menulis dan menguji `SELECT * FROM products WHERE ...` terlebih dahulu untuk memverifikasi baris target, baru ganti kata `SELECT * FROM` menjadi `DELETE FROM` atau `UPDATE`.
- **Menggunakan tanda kutip ganda `"..."` untuk nilai teks:**
  *Penyebab:* Terbiasa di JavaScript sehingga menulis `WHERE category = "electronics"`. Di PostgreSQL, kutip ganda `"..."` berarti **nama identifier/kolom**, sedangkan string literal **wajib** memakai kutip tunggal `'...'`.
  *Solusi:* Selalu gunakan kutip tunggal `'electronics'` untuk nilai teks.
- **Memeriksa nilai kosong dengan `= NULL` atau `!= NULL`:**
  *Penyebab:* Di SQL, `NULL` berarti "tidak diketahui", sehingga ekspresi `column = NULL` selalu menghasilkan `UNKNOWN` (tidak pernah `TRUE`).
  *Solusi:* Gunakan `WHERE deleted_at IS NULL` atau `WHERE deleted_at IS NOT NULL`.
- **Menaruh fungsi agregat di dalam `WHERE` (`WHERE COUNT(*) > 2`):**
  *Penyebab:* `WHERE` dievaluasi sebelum `GROUP BY` terbentuk.
  *Solusi:* Pindahkan syarat fungsi agregat ke dalam klausa `HAVING COUNT(*) > 2`.

## Checklist Pemahaman

- [ ] Mampu menjelaskan perbedaan fungsi Primary Key, Foreign Key, `UNIQUE`, `NOT NULL`, dan `CHECK` constraint
- [ ] Mampu membuat dan memodifikasi skema tabel PostgreSQL menggunakan `CREATE TABLE` dan `ALTER TABLE`
- [ ] Dapat menulis query `INSERT`, `UPDATE`, dan `DELETE` yang aman dengan klausa `WHERE` serta `RETURNING *`
- [ ] Memahami urutan evaluasi logis `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`

---

[← Kembali ke Daftar Lessons](../README.md)
