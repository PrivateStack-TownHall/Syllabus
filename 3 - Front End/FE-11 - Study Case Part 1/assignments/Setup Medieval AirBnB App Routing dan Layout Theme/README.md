# Assignment 1 - Setup Medieval AirBnB App Routing dan Layout Theme

## Gambaran Tugas

Selamat datang di proyek akhir Front End: **Medieval AirBnB — Fantasy Property Marketplace**! Seluruh assignment pada `FE-11` (Part 1) dan `FE-12` (Part 2) dikerjakan secara berkesinambungan di dalam satu repositori bernama `medieval-airbnb-fe`.

Pada tahap pembuka ini, kamu akan menginisialisasi seluruh stack modern (Vite React, Tailwind CSS, Shadcn/ui, TanStack Query, React Router DOM, React Hook Form, dan Zod), menata arsitektur folder berbasis fitur `src/features/`, merakit `MainLayout` dengan menu dinamis berdasarkan role serta badge Cart & Notification, dan membangun **Home Page** (`/`) bertema kerajaan abad pertengahan.

---

## Prasyarat & Struktur Folder

Jalankan instalasi stack lengkap proyek `medieval-airbnb-fe`:

```bash
npm create vite@latest medieval-airbnb-fe -- --template react
cd medieval-airbnb-fe
npm install react-router-dom axios @tanstack/react-query @tanstack/react-query-devtools
npm install react-hook-form zod @hookform/resolvers lucide-react tailwindcss @tailwindcss/vite
npx shadcn@latest init
npx shadcn@latest add button input label card badge avatar dropdown-menu skeleton
npm run dev
```

Susun arsitektur folder modular berikut sejak awal:

```txt
src/
├── components/
│   ├── ui/
│   └── MedievalImage.jsx
├── config/
│   └── env.js
├── features/
│   ├── auth/
│   ├── listings/
│   ├── cart/
│   ├── invoices/
│   ├── host/
│   └── notifications/
├── layouts/
│   ├── HostLayout.jsx
│   └── MainLayout.jsx
├── lib/
│   ├── apiClient.js
│   └── queryClient.js
├── pages/
│   ├── HomePage.jsx
│   └── NotFoundPage.jsx
├── App.jsx
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Konfigurasikan Providers, Axios Client, & Tema Visual Medieval**
   - Siapkan `ENV.API_URL` di `src/config/env.js` (`VITE_API_URL`), `apiClient.js`, dan `QueryClientProvider` + `BrowserRouter` di `src/main.jsx`.
   - Atur palet warna bernuansa *Medieval Parchment & Royal Gold* (mis. latar `bg-stone-50`, teks `text-stone-900`, aksen utama `bg-amber-600 text-stone-950` atau `bg-amber-700 text-white`, serta font judul serif klasik dari Google Fonts di `index.html`).
2. **Langkah 2 — Daftarkan Kerangka Pohon Routing Lengkap di `App.jsx`**
   - Daftarkan rute-rute utama Part 1 (`/`, `/listings`, `/listings/:id`, `/login`, `/register`, `/profile`) serta siapkan placeholder rute Part 2 (`/cart`, `/checkout`, `/invoices`, `/invoices/:id`, `/notifications`, `/host/dashboard`, `/host/listings`) dan fallback `*` (`NotFoundPage`) agar seluruh navigasi terpetakan rapi sejak hari pertama.
3. **Langkah 3 — Bangun `MainLayout` Responsif dengan Navigasi Sadar-Role**
   - Buat `Navbar` sticky dengan logo *Medieval AirBnB*, tautan *Explore Realms* (`/listings`), serta menu kanan yang beradaptasi:
     - Jika **belum login**: tombol *Enter Realm (Login)* dan *Join Guild (Register)*.
     - Jika **sudah login**: ikon **Notification Bell** (dengan badge unread), ikon **Cart** (khusus Traveler, dengan badge jumlah item), link **Lord Portal** (`/host/dashboard`, khusus `host`/`admin`), serta dropdown avatar user (`/profile` & *Logout*).
   - Sediakan juga menu drawer mobile agar seluruh navigasi nyaman di layar `375px`.
4. **Langkah 4 — Bangun `HomePage` (`/`) yang Imersif**
   - **Hero Banner:** Headline bertema fantasi abad pertengahan, kotak pencarian cepat (mengarahkan ke `/listings?search=...`), dan tombol CTA *Explore All Castles & Realms* (`/listings`).
   - **Category Showcase:** 5 kartu pintasan kategori (*Castle*, *Wooden Hut*, *Mage Tower*, *War Tent*, *Arena*) yang mengarah ke `/listings?category=...`.
   - **Popular Castles & Towers:** Grid 4–6 properti terpopuler dari API `GET /listings?sortBy=popular&limit=6` lengkap dengan skeleton loading dan fallback gambar `MedievalImage`.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Daftar Pintasan Kategori Home Page

| Slug Kategori | Nama Tampilan | Tujuan Navigasi Klik |
| --- | --- | --- |
| `Castle` | Royal Castles | `/listings?category=Castle` |
| `Wooden Hut` | Forest Wooden Huts | `/listings?category=Wooden+Hut` |
| `Mage Tower` | Arcane Mage Towers | `/listings?category=Mage+Tower` |
| `War Tent` | Knight War Tents | `/listings?category=War+Tent` |
| `Arena` | Grand Arenas | `/listings?category=Arena` |

### Contoh Komponen `MedievalImage.jsx` Anti-Broken Image

```jsx
const DEFAULT_CASTLE =
  "https://images.unsplash.com/photo-1533154683836-84ea7a0bc310?w=900&q=80";

