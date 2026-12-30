# Assignment 4 - In-Memory Notes REST API

## Gambaran Tugas

Pada tugas penutup modul ini, kamu akan merangkai seluruh konsep Express.js—mulai dari **Express Router modular**, pemisahan **Routes / Controllers / Middlewares**, kelengkapan HTTP Method (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), hingga **Centralized Error Handling**—untuk membangun aplikasi **Notes REST API** utuh menggunakan penyimpanan array *in-memory*.

Arsitektur modular ini merupakan fondasi standar industri yang akan terus kamu gunakan saat mengintegrasikan database PostgreSQL dan ORM Sequelize di modul-modul berikutnya.

## Prasyarat & Struktur Folder

Inisialisasi proyek baru dengan perintah berikut:

```bash
mkdir express-notes-api
cd express-notes-api
npm init -y
npm install express
npm install -D nodemon
```

Bangun struktur folder berarsitektur modular seperti berikut:

```txt
express-notes-api/
├── .gitignore
├── src/
│   ├── app.js
│   ├── controllers/
│   │   └── notes.controller.js
│   ├── data/
│   │   └── notes.store.js
│   ├── middlewares/
│   │   ├── errorHandler.js
│   │   └── validateNote.js
│   ├── routes/
│   │   └── notes.routes.js
│   └── utils/
│       └── AppError.js
├── index.js
└── package.json
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Custom Error Class (`src/utils/AppError.js`):**
   Buat class `AppError extends Error` yang menerima `(message, statusCode = 500, errors = null)` agar setiap controller dapat melempar error terstruktur cukup dengan `next(new AppError("Note not found", 404))`.
2. **Langkah 2 — Siapkan Penyimpanan In-Memory (`src/data/notes.store.js`):**
   Siapkan array awal berisi minimal 3 catatan dengan struktur `{ id, title, content, tags, pinned, createdAt, updatedAt }` serta penghitung `nextId` auto-increment agar ID tidak pernah bentrok meskipun ada catatan yang dihapus.
3. **Langkah 3 — Buat Validator Middleware (`src/middlewares/validateNote.js`):**
   Validasi request body untuk `POST` dan `PUT`:
   - `title`: wajib string minimal 3 karakter.
   - `content`: wajib string minimal 5 karakter.
   - `tags`: opsional (default `[]`), namun bila dikirim wajib berupa array berisi string non-kosong.
   - `pinned`: opsional (default `false`), namun bila dikirim wajib bertipe boolean (`true` / `false`).
   Jika gagal, teruskan `next(new AppError("Validation failed", 400, errors))`.
4. **Langkah 4 — Implementasikan Controller (`src/controllers/notes.controller.js`):**
   Buat 6 fungsi handler:
   - `getAllNotes`: mendukung filter query `?tag=...` (mencocokkan elemen di dalam `tags` secara *case-insensitive*), `?pinned=true|false`, dan `?search=...` (mencari pada `title` atau `content`).
   - `getNoteById`: mencari catatan berdasarkan `:id`, lempar `404` via `next(new AppError(...))` bila tidak ada.
   - `createNote`: menambah catatan baru, mengisi `createdAt` & `updatedAt`, dan membalas `201 Created`.
   - `updateNote`: memperbarui seluruh field (`title`, `content`, `tags`, `pinned`) dan memperbarui `updatedAt`.
   - `togglePinNote`: membalik nilai boolean `note.pinned = !note.pinned` dan memperbarui `updatedAt`.
   - `deleteNote`: menghapus catatan dari array dan mengembalikan `200 OK` berisi pesan konfirmasi serta data catatan yang dihapus.
5. **Langkah 5 — Hubungkan Router & Centralized Error Handler (`src/routes/notes.routes.js`, `src/middlewares/errorHandler.js`, `src/app.js`):**
   Daftarkan router di prefix `/api/notes` pada `src/app.js`. Pasang 404 handler dan centralized error middleware `(err, req, res, next)` berparameter 4 di bagian paling akhir `src/app.js`, lalu jalankan server dari `index.js`.

## Spesifikasi Teknis & Contoh Input / Output

| Method | Endpoint | Status | Deskripsi |
| --- | --- | --- | --- |
| `GET` | `/api/notes` | `200` | List catatan (mendukung `?tag=`, `?pinned=true\|false`, `?search=`) |
| `GET` | `/api/notes/:id` | `200 / 400 / 404` | Mengambil detail 1 catatan berdasarkan ID |
| `POST` | `/api/notes` | `201 / 400` | Membuat catatan baru (`title`, `content`, `tags`, `pinned`) |
| `PUT` | `/api/notes/:id` | `200 / 400 / 404` | Memperbarui seluruh field catatan |
| `PATCH` | `/api/notes/:id/pin` | `200 / 400 / 404` | Mengubah (*toggle*) status `pinned` catatan |
| `DELETE` | `/api/notes/:id` | `200 / 400 / 404` | Menghapus catatan berdasarkan ID |

**Contoh Request `POST /api/notes`:**

```json
{
  "title": "Belajar Express Router",
  "content": "Memisahkan routes, controllers, dan centralized error handler.",
  "tags": ["backend", "express"],
  "pinned": true
}
```

**Contoh Response `POST /api/notes` (`201 Created`):**

```json
{
  "message": "Note created successfully",
  "data": {
    "id": 4,
    "title": "Belajar Express Router",
    "content": "Memisahkan routes, controllers, dan centralized error handler.",
    "tags": ["backend", "express"],
    "pinned": true,
    "createdAt": "2026-03-15T10:00:00.000Z",
    "updatedAt": "2026-03-15T10:00:00.000Z"
  }
}
```

**Contoh Response Error Terpusat (`404 Not Found` atau `400 Bad Request`):**

```json
{
  "message": "Note with ID 99 not found",
  "errors": null
}
```

## Panduan Pengujian Mandiri

1. Uji siklus hidup penuh di Postman secara berurutan:
   - `POST /api/notes` untuk membuat catatan baru dengan tag `["work", "urgent"]` → catat `id` yang dikembalikan.
   - `GET /api/notes?tag=urgent&pinned=true` → pastikan catatan baru tersebut muncul di hasil filter.
   - `PUT /api/notes/:id` → ubah judul dan isi catatan, pastikan nilai `updatedAt` berubah sedangkan `createdAt` tetap.
   - `PATCH /api/notes/:id/pin` → panggil dua kali berturut-turut dan pastikan nilai `pinned` berubah dari `true` ke `false`, lalu kembali ke `true`.
   - `DELETE /api/notes/:id` → hapus catatan, kemudian panggil `GET /api/notes/:id` pada ID yang sama dan pastikan server membalas `404 Not Found`.
2. Uji validasi gagal pada `POST /api/notes` (misalnya `tags: "bukan-array"` atau `title: "ab"`) dan pastikan ditangani oleh `errorHandler.js` dengan status `400`.

## Checklist Pengumpulan

- [ ] Struktur folder terpisah dengan jelas antara `routes/`, `controllers/`, `middlewares/`, `data/`, dan `utils/`
- [ ] Keenam endpoint (`GET` list, `GET` detail, `POST`, `PUT`, `PATCH /pin`, `DELETE`) berjalan sesuai spesifikasi
- [ ] Filter `?tag=`, `?pinned=`, dan `?search=` pada `GET /api/notes` dapat dikombinasikan
- [ ] Seluruh error bisnis dan validasi diteruskan melalui `next(err)` ke *Centralized Error Handler*
- [ ] Format JSON response sukses maupun error seragam di seluruh endpoint

---

[← Kembali ke Daftar Assignment](../README.md)
