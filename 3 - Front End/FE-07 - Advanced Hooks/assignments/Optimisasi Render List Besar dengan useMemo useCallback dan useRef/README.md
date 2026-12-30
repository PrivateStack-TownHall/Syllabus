# Assignment 4 - Optimisasi Render List Besar dengan useMemo useCallback dan useRef

## Gambaran Tugas

Pada halaman katalog berskala besar (misalnya daftar **1.000 baris produk**), perubahan state kecil seperti membuka modal bantuan, mengubah tampilan dark/light, atau menandai 1 item favorit dapat memicu perhitungan ulang filter + sorting atas 1.000 elemen serta me-render ulang ke-1.000 komponen baris sekaligus. Pada tugas ini kamu akan mendiagnosis masalah performa tersebut dan mengoptimalkannya secara terukur menggunakan **`useMemo`**, **`React.memo` + `useCallback`**, serta **`useRef`** (baik untuk pintasan fokus DOM `Ctrl+K` maupun penghitung jumlah render tanpa memicu loop re-render).

## Prasyarat & Struktur Folder

Siapkan struktur folder berikut pada proyek React Vite milikmu:

```txt
src/
├── components/
│   ├── CatalogToolbar.jsx
│   ├── ProductRow.jsx
│   └── RenderDebugPanel.jsx
├── utils/
│   └── generateProducts.js
├── pages/
│   └── LargeCatalogPage.jsx
└── App.jsx
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Generator 1.000 Produk Deterministik**:
   - Di `src/utils/generateProducts.js`, buat fungsi `generateProducts(count = 1000)` yang menghasilkan 1.000 objek produk (`id`, `sku`, `name`, `category`, `price`, `rating`, `stock`).
   - Inisialisasi data sekali saja di `LargeCatalogPage` (misalnya lewat `useState(() => generateProducts(1000))`) serta simpan daftar favorit menggunakan `Set` atau objek/array `favoriteIds` (disarankan `favoriteMap` objek `{ [id]: true }` agar komponen baris menerima prop boolean primitif `isFavorite={Boolean(favorites[product.id])}`).
2. **Langkah 2 — Optimalkan Filtering & Sorting dengan `useMemo`**:
   - Sediakan kontrol `searchQuery`, `selectedCategory`, `sortBy` (`"price-asc"`, `"price-desc"`, `"rating-desc"`), `onlyFavorites`, serta satu state UI independen yang **tidak** berhubungan dengan list (misalnya `isCompactView` atau counter/panel catatan `"Quick Note"`).
   - Bungkus proses filter + sort 1.000 item di dalam `useMemo(() => { ... }, [products, searchQuery, selectedCategory, sortBy, onlyFavorites, favorites])` (atau pisahkan filter pencarian dari state catatan independen).
   - Verifikasi bahwa saat user mengetik di kotak `"Quick Note"` (state tidak terkait), kalkulasi filter + sort 1.000 produk **tidak dijalankan ulang**.
3. **Langkah 3 — Stabilkan `ProductRow` dengan `React.memo` dan `useCallback`**:
   - Buat komponen `ProductRow` yang dibungkus `memo(function ProductRow({ product, isFavorite, onToggleFavorite }) { ... })`.
   - Buat handler `handleToggleFavorite = useCallback((productId) => { setFavorites((prev) => ({ ...prev, [productId]: !prev[productId] })); }, [])` menggunakan *functional state updater* sehingga array dependensinya kosong `[]` dan referensinya selalu stabil!
   - Dengan pola ini, saat user mengklik bintang favorit pada produk `#42`, **hanya baris `#42` yang re-render**, sedangkan 999 baris lainnya tidak ikut re-render.
4. **Langkah 4 — Gunakan `useRef` untuk Pintasan Fokus DOM & Pelacak Render**:
   - Pasang `searchInputRef = useRef(null)` pada input pencarian utama.
   - Tambahkan tombol **"Focus Search (`Ctrl+K`)"** sekaligus event listener `keydown` (`(e.ctrlKey || e.metaKey) && e.key.toLowerCase() === "k"`) di dalam `useEffect` (jangan lupa `e.preventDefault()` dan `removeEventListener` saat cleanup) yang memanggil `searchInputRef.current?.focus()`.
   - Di dalam `ProductRow` dan `LargeCatalogPage`, gunakan `renderCountRef = useRef(0)` (`renderCountRef.current += 1`) untuk menampilkan badge kecil debug `Renders: N` pada tiap baris sehingga efek optimisasi terlihat langsung secara visual!

## Spesifikasi Teknis & Contoh Kode / Skenario UI

