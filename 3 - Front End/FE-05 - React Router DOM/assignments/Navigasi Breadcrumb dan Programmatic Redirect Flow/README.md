# Assignment 4 - Navigasi Breadcrumb dan Programmatic Redirect Flow

## Gambaran Tugas

Aplikasi CRUD yang matang tidak hanya menampilkan halaman, tetapi memandu orientasi pengguna melalui **jejak navigasi (Breadcrumb)** otomatis serta memberikan umpan balik yang mulus (*flash notification*) setelah pengguna membuat item baru dan diarahkan (*redirect*) kembali ke halaman daftar.

Pada tugas ini, kamu akan merakit alur *Master → Detail → Create Form* lengkap dengan komponen `Breadcrumb` dinamis berbasis `useLocation()`, redirect terprogram `navigate("/catalog", { state: { toast: ... } })` pada form `/catalog/new`, dan pembersihan `location.state` agar banner sukses tidak muncul berulang kali saat halaman di-refresh.

---

## Prasyarat & Struktur Folder

Inisialisasi atau kembangkan proyek Vite React + Tailwind CSS + `react-router-dom`:

```bash
npm create vite@latest fe05-breadcrumb-redirect -- --template react
cd fe05-breadcrumb-redirect
npm install react-router-dom tailwindcss @tailwindcss/vite
npm run dev
```

Susun struktur folder di dalam `src/` seperti berikut:

```txt
src/
├── components/
│   ├── Breadcrumb.jsx
│   └── FlashToast.jsx
├── context/
│   └── CatalogContext.jsx
├── layouts/
│   └── MainLayout.jsx
├── pages/
│   ├── CatalogCreatePage.jsx
│   ├── CatalogDetailPage.jsx
│   ├── CatalogPage.jsx
│   └── HomePage.jsx
├── App.jsx
├── index.css
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Buat Komponen `Breadcrumb` Otomatis Berbasis `useLocation()`**
   - Baca `const { pathname } = useLocation()`. Sembunyikan breadcrumb jika sedang di halaman root `/` (atau tampilkan `Home`).
   - Pecah `pathname.split("/").filter(Boolean)` menjadi segmen kumulatif (mis. untuk `/catalog/new` menjadi `Home` → `Catalog` (`/catalog`) → `Tambah Item`).
   - Jadikan seluruh segmen awal sebagai `<Link>` yang dapat diklik, sedangkan segmen terakhir (halaman saat ini) dirender sebagai `<span aria-current="page">` teks tebal non-link.
2. **Langkah 2 — Siapkan Penyimpanan Katalog di Memori / `localStorage` (`CatalogContext`)**
   - Buat state daftar item awal di `CatalogContext` agar item yang baru ditambahkan lewat `/catalog/new` benar-benar muncul di daftar `/catalog` dan dapat diklik menuju `/catalog/:id`.
3. **Langkah 3 — Bangun Halaman Form `/catalog/new` dengan Programmatic Redirect**
   - Buat form terkontrol dengan validasi dasar (`name` wajib diisi minimal 3 karakter, `category` dipilih, `price > 0`).
   - Saat submit valid, simpan item baru ke context, lalu panggil:
     ``navigate("/catalog", { state: { toast: `Item "${newItem.name}" berhasil dibuat!` } })``.
   - Tambahkan juga tombol **Batal** yang memanggil `navigate("/catalog")`.
4. **Langkah 4 — Tangkap & Bersihkan `location.state?.toast` di `CatalogPage`**
   - Tampilkan banner hijau untuk `location.state?.toast`.
   - Segera bersihkan `location.state` menggunakan `navigate(location.pathname + location.search, { replace: true, state: null })` di dalam `useEffect` setelah pesan disimpan ke state lokal banner, sehingga menekan `F5` tidak memunculkan banner duplikat!

---

## Spesifikasi Komponen & Contoh Kode / UI

### Pemetaan Jejak `Breadcrumb`

| URL Aktif | Tampilan Breadcrumb | Segmen yang Berupa `<Link>` |
| --- | --- | --- |
| `/catalog` | `Home / Catalog` | `Home` (`/`) |
| `/catalog/new` | `Home / Catalog / Tambah Item` | `Home` (`/`), `Catalog` (`/catalog`) |
| `/catalog/102` | `Home / Catalog / Detail #102` (atau nama item) | `Home` (`/`), `Catalog` (`/catalog`) |

