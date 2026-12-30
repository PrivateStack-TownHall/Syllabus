# Assignment 4 - Menu Dinamis Berbasis Role dan Halaman 403 Forbidden

## Gambaran Tugas

Aplikasi enterprise yang baik menyesuaikan antarmukanya dengan hak akses pengguna (*Role-Based UI Rendering*): seorang `member` tidak boleh dibingungkan oleh menu `"Admin Dashboard"` atau tombol `"Hapus Buku"`, sedangkan `admin` membutuhkan akses penuh ke kontrol pengelolaan. Pada tugas ini kamu akan membangun konfigurasi **Menu Navigasi Dinamis Berbasis Role**, komponen deklaratif **`<Can roles={[...]}>`** untuk mengatur visibilitas tombol aksi di dalam halaman, penanganan respons **`403 Forbidden`** dari backend, serta halaman **`/forbidden`** yang informatif.

## Prasyarat & Struktur Folder

Melanjutkan proyek `FE-08` dengan struktur folder berikut:

```txt
src/
├── components/
│   ├── auth/
│   │   └── Can.jsx
│   ├── guards/
│   │   ├── ProtectedRoute.jsx
│   │   └── PublicOnlyRoute.jsx
│   └── Navbar.jsx
├── config/
│   └── navigation.js
├── pages/
│   ├── CatalogPage.jsx
│   ├── MyLoansPage.jsx
│   ├── AdminDashboardPage.jsx
│   └── ForbiddenPage.jsx
└── App.jsx
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Konfigurasi Menu Terpusat di `src/config/navigation.js`**:
   - Definisikan array `NAV_ITEMS` yang memiliki properti `label`, `to`, `requiresAuth`, dan `roles` (opsional):
     - `Catalog` (`to: "/"`, publik untuk semua pengunjung)
     - `My Loans` (`to: "/my-loans"`, `roles: ["member", "admin"]`)
     - `Profile` (`to: "/profile"`, `roles: ["member", "admin"]`)
     - `Admin Dashboard` (`to: "/admin"`, `roles: ["admin"]`)
   - Filter `NAV_ITEMS` di dalam `Navbar.jsx` berdasarkan `user?.role` sehingga tidak ada percabangan `if/else` berantakan di JSX navigasi.
2. **Langkah 2 — Bangun Komponen Helper Deklaratif `<Can>`**:
   - Buat `src/components/auth/Can.jsx` yang menerima props `roles` (array role yang diizinkan) dan `fallback = null`.
   - Di dalamnya, ambil `{ user, isAuthenticated }` dari `useAuth()`. Jika `!isAuthenticated` atau `!roles.includes(user?.role)`, kembalikan `fallback`; selain itu kembalikan `children`.
   - Gunakan `<Can>` pada halaman **`CatalogPage.jsx`**:
     - Tombol **"+ Tambah Item"** serta tombol **"Edit"** & **"Hapus"** pada setiap kartu hanya dibungkus `<Can roles={["admin"]}>`.
     - Tombol **"Pinjam"** tampil untuk `["member", "admin"]`, atau menampilkan `fallback` berupa tombol `"Login untuk Meminjam"` bagi pengunjung tamu.
3. **Langkah 3 — Tangani Error `403 Forbidden` dari Backend Secara Defensif**:
   - Ingat prinsip keamanan: UI bisa saja dimanipulasi lewat DevTools. Pastikan ketika aksi mutasi/request API ditolak backend dengan status `403`, aplikasi menangkap `error.response?.status === 403` dan menampilkan alert/toast jelas: `"Akses ditolak (403): Akun Anda tidak memiliki izin untuk melakukan aksi ini."` (tanpa me-logout sesi user, berbeda dengan `401`!).
4. **Langkah 4 — Rancang Halaman `/forbidden` (`ForbiddenPage.jsx`)**:
   - Tampilkan kode status `403 — Akses Dibatasi`, penjelasan ramah beserta role aktif user saat ini (mis. `"Anda masuk sebagai 'member', sedangkan halaman ini membutuhkan hak akses 'admin'"`), tombol **"Kembali ke Beranda"** (`Link` ke `/`), dan tombol opsional **"Ganti Akun"** (logout lalu ke `/login`).

## Spesifikasi Teknis & Contoh Kode / Skenario UI

| Elemen UI / Halaman | Guest (Belum Login) | Role `member` | Role `admin` |
| --- | --- | --- | --- |
| Menu `Navbar` | `Catalog`, `Login`, `Register` | `Catalog`, `My Loans`, `Profile` | `Catalog`, `My Loans`, `Profile`, `Admin Dashboard` |
| Kartu Item di `CatalogPage` | Tombol `"Login untuk Meminjam"` | Tombol `"Pinjam"` | Tombol `"Pinjam"`, `"Edit"`, `"Hapus"`, `"+ Tambah Item"` |
| Akses URL `/admin` | Redirect ke `/login` | Redirect ke `/forbidden` (`403`) | Render `AdminDashboardPage` |

Contoh implementasi `src/components/auth/Can.jsx` dan pemakaiannya:

```jsx
import { useAuth } from "../../context/AuthContext";

