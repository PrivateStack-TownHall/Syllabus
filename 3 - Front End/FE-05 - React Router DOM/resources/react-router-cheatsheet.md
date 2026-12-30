# Cheatsheet — React Router DOM

## 1. Instalasi & Setup Dasar di `src/main.jsx`

```bash
npm install react-router-dom
```

```jsx
// src/main.jsx
import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import App from "./App";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>
);
```

---

## 2. Tabel Komponen & Hooks Utama `react-router-dom`

| Komponen / Hook | Kegunaan Utama | Contoh Sintaks |
| --- | --- | --- |
| `<BrowserRouter>` | Penyedia konteks routing berbasis HTML5 History API | `<BrowserRouter><App /></BrowserRouter>` |
| `<Routes>` & `<Route>` | Mencocokkan URL aktif dan memilih elemen komponen yang tepat | `<Route path="/users/:id" element={<UserPage />} />` |
| `<Route index />` | Rute anak default ketika URL persis berada di path induk | `<Route index element={<HomePage />} />` |
| `<Outlet />` | Slot di komponen layout tempat halaman anak dirender | `<main><Outlet /></main>` |
| `<Link>` | Navigasi internal SPA tanpa reload halaman | `<Link to="/catalog">Katalog</Link>` |
| `<NavLink>` | Seperti `<Link>` namun tahu apakah path sedang aktif (`isActive`) | `<NavLink to="/" end className={...}>Home</NavLink>` |
| `<Navigate>` | Komponen deklaratif untuk redirect langsung saat render | `<Navigate to="/login" replace />` |
| `useParams()` | Membaca segmen parameter dinamis dari URL (`:id`, `:slug`) | `const { id } = useParams();` |
| `useSearchParams()` | Membaca & memodifikasi query string (`?q=burger&page=2`) | `const [params, setParams] = useSearchParams();` |
| `useNavigate()` | Berpindah halaman lewat event handler / fungsi async | `navigate("/catalog", { replace: true });` |
| `useLocation()` | Membaca `pathname`, `search`, dan `state` kiriman `navigate` | `const { pathname, state } = useLocation();` |

---

## 3. Pola Copy-Paste Siap Pakai

### A. Struktur Nested Routes + Protected Guard + Fallback 404

```jsx
import { Navigate, Outlet, Route, Routes, useLocation } from "react-router-dom";

function RequireAuth({ isAuthenticated }) {
  const location = useLocation();
  if (!isAuthenticated) {
    return <Navigate to="/login" replace state={{ from: location.pathname }} />;
  }
  return <Outlet />;
}

export function AppRoutes({ isAuthenticated }) {
  return (
    <Routes>
      <Route element={<MainLayout />}>
        <Route index element={<HomePage />} />
        <Route path="catalog" element={<CatalogPage />} />
        <Route path="catalog/:id" element={<CatalogDetailPage />} />

        <Route element={<RequireAuth isAuthenticated={isAuthenticated} />}>
          <Route path="catalog/new" element={<CreateItemPage />} />
          <Route path="profile" element={<ProfilePage />} />
        </Route>

        <Route path="*" element={<NotFoundPage />} />
      </Route>
    </Routes>
  );
}
```

### B. Helper Sinkronisasi `useSearchParams` Tanpa Menghapus Param Lain

```jsx
import { useSearchParams } from "react-router-dom";

export function useQueryFilters() {
  const [searchParams, setSearchParams] = useSearchParams();

  const filters = {
    search: searchParams.get("search") || "",
    category: searchParams.get("category") || "all",
    page: Number(searchParams.get("page")) || 1,
  };

  const updateFilter = (patch) => {
    const next = new URLSearchParams(searchParams);
    Object.entries(patch).forEach(([key, val]) => {
      if (val === "" || val === null || val === undefined || val === "all") {
        next.delete(key);
      } else {
        next.set(key, String(val));
      }
    });
    setSearchParams(next);
  };

  const resetFilters = () => setSearchParams({});

  return { filters, updateFilter, resetFilters };
}
```

### C. Flash Message Satu Kali Pakai via `location.state`

```jsx
import { useEffect, useState } from "react";
import { useLocation, useNavigate } from "react-router-dom";

export function FlashToastBanner() {
  const location = useLocation();
  const navigate = useNavigate();
  const [message, setMessage] = useState(location.state?.toast || null);

  useEffect(() => {
    if (location.state?.toast) {
      setMessage(location.state.toast);
      // Bersihkan history state agar toast tidak muncul ulang saat F5 refresh
      navigate(location.pathname + location.search, { replace: true, state: null });
    }
  }, [location, navigate]);

  if (!message) return null;
  return (
    <div className="flex items-center justify-between rounded-xl bg-emerald-50 px-4 py-3 text-sm text-emerald-800">
      <span>{message}</span>
      <button type="button" onClick={() => setMessage(null)} className="font-bold">×</button>
    </div>
  );
}
```

---

## 4. Urutan Prioritas Route & Detail Penting

Di React Router v6+, urutan penulisan `<Route>` dipilih otomatis berdasarkan **spesifisitas segmen** (bukan urutan baris semata), sehingga `/catalog/new` otomatis lebih spesifik dibanding `/catalog/:id`. Namun, tetap tulis route statis (`catalog/new`) di dekat `catalog/:id` agar mudah dibaca oleh tim.

---

## 5. Troubleshooting & Best Practices

| Gejala Masalah | Penyebab Umum | Solusi |
| --- | --- | --- |
| Menu `Home (/)` selalu terlihat aktif di semua halaman | `NavLink to="/"` cocok secara prefix dengan semua path `/...` | Tambahkan prop `end` → `<NavLink to="/" end>` |
| Halaman kosong tanpa error saat membuka rute anak | Layout induk belum menaruh komponen `<Outlet />` | Pasang `<Outlet />` di area konten `MainLayout` |
| `navigate(-1)` keluar dari website saat URL dibuka di tab baru | Tab baru belum punya riwayat internal aplikasi | Sediakan fallback `<Link to="/catalog">` atau cek `window.history.length > 1` |
| Toast dari `location.state` muncul terus setiap tekan `F5` | `history.state` browser masih menyimpan objek `state` | Bersihkan dengan `navigate(pathname, { replace: true, state: null })` setelah dibaca |
| Refresh sub-route `/catalog/3` menghasilkan `404` setelah di-deploy | Hosting statis mencari file fisik `/catalog/3/index.html` | Tambahkan aturan SPA rewrite ke `/index.html` (dibahas mendalam di `FE-10`) |

---

[← Kembali ke Resources](./README.md)
