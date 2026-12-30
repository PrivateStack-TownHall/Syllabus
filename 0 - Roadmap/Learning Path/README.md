# 🧭 Learning Path

Peta urutan belajar resmi di **VICA** — mulai dari **Core Track** yang wajib dikuasai secara berurutan, **Program Suplemen** untuk memperkuat fondasi tampilan web, hingga **Rekomendasi Lanjutan** setelah menuntaskan seluruh jalur utama.

---

## 🗺️ Diagram Alur Belajar VICA

```mermaid
flowchart LR
    subgraph CORE["🎯 Core Track (Urutan Utama)"]
        direction LR
        JS["1. JavaScript (JS-00..14)"] --> OOP["2. OOP & MVC (OM-01..05)"]
        OOP --> BE["3. Back End (BE-01..12)"]
        BE --> FE["4. Front End (FE-01..12)"]
    end

    WD["🎨 Suplemen: Web Design (WD-01..12)"] -. "Sebelum / Bersamaan FE" .-> FE

    subgraph NEXT["🚀 Rekomendasi Lanjutan"]
        direction TB
        TS["TypeScript (TS-01..12)"]
        MONGO["MongoDB (NoSQL)"]
        MORE["Next.js, Prisma, Testing, Docker, Redis"]
    end

    FE --> NEXT
```

---

## 🎯 Core Track (Jalur Utama)

Ikuti 4 program utama ini secara berurutan agar fondasi logika, arsitektur, server, dan antarmuka terbentuk solid:

| Urutan | Program | Jumlah Modul | Fokus Utama |
| :---: | --- | :---: | --- |
| **1** | **1 - JavaScript** (`JS-00` – `JS-14`) | 15 Modul | Git & GitHub, algoritma & pseudocode, tipe data, percabangan, looping, function, ES6 modules, array, object, higher-order array methods, mini project CLI |
| **2** | **5 - OOP MVC** (`OM-01` – `OM-05`) | 5 Modul | Class, object, 4 pilar OOP (enkapsulasi, abstraksi, inheritance, polimorfisme), arsitektur Model–View–Controller, CLI interaktif |
| **3** | **2 - Back End** (`BE-01` – `BE-12`) | 12 Modul | Node.js, Express.js, REST API, PostgreSQL, ERD, Sequelize ORM, relasi & query lanjutan, JWT Auth & RBAC, CORS, Multer upload, deployment Render |
| **4** | **3 - Front End** (`FE-01` – `FE-12`) | 12 Modul | React components, event & hooks, Tailwind CSS, React Router, Fetch/Axios CRUD, auth & protected routes, shadcn/ui, TanStack Query, Zod, React Hook Form, deployment Vercel |

> **Kenapa Back End sebelum Front End?**  
> Dengan memahami cara kerja API, database, HTTP status code, dan autentikasi di Back End terlebih dahulu, kamu tidak lagi menganggap API sebagai "kotak hitam" saat membangun integrasi data di React (Front End).

---

## 🎨 Program Suplemen

Program suplemen dirancang untuk memperkuat keterampilan pendukung dan dapat diambil secara fleksibel:

| Program | Jumlah Modul | Kapan Diambil? | Fokus Utama |
| --- | :---: | --- | --- |
| **6 - Web Design** (`WD-01` – `WD-12`) | 12 Modul | **Sebelum** atau **bersamaan** dengan Front End | HTML5 semantik, CSS selector, tipografi & warna, box model, Flexbox & Grid, Responsive Web Design, form/table/navigasi, Bootstrap & Tailwind CSS |

Jika kamu masih baru mengenal HTML dan CSS, sangat disarankan menyelesaikan `WD-01` sampai `WD-08` sebelum masuk ke `3 - Front End` agar transisi ke komponen React + Tailwind terasa jauh lebih mulus.

---

## 🚀 Rekomendasi Lanjutan Setelah Menyelesaikan Core Track

Setelah seluruh Core Track selesai, berikut teknologi lanjutan yang paling direkomendasikan untuk menaikkan levelmu menuju standar industri:

### 1. **4 - TypeScript (`TS-01` – `TS-12`)** *(Sudah Tersedia di VICA!)*
- Menambahkan *static typing* di atas JavaScript agar bug tertangkap sejak di editor sebelum aplikasi dijalankan.
- Hampir semua proyek profesional React, Next.js, dan Node.js modern saat ini menggunakan TypeScript.

### 2. **MongoDB (NoSQL Database)**
- Memperluas pemahaman database di luar relasional (PostgreSQL) ke *document-based database* (JSON/BSON) menggunakan **MongoDB** dan **Mongoose**.
- Berguna untuk struktur data yang fleksibel, log aktivitas, katalog dinamis, dan sistem berskala horizontal.

### 3. **Next.js (Fullstack React Framework)**
- Kelanjutan alami dari React: menambahkan *Server Components*, *Server-Side Rendering (SSR)*, *Static Site Generation (SSG)*, SEO out-of-the-box, dan *App Router* dalam satu proyek.

### 4. **Prisma ORM**
- Alternatif ORM modern dengan *auto-generated TypeScript types* dan migrasi schema yang sangat bersih — bekerja mulus untuk PostgreSQL maupun MongoDB.

### 5. **Automated Testing (Vitest / Jest, Supertest, Playwright)**
- Menulis *unit test* untuk fungsi bisnis, *integration test* untuk endpoint Express API (Supertest), dan *end-to-end test* untuk alur UI (Playwright) agar perubahan kode tidak merusak fitur lama.

### 6. **Docker & CI/CD (GitHub Actions)**
- Membungkus aplikasi agar berjalan konsisten di semua mesin dengan **Docker**, lalu mengotomatiskan lint, test, dan deployment setiap kali push ke GitHub lewat **GitHub Actions**.

### 7. **Redis (Caching & Session Store)**
- Menyimpan data yang sering diakses di memori (*in-memory cache*), manajemen *rate limiting*, dan *background job queue* agar performa API tetap kencang di trafik tinggi.

### 8. **React Native** *(Opsional — Jalur Mobile)*
- Jika tertarik ke pengembangan aplikasi mobile Android & iOS, seluruh pemahaman React + TypeScript kamu dapat langsung diteruskan ke **React Native / Expo**.

---

[← Kembali ke 0 - Roadmap](../README.md)