export default function MedievalImage({ src, alt, className = "" }) {
  return (
    <img
      src={src || DEFAULT_CASTLE}
      alt={alt || "Medieval Property"}
      loading="lazy"
      onError={(e) => {
        e.currentTarget.onerror = null;
        e.currentTarget.src = DEFAULT_CASTLE;
      }}
      className={className}
    />
  );
}
```

### Aturan Perilaku UI

- **Identitas Tema Konsisten:** Warna, tipografi serif judul, badge emas/batu, dan footer selaras di seluruh halaman tanpa mengorbankan keterbacaan teks.
- **Responsive Mobile-First:** Hero search, 5 kartu kategori, grid properti populer, dan Navbar bekerja rapi pada layar `375px`, `768px`, dan `1280px+`.
- **Ketahanan Saat API Belum Siap / Loading:** Bagian *Popular Castles & Towers* merender `Skeleton` Shadcn saat memuat dan menampilkan kotak pesan retry elegan jika server belum merespons.

---

## Panduan Pengujian Mandiri

1. Jalankan `npm run dev`, buka `http://localhost:5173`, dan uji tampilan `HomePage` pada ukuran `375px` serta `1280px`.
2. Klik salah satu kartu kategori (misalnya **Mage Tower**) di Home Page: pastikan URL berpindah ke `/listings?category=Mage+Tower` tanpa full page reload.
3. Ketik URL yang tidak ada seperti `/dungeon-rahasia` dan pastikan `NotFoundPage` bertema Medieval muncul di dalam `MainLayout`.

---

## Checklist Pengumpulan

- [ ] Proyek `medieval-airbnb-fe` terkonfigurasi lengkap dengan Tailwind CSS, Shadcn/ui, TanStack Query, React Router, React Hook Form, dan Zod.
- [ ] Struktur folder modular `src/features/{auth,listings,cart,invoices,host,notifications}` telah terbentuk rapi.
- [ ] `MainLayout` menampilkan `Navbar` responsif dengan menu dinamis sesuai status login/role, Cart Badge, dan Notification Icon.
- [ ] `HomePage` (`/`) memiliki Medieval Hero Banner, pintasan 5 kategori, CTA ke `/listings`, dan section *Popular Castles & Towers*.

---

[← Kembali ke Daftar Assignment](../README.md)
