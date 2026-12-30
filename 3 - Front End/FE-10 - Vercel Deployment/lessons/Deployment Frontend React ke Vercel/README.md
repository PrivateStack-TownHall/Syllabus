# Deployment Frontend React SPA ke Vercel

## Tujuan Pembelajaran

Setelah mempelajari materi ini, kamu diharapkan mampu:

- Menyiapkan proyek React berbasis Vite untuk lingkungan produksi (`npm run build`, `npm run preview`, pemeriksaan case-sensitivity path Linux, dan penghapusan URL `localhost` hardcoded).
- Mengelola variabel lingkungan di Vite menggunakan prefix wajib `VITE_*` (`import.meta.env.VITE_API_URL`) baik di lokal maupun di dashboard **Vercel**.
- Memahami akar masalah `404 NOT_FOUND` saat me-refresh sub-route Single Page Application (SPA) di hosting statis serta menyelesaikannya dengan aturan *rewrite* `vercel.json`.
- Menghubungkan frontend produksi di Vercel (HTTPS) dengan backend live tanpa masalah **CORS** atau *Mixed Content*, sekaligus melengkapi aplikasi dengan `ErrorBoundary`, lazy loading, dan metadata SEO dasar.

---

## Gambaran & Alur Konsep

Ketika kamu menekan `git push` ke repositori GitHub yang terhubung dengan **Vercel**, server CI/CD Vercel menarik kode terbaru pada mesin berbasis **Linux**, menyuntikkan Environment Variables `VITE_*` pada tahap kompilasi `vite build`, lalu mendistribusikan aset statis hasil build (`dist/`) ke jaringan Edge CDN global ber-SSL/HTTPS otomatis.

```mermaid
flowchart LR
    GIT["Git Push ke GitHub (Branch PR / main)"] --> VCI["Vercel Build Container (Linux + VITE_* Env)"]
    VCI -- "npm run build" --> DIST["Static Assets (dist/index.html + JS/CSS Chunks)"]
    DIST --> CDN["Vercel Global Edge CDN (HTTPS + vercel.json Rewrite)"]
    CDN -- "Fetch / Axios + CORS Allowed" --> API["Live Backend API (HTTPS Render / Railway)"]
```

Setiap Pull Request otomatis memperoleh URL **Preview Deployment** unik untuk diuji sebelum digabung (*merge*) ke branch `main` yang memicu **Production Deployment**.

---

## Pembahasan Materi Inti

### 1. Environment Variables Vite (`VITE_*`) & Perbedaan Windows vs Linux Build

Vite menanamkan (*inline*) nilai environment variable ke dalam kode JavaScript **pada waktu build (`build-time`)**, bukan saat runtime di browser. Demi keamanan agar kunci rahasia server tidak sengaja bocor ke browser publik, Vite **hanya mengekspos variabel yang diawali prefix `VITE_`**.

```js
// src/lib/apiClient.js
import axios from "axios";

const baseURL = import.meta.env.VITE_API_URL;

if (!baseURL && import.meta.env.PROD) {
  console.error("VITE_API_URL belum dikonfigurasi pada Environment Variables Vercel!");
}

export const apiClient = axios.create({
  baseURL: baseURL || "http://localhost:4000",
  timeout: 15000,
});
```

Selain itu, sistem file Windows/macOS bersifat *case-insensitive*, sedangkan server build Linux di Vercel bersifat **case-sensitive**. Menulis `import Navbar from "./components/navbar"` padahal nama filenya `Navbar.jsx` akan berjalan di laptop Windows tetapi **gagal total saat `vite build` di Vercel**!

### 2. SPA Routing Rewrite dengan `vercel.json`

Aplikasi React SPA hanya menghasilkan **satu file `dist/index.html`**. Ketika pengguna mengakses `https://aplikasimu.vercel.app/catalog/12` secara langsung atau menekan tombol **Refresh (`F5`)**, server file statis mencari file fisik `dist/catalog/12/index.html` yang tidak ada dan mengembalikan halaman `404: NOT_FOUND` milik Vercel.

Solusinya adalah menambahkan file `vercel.json` di root repositori frontend agar semua request path diarahkan terlebih dahulu ke `/index.html`, lalu React Router mengambil alih pencocokan halaman di browser:

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

### 3. Integrasi CORS, `ErrorBoundary`, & Code Splitting (`React.lazy`)