### Contoh Komponen `Breadcrumb.jsx`

```jsx
import { Link, useLocation } from "react-router-dom";

const LABEL_MAP = {
  catalog: "Catalog",
  new: "Tambah Item",
  about: "About",
};

export default function Breadcrumb() {
  const { pathname } = useLocation();
  const segments = pathname.split("/").filter(Boolean);

  if (segments.length === 0) return null;

  return (
    <nav aria-label="Breadcrumb" className="mb-6 flex items-center gap-2 text-xs text-slate-500">
      <Link to="/" className="hover:text-indigo-600 hover:underline">Home</Link>
      {segments.map((segment, index) => {
        const to = "/" + segments.slice(0, index + 1).join("/");
        const isLast = index === segments.length - 1;
        const label = LABEL_MAP[segment] || `Detail #${segment}`;

        return (
          <span key={to} className="flex items-center gap-2">
            <span>/</span>
            {isLast ? (
              <span aria-current="page" className="font-semibold text-slate-800">{label}</span>
            ) : (
              <Link to={to} className="hover:text-indigo-600 hover:underline">{label}</Link>
            )}
          </span>
        );
      })}
    </nav>
  );
}
```

### Aturan Perilaku UI

- **Urutan Route Tepat:** Mengakses `/catalog/new` harus membuka form tambah item, bukan dianggap sebagai `/catalog/:id` dengan `id = "new"`.
- **Flash Toast Anti-Duplikat:** Setelah submit sukses dan redirect ke `/catalog`, banner hijau muncul. Ketika pengguna me-refresh browser (`F5`) atau menutup banner lalu berpindah halaman, banner tersebut **tidak muncul lagi**.
- **Validasi Form:** Jika pengguna menekan *Simpan* saat nama kosong atau harga `<= 0`, tampilkan pesan validasi merah dan **jangan** melakukan `navigate()`.

---

## Panduan Pengujian Mandiri

1. Telusuri rute `/` → `/catalog` → `/catalog/new` dan `/catalog/:id`: perhatikan komponen `Breadcrumb` berubah otomatis di setiap halaman, lalu klik kata `Catalog` pada breadcrumb untuk kembali ke `/catalog`.
2. Di `/catalog/new`, coba submit form dalam keadaan kosong untuk memastikan validasi menahan redirect.
3. Isi data produk baru dengan lengkap lalu klik **Simpan**: pastikan halaman berpindah ke `/catalog`, produk baru tampil di daftar, dan banner hijau `"Item ... berhasil dibuat!"` muncul di atas daftar.
4. Tekan **Refresh (`F5`)** pada halaman `/catalog`: pastikan banner toast **tidak muncul kembali** untuk kedua kalinya.

---

## Checklist Pengumpulan

- [ ] Komponen `Breadcrumb` membaca `useLocation()` secara dinamis dengan link aktif di segmen induk dan `aria-current="page"` di segmen terakhir.
- [ ] Halaman `/catalog/new` memvalidasi input, menyimpan item baru, dan melakukan `navigate("/catalog", { state: { toast } })`.
- [ ] Halaman `/catalog` menampilkan `location.state?.toast` dan membersihkan history state agar tidak duplikat saat refresh.
- [ ] Item yang baru dibuat dapat langsung diklik menuju halaman `/catalog/:id`.

---

[← Kembali ke Daftar Assignment](../README.md)
