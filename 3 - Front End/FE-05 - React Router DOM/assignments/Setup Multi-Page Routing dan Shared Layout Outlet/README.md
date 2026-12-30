# Assignment 1 - Setup Multi-Page Routing dan Shared Layout Outlet

## Gambaran Tugas

Pada tugas pertama modul routing ini, kamu akan mengubah proyek Vite React satu tampilan menjadi **Single Page Application (SPA) multi-halaman** menggunakan `react-router-dom`.

Kamu akan merancang komponen `MainLayout` yang memuat `Navbar` dengan indikator menu aktif (`NavLink`), slot konten dinamis `<Outlet />`, serta `Footer` bersama untuk empat rute: Beranda (`/`), Katalog (`/catalog`), Tentang (`/about`), dan halaman fallback `404 Not Found` (`*`).

---

## Prasyarat & Struktur Folder

Inisialisasi proyek Vite React + Tailwind CSS + `react-router-dom`:

```bash
npm create vite@latest fe05-spa-layout -- --template react
cd fe05-spa-layout
npm install react-router-dom tailwindcss @tailwindcss/vite
npm run dev
```

Susun struktur folder di dalam `src/` seperti berikut:

```txt
src/
├── layouts/
│   └── MainLayout.jsx
├── pages/
│   ├── AboutPage.jsx
│   ├── CatalogPage.jsx
│   ├── HomePage.jsx
│   └── NotFoundPage.jsx
├── App.jsx
├── index.css
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Pasang `<BrowserRouter>` di `src/main.jsx`**
   - Bungkus komponen `<App />` di dalam `<BrowserRouter>` agar seluruh komponen anak memiliki akses ke konteks React Router.
2. **Langkah 2 — Bangun `MainLayout` dengan `NavLink` & `<Outlet />`**
   - Buat `src/layouts/MainLayout.jsx` berisi `Navbar` sticky di atas, area `<main className="flex-1"><Outlet /></main>` di tengah, dan `Footer` di bagian bawah.
   - Gunakan `<NavLink>` untuk tautan `/` (**wajib memakai prop `end`**), `/catalog`, dan `/about`. Berikan gaya aktif yang kontras (mis. background pill `bg-indigo-50 text-indigo-600 font-semibold`).
3. **Langkah 3 — Buat Keempat Komponen Halaman di `src/pages/`**
   - `HomePage`: Hero banner sambutan dengan tombol CTA `<Link to="/catalog">Jelajahi Katalog</Link>`.
   - `CatalogPage`: Menampilkan grid minimal 4 kartu produk ringkas.
   - `AboutPage`: Informasi singkat profil toko/aplikasi.
   - `NotFoundPage`: Tampilan `404 — Halaman Tidak Ditemukan` yang ramah dengan tombol `<Link to="/">Kembali ke Beranda</Link>`.
4. **Langkah 4 — Konfigurasikan Nested `<Routes>` di `App.jsx`**
   - Daftarkan `<Route element={<MainLayout />}>` sebagai induk dan masukkan `index`, `catalog`, `about`, serta `*` sebagai rute anak.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Peta Rute Aplikasi

| Path URL | Komponen Halaman | Indikator `NavLink` Aktif | Keterangan |
| --- | --- | --- | --- |
| `/` | `HomePage` | Menu **Home** saja (`end`) | Index route di dalam `MainLayout` |
| `/catalog` | `CatalogPage` | Menu **Catalog** saja | Daftar ringkas item katalog |
| `/about` | `AboutPage` | Menu **About** saja | Profil singkat aplikasi |
| `*` (mis. `/promo-lama`) | `NotFoundPage` | Tidak ada menu utama aktif | Fallback URL tidak dikenal |

### Contoh Konfigurasi `MainLayout.jsx` & `App.jsx`

```jsx
// src/layouts/MainLayout.jsx
import { NavLink, Outlet } from "react-router-dom";

export default function MainLayout() {
  const linkClass = ({ isActive }) =>
    `rounded-lg px-3 py-2 text-sm transition ${
      isActive ? "bg-indigo-50 font-semibold text-indigo-600" : "text-slate-600 hover:text-slate-900"
    }`;

  return (
    <div className="flex min-h-screen flex-col bg-slate-50 text-slate-900">
      <header className="sticky top-0 z-30 border-b border-slate-200 bg-white/90 backdrop-blur">
        <div className="mx-auto flex h-16 max-w-6xl items-center justify-between px-4">
          <NavLink to="/" className="text-lg font-bold text-indigo-600">NovaSPA</NavLink>
          <nav className="flex items-center gap-2">
            <NavLink to="/" end className={linkClass}>Home</NavLink>
            <NavLink to="/catalog" className={linkClass}>Catalog</NavLink>
            <NavLink to="/about" className={linkClass}>About</NavLink>
          </nav>
        </div>
      </header>

      <main className="mx-auto w-full max-w-6xl flex-1 px-4 py-8">
        <Outlet />
      </main>

      <footer className="border-t border-slate-200 bg-white py-4 text-center text-xs text-slate-500">
        © {new Date().getFullYear()} NovaSPA — Built with React Router DOM
      </footer>
    </div>
  );
}
```

### Aturan Perilaku UI

- **Zero Full Reload:** Berpindah dari `/` → `/catalog` → `/about` terjadi instan tanpa ikon spinner tab browser berputar ulang.
- **Akurasi Active Link:** Saat berada di `/catalog`, hanya menu **Catalog** yang menyala aktif; menu **Home** tidak ikut menyala.
- **Konsistensi Shell:** Bahkan saat pengguna tersesat ke URL acak seperti `/xyz-123` (`404`), `Navbar` dan `Footer` tetap tampil membungkus `NotFoundPage` sehingga pengguna mudah berpindah kembali.

---

## Panduan Pengujian Mandiri

1. Buka `http://localhost:5173`, buka tab **Network** Chrome DevTools (filter **Doc**), lalu klik menu **Home**, **Catalog**, **About**, dan tombol CTA di Home: pastikan **tidak ada request dokumen HTML baru** setelah muatan pertama.
2. Periksa tampilan tombol menu di Navbar pada setiap rute untuk memastikan hanya 1 menu yang berstatus aktif pada satu waktu.
3. Ketik URL `http://localhost:5173/halaman-tidak-ada` di address bar browser: pastikan `NotFoundPage` muncul di dalam `MainLayout` dan tombol *Kembali ke Beranda* mengarahkan kembali ke `/`.

---

## Checklist Pengumpulan

- [ ] `react-router-dom` terpasang dan `<BrowserRouter>` membungkus aplikasi dengan benar.
- [ ] `MainLayout` merender `Navbar` (`NavLink`), `<Outlet />`, dan `Footer` tanpa duplikasi di tiap file halaman.
- [ ] Menu `Home` menggunakan prop `end` sehingga tidak tetap aktif di rute lain.
- [ ] Keempat rute (`/`, `/catalog`, `/about`, dan `*`) berjalan lancar tanpa *full page reload*.

---

[← Kembali ke Daftar Assignment](../README.md)
