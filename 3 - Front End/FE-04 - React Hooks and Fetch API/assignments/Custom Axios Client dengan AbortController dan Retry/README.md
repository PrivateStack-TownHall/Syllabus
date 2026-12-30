# Assignment 4 - Custom Axios Client dengan AbortController dan Retry

## Gambaran Tugas

Pada proyek React skala menengah hingga besar, menulis `fetch("https://...")` berulang-ulang di dalam komponen JSX akan menyulitkan pemeliharaan, pergantian environment URL, maupun penanganan error terpusat.

Pada tugas ini, kamu akan merancang arsitektur lapisan data yang bersih menggunakan **Axios Instance** (`src/lib/apiClient.js`), **Service Layer** (`src/services/product.service.js`), serta membangun halaman **Product Explorer** yang mengombinasikan **filter kategori**, **live search ber-debounce**, **tombol Refresh manual**, dan mekanisme **auto/manual retry** yang bebas dari *race condition*.

---

## Prasyarat & Struktur Folder

Inisialisasi proyek Vite React + Tailwind CSS + Axios:

```bash
npm create vite@latest fe04-axios-architecture -- --template react
cd fe04-axios-architecture
npm install axios tailwindcss @tailwindcss/vite lucide-react
npm run dev
```

Susun struktur folder secara modular seperti berikut:

```txt
src/
├── components/
│   ├── CategoryFilterBar.jsx
│   ├── ExplorerToolbar.jsx
│   └── ProductGrid.jsx
├── hooks/
│   └── useDebounce.js
├── lib/
│   └── apiClient.js
├── services/
│   └── product.service.js
├── App.jsx
├── index.css
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Konfigurasikan Axios Instance (`src/lib/apiClient.js`)**
   - Gunakan `axios.create({ baseURL: import.meta.env.VITE_API_URL || "https://dummyjson.com", timeout: 10000 })`.
   - Tambahkan response interceptor sederhana untuk menormalisasi pesan error jaringan/timeout agar mudah ditampilkan oleh UI.
2. **Langkah 2 — Bangun Service Layer (`src/services/product.service.js`)**
   - Ekspor objek `productService` dengan method `getCategories({ signal })` dan `getProducts({ category, search, limit, signal })`.
   - Pastikan **tidak ada komponen UI yang memanggil `axios` atau `fetch` secara langsung** — semua harus lewat `productService`.
   - Tambahkan helper `withRetry(fn, retries = 1)` pada service yang otomatis mencoba ulang maksimal 1x untuk kegagalan jaringan sementara (tetapi **langsung berhenti tanpa retry** jika error berasal dari `axios.isCancel(err)`!).
3. **Langkah 3 — Bangun Explorer dengan Kategori + Search Debounced + Manual Refresh**
   - Ambil daftar kategori di saat mount untuk merender pill filter kategori (`All`, `beauty`, `fragrances`, `furniture`, `groceries`, `laptops`, dsb.).
   - Saat user mengetik di search bar (debounce `400ms`) atau mengganti kategori dengan cepat, batalkan request yang sedang terbang memakai `AbortController`.
   - Sediakan tombol **Refresh** (ikon putar saat `isLoading`) yang memaksa pengambilan ulang data terkini menggunakan state `refreshTick`.
4. **Langkah 4 — Tampilkan Indikator Status & Penanganan Error Lengkap**
   - Sediakan tampilan skeleton loading, banner error dengan tombol **Retry**, dan tampilan *empty state* dengan tombol **Reset Filter**.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Kontrak Fungsi `productService`

| Method | Parameter | Return Value | Keterangan |
| --- | --- | --- | --- |
| `getCategories({ signal })` | `{ signal?: AbortSignal }` | `Promise<string[]>` | Mengambil daftar slug kategori produk |
| `getProducts({ category, search, limit, signal })` | `{ category, search, limit, signal }` | `Promise<{ products: object[], total: number }>` | Mengambil produk terfilter & mendukung pembatalan |

### Contoh `src/lib/apiClient.js` & `src/services/product.service.js`

```js
// src/lib/apiClient.js
import axios from "axios";

export const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_URL || "https://dummyjson.com",
  timeout: 10000,
});
```

```js
// src/services/product.service.js
import axios from "axios";
import { apiClient } from "../lib/apiClient";

async function withRetry(taskFn, retries = 1) {
  try {
    return await taskFn();
  } catch (err) {
    if (axios.isCancel(err) || err.name === "AbortError" || retries <= 0) {
      throw err;
    }
    return withRetry(taskFn, retries - 1);
  }
}

export const productService = {
  getCategories({ signal } = {}) {
    return withRetry(() =>
      apiClient.get("/products/category-list", { signal }).then((r) => r.data)
    );
  },

  getProducts({ category = "all", search = "", limit = 12, signal } = {}) {
    return withRetry(async () => {
      if (search) {
        const { data } = await apiClient.get("/products/search", {
          params: { q: search, limit },
          signal,
        });
        const items =
          category !== "all"
            ? data.products.filter((p) => p.category === category)
            : data.products;
        return { products: items, total: items.length };
      }

      const path =
        category !== "all" ? `/products/category/${encodeURIComponent(category)}` : "/products";
      const { data } = await apiClient.get(path, { params: { limit }, signal });
      return { products: data.products, total: data.total };
    });
  },
};
```

### Aturan Perilaku UI

- **Anti Race-Condition:** Mengklik 5 pill kategori secara cepat berurutan membatalkan 4 request pertama (`canceled`) dan hanya merender data kategori ke-5.
- **Pembatalan Tidak Memicu Retry:** Saat `controller.abort()` terpanggil, helper `withRetry` langsung keluar tanpa mengulang request yang sudah dibatalkan, dan UI tidak menampilkan banner error.
- **Kombinasi Filter & Search:** Pengguna dapat memadukan pilihan kategori + kata kunci pencarian + tombol **Refresh** maupun **Reset Semua Filter**.

---

## Panduan Pengujian Mandiri

1. Periksa seluruh file di `src/components/` dan `src/App.jsx`: pastikan **0 pemanggilan `fetch(` atau `axios.` langsung** di file komponen (semuanya melalui `productService`).
2. Buka tab **Network** Chrome DevTools (aktifkan *Fast 3G*), lalu klik cepat 4 kategori berbeda berturut-turut: pastikan 3 request awal berstatus `(canceled)` dan produk yang tampil di layar sesuai 100% dengan kategori terakhir yang aktif.
3. Klik tombol **Refresh** di toolbar dan pastikan request baru terkirim serta ikon/status loading berputar selama pengambilan data.
4. Matikan koneksi (*Offline* di DevTools), klik **Refresh**: amati `withRetry` mencoba ulang 1x lalu menampilkan banner error; nyalakan kembali koneksi dan klik **Retry** untuk memverifikasi pemulihan UI.

---

## Checklist Pengumpulan

- [ ] `src/lib/apiClient.js` memakai `axios.create({ baseURL, timeout: 10000 })`.
- [ ] Seluruh pemanggilan endpoint terpusat di `src/services/product.service.js` dan menerima `signal` dari `AbortController`.
- [ ] Fitur filter kategori, search ber-debounce, tombol **Refresh** manual, dan mekanisme retry berjalan mulus tanpa *race condition*.
- [ ] Error pembatalan (`axios.isCancel`) tidak pernah bocor menjadi pesan error di antarmuka pengguna.

---

[← Kembali ke Daftar Assignment](../README.md)
