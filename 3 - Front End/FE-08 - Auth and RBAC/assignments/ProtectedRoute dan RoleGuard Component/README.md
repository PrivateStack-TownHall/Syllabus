# Assignment 3 - ProtectedRoute dan RoleGuard Component

## Gambaran Tugas

Menyembunyikan tautan di `Navbar` saja tidak mencegah user mengetik langsung URL seperti `http://localhost:5173/profile` atau `http://localhost:5173/admin` di bilah alamat browser. Sebaliknya, user yang sudah login juga tidak seharusnya bisa membuka kembali halaman `/login` atau `/register`. Pada tugas ini kamu akan membangun sistem penjaga rute (**Route Guards**) berbasis `<Outlet />` React Router v6+: **`<ProtectedRoute>`** (lengkap dengan dukungan `allowedRoles` dan penyimpanan halaman tujuan `location.state.from`) serta **`<PublicOnlyRoute>`**.

## Prasyarat & Struktur Folder

Melanjutkan proyek `FE-08` dengan struktur folder berikut:

```txt
src/
├── components/
│   └── guards/
│       ├── ProtectedRoute.jsx
│       └── PublicOnlyRoute.jsx
├── context/
│   └── AuthContext.jsx
├── pages/
│   ├── HomePage.jsx
│   ├── LoginPage.jsx
│   ├── RegisterPage.jsx
│   ├── ProfilePage.jsx
│   ├── MyLoansPage.jsx
│   ├── AdminDashboardPage.jsx
│   └── ForbiddenPage.jsx
└── App.jsx
```

## Langkah Pengerjaan

1. **Langkah 1 — Bangun `<ProtectedRoute>` di `src/components/guards/ProtectedRoute.jsx`**:
   - Terima prop opsional `allowedRoles` (array string, misalnya `["admin"]` atau `["member", "admin"]`).
   - Baca `{ user, isAuthenticated, isInitializing }` dari `useAuth()` serta `const location = useLocation()`.
   - Urutan pengecekan wajib:
     1. Jika `isInitializing === true`, tampilkan komponen skeleton / spinner penuh `"Memeriksa sesi pengguna..."` (jangan me-redirect sebelum hidrasi `/auth/me` selesai!).
     2. Jika `!isAuthenticated`, kembalikan `<Navigate to="/login" state={{ from: location }} replace />`.
     3. Jika `allowedRoles?.length > 0` dan `!allowedRoles.includes(user.role)`, kembalikan `<Navigate to="/forbidden" replace />`.
     4. Jika lolos semua pengecekan, render `<Outlet />`.
2. **Langkah 2 — Bangun `<PublicOnlyRoute>` di `src/components/guards/PublicOnlyRoute.jsx`**:
   - Tunggu hingga `isInitializing === false`.
   - Jika `isAuthenticated === true`, redirect otomatis ke tujuan asal `location.state?.from?.pathname || "/"` menggunakan `<Navigate ... replace />`.
   - Jika belum login, render `<Outlet />`.
3. **Langkah 3 — Implementasikan *Return-to-Intended-URL* di `LoginPage.jsx`**:
   - Baca `const from = location.state?.from ? \`\${location.state.from.pathname}\${location.state.from.search || ""}\` : "/"`.
   - Setelah `await login(values)` sukses, panggil `navigate(from, { replace: true })` sehingga user langsung mendarat di halaman yang tadinya ingin ia buka (termasuk query string bila ada!).
4. **Langkah 4 — Susun Pohon Routing Bersarang di `App.jsx`**:
   - Kelompokkan `/login` dan `/register` di bawah `<Route element={<PublicOnlyRoute />}>`.
   - Kelompokkan `/profile` dan `/my-loans` di bawah `<Route element={<ProtectedRoute />}>`.
   - Kelompokkan `/admin` di bawah `<Route element={<ProtectedRoute allowedRoles={["admin"]} />}>`.

## Spesifikasi Teknis & Contoh Kode / Skenario UI

