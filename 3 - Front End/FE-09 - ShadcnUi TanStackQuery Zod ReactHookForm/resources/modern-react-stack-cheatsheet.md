# Cheatsheet — Shadcn/ui, TanStack Query, Zod & React Hook Form

## 1. Instalasi & Setup Lengkap di Proyek Vite React

```bash
# 1. Install TanStack Query (+ Devtools), React Hook Form, Zod & Resolver
npm install @tanstack/react-query @tanstack/react-query-devtools
npm install react-hook-form zod @hookform/resolvers

# 2. Inisialisasi Shadcn/ui & tambahkan komponen yang dibutuhkan
npx shadcn@latest init
npx shadcn@latest add button input label card badge dialog table dropdown-menu
```

### Konfigurasi Alias `@/` di `vite.config.js` & `jsconfig.json`

```js
// vite.config.js
import path from "node:path";
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
});
```

```json
// jsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

---

## 2. Setup `QueryClientProvider` & Devtools (`src/main.jsx`)

```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { ReactQueryDevtools } from "@tanstack/react-query-devtools";
import App from "./App";
import "./index.css";

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60 * 1000, // Cache dianggap fresh selama 60 detik
      retry: 1,
      refetchOnWindowFocus: false,
    },
  },
});

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  </React.StrictMode>
);
```

---

## 3. Tabel Referensi Cepat TanStack Query v5

| Hook / Properti | Fungsi Utama | Contoh Pemakaian |
| --- | --- | --- |
| `useQuery({ queryKey, queryFn })` | Mengambil & meng-cache data `GET` | `useQuery({ queryKey: ["products", page], queryFn })` |
| `enabled` | Menunda eksekusi query sampai syarat terpenuhi | `enabled: Boolean(productId)` |
| `staleTime` | Durasi data dianggap segar tanpa refetch latar | `staleTime: 60_000` (1 menit) |
| `isLoading` vs `isFetching` | `isLoading`: muatan awal belum ada cache; `isFetching`: setiap request berjalan | Gunakan `isFetching` untuk indikator sinkronisasi kecil |
| `useMutation({ mutationFn })` | Menjalankan `POST` / `PUT` / `DELETE` | `const { mutate, mutateAsync, isPending } = useMutation(...)` |
| `queryClient.invalidateQueries` | Menandai cache basi & otomatis memicu refetch | `queryClient.invalidateQueries({ queryKey: ["products"] })` |

---

## 4. Tabel Referensi Validator Zod & React Hook Form

| Pola Validasi Zod | Sintaks | Catatan |
| --- | --- | --- |
| String wajib & panjang min | `z.string().trim().min(3, "Min 3 huruf")` | `.trim()` mencegah input berisi spasi saja |
| Format Email & URL | `z.string().email("Email tidak valid")` | Tersedia juga `.url("URL tidak valid")` |
| Angka dari `<input type="number">` | `z.coerce.number().positive("Harus > 0")` | Otomatis mengonversi string input menjadi `number` |
| Pilihan terbatas (Enum) | `z.enum(["active", "inactive"])` | Menolak nilai di luar daftar |
| Field opsional | `z.string().optional().or(z.literal(""))` | Aman untuk input teks tidak wajib di HTML form |
| Validasi lintas field (Confirm Password) | `.refine((d) => d.password === d.confirmPassword, { path: ["confirmPassword"], message: "..." })` | Menempatkan error tepat di field `confirmPassword` |

---

## 5. Pola Copy-Paste Siap Pakai

### A. Schema Registrasi dengan `.refine()` Pencocokan Password

```js
import { z } from "zod";

export const registerSchema = z
  .object({
    name: z.string().trim().min(3, "Nama minimal 3 karakter"),
    email: z.string().trim().email("Format email tidak valid"),
    password: z.string().min(8, "Password minimal 8 karakter"),
    confirmPassword: z.string().min(1, "Konfirmasi password wajib diisi"),
  })
  .refine((data) => data.password === data.confirmPassword, {
    path: ["confirmPassword"],
    message: "Konfirmasi password tidak cocok dengan password",
  });
```

### B. Reset Nilai Form Saat Membuka Modal Edit di React Hook Form

```jsx
// Di dalam komponen ProductFormModal({ open, editingItem })
useEffect(() => {
  if (open) {
    reset(
      editingItem
        ? { name: editingItem.name, price: editingItem.price, stock: editingItem.stock }
        : { name: "", price: 0, stock: 0 }
    );
  }
}, [open, editingItem, reset]);
```

---

## 6. Troubleshooting & Best Practices

| Gejala Masalah | Penyebab Umum | Solusi |
| --- | --- | --- |
| Di TanStack Query v5 muncul error `isLoading` pada `useMutation` | Di v5 status loading mutation bernama **`isPending`** | Ganti `mutation.isLoading` menjadi `mutation.isPending` |
| Modal Edit masih menampilkan data item sebelumnya yang diklik | `defaultValues` `useForm` hanya diinisialisasi saat mount pertama | Panggil `reset(editingItem)` di dalam `useEffect` saat `editingItem` berubah |
| Komponen Select/Checkbox custom Shadcn tidak terkirim ke RHF | Komponen Radix bukan native `<select>` sehingga `register()` tidak cukup | Gunakan komponen `<Controller>` dari `react-hook-form` atau `setValue("field", val, { shouldValidate: true })` |
| Tabel tidak ter-update setelah tambah/edit data | `queryKey` di `invalidateQueries` berbeda dengan `queryKey` di `useQuery` | Gunakan prefix konsisten, mis. `["products"]` akan meng-invalidate `["products", { page: 1 }]` |

---

[← Kembali ke Resources](./README.md)
