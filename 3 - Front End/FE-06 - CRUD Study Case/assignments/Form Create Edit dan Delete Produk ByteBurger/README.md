# Assignment 3 - Form Create Edit dan Delete Produk ByteBurger

## Gambaran Tugas

Pada tahap ketiga studi kasus **ByteBurger**, kamu akan melengkapi operasi tulis CRUD (**Create**, **Update**, dan **Delete**) terhadap endpoint `/products` di `json-server`.

Tantangan arsitektur terpenting pada tugas ini adalah menerapkan prinsip **DRY (*Don't Repeat Yourself*)**: kamu wajib membuat **satu komponen reusable `ProductForm`** yang digunakan bersama oleh **Create Page** (`/menu/new`) dan **Edit Page** (`/menu/:id/edit`), serta menambahkan mekanisme konfirmasi sebelum menghapus menu (`DELETE /products/:id`).

---

## Prasyarat & Struktur Folder

Kembangkan proyek `byte-burger-app` dengan memastikan `json-server` aktif di port `4000`:

```bash
npx json-server@0.17.4 --watch data.json --port 4000
npm run dev
```

Tambahkan komponen form, dialog konfirmasi, dan halaman berikut ke `src/`:

```txt
src/
├── components/
│   ├── ConfirmDeleteModal.jsx
│   └── ProductForm.jsx
├── pages/
│   ├── CreateMenuPage.jsx
│   ├── EditMenuPage.jsx
│   ├── MenuDetailPage.jsx
│   └── MenuListPage.jsx
└── services/
    └── product.service.js
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Bangun Komponen Reusable `ProductForm.jsx`**
   - Sediakan controlled input untuk seluruh field skema `data.json`: `name`, `price` (`number > 0`), `category` (`burger` | `snack` | `hotdog` | `drink`), `stock` (`number >= 0`), `rating` (`1`–`5`, default `4.8`), `image` (URL/path dengan live preview gambar kecil), dan `description`.
   - Validasi input di sisi klien sebelum memanggil prop `onSubmit(normalizedPayload)` dan pastikan `price`, `stock`, serta `rating` dikonversi menggunakan `Number(...)`.
   - Nonaktifkan (`disabled`) tombol submit dan ubah labelnya menjadi `"Menyimpan..."` ketika `isSubmitting === true`.
2. **Langkah 2 — Bangun Halaman Create (`/menu/new`)**
   - Render `<ProductForm submitLabel="Tambah Menu Baru" ... />`.
   - Saat disubmit, panggil `await productService.create(payload)`, lalu arahkan pengguna ke `/menu` dengan pesan sukses (`navigate("/menu", { state: { toast: "Menu baru berhasil ditambahkan!" } })`).
3. **Langkah 3 — Bangun Halaman Edit (`/menu/:id/edit`)**
   - Baca `id` dari `useParams()`, ambil data awal melalui `productService.getById(id)`, dan tampilkan skeleton selama data lama dimuat.
   - Kirim data lama sebagai `initialValues` ke `<ProductForm submitLabel="Simpan Perubahan" />`.
   - Saat disubmit, panggil `await productService.update(id, payload)`, lalu redirect ke `/menu` (atau `/menu/${id}`) dengan notifikasi sukses.
4. **Langkah 4 — Implementasikan Delete dengan Konfirmasi Tanpa Reload Browser**
   - Saat tombol **Delete** diklik di `MenuListPage` atau `MenuDetailPage`, buka `ConfirmDeleteModal` yang menyebutkan nama menu yang akan dihapus (mis. *"Hapus 'Fusion Hotdog' secara permanen?"*).
   - Jika dikonfirmasi, panggil `await productService.remove(id)`, lalu perbarui state `products` di memori dengan `.filter((p) => p.id !== id)` (atau redirect ke `/menu` jika dihapus dari halaman detail).

---

## Spesifikasi Komponen & Contoh Kode / UI

### Aturan Validasi Field `ProductForm`

| Field | Tipe Input | Tipe Payload JSON | Aturan Validasi |
| --- | --- | --- | --- |
| `name` | `text` | `string` | Wajib diisi, minimal `3` karakter |
| `price` | `number` | `number` | Wajib angka `> 0` (mis. `45000`) |
| `category` | `select` | `string` | Salah satu dari `burger`, `snack`, `hotdog`, `drink` |
| `stock` | `number` | `number` | Wajib bilangan bulat `>= 0` |
| `rating` | `number` (`step="0.1"`) | `number` | Rentang `1.0` sampai `5.0` |
| `image` | `url` / `text` | `string` | Wajib diisi (mendukung URL `https://...` atau `/img/...`) |
| `description` | `textarea` | `string` | Wajib diisi, minimal `10` karakter |

### Contoh Halaman `EditMenuPage.jsx`

```jsx
import { useEffect, useState } from "react";
import { useNavigate, useParams } from "react-router-dom";
import ProductForm from "../components/ProductForm";
import { productService } from "../services/product.service";

export default function EditMenuPage() {
  const { id } = useParams();
  const navigate = useNavigate();
  const [initialData, setInitialData] = useState(null);
  const [isLoading, setIsLoading] = useState(true);
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();
    productService
      .getById(id, controller.signal)
      .then((data) => setInitialData(data))
      .catch((err) => {
        if (err.name !== "AbortError") setError("Gagal memuat data menu untuk diedit.");
      })
      .finally(() => setIsLoading(false));
    return () => controller.abort();
  }, [id]);

  const handleUpdate = async (payload) => {
    setIsSubmitting(true);
    setError(null);
    try {
      await productService.update(id, payload);
      navigate("/menu", { state: { toast: `Menu "${payload.name}" berhasil diperbarui!` } });
    } catch (err) {
      setError(err.message || "Gagal menyimpan perubahan.");
    } finally {
      setIsSubmitting(false);
    }
  };

  if (isLoading) return <p className="py-10 text-center text-sm text-slate-500">Memuat form edit...</p>;
  if (error && !initialData) return <p className="text-sm text-rose-600">{error}</p>;

  return (
    <section className="mx-auto max-w-2xl space-y-4">
      <h1 className="text-2xl font-bold text-slate-900">Edit Menu ByteBurger</h1>
      {error ? <p className="rounded-lg bg-rose-50 p-3 text-sm text-rose-700">{error}</p> : null}
      <ProductForm
        initialValues={initialData}
        submitLabel="Simpan Perubahan"
        isSubmitting={isSubmitting}
        onSubmit={handleUpdate}
      />
    </section>
  );
}
```

### Aturan Perilaku UI

- **Preload Akurat di Edit Page:** Membuka `/menu/1/edit` langsung mengisi seluruh field input dengan data *Byte Classic Burger* yang tersimpan di `data.json`.
- **Proteksi Double-Click:** Selama request `POST` / `PUT` / `DELETE` sedang berlangsung, tombol terkait terkunci (`disabled`).
- **Persisten di `data.json`:** Setelah Create, Edit, atau Delete selesai, membuka file `data.json` atau me-refresh browser membuktikan perubahan benar-benar tersimpan di server `json-server`.

---

## Panduan Pengujian Mandiri

1. Buka `/menu/new`, tambahkan menu baru *"Cyber Truffle Burger"* seharga `65000` dengan stok `15`, lalu submit: pastikan kamu diarahkan ke `/menu`, kartu menu baru muncul, dan di dalam `data.json` field `price` serta `stock` tertulis sebagai **angka** (`65000`, bukan `"65000"`).
2. Klik tombol **Edit** pada menu yang baru dibuat, ubah harganya menjadi `68000`, simpan, dan verifikasi harga di halaman `/menu` langsung terbarui.
3. Klik tombol **Delete** pada menu uji coba tersebut: pastikan modal konfirmasi muncul lebih dulu (uji tombol *Batal* terlebih dahulu, baru klik *Ya, Hapus*), dan pastikan kartu langsung lenyap dari daftar tanpa refresh halaman.

---

## Checklist Pengumpulan

- [ ] Satu komponen `ProductForm` dipakai ulang untuk halaman `/menu/new` dan `/menu/:id/edit`.
- [ ] Nilai numerik (`price`, `stock`, `rating`) dikonversi menjadi tipe `number` yang valid sebelum dikirim ke API.
- [ ] Tombol submit & delete berstatus `disabled` selama request HTTP sedang berjalan.
- [ ] Aksi Delete menampilkan konfirmasi terlebih dahulu dan langsung memperbarui daftar UI tanpa reload halaman penuh.

---

[← Kembali ke Daftar Assignment](../README.md)