Saat frontend live di `https://namaprojek.vercel.app` memanggil backend live di domain berbeda, browser menerapkan kebijakan keamanan **CORS** dan menolak *Mixed Content* (HTTPS tidak boleh memanggil `http://` non-SSL). Pastikan backend memiliki daftar `CORS_ORIGINS` yang memuat origin Vercel **persis tanpa garis miring penutup (`/`)**.

Untuk mencegah layar putih kosong (*White Screen of Death*) apabila terjadi crash tak terduga di salah satu komponen pada produksi, bungkus aplikasi dengan **Error Boundary** dan pecah halaman berat menggunakan `React.lazy` + `<Suspense>`.

---

## Contoh Implementasi Lengkap

Berikut implementasi `ErrorBoundary.jsx` siap produksi beserta contoh penerapan `React.lazy` dan `<Suspense>` pada router utama:

```jsx
// src/components/ErrorBoundary.jsx
import React from "react";

export class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, errorMessage: "" };
  }

  static getDerivedStateFromError(error) {
    return {
      hasError: true,
      errorMessage: error?.message || "Terjadi kesalahan tak terduga pada tampilan.",
    };
  }

  componentDidCatch(error, errorInfo) {
    console.error("Runtime UI Error:", error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="flex min-h-screen items-center justify-center bg-slate-50 p-6">
          <div className="max-w-md rounded-2xl border border-slate-200 bg-white p-8 text-center shadow-sm">
            <h1 className="text-xl font-bold text-slate-900">Ups, Terjadi Kendala Tampilan</h1>
            <p className="mt-2 text-sm text-slate-600">{this.state.errorMessage}</p>
            <button
              type="button"
              onClick={() => window.location.assign("/")}
              className="mt-6 rounded-xl bg-indigo-600 px-5 py-2.5 text-sm font-semibold text-white hover:bg-indigo-700"
            >
              Muat Ulang ke Beranda
            </button>
          </div>
        </div>
      );
    }

    return this.props.children;
  }
}
```

```jsx
// Contoh Code Splitting di src/App.jsx
import { Suspense, lazy } from "react";
import { Route, Routes } from "react-router-dom";
import { ErrorBoundary } from "./components/ErrorBoundary";

const HomePage = lazy(() => import("./pages/HomePage"));
const DashboardPage = lazy(() => import("./pages/DashboardPage"));

export default function App() {
  return (
    <ErrorBoundary>
      <Suspense fallback={<div className="p-10 text-center text-sm text-slate-500">Memuat halaman...</div>}>
        <Routes>
          <Route path="/" element={<HomePage />} />
          <Route path="/dashboard" element={<DashboardPage />} />
        </Routes>
      </Suspense>
    </ErrorBoundary>
  );
}
```

---

## Kesalahan Umum & Solusinya

- **Mengubah `VITE_API_URL` di dashboard Vercel tapi URL lama masih dipakai website:** Karena Vite menanamkan nilai env saat *build-time*, mengubah env di dashboard saja tidak mengubah bundle JS yang sudah terlanjur di-build. **Solusi:** Klik **Redeploy** pada tab *Deployments* Vercel setiap selesai mengubah Environment Variable.
- **Menambahkan slash di akhir origin CORS (`https://myapp.vercel.app/`):** Header `Origin` yang dikirim browser tidak pernah memakai trailing slash, sehingga pencocokan string CORS gagal. **Solusi:** Tulis persis `https://myapp.vercel.app`.
- **Menaruh `vercel.json` di dalam `src/` atau `public/`:** Vercel hanya membaca konfigurasi `vercel.json` di root proyek yang dipilih sebagai *Root Directory*. **Solusi:** Letakkan `vercel.json` sejajar dengan `package.json`.
- **Menyimpan file `.env` berisi kredensial ke Git:** Membocorkan konfigurasi lokal ke publik. **Solusi:** Masukkan `.env` dan `.env.local` ke `.gitignore`, dan hanya simpan `.env.example` berisi placeholder tanpa rahasia.

---

## Checklist Pemahaman

- [ ] Saya memahami kenapa variabel environment Vite wajib diawali `VITE_` dan membutuhkan *Redeploy* jika diubah di Vercel.
- [ ] Saya dapat menjalankan verifikasi `npm run build` dan `npm run preview` secara lokal sebelum men-deploy.
- [ ] Saya mampu mengonfigurasi `vercel.json` agar sub-route React Router aman saat di-refresh langsung di produksi.
- [ ] Saya dapat mendiagnosis masalah CORS / Mixed Content serta memasang `ErrorBoundary` dan `React.lazy`.

---

[← Kembali ke Daftar Lessons](../README.md)
