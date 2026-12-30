# Assignment 4 - CRUD Modal Dialog Lengkap Shadcn Query Zod dan RHF

## Gambaran Tugas

Pada tugas puncak modul `FE-09`, kamu akan merakit keempat teknologi modern (**Shadcn/ui + TanStack Query + React Hook Form + Zod**) menjadi satu halaman **Inventory Management Dashboard** berstandar produksi.

Pengguna dapat mencari dan memaginasi data produk di dalam Shadcn `Table`, melihat status stok melalui `Badge`, membuka menu aksi tiap baris menggunakan `DropdownMenu`, menambah maupun mengedit item lewat modal `Dialog` ber-validasi Zod, serta menghapus item melalui dialog konfirmasi khusus — semuanya dengan dukungan penuh interaksi keyboard (`Tab`, `Enter`, `Esc`).

---

## Prasyarat & Struktur Folder

Siapkan proyek dengan seluruh komponen Shadcn/ui yang dibutuhkan beserta `json-server` lokal:

```bash
npx shadcn@latest add button input label badge table dialog dropdown-menu card
npx json-server@0.17.4 --watch data.json --port 4000
npm run dev
```

Susun struktur folder di dalam `src/` seperti berikut:

```txt
src/
├── components/
│   ├── ui/                  # Komponen hasil CLI shadcn/ui
│   ├── DeleteConfirmDialog.jsx
│   ├── InventoryTable.jsx
│   └── ProductFormDialog.jsx
├── hooks/
│   ├── useDebounce.js
│   ├── useProductMutations.js
│   └── useProductsQuery.js
├── schemas/
│   └── product.schema.js
├── services/
│   └── product.service.js
├── App.jsx
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Bangun Tabel Inventaris dengan Shadcn `Table`, `Badge`, & `DropdownMenu`**
   - Tampilkan kolom: *Nama Produk*, *Kategori*, *Harga (Rp)*, *Status Stok* (`Badge` hijau jika `stock > 5`, kuning jika `1–5`, merah `"Habis"` jika `0`), dan kolom *Aksi*.
   - Di kolom *Aksi*, pasang Shadcn `DropdownMenu` berisi opsi **Edit Produk** dan **Hapus Produk**.
2. **Langkah 2 — Bangun Modal Create / Edit (`ProductFormDialog.jsx`)**
   - Gunakan Shadcn `Dialog` (`open={isFormOpen}` dan `onOpenChange={setIsFormOpen}`).
   - Satu komponen dialog melayani dua mode: jika `editingProduct === null` berarti **Tambah Produk**, jika berisi objek berarti **Edit Produk**.
   - Sinkronkan nilai form menggunakan `reset(...)` di dalam `useEffect` setiap kali `editingProduct` atau `open` berubah.
   - Validasi seluruh field dengan **React Hook Form + `zodResolver(productSchema)`**.
3. **Langkah 3 — Bangun Dialog Konfirmasi Hapus (`DeleteConfirmDialog.jsx`)**
   - Saat user memilih **Hapus Produk** dari `DropdownMenu`, simpan target ke state `deletingProduct` untuk membuka `Dialog` konfirmasi.
   - Ketika tombol **Ya, Hapus** ditekan, jalankan `deleteMutation.mutate(deletingProduct.id, { onSuccess: () => setDeletingProduct(null) })`.
4. **Langkah 4 — Integrasikan Search Debounced & Pagination Berbasis TanStack Query**
   - Tambahkan toolbar di atas tabel berisi input pencarian (`useDebounce` 400ms), filter kategori, tombol **+ Tambah Produk**, serta kontrol halaman *Previous / Next*.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Kontrak State Modal & Interaksi Keyboard

| Elemen Shadcn | State Pengendali | Perilaku Wajib |
| --- | --- | --- |
| `ProductFormDialog` | `isFormOpen`, `editingProduct` | Submit sukses otomatis menutup modal, me-reset form, & me-refetch tabel |
| `DeleteConfirmDialog` | `deletingProduct` (`object | null`) | Tombol hapus terkunci selama `isPending`, tertutup otomatis setelah sukses |
| `DropdownMenu` | Internal Radix UI | Dapat dibuka/dipilih memakai klik mouse maupun tombol `Tab` + `Enter` + `Esc` |

### Contoh Sinkronisasi `ProductFormDialog.jsx`

```jsx
import { useEffect } from "react";
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { Dialog, DialogContent, DialogHeader, DialogTitle } from "@/components/ui/dialog";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { productSchema } from "@/schemas/product.schema";

