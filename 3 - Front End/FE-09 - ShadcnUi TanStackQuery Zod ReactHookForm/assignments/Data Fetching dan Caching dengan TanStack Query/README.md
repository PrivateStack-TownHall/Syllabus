# Assignment 2 - Data Fetching dan Caching dengan TanStack Query

## Gambaran Tugas

Jika sebelumnya kamu harus menulis 25+ baris `useEffect`, `isLoading`, `error`, dan `AbortController` setiap kali mengambil data API, kini kamu akan me-refactor halaman **Daftar & Detail Produk** menggunakan **TanStack Query (`@tanstack/react-query`)**.

Kamu akan membuktikan langsung kekuatan *in-memory caching*: ketika pengguna berpindah filter/halaman lalu kembali ke halaman sebelumnya dalam kurun waktu `staleTime` (1 menit), data tampil **instan dari cache** tanpa loading spinner penuh, serta dapat diinspeksi melalui panel **React Query Devtools**.

---

## Prasyarat & Struktur Folder

Inisialisasi proyek Vite React + Tailwind + Axios + TanStack Query:

```bash
npm create vite@latest fe09-tanstack-caching -- --template react
cd fe09-tanstack-caching
npm install axios @tanstack/react-query @tanstack/react-query-devtools tailwindcss @tailwindcss/vite
npm run dev
```

Susun struktur folder di dalam `src/` seperti berikut:

```txt
src/
├── components/
│   ├── ProductDetailDrawer.jsx
│   └── ProductExplorer.jsx
├── hooks/
│   └── useProductsQuery.js
├── services/
│   └── product.service.js
├── App.jsx
├── index.css
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Pasang `QueryClientProvider` & `ReactQueryDevtools`**
   - Di `src/main.jsx`, buat instance `new QueryClient()` dan bungkus `<App />` dengan `<QueryClientProvider client={queryClient}>`, lalu letakkan `<ReactQueryDevtools initialIsOpen={false} />` di dalamnya.
2. **Langkah 2 — Buat Service Produk (`src/services/product.service.js`)**
   - Gunakan API publik `https://dummyjson.com` (atau `json-server` lokal) dengan method `getProducts({ search, category, page, limit = 6 })` dan `getProductById(id)`.
3. **Langkah 3 — Buat Custom Hooks `useProducts` & `useProductDetail`**
   - Di `src/hooks/useProductsQuery.js`:
     - `useProducts({ search, category, page })`: gunakan `useQuery` dengan `queryKey: ["products", { search, category, page }]` dan `staleTime: 1000 * 60` (1 menit).
     - `useProductDetail(id)`: gunakan `useQuery` dengan `queryKey: ["product", id]`, `queryFn: () => productService.getProductById(id)`, dan **`enabled: Boolean(id)`** agar query tidak menembak endpoint `/products/null` saat belum ada item dipilih!
4. **Langkah 4 — Bangun UI Explorer & Indikator Background Fetching**
   - Tampilkan skeleton hanya saat `isLoading === true` (belum ada cache), dan tampilkan badge halus *"Sinkronisasi..."* ketika `isFetching && !isLoading`, beserta tombol **Refetch Manual** dan panel detail saat item diklik.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Kontrak Custom Query Hooks

| Custom Hook | Query Key | Opsi Khusus | Kegunaan |
| --- | --- | --- | --- |
| `useProducts(params)` | `["products", { search, category, page }]` | `staleTime: 60_000` | Mengambil & meng-cache halaman daftar produk per kombinasi filter |
| `useProductDetail(id)` | `["product", id]` | `enabled: Boolean(id)`, `staleTime: 60_000` | Mengambil detail 1 produk hanya saat `id` dipilih |

### Contoh `src/hooks/useProductsQuery.js`

```js
import { keepPreviousData, useQuery } from "@tanstack/react-query";
import { productService } from "../services/product.service";

export function useProducts({ search = "", category = "all", page = 1 }) {
  return useQuery({
    queryKey: ["products", { search, category, page }],
    queryFn: ({ signal }) =>
      productService.getProducts({ search, category, page, limit: 6, signal }),
    staleTime: 1000 * 60,
    placeholderData: keepPreviousData,
  });
}

export function useProductDetail(id) {
  return useQuery({
    queryKey: ["product", id],
    queryFn: ({ signal }) => productService.getProductById(id, signal),
    enabled: Boolean(id),
    staleTime: 1000 * 60,
  });
}
```

### Aturan Perilaku UI

- **Instant Cache Hit:** Membuka Halaman 1 → klik Next ke Halaman 2 → klik Previous kembali ke Halaman 1 dalam waktu kurang dari 1 menit akan menampilkan Halaman 1 **seketika tanpa skeleton loading** dan tanpa request jaringan baru.
- **Conditional Query Execution:** Saat pertama kali halaman dibuka (`selectedId === null`), `useProductDetail(null)` berstatus *disabled/idle* dan tidak memicu request error ke server.
- **Error Recovery:** Jika request gagal, tampilkan pesan `error.message` beserta tombol **Coba Lagi** yang langsung memanggil fungsi `refetch()`.

---

## Panduan Pengujian Mandiri

1. Buka aplikasi di browser, klik ikon **TanStack Query Devtools** di pojok bawah layar untuk membuka panel inspeksi cache.
2. Pindah dari `Page 1` → `Page 2` → kembali ke `Page 1`: amati di panel Devtools bahwa entri `["products", {"search":"","category":"all","page":1}]` berstatus **fresh** (hijau) dan tab **Network** tidak mengirim request ulang!
3. Klik salah satu kartu produk untuk membuka detailnya, tutup panel detail, lalu klik produk yang sama sekali lagi: pastikan detail langsung muncul instan dari cache `["product", id]`.

---

## Checklist Pengumpulan

- [ ] `QueryClientProvider` dan `@tanstack/react-query-devtools` terpasang dengan benar di aplikasi.
- [ ] Hook `useProducts` menyertakan `{ search, category, page }` di dalam `queryKey` dan mengatur `staleTime: 1000 * 60`.
- [ ] Hook `useProductDetail(id)` memakai `enabled: Boolean(id)` sehingga aman saat belum ada produk dipilih.
- [ ] Tidak ada lagi boilerplate `useEffect` manual untuk pengambilan data API di komponen tampilan.

---

[← Kembali ke Daftar Assignment](../README.md)
