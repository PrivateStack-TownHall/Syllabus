# Assignment 2 - Axios Request dan Response Interceptor untuk JWT

## Gambaran Tugas

Menulis header `Authorization: Bearer ...` secara manual di setiap fungsi service (`productService`, `loanService`, `profileService`) sangat rawan terlupa dan menyulitkan pemeliharaan. Begitu pula ketika JWT kedaluwarsa di tengah pemakaian aplikasi: tanpa penanganan global, setiap komponen harus menangkap error `401` sendiri-sendiri. Pada tugas ini kamu akan memusatkan kedua mekanisme tersebut di **`src/lib/apiClient.js`** menggunakan **Axios Request Interceptor** dan **Axios Response Interceptor** yang terhubung rapi dengan `AuthContext` tanpa me-reload seluruh halaman secara kasar bila tidak diperlukan.

## Prasyarat & Struktur Folder

Melanjutkan proyek `FE-08` dari Assignment 1 dengan struktur folder berikut:

```txt
src/
├── context/
│   └── AuthContext.jsx
├── lib/
│   ├── apiClient.js
│   └── authStorage.js
├── pages/
│   ├── LoginPage.jsx
│   └── ProfilePage.jsx
├── services/
│   ├── auth.service.js
│   └── profile.service.js
└── App.jsx
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Helper `authStorage.js` & Event Callback Unauthorized**:
   - Buat `src/lib/authStorage.js` yang mengekspor `TOKEN_KEY = "access_token"`, `getAccessToken()`, `setAccessToken(token)`, dan `clearAccessToken()`.
   - Sediakan juga mekanisme listener ringan `onUnauthorized(callback)` (atau Custom Window Event `window.dispatchEvent(new Event("auth:unauthorized"))`) sehingga saat Axios mendeteksi `401`, `AuthContext` dapat langsung mengosongkan state React `user` dan mengarahkan router ke `/login?reason=session_expired`.
2. **Langkah 2 — Pasang Axios Request Interceptor di `src/lib/apiClient.js`**:
   - Gunakan `apiClient.interceptors.request.use((config) => { ... })`.
   - Ambil token dari `getAccessToken()`. Jika token tersedia, sisipkan `config.headers.Authorization = \`Bearer \${token}\``.
   - Hapus seluruh penulisan manual header `Authorization` dari `auth.service.js` dan `profile.service.js` agar terbukti semua endpoint terproteksi mengandalkan interceptor.
3. **Langkah 3 — Pasang Axios Response Interceptor dengan Pengecualian Endpoint Auth**:
   - Gunakan `apiClient.interceptors.response.use((response) => response, (error) => { ... })`.
   - Cek `const status = error.response?.status` dan `const requestUrl = error.config?.url || ""`.
   - **Penting**: Abaikan redirect global jika `401` berasal dari `/auth/login` atau `/auth/register` (karena `401` pada form login berarti password salah dan harus ditampilkan sebagai pesan error di form, bukan me-reload halaman!).
   - Untuk endpoint lainnya yang mengembalikan `401`, panggil `clearAccessToken()`, picu handler `auth:unauthorized`, lalu teruskan `Promise.reject(error)`.
4. **Langkah 4 — Uji pada Halaman Terproteksi (`ProfilePage`)**:
   - Buat tombol **"Muat Ulang Data Profil (`GET /api/auth/me`)"** di `ProfilePage.jsx` untuk mensimulasikan pemanggilan API terproteksi setelah token kedaluwarsa atau dirusak.
   - Pada `LoginPage.jsx`, baca query `?reason=session_expired` dan tampilkan banner kuning informatif: `"Sesi Anda telah berakhir. Silakan login kembali."`

## Spesifikasi Teknis & Contoh Kode / Skenario UI

| Jenis Interceptor | Kondisi Pemicu | Aksi Otomatis |
| --- | --- | --- |
| **Request Interceptor** | `getAccessToken()` mengembalikan string token | Menambahkan header `Authorization: Bearer <token>` ke setiap request keluar |
| **Response Interceptor (`401` di `/auth/login`)** | Kredensial login salah | **Tidak** menghapus/redirect paksa; meneruskan error ke komponen form `LoginPage` |
| **Response Interceptor (`401` di endpoint lain)** | Token expired / rusak / dicabut | Menghapus token lokal, mereset `AuthContext`, redirect ke `/login?reason=session_expired` |

Contoh implementasi `src/lib/apiClient.js`:

```js
import axios from "axios";
import { clearAccessToken, getAccessToken } from "./authStorage";

export const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_URL || "http://localhost:3000/api",
  timeout: 10000,
});

apiClient.interceptors.request.use(
  (config) => {
    const token = getAccessToken();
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
    const url = error.config?.url || "";
    const isAuthAttempt = url.includes("/auth/login") || url.includes("/auth/register");

    if (status === 401 && !isAuthAttempt) {
      clearAccessToken();
      window.dispatchEvent(new CustomEvent("auth:unauthorized"));
    }

    return Promise.reject(error);
  }
);
```

**Perilaku Skenario UI yang Wajib Dipenuhi:**

- **Automatic Header Injection**: Setiap request ke `/api/auth/me` atau endpoint data terproteksi otomatis memiliki header `Authorization: Bearer eyJ...` di DevTools Network.
- **Wrong Password Safe Handling**: Memasukkan password salah di `/login` tetap menampilkan error form secara tenang tanpa loop redirect.
- **Corrupted/Expired Token Auto-Logout**: Jika user sedang berada di `/profile`, lalu token di `localStorage` diubah menjadi `"token-rusak-123"` dan tombol `"Muat Ulang Data Profil"` diklik, aplikasi otomatis membersihkan sesi dan memindahkan user ke `/login?reason=session_expired` lengkap dengan banner pemberitahuan sesi berakhir.

## Panduan Pengujian Mandiri

1. Login dengan akun valid dan buka **DevTools → Network → Fetch/XHR**.
2. Klik request `me` atau endpoint data: periksa bagian **Request Headers** dan pastikan `Authorization: Bearer ...` terpasang otomatis.
3. Buka **DevTools → Application → Local Storage**, ubah isi `access_token` menjadi `eyJ.broken.token`.
4. Tanpa me-refresh browser, klik tombol **"Muat Ulang Data Profil"** di halaman aplikasi: pastikan kamu langsung diarahkan ke `/login?reason=session_expired`, `Navbar` kembali ke status belum login, dan Local Storage bersih.
5. Coba login dengan password salah di `/login`: pastikan halaman tidak me-redirect ulang ke `?reason=session_expired`, melainkan menampilkan pesan `"Email atau password salah"`.

## Checklist Pengumpulan

- [ ] Tidak ada lagi kode penambahan manual header `Authorization` di dalam file-file `src/services/*.js`
- [ ] Request Interceptor otomatis menyisipkan `Bearer` token bila tersedia di storage
- [ ] Response Interceptor mengecualikan endpoint `/auth/login` & `/auth/register` dari auto-logout `401`
- [ ] Error `401` pada request terproteksi otomatis membersihkan token, mereset state `AuthContext`, dan mengarahkan ke `/login`
- [ ] Halaman `/login` menampilkan notifikasi ramah ketika user diarahkan akibat sesi berakhir

---

[← Kembali ke Daftar Assignment](../README.md)
