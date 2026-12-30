# Assignment 2 - Auth Login Register Profile dan Role Guard Traveler Host

## Gambaran Tugas

Marketplace dua sisi seperti **Medieval AirBnB** membedakan hak akses antara penyewa penginapan (**Traveler**), pemilik kastel (**Host / Lord**), dan pengelola kerajaan (**Admin**).

Pada tugas kedua ini, kamu akan membangun halaman **Login** (`/login`) dan **Register** (`/register`) berbasis **React Hook Form + Zod**, manajemen sesi autentikasi persisten yang tahan refresh browser, komponen pelindung rute `ProtectedRoute` & `RoleGuard`, serta **Profile Page** (`/profile`) tempat pengguna menyunting `displayName`, `avatar`, dan gelar kebangsawanan `medievalTitle` (*Lord, Lady, Knight, Squire*).

---

## Prasyarat & Struktur Folder

Kembangkan fitur autentikasi di dalam folder `src/features/auth/` pada proyek `medieval-airbnb-fe`:

```txt
src/features/auth/
├── components/
│   ├── ProtectedRoute.jsx
│   └── RoleGuard.jsx
├── context/
│   └── AuthContext.jsx
├── pages/
│   ├── LoginPage.jsx
│   ├── ProfilePage.jsx
│   └── RegisterPage.jsx
├── schemas/
│   └── auth.schema.js
└── services/
    └── auth.service.js
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Bangun `AuthContext` & Interceptor Token Axios**
   - Simpan `user`, `token`, dan `isHydrating` di `AuthContext` (mendukung JWT REST API Back End atau Firebase Auth).
   - Pasang Axios request interceptor di `src/lib/apiClient.js` untuk menyertakan `Authorization: Bearer <token>` otomatis, serta response interceptor `401` untuk membersihkan sesi yang sudah kedaluwarsa.
   - Saat aplikasi dimuat pertama kali, panggil `authService.getMe()` (jika token ada di `localStorage`) dan jaga `isHydrating = true` sampai pengecekan selesai.
2. **Langkah 2 — Bangun Halaman `/login` & `/register` (RHF + Zod)**
   - `/register`: Validasi `displayName` (min 3 huruf), `email`, `password` (min 8 karakter), `confirmPassword` (`.refine()`), pilihan `role` (`traveler` atau `host`), dan pilihan `medievalTitle` (`Lord`, `Lady`, `Knight`, `Squire`).
   - `/login`: Validasi `email` dan `password`. Setelah login sukses, arahkan kembali ke `location.state?.from` (jika ada), atau ke `/host/dashboard` bagi `host`, dan `/` bagi `traveler`.
3. **Langkah 3 — Pasang `ProtectedRoute` & `RoleGuard`**
   - Lindungi `/profile`, `/cart`, `/checkout`, `/invoices/*`, dan `/notifications` dengan `ProtectedRoute`.
   - Lindungi seluruh rute `/host/*` dengan `<RoleGuard allowedRoles={["host", "admin"]} />`. Jika akun `traveler` mencoba membuka `/host/dashboard`, tampilkan tampilan akses ditolak (*Royal Decree 403 — Khusus Lord/Host*) atau arahkan ke beranda.
4. **Langkah 4 — Bangun Halaman `/profile` dengan Preview Avatar & Gelar**
   - Tampilkan kartu profil bangsawan berisi preview foto `avatar`, badge `role`, serta kombinasi gelar dan nama (contoh: *"Lady Nadia of Eldoria"*).
   - Sediakan form edit `displayName`, URL `avatar`, dan dropdown `medievalTitle` yang memperbarui profil ke server sekaligus menyinkronkan nama/avatar di `Navbar` secara langsung.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Matriks Hak Akses Rute

| Kondisi Pengguna | Akses `/profile` | Akses `/host/*` | Akses `/login` & `/register` |
| --- | --- | --- | --- |
| **Guest (Belum Login)** | Redirect ke `/login` | Redirect ke `/login` | Diizinkan |
| **Traveler** | Diizinkan | Ditolak (`403` / Redirect `/`) | Redirect ke `/` |
| **Host / Admin** | Diizinkan | Diizinkan | Redirect ke `/host/dashboard` |

### Contoh Schema Zod Registrasi & Profil (`src/features/auth/schemas/auth.schema.js`)

```js
import { z } from "zod";

export const MEDIEVAL_TITLES = ["Lord", "Lady", "Knight", "Squire"];

export const registerSchema = z
  .object({
    displayName: z.string().trim().min(3, "Nama panggilan minimal 3 karakter"),
    email: z.string().trim().email("Alamat email tidak valid"),
    password: z.string().min(8, "Kata sandi minimal 8 karakter"),
    confirmPassword: z.string().min(1, "Konfirmasi kata sandi wajib diisi"),
    role: z.enum(["traveler", "host"], { message: "Pilih peran akun" }),
    medievalTitle: z.enum(["Lord", "Lady", "Knight", "Squire"]),
  })
  .refine((d) => d.password === d.confirmPassword, {
    path: ["confirmPassword"],
    message: "Konfirmasi kata sandi tidak sama",
  });

export const profileSchema = z.object({
  displayName: z.string().trim().min(3, "Nama minimal 3 karakter"),
  avatar: z.string().trim().url("Masukkan URL gambar avatar yang valid").or(z.literal("")),
  medievalTitle: z.enum(["Lord", "Lady", "Knight", "Squire"]),
});
```

### Aturan Perilaku UI

- **Tahan Refresh (`F5`):** Menekan tombol Refresh browser saat berada di `/profile` atau `/host/dashboard` mempertahankan sesi pengguna tanpa berkedip terlempar ke `/login`.
- **Feedback Error Kredensial:** Jika email sudah terdaftar atau password salah (`401/409`), tampilkan pesan error dari API di dalam alert form.
- **Sinkronisasi Navbar Instan:** Mengganti `medievalTitle` atau `displayName` di `/profile` langsung memperbarui sapaan dan avatar pada pojok kanan `Navbar`.

---

## Panduan Pengujian Mandiri

1. Daftarkan 1 akun **Traveler** (mis. gelar *Knight*) dan 1 akun **Host** (mis. gelar *Lord*) melalui halaman `/register`; uji juga pengiriman password yang tidak cocok untuk memastikan Zod menahan submit.
2. Saat login sebagai **Traveler**, ketik langsung `http://localhost:5173/host/dashboard` di address bar: pastikan `RoleGuard` memblokir akses.
3. Buka `/profile`, ubah `medievalTitle` menjadi `Lady` dan ganti URL avatar, klik **Simpan Profil**, lalu tekan **Refresh (`F5`)**: pastikan data baru tetap tersimpan dan tampil di `Navbar`.
4. Klik **Logout**, lalu tekan tombol *Back* di browser: pastikan halaman terproteksi tidak lagi bisa diakses dan langsung mengarahkan ke `/login`.

---

## Checklist Pengumpulan

- [ ] Halaman `/login` dan `/register` dibangun menggunakan **React Hook Form + Zod** dengan pesan validasi per field.
- [ ] Sesi pengguna bertahan saat halaman di-refresh (`isHydrating` tertangani rapi sebelum evaluasi redirect).
- [ ] `ProtectedRoute` dan `RoleGuard` membatasi akses `/host/*` hanya untuk role `host` dan `admin`.
- [ ] Halaman `/profile` dapat menampilkan dan memperbarui `displayName`, `avatar`, serta `medievalTitle`.

---

[← Kembali ke Daftar Assignment](../README.md)