const EMPTY_FORM = { name: "", category: "burger", price: 25000, stock: 10, description: "" };

export default function ProductFormDialog({ open, onOpenChange, editingProduct, onSave, isSaving }) {
  const {
    register,
    handleSubmit,
    reset,
    formState: { errors },
  } = useForm({
    resolver: zodResolver(productSchema),
    defaultValues: EMPTY_FORM,
  });

  useEffect(() => {
    if (open) {
      reset(editingProduct ? { ...EMPTY_FORM, ...editingProduct } : EMPTY_FORM);
    }
  }, [open, editingProduct, reset]);

  return (
    <Dialog open={open} onOpenChange={onOpenChange}>
      <DialogContent className="sm:max-w-lg">
        <DialogHeader>
          <DialogTitle>{editingProduct ? "Edit Produk" : "Tambah Produk Baru"}</DialogTitle>
        </DialogHeader>
        <form onSubmit={handleSubmit(onSave)} className="space-y-4">
          <div>
            <label htmlFor="prod-name" className="text-sm font-medium">Nama Produk</label>
            <Input id="prod-name" {...register("name")} />
            {errors.name ? <p className="mt-1 text-xs text-rose-600">{errors.name.message}</p> : null}
          </div>
          {/* Lengkapi input category, price, stock, description */}
          <div className="flex justify-end gap-2 pt-2">
            <Button type="button" variant="outline" onClick={() => onOpenChange(false)}>
              Batal
            </Button>
            <Button type="submit" disabled={isSaving}>
              {isSaving ? "Menyimpan..." : "Simpan"}
            </Button>
          </div>
        </form>
      </DialogContent>
    </Dialog>
  );
}
```

### Aturan Perilaku UI

- **Clean Modal Lifecycle:** Membuka *Edit Produk A* → menutup modal dengan tombol `Esc` → mengklik **+ Tambah Produk** harus menampilkan form kosong bersih (bukan sisa data Produk A).
- **Empty & Loading Tabel:** Saat data sedang dimuat awal, baris `TableBody` menampilkan baris skeleton; saat pencarian tidak menemukan hasil, tampilkan baris pesan *Empty State* di tengah tabel.

---

## Panduan Pengujian Mandiri

1. Klik **+ Tambah Produk**, tekan `Esc` di keyboard untuk memverifikasi modal tertutup secara aksesibel; buka lagi, isi form valid, dan klik **Simpan** — pastikan modal otomatis tertutup dan baris baru langsung muncul di `Table`.
2. Klik ikon titik-tiga (`DropdownMenu`) pada produk A → pilih **Edit**, amati form terisi data produk A, tutup modal tanpa menyimpan, lalu klik **+ Tambah Produk** — pastikan form kembali kosong.
3. Pilih **Hapus** dari `DropdownMenu` pada salah satu baris, konfirmasi pada `DeleteConfirmDialog`, dan pastikan baris terhapus mulus dari tabel.

---

## Checklist Pengumpulan

- [ ] Tabel manajemen item menggunakan Shadcn `Table`, `Badge`, dan `DropdownMenu`.
- [ ] Form Create & Edit berada di dalam Shadcn `Dialog` dengan validasi **React Hook Form + Zod**.
- [ ] Tersedia dialog konfirmasi sebelum memanggil `useDeleteProduct`.
- [ ] Seluruh operasi baca, filter/search, mutasi, auto-close modal, dan auto-reset form berjalan mulus dengan TanStack Query.

---

[← Kembali ke Daftar Assignment](../README.md)
