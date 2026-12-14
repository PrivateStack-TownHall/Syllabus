# 🧩 Technology Stack

Seluruh teknologi yang dipelajari sepanjang course ini, dikelompokkan per layer.

## 🏗️ Arsitektur Stack

```mermaid
flowchart TB
    subgraph Client["💻 Client"]
        R["React + Tailwind CSS + shadcn/ui"]
    end
    subgraph API["⚙️ Server"]
        E["Express.js"]
        JWT["JWT Auth Middleware"]
    end
    subgraph DB["🗄️ Database"]
        PG[("PostgreSQL")]
    end
    R -- "TanStack Query / Axios" --> E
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
| **JavaScript** | Bahasa pemrograman utama untuk logic di sisi Front End maupun Back End. |
| **TypeScript** | Superset dari JavaScript yang menambahkan static typing, membantu menangkap error lebih awal. |

---

## 🎨 Front End

[![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![React Router](https://img.shields.io/badge/React%20Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)](https://reactrouter.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge&logo=shadcnui&logoColor=white)](https://ui.shadcn.com/)
[![TanStack Query](https://img.shields.io/badge/TanStack%20Query-FF4154?style=for-the-badge)](https://tanstack.com/query)
[![Zod](https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge)](https://zod.dev/)
[![React Hook Form](https://img.shields.io/badge/React%20Hook%20Form-EC5990?style=for-the-badge)](https://react-hook-form.com/)

| Nama | Fungsi |
|---|---|
| **React** | Library untuk membangun antarmuka (UI) berbasis komponen. |
| **React Router** | Mengatur routing/navigasi antar halaman pada Single Page Application. |
| **Tailwind CSS** | Utility-first CSS framework untuk styling cepat langsung dari class HTML. |
| **shadcn/ui** | Kumpulan komponen UI siap pakai berbasis Tailwind + Radix UI, bisa dikustomisasi bebas. |
| **TanStack Query** | Mengelola pengambilan (fetching), caching, dan sinkronisasi data dari server. |
| **Zod** | Validasi schema data dengan dukungan penuh TypeScript. |
| **React Hook Form** | Mengelola state form secara efisien dengan validasi yang mudah diintegrasikan. |

---

## ⚙️ Back End

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?style=for-the-badge&logo=sequelize&logoColor=white)](https://sequelize.org/)
[![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)

| Nama | Fungsi |
|---|---|
| **Node.js** | Runtime yang memungkinkan JavaScript dijalankan di server. |
| **Express.js** | Web framework minimalis untuk membangun REST API di atas Node.js. |
| **PostgreSQL** | Database relasional untuk menyimpan seluruh data aplikasi. |
| **Sequelize** | ORM (Object-Relational Mapping) untuk mengelola database PostgreSQL lewat JavaScript. |
| **JSON Web Token (JWT)** | Standar token untuk autentikasi dan menjaga sesi pengguna tetap aman. |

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
| **GitHub** | Platform hosting repository Git, tempat kolaborasi dan penyimpanan project. |
| **Postman** | Tool untuk menguji dan mendokumentasikan REST API. |
| **Visual Studio Code** | Code editor utama yang dipakai sepanjang course. |
| **Vercel** | Platform deployment untuk aplikasi Front End (React/Next.js). |
| **Render** | Platform deployment untuk aplikasi Back End (Node.js/Express + PostgreSQL). |

<details>
<summary>💡 Kenapa stack ini yang dipilih? (klik untuk lihat)</summary>
<br>

- **Satu bahasa (JavaScript/TypeScript) di Front End & Back End** — memudahkan transisi antara keduanya tanpa harus belajar bahasa baru.
- **Ekosistem React** adalah salah satu yang paling banyak dicari di industri saat ini.
- **PostgreSQL + Sequelize** memberi fondasi kuat untuk memahami database relasional sebelum eksplorasi ke NoSQL.
- **Vercel & Render** dipilih karena free-tier-nya ramah untuk belajar dan portofolio, dengan proses deploy yang relatif sederhana.

</details>

---

[← Kembali ke 0 - Roadmap](../README.md)
