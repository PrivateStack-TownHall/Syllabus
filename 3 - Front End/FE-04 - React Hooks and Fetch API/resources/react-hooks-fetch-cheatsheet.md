# Cheatsheet — useEffect, Fetch API & Axios

## 1. Instalasi & Setup Axios Client

```bash
# Memasang Axios pada proyek React Vite
npm install axios
```

```js
// src/lib/apiClient.js
import axios from "axios";

export const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_URL || "https://dummyjson.com",
  timeout: 10000,
  headers: {
    "Content-Type": "application/json",
  },
});
```

---

## 2. Tabel Perilaku `useEffect` Berdasarkan Dependency Array

| Bentuk Penulisan | Kapan Efek Dijalankan | Kapan Cleanup Dijalankan | Kasus Penggunaan Umum |
| --- | --- | --- | --- |
| `useEffect(fn, [])` | Hanya **1x** setelah komponen *mount* (2x di dev `StrictMode`) | Saat komponen *unmount* | Fetch data awal halaman, pasang listener `window` |
| `useEffect(fn, [id, page])` | Saat *mount* + setiap kali `id` atau `page` berubah (`Object.is`) | Sebelum efek baru berjalan & saat *unmount* | Fetch detail item, pagination, filter, debounce |
| `useEffect(fn)` *(tanpa array)* | Setelah **setiap** render | Sebelum setiap efek berikutnya | Sangat jarang dipakai; rawan *infinite loop* bila ada `setState` |

---

## 3. Perbandingan Fetch API vs Axios

| Aspek | Native `fetch()` | `axios` |
| --- | --- | --- |
| Instalasi | Bawaan browser (`0 KB`) | Perlu `npm install axios` |
| Parsing JSON | Manual: `const data = await res.json()` | Otomatis di `res.data` |
| Status HTTP `4xx` / `5xx` | **Tidak** throw error otomatis (wajib cek `!res.ok`) | **Otomatis** throw error ke blok `catch` |
| Query Params | `new URLSearchParams(...)` | Objek langsung: `api.get("/items", { params: { page, q } })` |
| Timeout Request | Manual via `AbortSignal.timeout(10000)` | Properti bawaan `timeout: 10000` |
| Pembatalan (`AbortController`) | `fetch(url, { signal })` → `err.name === "AbortError"` | `api.get(url, { signal })` → `axios.isCancel(err)` |

---

## 4. Pola Copy-Paste Siap Pakai

### A. Custom Hook `useDebounce(value, delay)`

```js
// src/hooks/useDebounce.js
import { useEffect, useState } from "react";

export function useDebounce(value, delay = 400) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}
```

### B. Service Layer Bersih dengan Dukungan `signal` (`src/services/product.service.js`)

```js
import { apiClient } from "../lib/apiClient";

export const productService = {
  async getAll({ limit = 6, skip = 0, category = "", search = "", signal } = {}) {
    if (search) {
      const res = await apiClient.get("/products/search", {
        params: { q: search, limit, skip },
        signal,
      });
      return res.data;
    }

    const endpoint = category ? `/products/category/${encodeURIComponent(category)}` : "/products";
    const res = await apiClient.get(endpoint, {
      params: { limit, skip },
      signal,
    });
    return res.data;
  },

  async getById(id, { signal } = {}) {
    const res = await apiClient.get(`/products/${id}`, { signal });
    return res.data;
  },
};
```

### C. Pola Fetch Axios + AbortController + Manual Retry Key

```jsx
import { useEffect, useState } from "react";
import axios from "axios";
import { productService } from "../services/product.service";

export function useProductsQuery(filters) {
  const [data, setData] = useState([]);
  const [total, setTotal] = useState(0);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState(null);
  const [retryCount, setRetryCount] = useState(0);

  useEffect(() => {
    const controller = new AbortController();

    async function run() {
      setIsLoading(true);
      setError(null);
      try {
        const result = await productService.getAll({ ...filters, signal: controller.signal });
        setData(result.products || []);
        setTotal(result.total || 0);
      } catch (err) {
        if (!axios.isCancel(err) && err.name !== "AbortError") {
          setError(err.response?.data?.message || err.message || "Gagal mengambil data.");
        }
      } finally {
        if (!controller.signal.aborted) {
          setIsLoading(false);
        }
      }
    }

    run();
    return () => controller.abort();
  }, [filters.limit, filters.skip, filters.category, filters.search, retryCount]);

  const refetch = () => setRetryCount((c) => c + 1);
  return { data, total, isLoading, error, refetch };
}
```

---

## 5. Troubleshooting & Best Practices

| Gejala Masalah | Penyebab Umum | Solusi |
| --- | --- | --- |
| Tab Network menembak ratusan request tak berhenti | `useEffect` tanpa `[]` atau bergantung pada objek/array literal yang dibuat ulang tiap render | Gunakan nilai primitif di dependency array (`[page, query]`) |
| Request terlihat jalan **2 kali** saat halaman baru dibuka di local dev | `<React.StrictMode>` di `main.jsx` sengaja melakukan *mount → unmount → remount* untuk menguji cleanup | Normal di mode dev; dengan `AbortController`, request pertama otomatis tertulis `(canceled)` |
| Muncul pesan error `canceled` sesaat di layar | Error pembatalan dari `AbortController` ikut masuk ke `setError()` | Cek `if (axios.isCancel(err) || err.name === "AbortError") return;` di blok `catch` |
| Data kategori lama menimpa kategori yang baru diklik | *Race condition* antar request paralel dengan kecepatan respons berbeda | Selalu kirim `signal: controller.signal` dan panggil `controller.abort()` di cleanup |
| Tombol *Next Page* lanjut terus melewati total data | Tidak menghitung `totalPages = Math.ceil(total / limit)` | Nonaktifkan tombol Next ketika `page >= totalPages` |

### Best Practices

- **Jangan gunakan `window.location.reload()` untuk tombol Coba Lagi:** Cukup tambahkan state counter `retryCount` di dependency array agar hanya komponen terkait yang memanggil ulang API.
- **Tampilkan Skeleton yang Mirip Bentuk Konten:** Skeleton grid mencegah halaman melompat (*layout shift*) dibandingkan teks `"Loading..."` kecil.
- **Reset Halaman ke 1 saat Filter/Search Berubah:** Jika user berada di halaman 4 lalu mengetik kata kunci baru yang hanya punya 2 hasil, posisi `skip` yang tidak di-reset akan menghasilkan halaman kosong palsu.

---

[← Kembali ke Resources](./README.md)
