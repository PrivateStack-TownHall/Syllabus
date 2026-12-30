# Modern React Stack: Shadcn/ui, TanStack Query, Zod & React Hook Form

## Tujuan Pembelajaran

Setelah mempelajari materi ini, kamu diharapkan mampu:

- Memahami peran keempat pilar stack React modern (**Shadcn/ui**, **TanStack Query**, **Zod**, dan **React Hook Form**) serta alasan keempatnya dipadukan di industri.
- Memasang dan mengkustomisasi komponen UI aksesibel berbasis Radix UI + Tailwind CSS menggunakan **Shadcn/ui** langsung di dalam folder `src/components/ui/`.
- Menggantikan boilerplate `useEffect` + `useState` untuk data API dengan **TanStack Query** (`useQuery`, `useMutation`, *Query Keys*, `staleTime`, dan `invalidateQueries`).
- Membangun form berkinerja tinggi dan bebas re-render berlebih menggunakan **React Hook Form** yang divalidasi secara deklaratif oleh schema **Zod** melalui `zodResolver`.

---

## Gambaran & Alur Konsep

Pada proyek React produksi, memelihara puluhan form dengan `useState` manual dan menyinkronkan cache API dengan `useEffect` sangat rawan bug. Stack modern membagi tanggung jawab secara tegas: **Shadcn/ui** menangani komponen visual aksesibel, **React Hook Form (RHF)** menangani state form tanpa re-render di tiap ketikan, **Zod** menjaga kontrak validasi tipe data, dan **TanStack Query** mengelola *server state* beserta sinkronisasi cache otomatis.

```mermaid
flowchart LR
    UI["Shadcn/ui Components (Dialog, Input, Table)"] --> RHF["React Hook Form (useForm + register)"]
    RHF -- "zodResolver" --> ZOD["Zod Schema Validation"]
    ZOD -- "Payload Valid" --> MUT["TanStack Query (useMutation)"]
    MUT -- "POST / PUT / DELETE" --> API["Backend REST API"]
    MUT -- "invalidateQueries" --> QRY["useQuery Cache (Auto-Refetch UI)"]
```

---

## Pembahasan Materi Inti

### 1. Shadcn/ui — Kepemilikan Kode Penuh di Atas Radix UI & Tailwind

Berbeda dari library komponen kemasan hitam (*black-box npm package*) seperti Material UI atau Bootstrap yang menyembunyikan kode komponen di dalam `node_modules`, **Shadcn/ui** menyalin source code komponen (`button.jsx`, `dialog.jsx`, `table.jsx`) langsung ke `src/components/ui/`.

Keuntungannya:
- **Aksesibilitas Standar Industri:** Dibangun di atas primitif **Radix UI**, sehingga *focus trap* modal, navigasi tombol `Tab`/`Esc`, dan atribut `aria-*` sudah tertangani otomatis.
- **Kustomisasi 100% Tailwind:** Kamu bebas mengedit class Tailwind di dalam file komponen milikmu sendiri tanpa bertarung melawan `!important`.

### 2. TanStack Query — Mengelola Server State & Cache Invalidation

Data dari server (*server state*) berbeda sifatnya dengan state UI lokal (seperti `isModalOpen`): data server bisa kedaluwarsa (*stale*) dan dipakai bersama oleh banyak komponen. **TanStack Query** menyimpan hasil fetch di cache global berdasarkan array identitas bernama **Query Key** (misalnya `["products", { category, page }]`).

- **`useQuery`** mengambil & meng-cache data baca (`GET`), menyediakan `data`, `isLoading`, `isFetching`, `isError`, dan `refetch`.
- **`useMutation`** mengeksekusi perubahan data (`POST`, `PUT`, `DELETE`), lalu memanggil `queryClient.invalidateQueries({ queryKey: ["products"] })` di dalam `onSuccess` agar seluruh daftar terkait otomatis mengambil data terbaru.

```jsx
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { productService } from "../services/product.service";

export function useProducts(filters) {
  return useQuery({
    queryKey: ["products", filters],
    queryFn: () => productService.getAll(filters),
    staleTime: 60 * 1000, // Data dianggap segar selama 1 menit
  });
}

export function useCreateProduct() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: productService.create,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["products"] });
    },
  });
}
```

### 3. React Hook Form + Zod (`zodResolver`) — Validasi Schema Deklaratif

Dengan **Zod**, kamu menulis aturan validasi satu kali di luar komponen (termasuk konversi angka otomatis `z.coerce.number()` dan validasi lintas field `.refine()`). Objek schema tersebut disambungkan ke `useForm({ resolver: zodResolver(schema) })` sehingga fungsi `onSubmit` **dijamin hanya terpanggil apabila seluruh data lolos validasi**.

