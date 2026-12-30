# Assignment 1 - AuthContext Login Logout dan Persist Session

## Gambaran Tugas

Autentikasi di Single Page Application (SPA) tidak cukup hanya dengan menyimpan respons login di `useState` biasa, karena begitu halaman di-refresh seluruh memori React akan hilang. Pada tugas ini kamu akan membangun **`AuthContext`** yang menghubungkan aplikasi React ke endpoint autentikasi backend (`POST /api/auth/login`, `POST /api/auth/register`, dan `GET /api/auth/me` dari modul `BE-08` atau mock API), menyimpan JWT secara terkelola, serta memvalidasi ulang sesi (`hydrate`) setiap kali aplikasi pertama kali dimuat agar user yang tokennya masih valid tidak ter-logout saat menekan Refresh.

## Prasyarat & Struktur Folder

Install `axios` dan `react-router-dom` pada proyek Vite React milikmu:

```bash
npm install axios react-router-dom
```

Susun struktur folder `src/` seperti berikut:

```txt
src/
├── components/
│   └── Navbar.jsx
├── context/
│   └── AuthContext.jsx
├── lib/
│   └── apiClient.js
├── pages/
│   ├── HomePage.jsx
│   ├── LoginPage.jsx
│   └── RegisterPage.jsx
├── services/
│   └── auth.service.js
└── App.jsx
```

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan `apiClient` & `auth.service.js`**:
   - Buat instance Axios di `src/lib/apiClient.js` dengan `baseURL: import.meta.env.VITE_API_URL || "http://localhost:3000/api"`.
   - Buat `src/services/auth.service.js` dengan fungsi `login({ email, password })`, `register({ name, email, password })`, dan `getMe(token)` yang memanggil `/auth/login`, `/auth/register`, dan `/auth/me`.
2. **Langkah 2 — Bangun `AuthProvider` & State Hidrasi Sesi**:
   - Di `src/context/AuthContext.jsx`, kelola state `user` (`null` atau objek `{ id, name, email, role }`), `token` (dibaca awal dari `localStorage.getItem("access_token")`), dan **`isInitializing`** (awalnya `true` jika ada token tersimpan).
   - Pada `useEffect` saat aplikasi pertama kali mount:
     - Jika tidak ada `token` di `localStorage`, langsung set `isInitializing(false)`.
     - Jika ada `token`, panggil `authService.getMe(token)` untuk mengambil profil terbaru dari server. Bila sukses, isi `setUser(data.user)`; bila gagal (`401` / token kedaluwarsa), hapus `"access_token"` dari `localStorage`, set `token` & `user` ke `null`. Akhiri dengan `setIsInitializing(false)` di blok `finally`.
3. **Langkah 3 — Implementasikan `login()`, `register()`, dan `logout()`**:
   - `login(credentials)`: panggil API login, simpan token ke `localStorage.setItem("access_token", res.token)`, perbarui state `token` dan `user`, lalu kembalikan data user.
   - `register(payload)`: panggil API register, lalu langsung arahkan user ke `/login` dengan pesan sukses (atau auto-login jika backend mengembalikan token).
   - `logout()`: hapus `"access_token"` dari `localStorage` dan reset `user` serta `token` ke `null`.
4. **Langkah 4 — Bangun Halaman `/login`, `/register`, dan Status Sesi di `Navbar`**:
   - Buat form terkontrol di `LoginPage.jsx` dan `RegisterPage.jsx` lengkap dengan state `isSubmitting` dan banner pesan error ramah pengguna.
   - Tampilkan informasi `user.name` + badge `user.role` + tombol **Logout** di `Navbar` ketika `isAuthenticated` bernilai `true`, atau link **Login / Register** ketika belum login.

## Spesifikasi Teknis & Contoh Kode / Skenario UI

| Endpoint Backend | Method | Request Body / Header | Respons Sukses (Contoh) |
| --- | --- | --- | --- |
| `/api/auth/register` | `POST` | `{ name, email, password }` | `201` `{ message, user: { id, name, email, role } }` |
| `/api/auth/login` | `POST` | `{ email, password }` | `200` `{ token: "eyJ...", user: { id, name, email, role } }` |
| `/api/auth/me` | `GET` | `Authorization: Bearer <token>` | `200` `{ user: { id, name, email, role } }` |

Contoh kerangka hidrasi sesi di `src/context/AuthContext.jsx`:

```jsx
useEffect(() => {
  let isMounted = true;
  const savedToken = localStorage.getItem("access_token");

  if (!savedToken) {
    setIsInitializing(false);
    return;
  }

  authService
    .getMe(savedToken)
    .then((data) => {
      if (isMounted) setUser(data.user);
    })
    .catch(() => {
      localStorage.removeItem("access_token");
      if (isMounted) {
        setToken(null);
        setUser(null);
      }
    })
    .finally(() => {
      if (isMounted) setIsInitializing(false);
    });

  return () => {
    isMounted = false;
  };
}, []);
```

**Perilaku Skenario UI yang Wajib Dipenuhi:**

- **Initial Session Check (`isInitializing`)**: Saat halaman di-refresh ketika token ada di storage, tampilkan indikator halus `"Memulihkan sesi..."` dan jangan berkedip menampilkan tombol `"Login"` sebelum `/api/auth/me` selesai.
- **Error `401` pada Login**: Jika password salah, tampilkan alert merah `"Email atau password yang kamu masukkan salah"` tanpa menghapus isi input `email` dan tombol submit kembali aktif.
- **Error `409 Conflict` pada Register**: Jika email sudah terdaftar, tampilkan pesan `"Email sudah terdaftar, silakan gunakan email lain atau masuk"`.
- **Clean Logout**: Klik tombol **Logout** langsung menghapus `access_token` di `localStorage`, mengosongkan `user`, dan mengarahkan ke `/login`.

## Panduan Pengujian Mandiri

1. Pastikan server backend (`BE-08` atau mock server) berjalan, lalu daftarkan akun baru melalui `/register`.
2. Login lewat `/login` dengan password salah terlebih dahulu untuk memastikan banner error `401` tampil rapi, kemudian login dengan password benar.
3. Buka **DevTools → Application → Local Storage** dan pastikan key `access_token` tersimpan.
4. Tekan **F5 / Refresh** browser: periksa tab **Network** bahwa `GET /api/auth/me` terpanggil otomatis dan `Navbar` tetap menampilkan nama serta role akunmu.
5. Klik **Logout**: pastikan `access_token` terhapus dari Local Storage.

## Checklist Pengumpulan

- [ ] `AuthContext` menyediakan `user`, `token`, `isAuthenticated`, `isInitializing`, `login`, `register`, dan `logout`
- [ ] Pemulihan sesi saat refresh memverifikasi token ke `GET /api/auth/me` (tidak sekadar percaya data lama di storage)
- [ ] Token kedaluwarsa/invalid saat startup otomatis dibersihkan tanpa membuat aplikasi crash
- [ ] Form `/login` dan `/register` memiliki state loading (`disabled` saat submit) dan menampilkan pesan error `400/401/409` dengan jelas
- [ ] `Navbar` berubah secara reaktif sesuai status login dan aksi Logout bekerja tuntas

---

[← Kembali ke Daftar Assignment](../README.md)