| Route Path | Guard Wrapper | Akses untuk Guest | Akses untuk `member` | Akses untuk `admin` |
| --- | --- | --- | --- | --- |
| `/` | Tanpa Guard | Diizinkan | Diizinkan | Diizinkan |
| `/login`, `/register` | `<PublicOnlyRoute />` | Diizinkan | Redirect ke `/` | Redirect ke `/` |
| `/profile`, `/my-loans` | `<ProtectedRoute />` | Redirect ke `/login` (`state.from`) | Diizinkan | Diizinkan |
| `/admin` | `<ProtectedRoute allowedRoles={["admin"]} />` | Redirect ke `/login` (`state.from`) | Redirect ke `/forbidden` | Diizinkan |

Contoh konfigurasi routing bersih di `src/App.jsx`:

```jsx
import { BrowserRouter, Route, Routes } from "react-router-dom";
import { ProtectedRoute } from "./components/guards/ProtectedRoute";
import { PublicOnlyRoute } from "./components/guards/PublicOnlyRoute";

export default function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<HomePage />} />
        <Route path="/forbidden" element={<ForbiddenPage />} />

        <Route element={<PublicOnlyRoute />}>
          <Route path="/login" element={<LoginPage />} />
          <Route path="/register" element={<RegisterPage />} />
        </Route>

        <Route element={<ProtectedRoute />}>
          <Route path="/profile" element={<ProfilePage />} />
          <Route path="/my-loans" element={<MyLoansPage />} />
        </Route>

        <Route element={<ProtectedRoute allowedRoles={["admin"]} />}>
          <Route path="/admin" element={<AdminDashboardPage />} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}
```

**Perilaku Skenario UI yang Wajib Dipenuhi:**

- **Deep-Link Redirect Back**: Saat belum login dan user membuka langsung `http://localhost:5173/my-loans?tab=active`, user diarahkan ke `/login`; begitu login sukses, URL otomatis kembali ke `/my-loans?tab=active`.
- **No Refresh Flash Logout**: Saat user sedang berada di `/profile` dan menekan tombol **Refresh (F5)**, halaman menampilkan loader singkat lalu tetap bertahan di `/profile` (tidak terlempar ke `/login`).
- **History Stack Bersih (`replace`)**: Setelah login dan masuk ke `/profile`, menekan tombol **Back** pada browser tidak mengembalikan user yang sudah login ke form `/login`.

## Panduan Pengujian Mandiri

1. Pastikan posisi belum login (hapus `access_token` jika ada), lalu ketik langsung `http://localhost:5173/profile` di address bar: pastikan otomatis pindah ke `/login`.
2. Masukkan akun dengan role `member` dan submit: pastikan setelah login berhasil kamu langsung mendarat di `/profile` (bukan `/`).
3. Dalam keadaan masih login sebagai `member`, ketik manual `http://localhost:5173/login`: pastikan `<PublicOnlyRoute>` langsung melemparmu kembali ke `/`.
4. Masih sebagai `member`, ketik manual `http://localhost:5173/admin`: pastikan kamu diarahkan ke `/forbidden`, bukan ke `/login` (karena kamu sudah terautentikasi `401` lolos, tetapi tidak terotorisasi `403`).
5. Logout lalu login menggunakan akun `admin` dan buka `/admin`: pastikan halaman `AdminDashboardPage` tampil normal.

## Checklist Pengumpulan

- [ ] `<ProtectedRoute>` menangani 3 kondisi secara berurutan: `isInitializing`, belum login (`-> /login`), dan role ditolak (`-> /forbidden`)
- [ ] `<PublicOnlyRoute>` mencegah user yang sudah login mengakses `/login` dan `/register`
- [ ] Lokasi tujuan awal (`pathname` + `search`) disimpan di `location.state.from` dan dipulihkan seusai login
- [ ] Navigasi redirect menggunakan prop `replace` agar tombol Back browser tidak terjebak loop
- [ ] Refresh browser di rute terproteksi tidak melempar user yang sesinya masih aktif

---

[← Kembali ke Daftar Assignment](../README.md)
