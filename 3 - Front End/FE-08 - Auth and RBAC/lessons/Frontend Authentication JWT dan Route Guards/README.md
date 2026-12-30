# Frontend Authentication, Axios Interceptor & RBAC

## Tujuan Pembelajaran

- Memahami siklus hidup sesi autentikasi JWT di aplikasi React (`Login`, `Persist/Hydrate /auth/me`, dan `Logout`) beserta trade-off keamanan penyimpanan token
- Mampu memasang **Axios Request & Response Interceptor** untuk menyisipkan header `Authorization` secara otomatis dan menangani `401 Unauthorized` secara terpusat
- Mampu menerapkan **Role-Based Access Control (RBAC)** di sisi Front End menggunakan `<ProtectedRoute>`, `<PublicOnlyRoute>`, dan komponen deklaratif `<Can>`

## Gambaran & Alur Konsep

Autentikasi (*Authentication* — *"Siapa kamu?"*) dan Otorisasi (*Authorization / RBAC* — *"Apa yang boleh kamu lakukan?"*) di Front End bekerja berpasangan dengan Back End. Prinsip emas yang wajib selalu diingat: **seluruh pembatasan route dan penyembunyian tombol di React bertujuan menjaga kenyamanan User Experience (UX), sedangkan keamanan sesungguhnya tetap wajib ditegakkan oleh middleware Back End.**

```mermaid
flowchart LR
    LOGIN["LoginPage: POST /api/auth/login"] --> CTX["AuthContext: Simpan token + user"]
    CTX --> REQ["Axios Request Interceptor: Bearer Token"]
    REQ --> API["Protected Back End API"]
    API -- "200 OK" --> UI["Render Data Sesuai Role"]
    API -- "401 Token Invalid atau Expired" --> RES["Response Interceptor: Clear Session ke /login"]
    CTX --> GUARD["ProtectedRoute + allowedRoles"]
    GUARD -- "Role Cocok" --> PAGE["Halaman Terproteksi"]
    GUARD -- "Role Ditolak (403)" --> FORB["Halaman /forbidden"]
```

## Pembahasan Materi Inti

### 1. Siklus Sesi di `AuthContext` & Hidrasi `GET /api/auth/me`

Kesalahan paling sering pada aplikasi React pemula adalah menyimpan objek `user` (termasuk `role: "member"`) di `localStorage` lalu mempercayainya bulat-bulat saat halaman di-refresh. Padahal user bisa saja mengedit `localStorage` menjadi `role: "admin"` di DevTools, atau tokennya sebenarnya sudah kedaluwarsa.

Pola yang benar saat aplikasi pertama kali dijalankan (*app boot*):

1. Set `isInitializing = true` jika terdapat `access_token` di storage.
2. Panggil `GET /api/auth/me` ke server. Server memverifikasi signature JWT dan mengembalikan profil + role asli dari database.
3. Jika valid, simpan `user` di memori React (`AuthContext`). Jika server menolak (`401`), bersihkan token.
4. Set `isInitializing = false` agar Route Guard baru mulai mengambil keputusan navigasi.

> **Catatan Penyimpanan Token**: Menyimpan JWT di `localStorage` sangat praktis untuk pembelajaran lintas domain (Vercel ↔ Render), tetapi rentan dibaca bila aplikasi memiliki celah *Cross-Site Scripting (XSS)*. Pada aplikasi produksi sensitif, alternatif yang lebih tahan XSS adalah `HttpOnly, Secure, SameSite Cookie` dikombinasikan dengan proteksi CSRF.

### 2. Otomatisasi Header & Penanganan `401` dengan Axios Interceptor

Dengan memasang interceptor pada satu instance `apiClient`, seluruh service API tidak perlu mengulang penulisan header `Authorization`. Pastikan Response Interceptor **mengecualikan** endpoint `/auth/login` agar kegagalan salah password tetap ditangani oleh form login.

```js
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem("access_token");
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    const isLoginRequest = error.config?.url?.includes("/auth/login");
    if (error.response?.status === 401 && !isLoginRequest) {
      localStorage.removeItem("access_token");
      window.dispatchEvent(new CustomEvent("auth:unauthorized"));
    }
    return Promise.reject(error);
  }
);
```

### 3. Route Guards (`<ProtectedRoute>` & `<PublicOnlyRoute>`) dan Redirect Balik

React Router v6+ memudahkan pembungkusan banyak rute sekaligus menggunakan komponen layout yang me-render `<Outlet />`. Menyimpan `state={{ from: location }}` memastikan user yang tadinya membuka `/checkout` sebelum login akan otomatis dikembalikan ke `/checkout` begitu berhasil masuk.

