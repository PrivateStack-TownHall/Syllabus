# 🎯 Portfolio & Interview Guide

Panduan praktis menyiapkan profil GitHub, proyek portofolio, CV *tech*, dan persiapan *technical interview* setelah kamu menyelesaikan kurikulum VICA.

---

## 🐙 1. Checklist Profil GitHub Profesional

Recruiter dan *hiring manager* hampir selalu membuka profil GitHub sebelum mengundang kandidat ke tahap interview. Pastikan hal berikut sudah rapi:

- [ ] **Username, Foto, & Bio Jelas** — gunakan nama profesional, foto profil rapi, bio singkat (mis. *"Junior Fullstack Developer | JavaScript, React, Node.js, PostgreSQL"*), serta link LinkedIn/portofolio.
- [ ] **Profile README (`username/username`)** — tambahkan ringkasan singkat tentang dirimu, tech stack utama, dan cara menghubungimu.
- [ ] **Pin 3–6 Repository Terbaik** — sematkan proyek utama yang sudah selesai, rapi, dan bisa diakses live (jangan pin repo latihan kosong atau fork tanpa kontribusi).
- [ ] **Commit History Bersih & Aktif** — hindari 1 commit `"upload project"`; tunjukkan proses pengerjaan bertahap dengan pesan commit yang deskriptif.
- [ ] **Bebas File Sampah & Rahasia** — pastikan tidak ada folder `node_modules/` dan tidak ada file `.env` yang ikut ter-push (cukup sertakan `.env.example`).

---

## 📄 2. Template `README.md` Proyek Portofolio

Setiap proyek yang kamu *pin* wajib punya `README.md` yang membuat recruiter paham nilai proyekmu dalam 30 detik:

```markdown
# Nama Proyek

Deskripsi singkat 1–2 kalimat tentang masalah apa yang diselesaikan aplikasi ini.

🔗 **Live Demo:** https://nama-app.vercel.app  
🔗 **API Docs / Repo Backend:** https://...

![Screenshot Aplikasi](./docs/preview.png)

## Fitur Utama
- Autentikasi & otorisasi berbasis role (JWT + RBAC)
- CRUD lengkap dengan validasi form (Zod + React Hook Form)
- Pencarian, filter, pagination, dan upload gambar

## Tech Stack
- **Front End:** React, Tailwind CSS, shadcn/ui, TanStack Query
- **Back End:** Node.js, Express.js, PostgreSQL, Sequelize
- **Deployment:** Vercel (FE) & Render (BE + DB)

## Cara Menjalankan Lokal
1. Clone repository & install dependencies (`npm install`)
2. Salin `.env.example` menjadi `.env` dan isi variabel yang diperlukan
3. Jalankan migrasi & seed database (`npx sequelize-cli db:migrate`)
4. Jalankan server development (`npm run dev`)
```

> **Tip Utama:** Proyek yang **sudah di-deploy** (bisa langsung diklik di browser tanpa clone lokal) memiliki peluang 3× lebih besar untuk benar-benar dicoba oleh recruiter.

---

## 📝 3. Checklist CV Tech (ATS-Friendly)

- [ ] **Maksimal 1 halaman** (untuk *fresh graduate* / Junior 0–2 tahun) dengan layout 1 kolom yang bersih agar mudah dibaca sistem ATS.
- [ ] **Bagian Utama Terurut:** Kontak (Email, GitHub, LinkedIn, Portofolio) → Ringkasan Singkat → Proyek Unggulan (2–3 proyek + link live demo & GitHub) → Pengalaman / Bootcamp → Skills (dikelompokkan: *Languages*, *Front End*, *Back End*, *Database & Tools*) → Pendidikan.
- [ ] **Jelaskan Dampak & Teknis di Setiap Proyek** — daripada hanya menulis *"Membuat web toko"*, tulis *"Membangun REST API e-commerce dengan Express.js & PostgreSQL (JWT RBAC, relasi 5 tabel, pagination) serta antarmuka React + Tailwind CSS yang di-deploy di Vercel & Render."*
- [ ] **Jujur pada Daftar Skill** — hanya cantumkan teknologi yang benar-benar siap kamu jelaskan dan praktikkan saat interview.

---

## 💻 4. Persiapan Live Coding & Technical Test

Tahap teknis untuk posisi Junior biasanya menguji salah satu dari 4 area berikut:

