# Cheatsheet — Frontend Auth, Axios Interceptor & RBAC

## 1. Instalasi & Environment Setup

```bash
npm install axios react-router-dom
```

File `.env`:

```env
VITE_API_URL=http://localhost:3000/api
```

---

## 2. Perbandingan Strategi Penyimpanan Token di Browser

| Tempat Penyimpanan | Ketahanan terhadap Refresh | Risiko XSS (Script Jahat) | Risiko CSRF | Kapan Digunakan |
| --- | --- | --- | --- | --- |
| **In-Memory (`useState` / variabel)** | Hilang saat tab di-refresh | Sangat Aman | Aman | Dipadukan dengan Refresh Token di `HttpOnly Cookie` |
| **`localStorage`** | Bertahan lintas tab & refresh | Rentan bila ada celah XSS | Aman (tidak terkirim otomatis oleh browser) | SPA + REST API beda domain (`Authorization: Bearer`) dengan sanitasi ketat |
| **`sessionStorage`** | Bertahan saat refresh, hilang saat tab ditutup | Rentan bila ada celah XSS | Aman | Sesi singkat per-tab (dashboard internal) |
| **`HttpOnly; Secure; SameSite Cookie`** | Bertahan otomatis diatur server | Sangat Aman (tidak bisa dibaca `document.cookie`) | Perlu `SameSite=Lax/Strict` atau CSRF token | Aplikasi produksi dengan domain terpadu / subdomain sama |

---

## 3. Matriks HTTP Status Autentikasi vs Otorisasi

| HTTP Status | Arti Semantik | Penyebab Umum | Tindakan Front End yang Tepat |
| --- | --- | --- | --- |
| `400 Bad Request` | Format input tidak valid | Email kosong / password kurang dari 8 karakter | Tampilkan pesan validasi per field di form |
| `401 Unauthorized` (di `/auth/login`) | Kredensial salah | Email tidak ditemukan / password salah | Tampilkan alert merah di form login, jangan reload halaman |
| `401 Unauthorized` (di endpoint lain) | Sesi tidak sah | JWT expired, rusak, atau belum dikirim | Hapus token lokal, reset `AuthContext`, arahkan ke `/login?reason=expired` |
| `403 Forbidden` | Izin role ditolak | User `member` mengakses fitur `admin` | **Jangan logout!** Arahkan ke `/forbidden` atau tampilkan toast akses ditolak |
| `409 Conflict` | Konflik data unik | Email sudah terdaftar saat registrasi | Tampilkan error pada field `email` dan tawarkan link ke `/login` |

---

## 4. Template Produksi: `apiClient.js` dengan Request & Response Interceptor

```js
// src/lib/apiClient.js
import axios from "axios";

export const TOKEN_KEY = "access_token";

export const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_URL || "http://localhost:3000/api",
  timeout: 12000,
  headers: {
    "Content-Type": "application/json",
  },
});

apiClient.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem(TOKEN_KEY);
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    const status = error.response?.status;
    const reqUrl = error.config?.url || "";
    const isPublicAuthCall =
      reqUrl.includes("/auth/login") || reqUrl.includes("/auth/register");

    if (status === 401 && !isPublicAuthCall) {
      localStorage.removeItem(TOKEN_KEY);
      window.dispatchEvent(new CustomEvent("auth:unauthorized"));
    }

    return Promise.reject(error);
  }
);
```

---

## 5. Template Route Guards & Redirect Balik (`location.state.from`)

```jsx
// src/components/guards/ProtectedRoute.jsx
import { Navigate, Outlet, useLocation } from "react-router-dom";
import { useAuth } from "../../context/AuthContext";

export function ProtectedRoute({ allowedRoles }) {
  const { user, isAuthenticated, isInitializing } = useAuth();
  const location = useLocation();

  if (isInitializing) {
    return <div className="p-10 text-center text-sm text-slate-500">Memulihkan sesi...</div>;
  }

  if (!isAuthenticated) {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  if (allowedRoles?.length > 0 && !allowedRoles.includes(user.role)) {
    return <Navigate to="/forbidden" replace />;
  }

  return <Outlet />;
}
```

