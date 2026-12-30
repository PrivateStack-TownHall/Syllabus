# Assignment 4 - Implementasi ERD E-Learning dengan Sequelize

## Gambaran Tugas

Tugas ini menguji kemampuanmu menggabungkan **ketiga jenis relasi (`1:1`, `1:M`, dan `M:M`) sekaligus** dalam satu aplikasi mini **E-Learning API** dari nol: mulai dari merancang ERD, menulis 5 migration berurutan, mengisi seeder realistis, hingga menyajikan endpoint detail kursus yang kaya informasi.

## Prasyarat & Struktur Folder

```txt
elearning-erd-api/
├── docs/
│   └── erd.md
├── migrations/
├── models/
├── seeders/
└── src/
    ├── app.js
    ├── controllers/
    └── routes/
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Diagram ERD di `docs/erd.md`**: Gambarkan hubungan 5 tabel berikut dengan Mermaid `erDiagram`:
   - `Users` (`id`, `name`, `email` unique, `role` ENUM `"instructor" | "student"`)
   - `Profiles` (**1:1** ke `Users` — `userId` unique FK, `headline`, `avatarUrl`)
   - `Courses` (**M:1** ke `Users` sebagai `instructorId` — `title`, `level`, `price`)
   - `Lessons` (**M:1** ke `Courses` — `courseId` FK `CASCADE`, `title`, `orderIndex`, `durationMinutes`)
   - `Enrollments` (**M:M** antara `Users` & `Courses` — `studentId`, `courseId`, `progressPercent` default `0`, `enrolledAt`)
2. **Langkah 2 — Implementasikan 5 Migration & Model**: Pastikan urutan timestamp migration: `Users` → `Profiles` → `Courses` → `Lessons` → `Enrollments`.
3. **Langkah 3 — Buat Seeder Lengkap**: Minimal 2 instructor (+ profile), 3 student (+ profile), 3 course, 9 lesson, dan 5 enrollment.
4. **Langkah 4 — Buat 3 Endpoint Utama**:
   - `GET /api/courses` — daftar course beserta nama instructor & headline-nya.
   - `GET /api/courses/:id` — detail course, profil instructor, daftar `lessons` terurut `orderIndex ASC`, dan jumlah student terdaftar.
   - `POST /api/courses/:id/enroll` — mendaftarkan `studentId` ke course (tolak `409 Conflict` jika student sudah pernah terdaftar di course yang sama!).

## Spesifikasi Teknis & Contoh Input / Output

Contoh Response `GET /api/courses/1`:

```json
{
  "data": {
    "id": 1,
    "title": "Mastering PostgreSQL & Sequelize",
    "level": "Intermediate",
    "price": 250000,
    "enrolledCount": 2,
    "instructor": {
      "id": 1,
      "name": "Budi Santoso",
      "profile": { "headline": "Senior Backend Engineer" }
    },
    "lessons": [
      { "id": 1, "orderIndex": 1, "title": "Setup & Architecture", "durationMinutes": 25 },
      { "id": 2, "orderIndex": 2, "title": "Associations Deep Dive", "durationMinutes": 40 }
    ]
  }
}
```

## Panduan Pengujian Mandiri

1. Drop database lalu jalankan `db:create` → `db:migrate` → `db:seed:all` untuk memastikan semuanya otomatis dari nol.
2. Uji `POST /api/courses/1/enroll` dua kali untuk `studentId` yang sama — percobaan pertama `201`, percobaan kedua wajib `409`.
3. Hapus 1 course percobaan dan pastikan `Lessons` miliknya ikut terhapus (`CASCADE`).

## Checklist Pengumpulan

- [ ] File `docs/erd.md` memuat diagram Mermaid 5 tabel yang selaras dengan migration
- [ ] Ketiga jenis relasi (`1:1`, `1:M`, `M:M`) terimplementasi dan berfungsi
- [ ] Endpoint `GET /api/courses/:id` mengurutkan `lessons` berdasarkan `orderIndex ASC`
- [ ] Duplikasi pendaftaran student pada course yang sama ditolak dengan `409 Conflict`

---

[← Kembali ke Daftar Assignment](../README.md)
