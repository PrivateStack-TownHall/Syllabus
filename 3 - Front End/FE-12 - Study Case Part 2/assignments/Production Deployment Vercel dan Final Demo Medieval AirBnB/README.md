# Assignment 4 - Production Deployment Vercel dan Final Demo Medieval AirBnB

## Gambaran Tugas

Selamat telah mencapai tugas pamungkas dari keseluruhan silabus **Front End**! Pada tahap final ini, kamu akan melakukan *production hardening*, optimasi bundel, deployment live ke **Vercel**, pengujian menyeluruh lintas perangkat dan lintas peran (**Traveler** & **Host**), serta menyusun dokumentasi `README.md` berkelas portofolio untuk dipresentasikan pada sesi demo kelulusan.

---

## Prasyarat & Struktur Folder

Pastikan seluruh fitur Part 1 (`FE-11`) dan Part 2 (`FE-12`) telah terintegrasi di dalam repositori `medieval-airbnb-fe`:

```bash
# Verifikasi akhir di lokal sebelum push ke GitHub & Vercel
Select-String -Path "src\**\*.js*","src\**\*.ts*" -Pattern "localhost"
npm run build
npm run preview
```

Pastikan kelengkapan file tingkat root repositori produksi seperti berikut:

```txt
medieval-airbnb-fe/
├── .env.example
├── .gitignore
├── index.html            # Title, meta description, Open Graph & favicon Medieval
├── package.json
├── README.md             # Dokumentasi portofolio lengkap + Live URL + Akun Demo
├── vercel.json           # SPA rewrite ke /index.html
└── src/
    ├── components/
    │   └── ErrorBoundary.jsx
    └── App.jsx           # React.lazy + Suspense untuk halaman Host & Invoice
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Pasang `vercel.json`, `ErrorBoundary`, Metadata SEO, & Lazy Loading**
   - Tambahkan `vercel.json` di root proyek dengan rewrite `"/(.*)" -> "/index.html"`.
   - Bungkus aplikasi utama dengan `ErrorBoundary` bertema Medieval agar crash tak terduga selalu tertangani dengan tombol kembali yang aman.
   - Terapkan `React.lazy()` dan `<Suspense>` pada kelompok halaman **Host** (`/host/*`) dan **Invoice** (`/invoices/*`) agar ukuran bundel awal halaman Home/Explore tetap ramping.
   - Lengkapi `<title>`, `meta description`, dan favicon bertema Medieval AirBnB di `index.html`.
2. **Langkah 2 — Deploy ke Vercel & Integrasikan dengan API Production**
   - Hubungkan repositori `medieval-airbnb-fe` ke **Vercel**, setel `VITE_API_URL` (beserta env pendukung lain) ke endpoint HTTPS backend live, dan daftarkan domain `https://<medieval-app>.vercel.app` pada `CORS_ORIGINS` backend.
   - Jalankan deployment produksi dan pastikan `npm run build` di server Linux Vercel berstatus **Ready**.
3. **Langkah 3 — Jalankan Uji Regresi Penuh (Traveler Flow & Host Flow) di Domain Live**
   - Buka URL live Vercel di jendela Incognito pada ukuran desktop (`1280px+`) dan mobile (`375px`), lalu jalankan seluruh skenario ujung-ke-ujung tanpa satu pun error merah di Console maupun kegagalan refresh `F5`.
4. **Langkah 4 — Tulis Dokumentasi Portofolio `README.md` yang Siap Direview**
   - Susun `README.md` repositori yang memuat: deskripsi singkat proyek, **Live Demo URL Vercel**, tangkapan layar (*screenshots*) halaman utama/detail/dashboard, daftar fitur per role (**Traveler** vs **Host**), daftar tech stack, panduan instalasi lokal (`.env.example`), serta **kredensial akun demo siap uji** (1 akun Traveler & 1 akun Host) untuk pengujian mentor/rekruter.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Struktur Wajib `README.md` Repositori Portofolio

| Bagian `README.md` | Isi Minimum yang Wajib Dicantumkan |
| --- | --- |
| **Header & Live Demo** | Judul proyek, ringkasan 2 kalimat, & tautan aktif `https://<app>.vercel.app` |
| **Screenshots** | Minimal 3 tangkapan layar (Explore/Detail, Checkout/Invoice, Host Dashboard) |
| **Fitur Berdasarkan Role** | Daftar poin fitur **Traveler** dan daftar poin fitur **Host / Lord** |
| **Tech Stack** | React Vite, Tailwind CSS, Shadcn/ui, TanStack Query, React Hook Form, Zod, React Router |
| **Akun Demo Pengujian** | Email & password akun **Traveler** dan akun **Host** (bukan kredensial sensitif pribadi) |
| **Cara Menjalankan Lokal** | Perintah `git clone`, `npm install`, konfigurasi `.env`, dan `npm run dev` |

### Contoh Kerangka Lazy Route di `src/App.jsx`

```jsx
import { Suspense, lazy } from "react";
import { Route, Routes } from "react-router-dom";
import { ErrorBoundary } from "./components/ErrorBoundary";
import MainLayout from "./layouts/MainLayout";
import { ProtectedRoute } from "./features/auth/components/ProtectedRoute";
import { RoleGuard } from "./features/auth/components/RoleGuard";

const InvoiceListPage = lazy(() => import("./features/invoices/pages/InvoiceListPage"));
const InvoiceDetailPage = lazy(() => import("./features/invoices/pages/InvoiceDetailPage"));
const HostDashboardPage = lazy(() => import("./features/host/pages/HostDashboardPage"));
const HostListingsPage = lazy(() => import("./features/host/pages/HostListingsPage"));

export default function App() {
  return (
    <ErrorBoundary>
      <Suspense fallback={<div className="p-12 text-center text-sm text-stone-500">Memuat halaman kerajaan...</div>}>
        <Routes>
          <Route element={<MainLayout />}>
            {/* Public & Protected Traveler Routes */}
            <Route element={<ProtectedRoute />}>
              <Route path="invoices" element={<InvoiceListPage />} />
              <Route path="invoices/:id" element={<InvoiceDetailPage />} />
            </Route>

            {/* Host / Admin Only Routes */}
            <Route element={<RoleGuard allowedRoles={["host", "admin"]} />}>
              <Route path="host/dashboard" element={<HostDashboardPage />} />
              <Route path="host/listings" element={<HostListingsPage />} />
            </Route>
          </Route>
        </Routes>
      </Suspense>
    </ErrorBoundary>
  );
}
```

### Aturan Perilaku Produksi

- **Zero 404 on Sub-Route Refresh:** Menekan `F5` langsung di `/listings?category=Castle`, `/listings/:id`, `/invoices/:id`, dan `/host/dashboard` pada URL Vercel me-render halaman aplikasi dengan status `200`.
- **Zero Console/CORS Errors:** Seluruh interaksi mutasi dan query berjalan di atas HTTPS tanpa *Mixed Content*, tanpa sisa request `localhost`, dan tanpa unhandled runtime exception.

---

## Panduan Pengujian Mandiri

1. Buka URL produksi Vercel di jendela **Incognito**, login memakai **Akun Demo Host** yang kamu tulis di `README.md`, buat 1 properti baru, lalu logout.
2. Login memakai **Akun Demo Traveler** dari `README.md`, cari properti yang baru dibuat tadi lewat filter `/listings`, buka detailnya, masukkan ke `/cart`, ubah durasi malam, selesaikan `/checkout`, periksa `/invoices/:id`, lalu tandai notifikasi dibaca di `/notifications`.
3. Tekan **Refresh (`F5`)** langsung pada halaman `/invoices/:id` dan uji tampilan pada lebar mobile `375px` di Chrome DevTools untuk memastikan tidak ada layout pecah maupun `404`.

---

## Checklist Pengumpulan

- [ ] `vercel.json` (SPA rewrite), `ErrorBoundary`, metadata HTML/SEO, dan `React.lazy` + `<Suspense>` pada halaman Host/Invoice telah terpasang.
- [ ] Aplikasi **Medieval AirBnB** berhasil di-deploy live ke **Vercel** dan terhubung penuh dengan API production tanpa error CORS.
- [ ] Seluruh alur **Traveler** dan **Host** berjalan mulus end-to-end baik di desktop maupun mobile (`375px`) tanpa error di Console.
- [ ] `README.md` repositori memuat Live Demo URL Vercel, screenshot, daftar fitur per role, panduan setup lokal, dan akun demo siap uji.

---

[← Kembali ke Daftar Assignment](../README.md)