```jsx
// src/components/guards/PublicOnlyRoute.jsx
import { Navigate, Outlet, useLocation } from "react-router-dom";
import { useAuth } from "../../context/AuthContext";

export function PublicOnlyRoute() {
  const { isAuthenticated, isInitializing } = useAuth();
  const location = useLocation();

  if (isInitializing) return null;

  if (isAuthenticated) {
    const destination = location.state?.from?.pathname || "/";
    return <Navigate to={destination} replace />;
  }

  return <Outlet />;
}
```

```jsx
// Pola redirect balik di LoginPage.jsx seusai login sukses
const location = useLocation();
const navigate = useNavigate();

const fromLocation = location.state?.from;
const targetUrl = fromLocation
  ? `${fromLocation.pathname}${fromLocation.search || ""}`
  : "/";

async function handleLoginSubmit(credentials) {
  await login(credentials);
  navigate(targetUrl, { replace: true });
}
```

---

## 6. Komponen RBAC Deklaratif `<Can>` & Konfigurasi Menu

```jsx
// src/components/auth/Can.jsx
import { useAuth } from "../../context/AuthContext";

export function Can({ roles = [], fallback = null, children }) {
  const { user, isAuthenticated } = useAuth();
  if (!isAuthenticated || !user) return fallback;
  if (roles.length > 0 && !roles.includes(user.role)) return fallback;
  return children;
}
```

```js
// src/config/navigation.js
export const NAV_ITEMS = [
  { label: "Beranda", to: "/", public: true },
  { label: "Pinjaman Saya", to: "/my-loans", roles: ["member", "admin"] },
  { label: "Profil", to: "/profile", roles: ["member", "admin"] },
  { label: "Admin Panel", to: "/admin", roles: ["admin"] },
];

export function getVisibleNavItems(user) {
  return NAV_ITEMS.filter((item) => {
    if (item.public) return true;
    if (!user) return false;
    return !item.roles || item.roles.includes(user.role);
  });
}
```

---

## 7. Troubleshooting Lookup Table

| Masalah yang Terjadi | Penyebab | Solusi |
| --- | --- | --- |
| User selalu terlempar ke `/login` setiap kali menekan F5 | `isInitializing` dimulai dari `false` sehingga `<ProtectedRoute>` berjalan sebelum `GET /auth/me` selesai | Inisialisasi `useState(() => Boolean(localStorage.getItem("access_token")))` untuk `isInitializing` |
| Header `Authorization` bernilai `Bearer null` di backend | `localStorage.getItem("access_token")` mengembalikan `null` atau string `"undefined"` | Cek `if (token && token !== "undefined")` sebelum mengisi `config.headers.Authorization` |
| Tombol Back browser mengembalikan user ke halaman `/login` setelah login | Navigasi memakai `navigate(target)` tanpa `{ replace: true }` | Selalu gunakan `replace` pada `<Navigate replace />` dan `navigate(target, { replace: true })` |
| Setelah Logout, data milik user lama masih tampil sebentar dari cache | Cache client (mis. TanStack Query / Context lain) belum dibersihkan saat `logout()` | Panggil `queryClient.clear()` atau reset state sensitif di dalam fungsi `logout()` |

---

## 8. Best Practices Keamanan Front End

1. **Jangan Pernah Decode JWT di Client untuk Keputusan Keamanan Kritis Tanpa Verifikasi Server**: Selalu sinkronkan profil & role aktif lewat `/api/auth/me`.
2. **Jangan Render Data Rahasia dengan CSS `display: none`**: Gunakan conditional rendering (`<Can>`) agar komponen admin tidak pernah masuk ke pohon DOM user biasa.
3. **Hindari `dangerouslySetInnerHTML`**: Mencegah XSS adalah kunci utama menjaga keamanan sesi di sisi browser.
