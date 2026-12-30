# Assignment 3 - Create dan Update Mutation dengan Cache Invalidation

## Gambaran Tugas

Mengambil data dengan `useQuery` baru separuh perjalanan; separuh lainnya adalah memodifikasi data di server menggunakan `useMutation` dan menjaga agar seluruh tampilan aplikasi otomatis tersinkronisasi melalui **Cache Invalidation** (`queryClient.invalidateQueries`).

Pada tugas ini, kamu akan menghubungkan aplikasi React ke REST API CRUD (`json-server` lokal dengan `byte-burger-data.json` atau mock REST API produk) dan membangun tiga custom mutation hook: `useCreateProduct`, `useUpdateProduct`, dan `useDeleteProduct` lengkap dengan penanganan loading `isPending` serta pesan error server (`400` / `404` / `409`).

---

## Prasyarat & Struktur Folder

Siapkan mock server `json-server` (port `4000`) dan proyek React + TanStack Query + Axios:

```bash
# Terminal 1 — Jalankan json-server pada data.json
npx json-server@0.17.4 --watch data.json --port 4000

# Terminal 2 — Proyek Vite React + TanStack Query
npm install axios @tanstack/react-query @tanstack/react-query-devtools react-hook-form zod @hookform/resolvers
npm run dev
```

Susun struktur folder di dalam `src/` seperti berikut:

```txt
src/
├── components/
│   ├── ProductFormPanel.jsx
│   └── ProductListSection.jsx
├── hooks/
│   ├── useProductMutations.js
│   └── useProductsQuery.js
├── services/
│   └── product.service.js
├── App.jsx
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Buat Tiga Custom Mutation Hook (`src/hooks/useProductMutations.js`)**
   - Gunakan `useQueryClient()` di dalam masing-masing hook:
     - `useCreateProduct()`: `mutationFn: productService.create`, pada `onSuccess` panggil `queryClient.invalidateQueries({ queryKey: ["products"] })`.
     - `useUpdateProduct()`: `mutationFn: ({ id, payload }) => productService.update(id, payload)`, pada `onSuccess` invalidate `["products"]` sekaligus `["product", id]`.
     - `useDeleteProduct()`: `mutationFn: (id) => productService.remove(id)`, pada `onSuccess` invalidate `["products"]`.
2. **Langkah 2 — Hubungkan Form Create & Edit ke Mutation**
   - Gunakan `mutateAsync` atau callback `mutate(payload, { onSuccess })` agar form hanya di-reset / mode edit ditutup **setelah** server merespons sukses.
   - Tampilkan `isPending` pada tombol submit (`disabled={activeMutation.isPending}`) sehingga klik ganda mustahil terjadi.
3. **Langkah 3 — Tangani Feedback Sukses & Error Server (`400/409/Network`)**
   - Ekstrak pesan error ramah dari `mutation.error?.response?.data?.message || mutation.error?.message`.
   - Tambahkan validasi keunikan nama (atau tombol simulasi konflik) sehingga jika user mencoba menyimpan data tidak valid / server mengembalikan error, banner error tampil jelas di atas form tanpa merusak data yang sedang diketik user.
4. **Langkah 4 — Verifikasi Sinkronisasi Tanpa `window.location.reload()`**
   - Pastikan setelah tambah, ubah harga, atau hapus item, daftar produk dan angka total produk di header langsung terbarui otomatis berkat refetch dari `invalidateQueries`.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Kontrak Custom Mutation Hooks

| Hook | Argumen `mutate(...)` | Query Key yang Di-invalidate | Status UI Penting |
| --- | --- | --- | --- |
| `useCreateProduct()` | `payload` | `["products"]` | `isPending`, `isError`, `error` |
| `useUpdateProduct()` | `{ id, payload }` | `["products"]`, `["product", id]` | `isPending`, `isError`, `error` |
| `useDeleteProduct()` | `id` | `["products"]` | `isPending`, `variables` (ID yang sedang dihapus) |

### Contoh `src/hooks/useProductMutations.js`

```js
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { productService } from "../services/product.service";

export function useCreateProduct() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (payload) => productService.create(payload),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["products"] });
    },
  });
}

export function useUpdateProduct() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: ({ id, payload }) => productService.update(id, payload),
    onSuccess: (_data, variables) => {
      queryClient.invalidateQueries({ queryKey: ["products"] });
      queryClient.invalidateQueries({ queryKey: ["product", variables.id] });
    },
  });
}

export function useDeleteProduct() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (id) => productService.remove(id),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["products"] });
    },
  });
}
```

### Aturan Perilaku UI

- **Indikator Per-Item Saat Delete:** Ketika menghapus 1 item, gunakan `deleteMutation.isPending && deleteMutation.variables === item.id` agar hanya tombol hapus milik item tersebut yang bertuliskan `"Menghapus..."`, bukan seluruh tombol di halaman!
- **Zero Manual State Patching / Reload:** Dilarang menggunakan `window.location.reload()`; biarkan mekanisme `invalidateQueries` menyinkronkan cache dengan kebenaran data di server.

---

## Panduan Pengujian Mandiri

1. Buka panel **React Query Devtools** sambil menambahkan produk baru: perhatikan segera setelah `POST /products` sukses, query `["products", ...]` otomatis ditandai *stale* dan melakukan background `GET /products` sehingga produk baru langsung muncul di daftar.
2. Klik **Edit** pada salah satu produk, ubah namanya, lalu simpan: verifikasi perubahan langsung tercermin di daftar tanpa reload browser.
3. Matikan sementara `json-server` lalu coba tekan **Simpan**: pastikan banner error server/jaringan muncul di atas form dan isi ketikan pengguna tidak hilang.

---

## Checklist Pengumpulan

- [ ] Tersedia tiga custom hook `useCreateProduct`, `useUpdateProduct`, dan `useDeleteProduct` berbasis `useMutation`.
- [ ] Ketiga mutasi memanggil `queryClient.invalidateQueries({ queryKey: ["products"] })` saat sukses.
- [ ] Tombol aksi menonaktifkan diri selama `isPending === true` dan menampilkan pesan error server ketika mutasi gagal.
- [ ] Tidak ada pemanggilan `window.location.reload()` di seluruh kode sumber.

---

[← Kembali ke Daftar Assignment](../README.md)