```jsx
import { Navigate, Outlet, useLocation } from "react-router-dom";
import { useAuth } from "../../context/AuthContext";

export function ProtectedRoute({ allowedRoles }) {
  const { user, isAuthenticated, isInitializing } = useAuth();
  const location = useLocation();

  if (isInitializing) {
    return <div className="p-8 text-center text-sm text-slate-500">Memeriksa sesi...</div>;
  }

  if (!isAuthenticated) {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  if (allowedRoles?.length && !allowedRoles.includes(user.role)) {
    return <Navigate to="/forbidden" replace />;
  }

  return <Outlet />;
}
```

### 4. Role-Based UI Rendering dengan Komponen `<Can>`

Untuk menyembunyikan bagian kecil di dalam sebuah halaman (seperti tombol **Hapus**, **Approve**, atau tab pengaturan khusus Admin), buat komponen deklaratif `<Can roles={["admin"]}>` agar JSX halaman tetap bersih dari ekspresi boolean panjang.

## Contoh Implementasi Lengkap

Berikut integrasi utuh `AuthContext.jsx` yang mendengarkan event `auth:unauthorized` dari Axios Interceptor dan memulihkan sesi secara aman:

```jsx
// src/context/AuthContext.jsx
import { createContext, useCallback, useContext, useEffect, useMemo, useState } from "react";
import { apiClient } from "../lib/apiClient";

const AuthContext = createContext(null);
const TOKEN_KEY = "access_token";

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [isInitializing, setIsInitializing] = useState(() =>
    Boolean(localStorage.getItem(TOKEN_KEY))
  );

  const logout = useCallback(() => {
    localStorage.removeItem(TOKEN_KEY);
    setUser(null);
  }, []);

  useEffect(() => {
    const token = localStorage.getItem(TOKEN_KEY);
    if (!token) {
      setIsInitializing(false);
      return;
    }

    apiClient
      .get("/auth/me")
      .then((res) => setUser(res.data.user))
      .catch(() => logout())
      .finally(() => setIsInitializing(false));
  }, [logout]);

  useEffect(() => {
    const handleUnauthorized = () => logout();
    window.addEventListener("auth:unauthorized", handleUnauthorized);
    return () => window.removeEventListener("auth:unauthorized", handleUnauthorized);
  }, [logout]);

  const login = useCallback(async (credentials) => {
    const res = await apiClient.post("/auth/login", credentials);
    localStorage.setItem(TOKEN_KEY, res.data.token);
    setUser(res.data.user);
    return res.data.user;
  }, []);

  const value = useMemo(
    () => ({
      user,
      isAuthenticated: Boolean(user),
      isInitializing,
      login,
      logout,
    }),
    [user, isInitializing, login, logout]
  );

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

export function useAuth() {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error("useAuth wajib digunakan di dalam <AuthProvider>");
  return ctx;
}
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

| Kesalahan Umum | Dampak di Aplikasi | Solusi yang Benar |
| --- | --- | --- |
| `<ProtectedRoute>` langsung mengecek `if (!user)` tanpa menunggu `isInitializing` selesai | Setiap kali user menekan tombol Refresh (F5), user langsung terlempar ke `/login` walau tokennya masih aktif | Tampilkan loader selama `isInitializing === true` hingga request `GET /auth/me` tuntas |
| Mempercayai `role` dari objek JSON yang disimpan di `localStorage` | User dapat mengubah `"member"` menjadi `"admin"` di DevTools dan membuka seluruh tampilan admin | Simpan token saja di storage; selalu ambil objek `user` & `role` dari respons terverifikasi `GET /auth/me` |
| Me-redirect ke `/login` pada **semua** respons `401` termasuk dari `/auth/login` | Saat user salah mengetik password di form login, halaman malah reload paksa dan pesan error form hilang | Kecualikan URL `/auth/login` dan `/auth/register` di dalam Axios Response Interceptor |
| Menyamakan perlakuan `401 Unauthorized` dan `403 Forbidden` | User `member` yang tidak sengaja membuka halaman `admin` malah ikut ter-logout dari akunnya | `401` -> bersihkan sesi & ke `/login`; `403` -> pertahankan sesi & arahkan ke `/forbidden` |

## Checklist Pemahaman

- [ ] Memahami perbedaan fungsi `401 Unauthorized` (belum/gagal autentikasi) dan `403 Forbidden` (role tidak memiliki izin)
- [ ] Mampu menjelaskan mengapa RBAC di Front End hanyalah lapisan UX dan wajib dibarengi validasi role di Back End
- [ ] Mampu mengimplementasikan `AuthContext` dengan hidrasi `/auth/me` dan flag `isInitializing`
- [ ] Mampu memasang Axios Request & Response Interceptor tanpa merusak penanganan error pada form login
- [ ] Mampu melindungi halaman dengan `<ProtectedRoute allowedRoles={[...]}>` dan mengembalikan user ke `location.state.from`

---

[← Kembali ke Daftar Lessons](../README.md)
