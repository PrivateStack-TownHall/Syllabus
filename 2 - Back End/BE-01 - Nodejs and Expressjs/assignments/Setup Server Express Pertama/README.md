# Assignment 1 - Setup Server Express Pertama

## Gambaran Tugas

Pada tugas pertama ini, kamu akan membangun server HTTP pertamamu menggunakan **Node.js** dan **Express.js**. Di dunia kerja, setiap layanan backend modern selalu memiliki endpoint dasar informasi aplikasi serta endpoint pemeriksaan kesehatan sistem (*health check*) yang dipantau oleh sistem monitoring atau *load balancer* untuk memastikan server masih aktif dan responsif.

Melalui tugas ini, kamu akan berlatih menginisialisasi proyek Node.js dari nol, mengatur *dependencies* maupun *devDependencies*, menyiapkan *auto-reload* dengan `nodemon`, membuat file `.gitignore` yang benar, dan mengembalikan response berformat JSON standar dengan HTTP status code yang tepat.

## Prasyarat & Struktur Folder

Pastikan Node.js (disarankan versi LTS) dan Postman (atau Thunder Client / Insomnia) sudah terpasang di komputermu. Jalankan perintah berikut di terminal untuk membuat proyek baru:

```bash
mkdir express-first-server
cd express-first-server
npm init -y
npm install express dotenv
npm install -D nodemon
```

Susun struktur folder proyekmu agar rapi seperti berikut:

```txt
express-first-server/
├── .env
├── .env.example
├── .gitignore
├── index.js
└── package.json
```

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan `.gitignore` dan Environment Variable:**
   Buat file `.gitignore` dan tuliskan `node_modules/` serta `.env` di dalamnya agar folder dependensi dan konfigurasi lokal tidak ikut terlacak oleh Git. Buat file `.env` berisi `PORT=3000` dan `APP_NAME="VICA Express Server"`, lalu salin format kosongnya ke `.env.example`.
2. **Langkah 2 — Konfigurasi Script di `package.json`:**
   Buka `package.json` dan tambahkan dua script di dalam blok `"scripts"`:
   - `"start": "node index.js"` untuk menjalankan server secara normal.
   - `"dev": "nodemon index.js"` untuk menjalankan server dalam mode pengembangan (*auto-restart* saat file disimpan).
3. **Langkah 3 — Inisialisasi Aplikasi Express di `index.js`:**
   Muat `dotenv` (`require("dotenv").config()`), import `express`, buat instance `const app = express()`, dan pasang middleware `app.use(express.json())`. Baca nilai port menggunakan `const PORT = process.env.PORT || 3000`.
4. **Langkah 4 — Buat Endpoint Informasi Utama (`GET /`):**
   Tambahkan route `app.get("/", (req, res) => { ... })` yang mengembalikan status `200` dan objek JSON berisi pesan sambutan, nama aplikasi dari `.env`, dan versi aplikasi (`"1.0.0"`).
5. **Langkah 5 — Buat Endpoint Health Check (`GET /health`):**
   Tambahkan route `app.get("/health", (req, res) => { ... })` yang mengembalikan status `200` dengan objek JSON berisi `status: "ok"`, `uptime` dalam satuan detik (`Math.floor(process.uptime())`), serta `timestamp` saat ini dalam format ISO (`new Date().toISOString()`).
6. **Langkah 6 — Tambahkan Fallback Route 404 & Jalankan Server:**
   Di bawah seluruh route, tambahkan middleware fallback `app.use((req, res) => { ... })` yang mengembalikan status `404` bila client mengakses URL yang tidak terdaftar. Akhiri file dengan `app.listen(PORT, ...)` yang mencetak alamat server di terminal.

## Spesifikasi Teknis & Contoh Input / Output

| Method | Endpoint | Status Sukses | Deskripsi |
| --- | --- | --- | --- |
| `GET` | `/` | `200 OK` | Menampilkan pesan sambutan dan identitas aplikasi |
| `GET` | `/health` | `200 OK` | Menampilkan status kesehatan server, waktu aktif, dan timestamp ISO |
| `ANY` | `/*` (selain di atas) | `404 Not Found` | Menangani request ke endpoint yang tidak terdaftar |

**Contoh Response `GET http://localhost:3000/` (`200 OK`):**

```json
{
  "message": "Welcome to VICA Express Server",
  "appName": "VICA Express Server",
  "version": "1.0.0"
}
```

**Contoh Response `GET http://localhost:3000/health` (`200 OK`):**

```json
{
  "status": "ok",
  "uptime": 42,
  "timestamp": "2026-03-15T08:30:12.450Z"
}
```

**Contoh Response `GET http://localhost:3000/unknown` (`404 Not Found`):**

```json
{
  "message": "Route GET /unknown not found"
}
```

## Panduan Pengujian Mandiri

1. Jalankan server menggunakan perintah `npm run dev` di terminal, lalu pastikan muncul pesan `Server running on http://localhost:3000`.
2. Buka Postman dan kirim request `GET http://localhost:3000/`. Pastikan status code bernilai `200 OK` dan header `Content-Type` mengandung `application/json`.
3. Kirim request `GET http://localhost:3000/health` sebanyak dua kali dengan jeda beberapa detik. Perhatikan bahwa nilai `uptime` bertambah dan `timestamp` diperbarui secara dinamis.
4. Kirim request `GET http://localhost:3000/halo` dan pastikan server membalas status `404 Not Found` dengan JSON pesan error yang rapi (bukan halaman HTML bawaan Express).
5. Ubah sedikit teks pesan di `index.js` lalu simpan file. Pastikan terminal `nodemon` otomatis me-restart server tanpa perlu menghentikan proses secara manual.

## Checklist Pengumpulan

- [ ] `package.json` memiliki `express` & `dotenv` di `dependencies`, serta `nodemon` di `devDependencies`
- [ ] Script `"start"` dan `"dev"` terdaftar dan berfungsi di `package.json`
- [ ] File `.gitignore` mencantumkan `node_modules/` dan `.env`, serta file `.env.example` tersedia
- [ ] Endpoint `GET /` dan `GET /health` mengembalikan JSON sesuai spesifikasi dengan status `200`
- [ ] Akses ke URL yang tidak dikenal mengembalikan JSON dengan status `404`

---

[← Kembali ke Daftar Assignment](../README.md)
