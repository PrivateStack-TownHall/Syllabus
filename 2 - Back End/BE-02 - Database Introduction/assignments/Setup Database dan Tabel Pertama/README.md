# Assignment 1 - Setup Database dan Tabel Pertama

## Gambaran Tugas

Pada tugas sebelumnya di Express.js, seluruh data disimpan di dalam variabel array *in-memory* yang langsung hilang setiap kali server di-restart. Di aplikasi nyata, data wajib disimpan secara persisten di dalam **Relational Database Management System (RDBMS)** seperti **PostgreSQL**, lengkap dengan aturan validasi struktur (*constraints*) di level database agar data yang rusak tidak pernah bisa masuk.

Pada tugas pertama ini, kamu akan membuat database PostgreSQL baru bernama `vica_bootcamp` dan menyusun skrip DDL (*Data Definition Language*) yang idempoten (aman dijalankan ulang) untuk membangun tabel `students` beserta pengujian constraint-nya.

## Prasyarat & Struktur Folder

Pastikan layanan **PostgreSQL** sudah berjalan di komputermu dan kamu dapat mengaksesnya melalui terminal `psql` ataupun antarmuka grafis **pgAdmin 4** / **DBeaver**.

Buat folder kerja untuk menyimpan seluruh skrip SQL pada modul ini:

```txt
sql-bootcamp-labs/
└── 01-setup-students.sql
```

Perintah koneksi awal menggunakan `psql` di terminal:

```bash
psql -U postgres
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Database `vica_bootcamp`:**
   Buka `psql` atau Query Tool pgAdmin, lalu jalankan perintah pembuatan database:
   ```sql
   CREATE DATABASE vica_bootcamp;
   ```
   Setelah database dibuat, pindahkan koneksi aktifmu ke database `vica_bootcamp` (gunakan `\c vica_bootcamp` di `psql` atau buka Query Tool langsung pada database `vica_bootcamp` di pgAdmin).
2. **Langkah 2 — Tulis Skrip DDL Tabel `students` di `01-setup-students.sql`:**
   Awali file `01-setup-students.sql` dengan `DROP TABLE IF EXISTS students;` agar skrip dapat dieksekusi ulang secara bersih selama proses latihan. Selanjutnya tulis perintah `CREATE TABLE students (...)` sesuai tabel spesifikasi kolom di bawah.
3. **Langkah 3 — Masukkan Data Uji Coba Awal:**
   Di bawah perintah `CREATE TABLE` pada file yang sama, tambahkan perintah `INSERT INTO students (full_name, email, batch) VALUES ... RETURNING *;` untuk memasukkan **3 data peserta** tanpa mengisi kolom `is_active` dan `created_at` secara manual (biarkan nilai `DEFAULT` PostgreSQL bekerja).
4. **Langkah 4 — Tulis Query Verifikasi di Bagian Akhir File:**
   Tambahkan perintah `SELECT * FROM students ORDER BY id ASC;` di akhir file `01-setup-students.sql` untuk menampilkan hasil penyimpanan data.

## Spesifikasi Teknis & Contoh Input / Output

**Spesifikasi Struktur Tabel `students`:**

| Nama Kolom | Tipe Data PostgreSQL | Constraint | Keterangan |
| --- | --- | --- | --- |
| `id` | `SERIAL` | `PRIMARY KEY` | Identitas unik baris yang bertambah otomatis (`1, 2, 3, ...`) |
| `full_name` | `VARCHAR(100)` | `NOT NULL` | Nama lengkap peserta bootcamp |
| `email` | `VARCHAR(150)` | `UNIQUE NOT NULL` | Alamat email unik tiap peserta (tidak boleh kembar) |
| `batch` | `VARCHAR(20)` | `NOT NULL` | Kode angkatan belajar, misal `'Batch-01'` |
| `is_active` | `BOOLEAN` | ` NOT NULL DEFAULT TRUE` | Status keaktifan peserta |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | Waktu pembuatan baris otomatis |

**Contoh Potongan Query `INSERT` & Output Hasil `SELECT * FROM students;`:**

```sql
INSERT INTO students (full_name, email, batch)
VALUES
  ('Alya Pratama', 'alya@vica.dev', 'Batch-01'),
  ('Bima Nugraha', 'bima@vica.dev', 'Batch-01'),
  ('Citra Lestari', 'citra@vica.dev', 'Batch-02')
RETURNING *;
```

```txt
 id |   full_name   |     email      |  batch   | is_active |          created_at
----+---------------+----------------+----------+-----------+-------------------------------
  1 | Alya Pratama  | alya@vica.dev  | Batch-01 | t         | 2026-03-15 09:00:00.120+07
  2 | Bima Nugraha  | bima@vica.dev  | Batch-01 | t         | 2026-03-15 09:00:00.120+07
  3 | Citra Lestari | citra@vica.dev | Batch-02 | t         | 2026-03-15 09:00:00.120+07
(3 rows)
```

**Contoh Respon Error Saat Melanggar Constraint `UNIQUE`:**

```sql
-- Mencoba memasukkan email yang sudah terdaftar (jangan dimasukkan ke file final, cukup uji di console)
INSERT INTO students (full_name, email, batch) VALUES ('Duplikat', 'alya@vica.dev', 'Batch-01');
-- ERROR: duplicate key value violates unique constraint "students_email_key"
```

## Panduan Pengujian Mandiri

1. Jalankan keseluruhan isi file `01-setup-students.sql` menggunakan perintah `psql -U postgres -d vica_bootcamp -f 01-setup-students.sql` atau tekan tombol **Execute (F5)** di pgAdmin.
2. Jalankan perintah yang sama sekali lagi untuk memastikan skrip bersifat idempoten dan tidak memunculkan syntax error.
3. Ketik `\d students` di `psql` (atau periksa tab *Properties / Constraints* di pgAdmin) untuk memastikan Primary Key `students_pkey` dan Unique Constraint `students_email_key` benar-benar terdaftar.
4. Uji secara manual di terminal SQL: coba `INSERT` satu baris dengan `email` kembar dan satu baris dengan `full_name` bernilai `NULL`. Pastikan PostgreSQL menolak kedua perintah tersebut.

## Checklist Pengumpulan

- [ ] Database `vica_bootcamp` berhasil dibuat di PostgreSQL lokal
- [ ] File `01-setup-students.sql` berisi DDL lengkap keenam kolom sesuai tipe data dan constraint
- [ ] Constraint `PRIMARY KEY`, `UNIQUE`, `NOT NULL`, dan `DEFAULT` berfungsi sebagaimana mestinya
- [ ] Minimal 3 data awal berhasil dimasukkan dan terverifikasi lewat query `SELECT`
- [ ] File `01-setup-students.sql` dapat dieksekusi ulang tanpa error sintaks

---

[← Kembali ke Daftar Assignment](../README.md)
