# Assignment 1 - Desain ERD Sistem Kampus

## Gambaran Tugas

Sebelum menulis satu baris pun kode migration atau model Sequelize, seorang Backend Engineer wajib menyepakati struktur data melalui **ERD (*Entity Relational Diagram*)**. Kesalahan meletakkan Foreign Key atau melupakan junction table di awal proyek akan memaksa tim membongkar ulang seluruh database dan endpoint di tengah jalan.

Pada tugas ini kamu akan mengubah kebutuhan bisnis sistem akademik kampus menjadi diagram ERD lengkap menggunakan **Mermaid `erDiagram`** beserta kamus tabel tertulis yang menjelaskan alasan pemilihan setiap kardinalitas dan kebijakan `ON DELETE`.

## Prasyarat & Struktur Folder

Buat folder dokumentasi dengan struktur berikut:

```txt
erd-sistem-kampus/
└── erd-kampus.md
```

## Langkah Pengerjaan

1. **Langkah 1 — Analisis Aturan Bisnis Kampus**:
   Baca keempat aturan bisnis di bawah ini dan petakan menjadi minimal **5 tabel**:
   - Setiap mahasiswa (`Students`) memiliki tepat satu biodata detail (`StudentProfiles`: alamat lengkap, tanggal lahir, nama wali, nomor kontak darurat).
   - Setiap dosen (`Lecturers`) dapat mengampu banyak mata kuliah (`Courses`), namun satu mata kuliah hanya memiliki satu dosen penanggung jawab utama.
   - Seorang mahasiswa dapat mengambil banyak mata kuliah dalam berbagai semester, dan satu mata kuliah dapat diikuti oleh banyak mahasiswa.
   - Sistem wajib mencatat **semester pengambilan** (`semester`, mis. `"2026-Ganjil"`), **nilai angka** (`score`), **nilai huruf** (`grade`, mis. `"A"`), serta waktu pendaftaran (`enrolledAt`) untuk setiap pengambilan mata kuliah oleh seorang mahasiswa.
2. **Langkah 2 — Buat Diagram Mermaid `erDiagram`**:
   Di dalam `erd-kampus.md`, gambarkan kelima tabel (`STUDENTS`, `STUDENT_PROFILES`, `LECTURERS`, `COURSES`, dan `ENROLLMENTS`) beserta tipe data dan penanda `PK`, `FK`, serta `UK` (*Unique Key*).
3. **Langkah 3 — Susun Tabel Kamus Relasi & Kebijakan `ON DELETE`**:
   Jelaskan untuk setiap Foreign Key:
   - Tabel pemegang FK dan tabel induk rujukannya
   - Jenis kardinalitas (`1:1`, `1:M`, atau `M:M` via junction)
   - Pilihan `ON DELETE` (`CASCADE`, `RESTRICT`, atau `SET NULL`) disertai alasan bisnis satu kalimat.
4. **Langkah 4 — Tuliskan 3 Contoh Query Kebutuhan Akademik (Konseptual)**:
   Jelaskan secara singkat tabel mana saja yang harus di-`JOIN` untuk menjawab:
   - Menampilkan biodata lengkap seorang mahasiswa beserta kontak daruratnya
   - Menampilkan daftar mata kuliah yang diajar oleh seorang dosen tertentu
   - Menampilkan Kartu Hasil Studi (KHS) seorang mahasiswa berisi kode mata kuliah, nama dosen pengampu, semester, dan nilai huruf.

## Spesifikasi Teknis & Contoh Input / Output

| Relasi | Kardinalitas | Lokasi Foreign Key | Constraint Penting | Rekomendasi `ON DELETE` |
| --- | --- | --- | --- | --- |
| `Students` ↔ `StudentProfiles` | `1:1` | `StudentProfiles.studentId` | `UNIQUE, NOT NULL` | `CASCADE` (profil melekat penuh pada mahasiswa) |
| `Lecturers` → `Courses` | `1:M` | `Courses.lecturerId` | `NOT NULL` | `RESTRICT` (cegah dosen dihapus bila masih mengampu MK) |
| `Students` ↔ `Courses` | `M:M` | Junction `Enrollments` (`studentId`, `courseId`) | `UNIQUE(studentId, courseId, semester)` | `RESTRICT` (lindungi histori nilai akademik) |

Contoh kerangka awal Mermaid yang dapat kamu lengkapi di `erd-kampus.md`:

```mermaid
erDiagram
    STUDENTS ||--|| STUDENT_PROFILES : has_profile
    LECTURERS ||--o{ COURSES : teaches
    STUDENTS ||--o{ ENROLLMENTS : takes
    COURSES ||--o{ ENROLLMENTS : taken_in

    STUDENTS {
        int id PK
        string nim UK
        string fullName
        string email UK
    }
    STUDENT_PROFILES {
        int id PK
        int studentId FK,UK
        date birthDate
        string address
        string emergencyPhone
    }
```

## Panduan Pengujian Mandiri

1. Buka `erd-kampus.md` menggunakan **Markdown Preview** di VS Code (atau tempel blok Mermaid ke `mermaid.live`) dan pastikan diagram tampil utuh tanpa syntax error.
2. Periksa penempatan atribut `grade` dan `semester`: pastikan keduanya berada di tabel **`ENROLLMENTS`**, bukan di `STUDENTS` maupun `COURSES`.
3. Periksa tabel `STUDENT_PROFILES`: pastikan `studentId` ditandai `UK` (*Unique*) karena tanpa constraint unik relasi tersebut akan berubah menjadi `1:M`.

## Checklist Pengumpulan

- [ ] Diagram Mermaid memuat minimal 5 tabel lengkap dengan tipe kolom serta label `PK`, `FK`, dan `UK`
- [ ] Relasi `1:1`, `1:M`, dan `M:M` (junction table `Enrollments`) tergambar dengan notasi kardinalitas yang tepat
- [ ] Constraint unik gabungan `(studentId, courseId, semester)` pada `Enrollments` terdokumentasi
- [ ] Tabel penjelasan kebijakan `ON DELETE` dan 3 skenario `JOIN` tertulis jelas di `erd-kampus.md`

---

[← Kembali ke Daftar Assignment](../README.md)