export function Can({ roles = [], fallback = null, children }) {
  const { user, isAuthenticated } = useAuth();

  if (!isAuthenticated || !user) {
    return fallback;
  }

  if (roles.length > 0 && !roles.includes(user.role)) {
    return fallback;
  }

  return children;
}
```

```jsx
// Contoh penggunaan di CatalogPage.jsx
<div className="flex items-center gap-2">
  <Can
    roles={["member", "admin"]}
    fallback={
      <Link to="/login" className="text-xs font-medium text-indigo-600 underline">
        Login untuk Meminjam
      </Link>
    }
  >
    <button onClick={() => handleBorrow(book.id)} className="rounded bg-indigo-600 px-3 py-1 text-xs text-white">
      Pinjam
    </button>
  </Can>

  <Can roles={["admin"]}>
    <button onClick={() => handleEdit(book)} className="rounded border px-2.5 py-1 text-xs">
      Edit
    </button>
    <button onClick={() => handleDelete(book.id)} className="rounded bg-rose-600 px-2.5 py-1 text-xs text-white">
      Hapus
    </button>
  </Can>
</div>
```

**Perilaku Skenario UI yang Wajib Dipenuhi:**

- **Perbedaan Jelas `401` vs `403`**: Status `401` berarti identitas tidak sah/kedaluwarsa (wajib logout & ke `/login`), sedangkan status `403` berarti identitas sah tetapi role tidak cukup (sesi tetap login & tampilkan `/forbidden` atau pesan penolakan aksi).
- **Zero Admin Leak di UI Member**: Saat login sebagai `member`, elemen DOM tombol `Edit`/`Hapus` dan link `Admin Dashboard` benar-benar tidak dirender di DOM (bukan sekadar disembunyikan dengan CSS `hidden`).
- **Informative 403 Page**: Halaman `/forbidden` menampilkan role user yang sedang login dan menyediakan navigasi keluar yang jelas.

## Panduan Pengujian Mandiri

1. Buka aplikasi tanpa login (Guest): periksa bahwa `Navbar` hanya menampilkan `Catalog`, `Login`, dan `Register`, serta kartu katalog menampilkan link `"Login untuk Meminjam"`.
2. Login sebagai `member`:
   - Pastikan menu `My Loans` dan `Profile` muncul, sedangkan `Admin Dashboard` serta tombol `Edit`/`Hapus` **tidak ada** di layar maupun saat di-inspect di tab **Elements DevTools**.
   - Ketik URL `http://localhost:5173/admin` di browser: pastikan diarahkan ke halaman `/forbidden` yang menampilkan status role `member`, dan sesi loginmu **tidak** terputus.
3. Logout lalu login sebagai `admin`: pastikan menu `Admin Dashboard` serta seluruh tombol `+ Tambah Item`, `Edit`, dan `Hapus` muncul dan berfungsi.

## Checklist Pengumpulan

- [ ] Daftar menu `Navbar` dirender dari konfigurasi deklaratif `src/config/navigation.js` berdasarkan role
- [ ] Komponen `<Can roles={[...]} fallback={...}>` dibangun reusable dan digunakan untuk membatasi tombol aksi di halaman
- [ ] Elemen khusus `admin` tidak dirender ke DOM sama sekali saat diakses oleh Guest atau `member`
- [ ] Respons `403 Forbidden` tidak me-logout sesi aktif user dan dibedakan secara tepat dari `401 Unauthorized`
- [ ] Halaman `/forbidden` informatif, menampilkan konteks role saat ini, dan memiliki tombol kembali ke halaman aman

---

[← Kembali ke Daftar Assignment](../README.md)
