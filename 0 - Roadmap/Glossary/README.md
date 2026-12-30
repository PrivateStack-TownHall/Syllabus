# 📖 Glossary

Kamus ringkas istilah pemrograman dan *web development* yang paling sering muncul sepanjang kurikulum VICA. Gunakan halaman ini sebagai referensi cepat setiap kali menemukan istilah baru di Lessons atau Assignments.

---

## 💻 Fundamental & Git

| Istilah | Arti & Penjelasan Singkat |
| --- | --- |
| **Algorithm (Algoritma)** | Urutan langkah logis dan terstruktur untuk menyelesaikan suatu masalah dari input menuju output. |
| **Pseudocode** | Penulisan langkah algoritma dalam bentuk teks terstruktur menyerupai bahasa manusia sebelum diterjemahkan ke kode. |
| **Variable & Scope** | Wadah penyimpanan data (`const`, `let`); *scope* menentukan di area kode mana variabel dapat diakses (*global*, *function*, *block*). |
| **Hoisting & TDZ** | Mekanisme JavaScript mengangkat deklarasi ke atas scope; *Temporal Dead Zone (TDZ)* melarang akses `let`/`const` sebelum baris deklarasinya. |
| **Closure** | Fungsi di dalam fungsi yang tetap mengingat variabel dari scope induknya meski fungsi induk sudah selesai dieksekusi. |
| **Callback** | Fungsi yang dikirim sebagai argumen ke fungsi lain untuk dijalankan kemudian (mis. di `.map()`, `.filter()`, `setTimeout`). |
| **Asynchronous & Event Loop** | Cara JavaScript menjalankan proses lambat (I/O, timer, fetch) tanpa memblokir eksekusi utama (*non-blocking*). |
| **Static Typing** | Pemeriksaan tipe data saat *compile-time* (sebelum program jalan) seperti pada TypeScript, kebalikan dari *dynamic typing* di JavaScript. |
| **Repository (Repo)** | Folder proyek yang riwayat perubahannya dilacak oleh Git (lokal maupun di GitHub). |
| **Staging Area, Commit, Branch, Merge** | Tahap menyimpan perubahan di Git: pilih file (`git add`), simpan snapshot (`git commit`), buat jalur kerja terpisah (`branch`), dan gabungkan kembali (`merge`). |
| **Merge Conflict** | Kondisi ketika dua branch mengubah baris yang sama pada file yang sama sehingga perlu dipilih manual sebelum di-commit. |
| **Pull Request (PR)** | Permintaan menggabungkan perubahan dari satu branch ke branch lain di GitHub untuk ditinjau (*code review*) terlebih dahulu. |

---

## 🏗️ OOP & Arsitektur

| Istilah | Arti & Penjelasan Singkat |
| --- | --- |
| **Class & Object (Instance)** | `class` adalah cetakan (*blueprint*), sedangkan `object` adalah wujud nyata hasil `new Class()` yang menyimpan data sendiri. |
| **Encapsulation (Enkapsulasi)** | Membungkus dan melindungi data internal (mis. `#saldo`) agar hanya dapat diubah lewat method yang tervalidasi. |
| **Abstraction (Abstraksi)** | Menyembunyikan kerumitan langkah teknis internal di balik satu antarmuka method yang sederhana. |
| **Inheritance (Pewarisan)** | Mekanisme subclass mewarisi properti dan method dari parent class menggunakan `extends` dan `super()`. |
| **Polymorphism (Polimorfisme)** | Kemampuan satu nama method yang sama (`hitungTarif()`, `luas()`) menjalankan perilaku berbeda sesuai class object-nya (*method overriding*). |
| **Design Pattern** | Pola solusi desain yang teruji untuk masalah pemrograman berulang (*Creational*, *Structural*, *Behavioral*, *Architectural*). |
| **MVC (Model–View–Controller)** | Pola arsitektur yang memisahkan lapisan data/logika bisnis (**Model**), tampilan (**View**), dan pengatur alur/validasi (**Controller**). |
| **Separation of Concerns (SoC)** | Prinsip memecah aplikasi menjadi bagian-bagian independen agar masing-masing fokus pada satu tanggung jawab jelas. |

---

## 🎨 Front End & Web Design