```js
import { z } from "zod";

export const productSchema = z.object({
  name: z.string().trim().min(3, "Nama produk minimal 3 karakter"),
  category: z.enum(["burger", "snack", "drink"], {
    message: "Pilih kategori yang valid",
  }),
  price: z.coerce.number().positive("Harga harus lebih besar dari 0"),
  stock: z.coerce.number().int().min(0, "Stok tidak boleh negatif"),
});
```

---

## Contoh Implementasi Lengkap

Berikut contoh penggabungan utuh **Zod + React Hook Form + TanStack Query `useMutation` + komponen Shadcn/ui** pada form penambahan produk di dalam modal dialog:

```jsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { productService } from "@/services/product.service";

const itemSchema = z.object({
  name: z.string().trim().min(3, "Minimal 3 karakter"),
  price: z.coerce.number().min(1000, "Harga minimal Rp 1.000"),
  stock: z.coerce.number().int().min(0, "Stok minimal 0"),
});

export default function QuickCreateProductForm({ onSuccessClose }) {
  const queryClient = useQueryClient();

  const {
    register,
    handleSubmit,
    reset,
    formState: { errors },
  } = useForm({
    resolver: zodResolver(itemSchema),
    defaultValues: { name: "", price: 15000, stock: 10 },
  });

  const createMutation = useMutation({
    mutationFn: productService.create,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["products"] });
      reset();
      onSuccessClose?.();
    },
  });

  const onValidSubmit = (values) => {
    createMutation.mutate(values);
  };

  return (
    <form onSubmit={handleSubmit(onValidSubmit)} className="space-y-4">
      {createMutation.isError ? (
        <p className="rounded-md bg-rose-50 p-3 text-xs font-medium text-rose-700">
          {createMutation.error?.response?.data?.message || "Gagal menyimpan produk ke server."}
        </p>
      ) : null}

      <div className="space-y-1">
        <label htmlFor="name" className="text-sm font-medium">Nama Produk</label>
        <Input id="name" placeholder="Contoh: Cyber Latte" {...register("name")} />
        {errors.name ? <p className="text-xs text-rose-600">{errors.name.message}</p> : null}
      </div>

      <div className="grid grid-cols-2 gap-3">
        <div className="space-y-1">
          <label htmlFor="price" className="text-sm font-medium">Harga (Rp)</label>
          <Input id="price" type="number" {...register("price")} />
          {errors.price ? <p className="text-xs text-rose-600">{errors.price.message}</p> : null}
        </div>
        <div className="space-y-1">
          <label htmlFor="stock" className="text-sm font-medium">Stok</label>
          <Input id="stock" type="number" {...register("stock")} />
          {errors.stock ? <p className="text-xs text-rose-600">{errors.stock.message}</p> : null}
        </div>
      </div>

      <div className="flex justify-end gap-2 pt-2">
        <Button type="submit" disabled={createMutation.isPending}>
          {createMutation.isPending ? "Menyimpan..." : "Simpan Produk"}
        </Button>
      </div>
    </form>
  );
}
```

---

## Kesalahan Umum & Solusinya

- **Memakai `z.number()` tanpa `z.coerce.number()` pada `<Input type="number">`:** Nilai DOM input bertipe `string`, sehingga `z.number()` menolak input valid dengan pesan *"Expected number, received string"*. **Solusi:** Gunakan `z.coerce.number()` atau opsi `register("price", { valueAsNumber: true })`.
- **Lupa memasukkan variabel filter ke dalam `queryKey`:** Menulis `queryKey: ["products"]` padahal `queryFn` membaca `page` dan `search` membuat TanStack Query menampilkan cache halaman 1 terus saat `page` berubah. **Solusi:** Sertakan seluruh parameter di key: `queryKey: ["products", { search, category, page }]`.
- **Memanggil `window.location.reload()` setelah mutasi berhasil:** Menghancurkan seluruh cache in-memory dan memperlambat UX. **Solusi:** Gunakan `queryClient.invalidateQueries({ queryKey: ["products"] })`.
- **Path alias `@/` belum dikonfigurasi di `jsconfig.json` / `vite.config.js` saat init Shadcn/ui:** CLI Shadcn gagal menempatkan komponen. **Solusi:** Tambahkan alias `"@": path.resolve(__dirname, "./src")` di `vite.config.js` dan `compilerOptions.paths` di `jsconfig.json`.

---

## Checklist Pemahaman

- [ ] Saya memahami perbedaan komponen berbasis kepemilikan kode (**Shadcn/ui**) dengan library komponen tradisional.
- [ ] Saya dapat memasang `QueryClientProvider` dan menggunakan `useQuery` dengan struktur `queryKey` serta `staleTime` yang tepat.
- [ ] Saya mampu mengeksekusi operasi Create/Update/Delete melalui `useMutation` dan menyegarkan UI lewat `invalidateQueries`.
- [ ] Saya dapat mengintegrasikan schema **Zod** (`z.object`, `z.coerce.number`, `.refine`) ke **React Hook Form** menggunakan `zodResolver`.

---

[← Kembali ke Daftar Lessons](../README.md)
