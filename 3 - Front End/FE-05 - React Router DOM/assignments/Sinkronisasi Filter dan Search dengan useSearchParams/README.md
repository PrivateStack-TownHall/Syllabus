# Assignment 3 - Sinkronisasi Filter dan Search dengan useSearchParams

## Gambaran Tugas

Pernahkah kamu memfilter produk di toko online, menekan tombol *Refresh* atau membagikan link-nya ke teman, lalu kecewa karena seluruh filter hilang kembali ke awal? Itu terjadi apabila state filter hanya disimpan di `useState` lokal, bukan di **URL Query String**.

Pada tugas ini, kamu akan menjadikan URL (`?search=&category=&page=`) sebagai *single source of truth* pada halaman katalog menggunakan hook `useSearchParams()` dari `react-router-dom`.

---

## Prasyarat & Struktur Folder

Kembangkan proyek routing sebelumnya atau buat workspace baru:

```bash
npm create vite@latest fe05-url-search-params -- --template react
cd fe05-url-search-params
npm install react-router-dom tailwindcss @tailwindcss/vite
npm run dev
```

Susun struktur folder di dalam `src/` seperti berikut:

```txt
src/
├── components/
│   ├── CatalogFilterBar.jsx
│   └── PaginationControls.jsx
├── layouts/
│   └── MainLayout.jsx
├── pages/
│   ├── CatalogDetailPage.jsx
│   └── CatalogPage.jsx
├── App.jsx
├── index.css
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Baca Parameter Aktif dari `useSearchParams()`**
   - Di `CatalogPage.jsx`, baca tiga nilai langsung dari URL:
     - `const search = searchParams.get("search") || ""`
     - `const category = searchParams.get("category") || "all"`
     - `const page = Math.max(1, Number(searchParams.get("page")) || 1)`
2. **Langkah 2 — Buat Fungsi Update Query URL yang Mereset `page` ke `1`**
   - Untuk input pencarian, gunakan state input lokal `searchDraft` yang disinkronkan dengan `search` dari URL dan diperbarui ke `setSearchParams` setelah debounce `400ms` (gunakan `{ replace: true }` saat mengetik agar tombol Back browser tidak tertimbun tiap huruf).
   - Saat nilai `search` atau dropdown `category` berubah, **wajib reset `page` kembali ke `1`** (atau hapus key `page` jika bernilai `1` agar URL tetap bersih).
3. **Langkah 3 — Hubungkan Parameter URL ke Pengambilan Data & Pagination**
   - Filter data katalog (bisa menggunakan dataset lokal minimal 18 produk lintas 4 kategori atau REST API `dummyjson.com/products`) berdasarkan `search`, `category`, dan `page` (`LIMIT = 6` per halaman).
   - Saat user menekan tombol halaman berikutnya, perbarui parameter `page` di URL tanpa menghapus `search` dan `category` yang sedang aktif!
4. **Langkah 4 — Tambahkan Tombol "Reset Filter" & Badge Filter Aktif**
   - Sediakan tombol **Reset Filter** (aktif bila ada minimal satu parameter filter) yang memanggil `setSearchParams({})` untuk mengembalikan URL bersih ke `/catalog`.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Kontrak Parameter Query String `/catalog`

| Query Key | Default | Contoh di URL | Aturan Sinkronisasi |
| --- | --- | --- | --- |
| `search` | `""` | `?search=chair` | Dihapus dari URL jika kosong; perubahan mereset `page=1` |
| `category` | `"all"` | `?category=furniture` | Dihapus dari URL jika `"all"`; perubahan mereset `page=1` |
| `page` | `1` | `?category=furniture&page=2` | Bilangan bulat `>= 1`; mempertahankan `search` & `category` |

### Contoh Helper Update `useSearchParams`

```jsx
import { useSearchParams } from "react-router-dom";

export function useCatalogParams() {
  const [searchParams, setSearchParams] = useSearchParams();

  const search = searchParams.get("search") || "";
  const category = searchParams.get("category") || "all";
  const page = Math.max(1, Number(searchParams.get("page")) || 1);

  const setFilters = (updates, options = {}) => {
    const next = new URLSearchParams(searchParams);

    Object.entries(updates).forEach(([key, value]) => {
      const isDefault =
        value === "" || value === null || value === undefined ||
        (key === "category" && value === "all") ||
        (key === "page" && Number(value) <= 1);

      if (isDefault) next.delete(key);
      else next.set(key, String(value));
    });

    setSearchParams(next, options);
  };

  const resetAll = () => setSearchParams({});
  const hasActiveFilter = Boolean(search || category !== "all" || page > 1);

  return { search, category, page, setFilters, resetAll, hasActiveFilter };
}
```

### Aturan Perilaku UI

- **Shareable URL:** Menyalin URL `http://localhost:5173/catalog?category=laptops&page=2` lalu membukanya di jendela *Incognito* baru harus langsung mengaktifkan dropdown `laptops`, mengisi kotak pencarian sesuai query, dan menampilkan halaman ke-2.
- **Auto-Reset Page:** Jika pengguna sedang di `page=3` lalu memilih kategori baru, URL langsung berubah ke halaman `1` kategori tersebut sehingga pengguna tidak terjebak di halaman kosong.
- **Empty State Terfilter:** Jika kombinasi `search` + `category` menghasilkan `0` item, tampilkan pesan kosong beserta tombol **Reset Filter**.

---

## Panduan Pengujian Mandiri

1. Pilih kategori tertentu, ketik kata kunci pencarian, dan pindah ke halaman 2: perhatikan address bar browser berubah menjadi `/catalog?category=...&search=...&page=2`.
2. Salin URL tersebut, buka **tab browser baru**, dan tempelkan URL: pastikan nilai input search, pilihan dropdown kategori, daftar hasil, dan nomor halaman aktif sama persis dengan tab pertama.
3. Saat berada di `page=2`, ubah kategori ke pilihan lain: pastikan parameter `page` di URL otomatis kembali ke halaman 1.
4. Klik tombol **Reset Filter**: pastikan address bar kembali bersih ke `/catalog` dan seluruh kontrol filter kembali ke nilai awal.

---

## Checklist Pengumpulan

- [ ] `useSearchParams()` digunakan sebagai sumber state untuk `search`, `category`, dan `page`.
- [ ] Mengubah `search` atau `category` otomatis me-reset `page` kembali ke `1`.
- [ ] Berpindah halaman pagination tidak menghilangkan parameter `search` maupun `category` yang sedang aktif.
- [ ] Tombol **Reset Filter** membersihkan seluruh query string dan memulihkan katalog awal.

---

[← Kembali ke Daftar Assignment](../README.md)
