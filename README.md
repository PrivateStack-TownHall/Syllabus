<div align="center">

# 📚 VICA — Fullstack Web Development Syllabus

**Vincent's Coding Academy — Kurikulum Pemrograman Web Terstruktur, Praktis, & Siap Industri**  
*Build. Code. Grow.*

[![Live Portal](https://img.shields.io/badge/VICA_Learning_Portal-0D1B2A?style=for-the-badge&logo=vercel&logoColor=white)](https://vica-navy.vercel.app/)
[![Programs](https://img.shields.io/badge/Programs-7-1B2D4A?style=for-the-badge)](./README.md#-ringkasan-kurikulum)
[![Modules](https://img.shields.io/badge/Modules-75-2E4A7D?style=for-the-badge)](./README.md#-rincian-lengkap-program--modul)
[![Lessons](https://img.shields.io/badge/Lessons-68-0F766E?style=for-the-badge)](./README.md#-rincian-lengkap-program--modul)
[![Assignments](https://img.shields.io/badge/Assignments-465-D97706?style=for-the-badge)](./README.md#-rincian-lengkap-program--modul)
[![Resources](https://img.shields.io/badge/Resources-69-4F46E5?style=for-the-badge)](./README.md#-rincian-lengkap-program--modul)

</div>

---

## ✨ Tentang Repository Ini

Repository **Syllabus** ini adalah sumber kurikulum resmi yang menggerakkan portal belajar **[VICA (Vincent's Coding Academy)](https://vica-navy.vercel.app/)**. Dirancang untuk peserta bootcamp, mentor, maupun *self-paced learner* agar dapat belajar secara bertahap dari nol hingga mampu membangun dan men-deploy aplikasi web *fullstack* modern.

Setiap modul kurikulum dilengkapi tiga komponen lengkap:
- **📖 Lessons** — materi inti mendalam lengkap dengan diagram alur, contoh kode utuh, *common pitfalls*, dan checklist pemahaman.
- **🧪 Assignments** — latihan praktik bertahap dengan spesifikasi jelas, langkah pengerjaan, test case, dan soal teori konseptual.
- **📑 Resources (Cheatsheets)** — lembar referensi cepat berisi tabel sintaks, perbandingan, resep kode siap pakai, dan tips debugging.

---

## 🗺️ Alur Belajar Resmi

```mermaid
flowchart LR
    RM["🛣️ 0. Roadmap (Setup & Panduan)"] --> JS

    subgraph CORE["🎯 Core Track (Urutan Utama)"]
        direction LR
        JS["🟨 1. JavaScript (15 Modul)"] --> OOP["🏛️ 2. OOP & MVC (5 Modul)"]
        OOP --> BE["🟩 3. Back End (12 Modul)"]
        BE --> FE["🟦 4. Front End (12 Modul)"]
    end

    WD["🎨 Suplemen: Web Design (12 Modul)"] -. "Sebelum / Bersamaan FE" .-> FE
    FE --> TS["🔷 Lanjutan: TypeScript (12 Modul)"]
```

- **Mulai dari [0 - Roadmap](./0%20-%20Roadmap/README.md):** instalasi tools, akun wajib, cara belajar, peta kurikulum, dan kamus istilah.
- **Ikuti Core Track berurutan:** `JavaScript` → `OOP & MVC` → `Back End` → `Front End`.
- **Program Suplemen:** `Web Design` dapat diambil sebelum atau bersamaan dengan `Front End` untuk memperkuat HTML5, CSS3, Flexbox/Grid, dan responsivitas.
- **Rekomendasi Lanjutan:** `TypeScript` (tersedia di repo ini) diikuti eksplorasi industri seperti MongoDB, Next.js, Prisma, Testing, Docker, dan Redis (detail di [Learning Path](./0%20-%20Roadmap/Learning%20Path/README.md)).

---

## 📊 Ringkasan Kurikulum

| Program | Kategori | Modul | Lessons | Assignments | Resources | Ringkasan Fokus |
| --- | --- | :---: | :---: | :---: | :---: | --- |
| [🛣️ 0 - Roadmap](./0%20-%20Roadmap/README.md) | Onboarding & Karier | 7 | — | — | — | Instalasi tools, study guide, learning path, tech stack, glossary, karier & interview |
| [🟨 1 - JavaScript](./1%20-%20JavaScript/README.md) | Core Track #1 | 15 | 15 | 149 | 15 | Git & GitHub, algoritma, fundamental JS, ES6+, array/object methods, mini project |
| [🏛️ 5 - OOP MVC](./5%20-%20OOP%20MVC/README.md) | Core Track #2 | 5 | 5 | 40 | 5 | Class vs Object, 4 pilar OOP, design pattern, arsitektur MVC, CLI interaktif |
| [🟩 2 - Back End](./2%20-%20Back%20End/README.md) | Core Track #3 | 12 | 12 | 60 | 12 | Node.js, Express, PostgreSQL, ERD, Sequelize, Auth JWT & RBAC, Multer, Render |
| [🟦 3 - Front End](./3%20-%20Front%20End/README.md) | Core Track #4 | 12 | 12 | 60 | 13 | React, Tailwind CSS, Hooks, Router, CRUD, Auth, shadcn/ui, TanStack Query, Vercel |
| [🎨 6 - Web Design](./6%20-%20Web%20Design/README.md) | Suplemen | 12 | 12 | 60 | 12 | HTML5 semantik, CSS3, Box Model, Flexbox & Grid, Responsive, Bootstrap & Tailwind |
| [🔷 4 - TypeScript](./4%20-%20TypeScript/README.md) | Lanjutan | 12 | 12 | 96 | 12 | Static typing, union/literal, interface, enum, utility types, OOP TS, generic |
| **Total** | **7 Programs** | **75** | **68** | **465** | **69** | **Kurikulum lengkap siap pakai** |

---

## 📂 Rincian Lengkap Program & Modul

Klik setiap program di bawah untuk melihat seluruh daftar modul dan langsung membuka materinya:

<details open>
<summary><strong>🛣️ 0 - Roadmap (7 Modul)</strong> — Persiapan, Panduan Belajar, Referensi, & Kesiapan Karier</summary>
<br>

1. [Installations](./0%20-%20Roadmap/Installations/README.md) — Checklist 8 tools utama, akun wajib (GitHub, Vercel, Render), `git config`, dan ekstensi VS Code rekomendasi
2. [Study Guide](./0%20-%20Roadmap/Study%20Guide/README.md) — Alur belajar efektif di VICA, kebiasaan Git harian, debugging mandiri, dan cara bertanya ke mentor
3. [Learning Path](./0%20-%20Roadmap/Learning%20Path/README.md) — Peta Core Track, program suplemen Web Design, dan rekomendasi lanjutan (TypeScript, MongoDB, Next.js, dll.)
4. [Technology Stack](./0%20-%20Roadmap/Technology%20Stack/README.md) — Arsitektur & daftar teknologi dari Web Design, Front End, Back End, hingga Deployment
5. [Glossary](./0%20-%20Roadmap/Glossary/README.md) — Kamus istilah pemrograman & web development per kategori
6. [Career Path](./0%20-%20Roadmap/Career%20Path/README.md) — Alur jenjang Junior → Mid → Senior dan pemetaan program VICA ke posisi kerja
7. [Portfolio & Interview Guide](./0%20-%20Roadmap/Portfolio%20%26%20Interview%20Guide/README.md) — Panduan profil GitHub, template `README.md` portofolio, CV tech, live coding, & bank soal interview

</details>

<details>
<summary><strong>🟨 1 - JavaScript (15 Modul · 15 Lessons · 149 Assignments · 15 Cheatsheets)</strong> — Core Track #1</summary>
<br>

- [JS-00 - Git dan GitHub](./1%20-%20JavaScript/JS-00%20-%20Git%20dan%20GitHub/README.md)
- [JS-01 - Introduction to JavaScript](./1%20-%20JavaScript/JS-01%20-%20Introduction%20to%20JavaScript/README.md)
- [JS-02 - Algoritma Pseudocode](./1%20-%20JavaScript/JS-02%20-%20Algoritma%20Pseudocode/README.md)
- [JS-03 - Variables Data Type](./1%20-%20JavaScript/JS-03%20-%20Variables%20Data%20Type/README.md)
- [JS-04 - Operator dan Expression](./1%20-%20JavaScript/JS-04%20-%20Operator%20dan%20Expression/README.md)
- [JS-05 - Conditional Statement](./1%20-%20JavaScript/JS-05%20-%20Conditional%20Statement/README.md)
- [JS-06 - Looping](./1%20-%20JavaScript/JS-06%20-%20Looping/README.md)
- [JS-07 - Function](./1%20-%20JavaScript/JS-07%20-%20Function/README.md)
- [JS-08 - Modular Function](./1%20-%20JavaScript/JS-08%20-%20Modular%20Function/README.md)
- [JS-09 - Array](./1%20-%20JavaScript/JS-09%20-%20Array/README.md)
- [JS-10 - Object](./1%20-%20JavaScript/JS-10%20-%20Object/README.md)
- [JS-11 - Array of Object](./1%20-%20JavaScript/JS-11%20-%20Array%20of%20Object/README.md)
- [JS-12 - ES6 Modern JavaScript](./1%20-%20JavaScript/JS-12%20-%20ES6%20Modern%20JavaScript/README.md)
- [JS-13 - Array Methods](./1%20-%20JavaScript/JS-13%20-%20Array%20Methods/README.md)
- [JS-14 - Mini Project JavaScript](./1%20-%20JavaScript/JS-14%20-%20Mini%20Project%20JavaScript/README.md)

</details>

<details>
<summary><strong>🏛️ 5 - OOP MVC (5 Modul · 5 Lessons · 40 Assignments · 5 Cheatsheets)</strong> — Core Track #2</summary>
<br>

- [OM-01 - Pengenalan OOP](./5%20-%20OOP%20MVC/OM-01%20-%20Pengenalan%20OOP/README.md) *(mencakup Object vs Class, constructor, getter/setter, static)*
- [OM-02 - Teori OOP](./5%20-%20OOP%20MVC/OM-02%20-%20Teori%20OOP/README.md) *(4 pilar OOP: Enkapsulasi, Abstraksi, Inheritance, Polimorfisme)*
- [OM-03 - Pengenalan MVC](./5%20-%20OOP%20MVC/OM-03%20-%20Pengenalan%20MVC/README.md) *(mencakup macam-macam Design Pattern & CLI `process.argv`)*
- [OM-04 - Study Case MVC](./5%20-%20OOP%20MVC/OM-04%20-%20Study%20Case%20MVC/README.md)
- [OM-05 - MVC Advanced](./5%20-%20OOP%20MVC/OM-05%20-%20MVC%20Advanced/README.md)

</details>

<details>
<summary><strong>🟩 2 - Back End (12 Modul · 12 Lessons · 60 Assignments · 12 Cheatsheets)</strong> — Core Track #3</summary>
<br>

- [BE-01 - Nodejs and Expressjs](./2%20-%20Back%20End/BE-01%20-%20Nodejs%20and%20Expressjs/README.md)
- [BE-02 - Database Introduction](./2%20-%20Back%20End/BE-02%20-%20Database%20Introduction/README.md)
- [BE-03 - PostgresSQL and Sequelize](./2%20-%20Back%20End/BE-03%20-%20PostgresSQL%20and%20Sequelize/README.md)
- [BE-04 - Entity Relational Diagram](./2%20-%20Back%20End/BE-04%20-%20Entity%20Relational%20Diagram/README.md)
- [BE-05 - CRUD Study Case Part 1](./2%20-%20Back%20End/BE-05%20-%20CRUD%20Study%20Case%20Part%201/README.md)
- [BE-06 - CRUD Study Case Part 2](./2%20-%20Back%20End/BE-06%20-%20CRUD%20Study%20Case%20Part%202/README.md)
- [BE-07 - Advanced Query](./2%20-%20Back%20End/BE-07%20-%20Advanced%20Query/README.md)
- [BE-08 - Auth and RBAC](./2%20-%20Back%20End/BE-08%20-%20Auth%20and%20RBAC/README.md)
- [BE-09 - CORS Multer Etc](./2%20-%20Back%20End/BE-09%20-%20CORS%20Multer%20Etc/README.md)
- [BE-10 - Render Deployment](./2%20-%20Back%20End/BE-10%20-%20Render%20Deployment/README.md)
- [BE-11 - Study Case Part 1](./2%20-%20Back%20End/BE-11%20-%20Study%20Case%20Part%201/README.md)
- [BE-12 - Study Case Part 2](./2%20-%20Back%20End/BE-12%20-%20Study%20Case%20Part%202/README.md)

</details>

<details>
<summary><strong>🟦 3 - Front End (12 Modul · 12 Lessons · 60 Assignments · 13 Resources)</strong> — Core Track #4</summary>
<br>

- [FE-01 - React Components](./3%20-%20Front%20End/FE-01%20-%20React%20Components/README.md)
- [FE-02 - Event Handlers](./3%20-%20Front%20End/FE-02%20-%20Event%20Handlers/README.md)
- [FE-03 - TailwindCSS](./3%20-%20Front%20End/FE-03%20-%20TailwindCSS/README.md)
- [FE-04 - React Hooks and Fetch API](./3%20-%20Front%20End/FE-04%20-%20React%20Hooks%20and%20Fetch%20API/README.md)
- [FE-05 - React Router DOM](./3%20-%20Front%20End/FE-05%20-%20React%20Router%20DOM/README.md)
- [FE-06 - CRUD Study Case](./3%20-%20Front%20End/FE-06%20-%20CRUD%20Study%20Case/README.md)
- [FE-07 - Advanced Hooks](./3%20-%20Front%20End/FE-07%20-%20Advanced%20Hooks/README.md)
- [FE-08 - Auth and RBAC](./3%20-%20Front%20End/FE-08%20-%20Auth%20and%20RBAC/README.md)
- [FE-09 - ShadcnUi TanStackQuery Zod ReactHookForm](./3%20-%20Front%20End/FE-09%20-%20ShadcnUi%20TanStackQuery%20Zod%20ReactHookForm/README.md)
- [FE-10 - Vercel Deployment](./3%20-%20Front%20End/FE-10%20-%20Vercel%20Deployment/README.md)
- [FE-11 - Study Case Part 1](./3%20-%20Front%20End/FE-11%20-%20Study%20Case%20Part%201/README.md)
- [FE-12 - Study Case Part 2](./3%20-%20Front%20End/FE-12%20-%20Study%20Case%20Part%202/README.md)

</details>

<details>
<summary><strong>🎨 6 - Web Design (12 Modul · 12 Lessons · 60 Assignments · 12 Cheatsheets)</strong> — Program Suplemen</summary>
<br>

- [WD-01 - Pengenalan Web Design HTML dan CSS](./6%20-%20Web%20Design/WD-01%20-%20Pengenalan%20Web%20Design%20HTML%20dan%20CSS/README.md)
- [WD-02 - Struktur HTML dan Semantic Elements](./6%20-%20Web%20Design/WD-02%20-%20Struktur%20HTML%20dan%20Semantic%20Elements/README.md)
- [WD-03 - CSS Selector dan Styling Dasar](./6%20-%20Web%20Design/WD-03%20-%20CSS%20Selector%20dan%20Styling%20Dasar/README.md)
- [WD-04 - Typography, Color, dan Background](./6%20-%20Web%20Design/WD-04%20-%20Typography%2C%20Color%2C%20dan%20Background/README.md)
- [WD-05 - Box Model, Margin, Padding, dan Border](./6%20-%20Web%20Design/WD-05%20-%20Box%20Model%2C%20Margin%2C%20Padding%2C%20dan%20Border/README.md)
- [WD-06 - Layout 1 Kolom, 2 Kolom, dan Multi Kolom](./6%20-%20Web%20Design/WD-06%20-%20Layout%201%20Kolom%2C%202%20Kolom%2C%20dan%20Multi%20Kolom/README.md)
- [WD-07 - CSS Flexbox dan Grid Layout](./6%20-%20Web%20Design/WD-07%20-%20CSS%20Flexbox%20dan%20Grid%20Layout/README.md)
- [WD-08 - Responsive Web Design dan Media Query](./6%20-%20Web%20Design/WD-08%20-%20Responsive%20Web%20Design%20dan%20Media%20Query/README.md)
- [WD-09 - Form, Table, dan Navigation Design](./6%20-%20Web%20Design/WD-09%20-%20Form%2C%20Table%2C%20dan%20Navigation%20Design/README.md)
- [WD-10 - Bootstrap dan Tailwind CSS](./6%20-%20Web%20Design/WD-10%20-%20Bootstrap%20dan%20Tailwind%20CSS/README.md)
- [WD-11 - Study Case Landing Page Website](./6%20-%20Web%20Design/WD-11%20-%20Study%20Case%20Landing%20Page%20Website/README.md)
- [WD-12 - Study Case Company Profile Website dan Presentasi Project](./6%20-%20Web%20Design/WD-12%20-%20Study%20Case%20Company%20Profile%20Website%20dan%20Presentasi%20Project/README.md)

</details>

<details>
<summary><strong>🔷 4 - TypeScript (12 Modul · 12 Lessons · 96 Assignments · 12 Cheatsheets)</strong> — Rekomendasi Lanjutan</summary>
<br>

- [TS-01 - Pengenalan TypeScript](./4%20-%20TypeScript/TS-01%20-%20Pengenalan%20TypeScript/README.md)
- [TS-02 - Basic Types](./4%20-%20TypeScript/TS-02%20-%20Basic%20Types/README.md)
- [TS-03 - Variable dan Type Annotation](./4%20-%20TypeScript/TS-03%20-%20Variable%20dan%20Type%20Annotation/README.md)
- [TS-04 - Function pada TypeScript](./4%20-%20TypeScript/TS-04%20-%20Function%20pada%20TypeScript/README.md)
- [TS-05 - Array dan Tuple](./4%20-%20TypeScript/TS-05%20-%20Array%20dan%20Tuple/README.md)
- [TS-06 - Object Type](./4%20-%20TypeScript/TS-06%20-%20Object%20Type/README.md)
- [TS-07 - Type Alias](./4%20-%20TypeScript/TS-07%20-%20Type%20Alias/README.md)
- [TS-08 - Interface](./4%20-%20TypeScript/TS-08%20-%20Interface/README.md)
- [TS-09 - Enum dan Utility Types](./4%20-%20TypeScript/TS-09%20-%20Enum%20dan%20Utility%20Types/README.md)
- [TS-10 - Class dan OOP Dasar](./4%20-%20TypeScript/TS-10%20-%20Class%20dan%20OOP%20Dasar/README.md)
- [TS-11 - Generic Dasar](./4%20-%20TypeScript/TS-11%20-%20Generic%20Dasar/README.md)
- [TS-12 - Mini Project TypeScript](./4%20-%20TypeScript/TS-12%20-%20Mini%20Project%20TypeScript/README.md)

</details>

---

## 🧩 Struktur Folder Setiap Modul

Setiap modul kurikulum (`1 - JavaScript` hingga `6 - Web Design`) mengikuti struktur seragam agar mudah dinavigasi baik di GitHub maupun di portal VICA:

```text
<Program>/
└── <Kode - Nama Modul>/
    ├── README.md                 # Navigasi modul
    ├── lessons/
    │   ├── README.md             # Daftar lesson
    │   └── <Judul Lesson>/
    │       └── README.md         # Materi lengkap, diagram, contoh kode, pitfalls
    ├── assignments/
    │   ├── README.md             # Tujuan pembelajaran & urutan assignment
    │   └── <Nama Assignment>/
    │       └── README.md         # Spesifikasi, langkah pengerjaan, test case, checklist
    └── resources/
        ├── README.md             # Daftar resource
        └── <topik>-cheatsheet.md # Cheatsheet ringkas & aset pendukung
```

---

## 🛠️ Tech Stack yang Dipelajari

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=flat-square&logo=shadcnui&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?style=flat-square&logo=sequelize&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black)

Detail lengkap kegunaan tiap teknologi tersedia di [Technology Stack](./0%20-%20Roadmap/Technology%20Stack/README.md).

---

## 🚀 Cara Mulai Belajar

1. **Akses lewat Web Portal atau GitHub** — baca materi dengan tampilan interaktif di **[vica-navy.vercel.app](https://vica-navy.vercel.app/)**, atau telusuri langsung folder di repository ini.
2. **Siapkan lingkungan kerja** — selesaikan seluruh checklist di [0 - Roadmap / Installations](./0%20-%20Roadmap/Installations/README.md).
3. **Pahami pola belajar** — baca [Study Guide](./0%20-%20Roadmap/Study%20Guide/README.md) dan [Learning Path](./0%20-%20Roadmap/Learning%20Path/README.md).
4. **Mulai Core Track #1** — buka [JS-00 - Git dan GitHub](./1%20-%20JavaScript/JS-00%20-%20Git%20dan%20GitHub/README.md) dan kerjakan secara berurutan.

---

<div align="center">

**VICA — Vincent's Coding Academy**  
*Build. Code. Grow.*

</div>