| Area Uji | Topik yang Sering Keluar | Modul VICA Terkait |
| --- | --- | --- |
| **Logika & Array/Object JS** | Manipulasi string, filter/map/reduce, grouping data, hapus duplikat, bilangan prima, FizzBuzz | `JS-05`, `JS-06`, `JS-09`–`JS-13` |
| **OOP & Struktur Kode** | Membuat class dengan enkapsulasi (`#private`), inheritance, polimorfisme, memisahkan MVC | `OM-01` – `OM-05` |
| **Front End React** | Membuat komponen list + search/filter, form terkontrol + validasi, fetch API + loading/error state | `FE-01`, `FE-04`, `FE-06`, `FE-09` |
| **Back End & SQL** | Merancang ERD sederhana, query `JOIN`/`GROUP BY`, membuat endpoint CRUD Express + validasi & status code | `BE-01` – `BE-08` |

### Strategi Saat Live Coding
1. **Jangan langsung mengetik kode** — ulangi soal dengan bahasamu sendiri, klarifikasi input/output dan *edge case* (array kosong, angka negatif, `null`).
2. **Bicara sambil berpikir (*think out loud*)** — interviewer menilai *cara berpikirmu*, bukan hanya hasil akhir yang sempurna.
3. **Selesaikan versi paling sederhana dulu**, baru rapikan atau optimalkan (*refactor*) jika waktu masih ada.
4. **Uji kode sendiri** dengan 2–3 contoh input sebelum bilang selesai.

---

## 🎤 5. Daftar Pertanyaan Interview Umum (FE & BE)

<details>
<summary><strong>🎨 Pertanyaan Umum Front End & JavaScript</strong> (klik untuk latihan)</summary>
<br>

1. Apa perbedaan `var`, `let`, dan `const`? Jelaskan *hoisting* dan *Temporal Dead Zone*.
2. Apa perbedaan `==` dan `===` serta `null` dan `undefined`?
3. Jelaskan cara kerja *Event Loop* di JavaScript (kenapa `setTimeout(..., 0)` berjalan setelah `console.log` di bawahnya?).
4. Apa perbedaan `.forEach()`, `.map()`, `.filter()`, dan `.reduce()`?
5. Apa perbedaan **Props** dan **State** di React? Kapan komponen melakukan *re-render*?
6. Bagaimana cara kerja `useEffect` dan fungsi *dependency array* (`[]`, `[id]`, tanpa array)?
7. Mengapa memakai **TanStack Query** dibanding `useEffect` + `fetch` manual?
8. Bagaimana cara kerja CSS Flexbox vs CSS Grid, dan apa itu *Box Model*?

</details>

<details>
<summary><strong>⚙️ Pertanyaan Umum Back End, OOP, & Database</strong> (klik untuk latihan)</summary>
<br>

1. Jelaskan 4 pilar OOP beserta contoh kasus nyatanya.
2. Jelaskan alur arsitektur **MVC** dan kenapa logika bisnis sebaiknya tidak ditaruh di View.
3. Apa perbedaan HTTP method `GET`, `POST`, `PUT`, `PATCH`, dan `DELETE`? Kapan memakai status code `200`, `201`, `400`, `401`, `403`, `404`, `500`?
4. Apa itu **Middleware** di Express.js dan bagaimana cara kerja *error-handling middleware*?
5. Jelaskan perbedaan **Authentication** dan **Authorization**, serta bagaimana alur kerja **JWT** dan **bcrypt**.
6. Apa itu **CORS** dan bagaimana cara menanganinya di Express?
7. Apa perbedaan relasi database `One-to-Many` dan `Many-to-Many`? Kapan butuh *junction table*?
8. Bagaimana cara mencegah *SQL Injection* dan kebocoran credential (`.env`)?

</details>

<details>
<summary><strong>🤝 Pertanyaan Non-Teknis & Proyek</strong> (klik untuk latihan)</summary>
<br>

1. Ceritakan proyek yang paling kamu banggakan — apa tantangan teknis terbesarnya dan bagaimana kamu menyelesaikannya?
2. Bagaimana proses debugging yang kamu lakukan saat menemukan bug yang sulit di produksi?
3. Ceritakan pengalamanmu menggunakan Git dalam tim atau menyelesaikan *merge conflict*.
4. Teknologi apa yang sedang kamu pelajari saat ini dan kenapa memilihnya?

</details>

---

[← Kembali ke 0 - Roadmap](../README.md)
