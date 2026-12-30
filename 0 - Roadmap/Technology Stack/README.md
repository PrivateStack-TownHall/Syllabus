# 🧩 Technology Stack

Seluruh teknologi yang dipelajari sepanjang kurikulum VICA, dikelompokkan per layer.

## 🏗️ Arsitektur Stack

```mermaid
flowchart TB
    subgraph Client["💻 Client (Web Design & Front End)"]
        R["HTML5 + CSS3 / React + Vite + Tailwind CSS + shadcn/ui"]
    end
    subgraph API["⚙️ Server (Back End)"]
        E["Node.js + Express.js + CORS + Multer"]
        JWT["JWT Auth + bcrypt"]
    end
    subgraph DB["🗄️ Database"]
        PG[("PostgreSQL")]
    end
    R -- "Fetch / Axios / TanStack Query" --> E
    E -- "Sequelize ORM" --> PG
    E --- JWT
    R -. "Deployed on" .-> Vercel(["▲ Vercel"])
    E -. "Deployed on" .-> Render(["Render"])
```

## 💬 Bahasa Pemrograman

[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

| Nama | Fungsi |
|---|---|
| **JavaScript** | Bahasa pemrograman utama untuk logic di sisi CLI, Front End, maupun Back End. |
| **TypeScript** | Superset dari JavaScript yang menambahkan *static typing*, membantu menangkap bug tipe lebih awal sebelum kode dijalankan. |

---

## 🖌️ Web Design & Styling Fundamental

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

| Nama | Fungsi |
|---|---|
| **HTML5** | Struktur dasar dan elemen semantik halaman web (heading, navigasi, form, tabel, aksesibilitas). |
| **CSS3** | Styling, tipografi, warna, Box Model, Flexbox, CSS Grid, dan Responsive Web Design (*media query*). |
| **Bootstrap** | Framework CSS berbasis komponen siap pakai (grid 12-kolom, navbar, card, modal) untuk membangun layout cepat. |
| **Tailwind CSS** | *Utility-first* CSS framework — dapat dipakai lewat **CDN** (Play CDN, cocok untuk belajar HTML statis tanpa setup build) maupun **instalasi manual / CLI / Vite** (standar produksi agar ukuran CSS hasil build minimal). |

<details>
<summary>📌 Perbedaan Tailwind CSS via CDN vs Instalasi Manual (klik untuk lihat)</summary>
<br>

- **Via CDN (`<script src="https://cdn.tailwindcss.com"></script>`):** cukup tempel 1 baris di `<head>` file HTML; langsung bisa dipakai tanpa Node.js/npm. Cocok untuk latihan Web Design dan prototipe cepat.
- **Via Instalasi Manual (`npm install tailwindcss @tailwindcss/vite` atau Tailwind CLI):** mengompilasi hanya class yang benar-benar dipakai sehingga ukuran file CSS super kecil dan mendukung kustomisasi tema penuh. Wajib dipakai untuk proyek React / produksi.

</details>

---

## 🎨 Front End

[![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![React Router](https://img.shields.io/badge/React%20Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)](https://reactrouter.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge&logo=shadcnui&logoColor=white)](https://ui.shadcn.com/)
[![TanStack Query](https://img.shields.io/badge/TanStack%20Query-FF4154?style=for-the-badge)](https://tanstack.com/query)
[![Axios](https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white)](https://axios-http.com/)
[![Zod](https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge)](https://zod.dev/)
[![React Hook Form](https://img.shields.io/badge/React%20Hook%20Form-EC5990?style=for-the-badge&logo=reacthookform&logoColor=white)](https://react-hook-form.com/)

| Nama | Fungsi |
|---|---|
| **React** | Library untuk membangun antarmuka (UI) interaktif berbasis komponen. |
| **Vite** | Build tool & dev server modern yang sangat cepat (*Hot Module Replacement*) untuk proyek React. |
| **React Router** | Mengatur routing/navigasi antar halaman & *protected routes* pada Single Page Application. |
| **Tailwind CSS** | *Utility-first* CSS framework untuk styling cepat dan konsisten langsung di JSX. |
| **shadcn/ui** | Kumpulan komponen UI siap pakai berbasis Tailwind + Radix UI yang kodenya bisa dikustomisasi bebas. |
| **TanStack Query** | Mengelola *data fetching*, caching, loading/error state, dan sinkronisasi data dari server. |
| **Axios / Fetch API** | HTTP client untuk mengirim request REST API dan melampirkan header `Authorization` dari client ke Back End. |
| **Zod** | Validasi schema data dengan pesan error terstruktur dan dukungan penuh TypeScript. |
| **React Hook Form** | Mengelola state form secara efisien dengan performa tinggi dan integrasi validasi Zod. |

---

## ⚙️ Back End & CLI

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?style=for-the-badge&logo=sequelize&logoColor=white)](https://sequelize.org/)
[![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)

| Nama | Fungsi |
|---|---|
| **Node.js** | Runtime yang memungkinkan JavaScript dijalankan di server dan terminal CLI. |
| **Express.js** | Web framework minimalis untuk membangun RESTful API & middleware pipeline di atas Node.js. |
| **PostgreSQL** | Database relasional (SQL) untuk menyimpan seluruh data aplikasi secara konsisten. |
| **Sequelize** | ORM (Object-Relational Mapping) untuk migrasi, seeding, relasi, dan query PostgreSQL lewat JavaScript. |
| **JSON Web Token (JWT)** | Standar token *stateless* untuk autentikasi login dan kontrol akses berbasis role (RBAC). |
| **bcrypt** | Library *password hashing* satu arah + *salt* agar password tidak pernah disimpan dalam bentuk teks biasa. |
| **Multer** | Middleware Express untuk menangani upload file (`multipart/form-data`) seperti gambar profil atau produk. |
| **CORS** | Middleware untuk mengatur izin akses lintas domain antara Front End dan Back End API. |
| **dotenv & nodemon** | `dotenv` memuat rahasia dari file `.env`; `nodemon` me-restart server otomatis saat kode diubah saat development. |
| **prompt-sync** | Package input CLI interaktif sinkron yang dipakai pada studi kasus aplikasi terminal OOP & MVC. |

---

## 🚢 Tools & Deployment

[![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/)
[![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)](https://www.postman.com/)
[![Visual Studio Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://code.visualstudio.com/)
[![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)
[![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge)](https://render.com/)

| Nama | Fungsi |
|---|---|
| **Git** | Version control untuk melacak dan mengelola perubahan kode. |
| **GitHub** | Platform hosting repository Git, tempat kolaborasi, PR, dan penyimpanan portofolio. |
| **Postman** | Tool untuk menguji endpoint REST API (GET/POST/PUT/DELETE, header JWT, upload file). |
| **Visual Studio Code** | Code editor utama yang dipakai sepanjang course. |
| **Vercel** | Platform deployment untuk aplikasi Front End (React/Vite/Next.js). |
| **Render** | Platform deployment untuk aplikasi Back End (Node.js/Express) dan managed PostgreSQL. |

<details>
<summary>💡 Kenapa stack ini yang dipilih? (klik untuk lihat)</summary>
<br>

- **Satu bahasa (JavaScript/TypeScript) di Front End & Back End** — memudahkan transisi antar layer tanpa harus belajar bahasa baru dari nol.
- **Ekosistem React + Tailwind + Express + PostgreSQL** adalah salah satu kombinasi yang paling banyak dicari di industri saat ini.
- **PostgreSQL + Sequelize** memberi fondasi kuat untuk memahami database relasional (SQL, ERD, relasi tabel) sebelum meluas ke NoSQL seperti MongoDB.
- **Vercel & Render** dipilih karena *free-tier*-nya ramah untuk belajar dan portofolio, dengan proses deploy langsung dari GitHub.

</details>

---

[← Kembali ke 0 - Roadmap](../README.md)