| Istilah | Arti & Penjelasan Singkat |
| --- | --- |
| **Semantic HTML** | Penggunaan elemen HTML sesuai maknanya (`<header>`, `<main>`, `<nav>`, `<article>`, `<footer>`) untuk aksesibilitas & SEO. |
| **Box Model** | Model tata letak CSS yang memandang setiap elemen sebagai kotak berlapis: *Content → Padding → Border → Margin*. |
| **Flexbox & CSS Grid** | Sistem layout CSS modern: **Flexbox** untuk tata letak 1 dimensi (baris *atau* kolom), **Grid** untuk tata letak 2 dimensi (baris *dan* kolom). |
| **Responsive Web Design (RWD)** | Pendekatan desain agar tampilan web otomatis menyesuaikan ukuran layar mobile, tablet, hingga desktop memakai *media query* / breakpoint. |
| **DOM (Document Object Model)** | Representasi pohon elemen HTML di memori browser yang dapat dibaca dan diubah oleh JavaScript. |
| **SPA (Single Page Application)** | Aplikasi web (seperti React + React Router) yang berpindah halaman secara dinamis di sisi client tanpa *reload* penuh dari server. |
| **Component, Props, & State** | Unit UI reusable di React: **Props** adalah data kiriman dari parent (read-only), **State** adalah data internal komponen yang memicu render ulang saat berubah. |
| **React Hooks** | Fungsi bawaan React (`useState`, `useEffect`, `useMemo`, `useContext`, dll.) untuk mengelola state dan siklus hidup di *function component*. |
| **Client-Side Caching (TanStack Query)** | Menyimpan sementara hasil fetch API di client agar navigasi cepat, otomatis menyinkronkan data basi (*stale*), dan mengelola status *loading/error*. |

---

## ⚙️ Back End & Database

| Istilah | Arti & Penjelasan Singkat |
| --- | --- |
| **API & RESTful API** | Antarmuka komunikasi antar sistem; REST menggunakan URL berbasis resource (`/api/books`) dan metode HTTP standar (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`). |
| **CRUD** | Empat operasi dasar manajemen data: **Create**, **Read**, **Update**, dan **Delete**. |
| **Middleware** | Fungsi perantara di Express `(req, res, next)` yang berjalan sebelum/sesudah route handler (untuk parsing JSON, logging, validasi, autentikasi, error handling). |
| **HTTP Status Code** | Kode 3 digit balasan server: `2xx` sukses (`200`, `201`), `4xx` error client (`400`, `401`, `403`, `404`), `5xx` error server (`500`). |
| **ERD (Entity Relationship Diagram)** | Diagram perancangan tabel database relasional beserta relasinya (`1:1`, `1:N`, `M:N`), *Primary Key (PK)*, dan *Foreign Key (FK)*. |
| **ORM (Object-Relational Mapping)** | Library seperti **Sequelize** atau **Prisma** yang memetakan tabel database SQL ke class/object JavaScript agar query lebih aman dan terstruktur. |
| **Migration & Seeder** | **Migration** mencatat perubahan struktur tabel database secara terversi; **Seeder** mengisi data awal (*dummy/master data*) ke database. |
| **Authentication vs Authorization** | **Authentication** membuktikan identitas pengguna (*siapa kamu?* — login/JWT); **Authorization / RBAC** memeriksa izin akses (*boleh melakukan apa?* — admin vs user). |
| **JWT (JSON Web Token)** | Token bertanda tangan kriptografi untuk menjaga sesi login *stateless* di header `Authorization: Bearer <token>`. |
| **Hashing (`bcrypt`)** | Mengubah password menjadi teks acak satu arah (*one-way hash*) + *salt* agar password asli tidak pernah tersimpan di database. |
| **CORS (Cross-Origin Resource Sharing)** | Kebijakan keamanan browser yang mengatur domain Front End mana yang diizinkan memanggil Back End API di domain/port berbeda. |

---

## 🚢 Deployment & Keamanan

| Istilah | Arti & Penjelasan Singkat |
| --- | --- |
| **Environment Variable (`.env`)** | Variabel konfigurasi di luar kode sumber (port, URL database, secret JWT) agar rahasia tidak pernah di-commit ke Git. |
| **Production Build** | Proses kompilasi, bundling, dan minifikasi kode (`npm run build`) agar aplikasi siap dan cepat saat dijalankan pengguna nyata. |
| **CI/CD** | *Continuous Integration / Continuous Deployment*: proses otomatis menjalankan test, build, dan deploy setiap kali ada pembaruan kode di GitHub. |
| **SSRF / SQL Injection / XSS** | Kerentanan keamanan web umum: manipulasi URL server (**SSRF**), injeksi perintah SQL (**SQLi**), dan penyisipan script berbahaya ke halaman pengguna (**XSS**). |

---

[← Kembali ke 0 - Roadmap](../README.md)