| Hook / API | Lokasi Pemakaian | Tujuan Spesifik |
| --- | --- | --- |
| `useMemo` | `LargeCatalogPage` | Mencegah filter & sort 1.000 produk dihitung ulang saat state tak terkait berubah |
| `React.memo` | `ProductRow` | Melewati re-render baris yang props `product`, `isFavorite`, & `onToggleFavorite`-nya tetap sama |
| `useCallback` | `handleToggleFavorite` | Menjaga referensi fungsi tetap identik lintas render (`deps: []`) |
| `useRef` (DOM) | `searchInputRef` | Memfokuskan input pencarian saat klik tombol atau tekan `Ctrl+K` / `Cmd+K` |
| `useRef` (Mutable) | `renderCountRef` | Menghitung berapa kali komponen dirender tanpa memicu re-render baru |

Contoh kerangka `src/components/ProductRow.jsx`:

```jsx
import { memo, useRef } from "react";

export const ProductRow = memo(function ProductRow({
  product,
  isFavorite,
  onToggleFavorite,
}) {
  const renderCountRef = useRef(0);
  renderCountRef.current += 1;

  return (
    <div className="flex items-center justify-between border-b border-slate-200 px-4 py-2.5 text-sm">
      <div>
        <p className="font-medium text-slate-900">{product.name}</p>
        <p className="text-xs text-slate-500">
          {product.sku} • {product.category} • ★ {product.rating}
        </p>
      </div>

      <div className="flex items-center gap-3">
        <span className="rounded bg-slate-100 px-2 py-0.5 font-mono text-xs text-slate-600">
          Render #{renderCountRef.current}
        </span>
        <span className="w-28 text-right font-semibold">
          Rp {product.price.toLocaleString("id-ID")}
        </span>
        <button
          type="button"
          onClick={() => onToggleFavorite(product.id)}
          aria-label={`Toggle favorit ${product.name}`}
          className={`rounded px-2.5 py-1 text-xs font-medium ${
            isFavorite
              ? "bg-amber-100 text-amber-800"
              : "bg-slate-100 text-slate-600 hover:bg-slate-200"
          }`}
        >
          {isFavorite ? "★ Favorit" : "☆ Simpan"}
        </button>
      </div>
    </div>
  );
});
```

**Perilaku Skenario UI yang Wajib Dipenuhi:**

- **Unrelated State Test**: Mengetik catatan di kotak `"Quick Note"` di header halaman hanya menaikkan counter render parent `LargeCatalogPage`, sedangkan badge `Render #` pada seluruh `ProductRow` **tetap diam** (tidak bertambah) dan perhitungan `useMemo` tidak tereksekusi ulang.
- **Single-Row Favorite Update**: Mengklik tombol favorit pada 1 baris produk hanya menaikkan badge `Render #` pada **1 baris tersebut**, bukan 1.000 baris lainnya.
- **Keyboard Shortcut Focus**: Menekan `Ctrl+K` (Windows/Linux) atau `Cmd+K` (macOS) langsung memindahkan kursor ke input pencarian tanpa membuka omnibox browser.
- **Empty Filter State**: Jika kombinasi pencarian + kategori menghasilkan `0` produk, tampilkan informasi `"0 dari 1.000 produk cocok"` beserta tombol **"Reset Filter"**.

## Panduan Pengujian Mandiri

1. Buka halaman katalog 1.000 produk di browser dan buka **React DevTools → Tab Profiler** (aktifkan opsi *"Record why each component rendered while profiling"*).
2. Klik tombol **Record** di Profiler, lalu klik tombol `☆ Simpan` pada 2 produk berbeda, dan ketik beberapa huruf pada kotak `"Quick Note"` (state tidak terkait). Hentikan rekaman.
3. Periksa *Flamegraph* di React DevTools serta badge `Render #` di layar:
   - Pastikan saat mengetik di `"Quick Note"`, komponen `ProductRow` berstatus *Did not render* (abu-abu).
   - Pastikan saat toggle favorit 1 produk, hanya 1 `ProductRow` yang ikut re-render.
4. Klik di area kosong halaman, lalu tekan `Ctrl+K`: pastikan kursor langsung fokus ke kotak pencarian produk.

## Checklist Pengumpulan

- [ ] Halaman me-render 1.000 item dummy lengkap dengan fitur search, filter kategori, sort, dan toggle favorit
- [ ] `useMemo` membungkus logika filter + sort dengan dependency array yang akurat
- [ ] `ProductRow` dibungkus `React.memo` dan menerima `onToggleFavorite` yang distabilkan dengan `useCallback`
- [ ] Perubahan state independen atau toggle 1 favorit tidak memicu re-render massal 999 baris lainnya
- [ ] `useRef` digunakan dengan benar untuk fokus input (`Ctrl+K` + tombol) dan pelacak jumlah render

---

[← Kembali ke Daftar Assignment](../README.md)
