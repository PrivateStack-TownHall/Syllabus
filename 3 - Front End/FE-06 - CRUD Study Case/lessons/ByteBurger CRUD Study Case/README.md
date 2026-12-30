# ByteBurger CRUD Study Case — Digital Fast Food Ordering App

## Tujuan Pembelajaran

Setelah menyelesaikan studi kasus ini, kamu diharapkan mampu:

- Merancang dan membangun aplikasi Front End CRUD utuh (**ByteBurger — Digital Fast Food Ordering App**) dari nol dengan memadukan React Components, Tailwind CSS, Hooks, Axios, dan React Router DOM.
- Menjalankan mock REST API lokal menggunakan `json-server` di atas dataset `byte-burger-data.json` serta mengisolasi seluruh operasi HTTP ke dalam *service layer* (`product.service.js` & `order.service.js`).
- Membangun komponen `ProductForm` *controlled* yang dapat digunakan ulang (*reusable*) baik untuk halaman **Create** (`POST /products`) maupun halaman **Edit** (`PUT /products/:id`).
- Mengelola state keranjang belanja global (`CartContext` atau Redux Toolkit) lengkap dengan proteksi stok dan simulasi pembuatan pesanan (`POST /orders`).

---

## Gambaran & Alur Konsep

**ByteBurger** mensimulasikan pengalaman aplikasi pemesanan restoran cepat saji modern sekaligus panel pengelolaan menunya. Aplikasi terdiri dari **6 halaman terintegrasi** yang berkomunikasi dengan server REST `json-server` (`http://localhost:4000`) untuk data persisten produk/pesanan serta *Cart Store* terpusat agar angka badge keranjang di `Navbar` selalu sinkron dengan aksi di halaman mana pun.

```mermaid
flowchart LR
    PAGES["6 Halaman React Router (Home, Menu, Detail, Create, Edit, Cart)"] --> SVC["Axios Service Layer (product & order service)"]
    SVC -- "GET / POST / PUT / DELETE" --> API["json-server (:4000) byte-burger-data.json"]
    PAGES --> CART["Global Cart State (Context / Redux Toolkit)"]
    CART --> NAV["Navbar Cart Bubble Badge & Grand Total"]
```

---

## Pembahasan Materi Inti

### 1. Arsitektur 6 Halaman & Axios CRUD Service Layer

Langkah pertama dalam studi kasus CRUD adalah memisahkan tanggung jawab jaringan dari komponen tampilan. Dengan menyalin `resources/byte-burger-data.json` menjadi `data.json` di root proyek React lalu menjalankan `npx json-server --watch data.json --port 4000`, kamu langsung memperoleh REST API penuh untuk koleksi `/products`, `/orders`, `/cart`, dan `/users`.

```js
// src/services/product.service.js
import axios from "axios";

export const byteApi = axios.create({
  baseURL: import.meta.env.VITE_API_URL || "http://localhost:4000",
  timeout: 10000,
});

export const productService = {
  getAll: (params = {}, signal) =>
    byteApi.get("/products", { params, signal }).then((res) => res.data),
  getById: (id, signal) =>
    byteApi.get(`/products/${id}`, { signal }).then((res) => res.data),
  create: (payload) =>
    byteApi.post("/products", payload).then((res) => res.data),
  update: (id, payload) =>
    byteApi.put(`/products/${id}`, payload).then((res) => res.data),
  remove: (id) =>
    byteApi.delete(`/products/${id}`).then((res) => res.data),
};

export const orderService = {
  create: (orderPayload) =>
    byteApi.post("/orders", orderPayload).then((res) => res.data),
};
```

### 2. Controlled Reusable `ProductForm` untuk Create & Edit

Hindari menyalin kode form dua kali untuk halaman tambah dan halaman edit! Buat **satu komponen `ProductForm`** yang menerima props `initialValues`, `onSubmit`, dan `isSubmitting`.

Hal krusial pada *controlled form* di JavaScript: `e.target.value` dari `<input type="number">` selalu menghasilkan tipe `string`. Sebelum mengirim payload ke `json-server`, selalu konversi `price`, `stock`, dan `rating` menggunakan `Number(...)` agar kalkulasi harga dan perbandingan stok tetap akurat.

```jsx
const EMPTY_PRODUCT = {
  name: "",
  price: "",
  category: "burger",
  stock: "",
  rating: 4.8,
  image: "/img/burger1.jpg",
  description: "",
};
```

### 3. Sinkronisasi UI Setelah Mutasi Delete & State Keranjang Global

Saat pengguna menekan tombol **Delete** pada sebuah menu:
1. Selalu tampilkan konfirmasi terlebih dahulu (dialog modal atau `window.confirm`) agar pengguna tidak kehilangan data karena salah klik.
2. Setelah `await productService.remove(id)` sukses di server, segera perbarui state lokal dengan `setProducts((prev) => prev.filter((item) => item.id !== id))` (dan hapus item tersebut dari keranjang jika ada) sehingga kartu langsung hilang dari layar tanpa perlu `window.location.reload()`.

Untuk keranjang belanja (`CartContext`), simpan daftar item `{ productId, name, price, image, stock, qty }`. Saat `addItem` atau `updateQty` dipanggil, batasi agar `qty` tidak pernah melebihi `product.stock` dan hapus item apabila `qty <= 0`.

---

## Contoh Implementasi Lengkap

Berikut contoh komponen reusable `ProductForm.jsx` yang siap dipakai oleh halaman `CreateProductPage` (`/menu/new`) maupun `EditProductPage` (`/menu/:id/edit`):

```jsx
import { useEffect, useState } from "react";

const DEFAULT_VALUES = {
  name: "",
  price: "",
  category: "burger",
  stock: "",
  rating: "4.7",
  image: "https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=600",
  description: "",
};

export default function ProductForm({
  initialValues = DEFAULT_VALUES,
  submitLabel = "Simpan Menu",
  isSubmitting = false,
  onSubmit,
}) {
  const [form, setForm] = useState({ ...DEFAULT_VALUES, ...initialValues });
  const [validationError, setValidationError] = useState(null);

  useEffect(() => {
    if (initialValues) {
      setForm({ ...DEFAULT_VALUES, ...initialValues });
    }
  }, [initialValues]);

  const handleChange = (e) => {
    const { name, value } = e.target;
    setForm((prev) => ({ ...prev, [name]: value }));
  };

  const handleFormSubmit = async (e) => {
    e.preventDefault();
    const numericPrice = Number(form.price);
    const numericStock = Number(form.stock);

    if (form.name.trim().length < 3) {
      return setValidationError("Nama menu minimal 3 karakter.");
    }
    if (!Number.isFinite(numericPrice) || numericPrice <= 0) {
      return setValidationError("Harga menu harus berupa angka lebih dari 0.");
    }
    if (!Number.isInteger(numericStock) || numericStock < 0) {
      return setValidationError("Stok harus berupa bilangan bulat 0 atau lebih.");
    }

    setValidationError(null);
    await onSubmit({
      name: form.name.trim(),
      price: numericPrice,
      category: form.category,
      stock: numericStock,
      rating: Number(form.rating) || 4.5,
      image: form.image.trim() || "/img/burger1.jpg",
      description: form.description.trim(),
    });
  };

  return (
    <form onSubmit={handleFormSubmit} className="space-y-4 rounded-2xl border bg-white p-6 shadow-sm">
      {validationError ? (
        <p className="rounded-lg bg-rose-50 px-4 py-2.5 text-sm font-medium text-rose-700">
          {validationError}
        </p>
      ) : null}

      <div>
        <label htmlFor="name" className="block text-sm font-medium text-slate-700">Nama Menu</label>
        <input
          id="name"
          name="name"
          value={form.name}
          onChange={handleChange}
          required
          className="mt-1 w-full rounded-xl border border-slate-300 px-3.5 py-2 text-sm"
        />
      </div>

      <div className="grid grid-cols-1 gap-4 sm:grid-cols-3">
        <div>
          <label htmlFor="price" className="block text-sm font-medium text-slate-700">Harga (Rp)</label>
          <input
            id="price"
            name="price"
            type="number"
            min="1000"
            value={form.price}
            onChange={handleChange}
            required
            className="mt-1 w-full rounded-xl border border-slate-300 px-3.5 py-2 text-sm"
          />
        </div>
        <div>
          <label htmlFor="category" className="block text-sm font-medium text-slate-700">Kategori</label>
          <select
            id="category"
            name="category"
            value={form.category}
            onChange={handleChange}
            className="mt-1 w-full rounded-xl border border-slate-300 px-3.5 py-2 text-sm"
          >
            <option value="burger">Burger</option>
            <option value="snack">Snack</option>
            <option value="hotdog">Hotdog</option>
            <option value="drink">Drink</option>
          </select>
        </div>
        <div>
          <label htmlFor="stock" className="block text-sm font-medium text-slate-700">Stok</label>
          <input
            id="stock"
            name="stock"
            type="number"
            min="0"
            value={form.stock}
            onChange={handleChange}
            required
            className="mt-1 w-full rounded-xl border border-slate-300 px-3.5 py-2 text-sm"
          />
        </div>
      </div>

      <div>
        <label htmlFor="image" className="block text-sm font-medium text-slate-700">URL Gambar</label>
        <input
          id="image"
          name="image"
          value={form.image}
          onChange={handleChange}
          className="mt-1 w-full rounded-xl border border-slate-300 px-3.5 py-2 text-sm"
        />
      </div>

      <div>
        <label htmlFor="description" className="block text-sm font-medium text-slate-700">Deskripsi</label>
        <textarea
          id="description"
          name="description"
          rows={3}
          value={form.description}
          onChange={handleChange}
          className="mt-1 w-full rounded-xl border border-slate-300 px-3.5 py-2 text-sm"
        />
      </div>

      <button
        type="submit"
        disabled={isSubmitting}
        className="rounded-xl bg-amber-500 px-5 py-2.5 text-sm font-bold text-slate-950 hover:bg-amber-400 disabled:opacity-50"
      >
        {isSubmitting ? "Menyimpan..." : submitLabel}
      </button>
    </form>
  );
}
```

---

## Kesalahan Umum & Solusinya

- **Mengirim `price` dan `stock` sebagai string (`"45000"`):** Menyebabkan `total + item.price` melakukan penggabungan teks (`"045000"`) bukannya penjumlahan matematika. **Solusi:** Konversi dengan `Number(form.price)` dan `Number(form.stock)` saat submit.
- **Gambar lokal `/img/burger1.jpg` dari `byte-burger-data.json` tampak broken:** Starter JSON memiliki path relatif `/img/...`. **Solusi:** Pasang handler `onError={(e) => { e.currentTarget.src = FALLBACK_BURGER_IMG; }}` pada tag `<img />` agar setiap menu tetap tampil menggugah selera.
- **Double Submit saat jaringan lambat:** Pengguna menekan tombol *Simpan* atau *Checkout* berkali-kali sehingga tercipta 3 burger identik. **Solusi:** Kunci tombol dengan `disabled={isSubmitting}` selama Promise Axios belum selesai.
- **Port `json-server` mati atau berbeda port:** Aplikasi React gagal memuat `/products`. **Solusi:** Jalankan `json-server` di terminal terpisah pada port `4000` dan tampilkan pesan error informatif di UI jika server lokal belum dinyalakan.

---

## Checklist Pemahaman

- [ ] Saya dapat menyalakan mock REST API `json-server` menggunakan dataset `byte-burger-data.json` pada port `4000`.
- [ ] Saya mampu membangun ke-6 halaman ByteBurger (`/`, `/menu`, `/menu/:id`, `/menu/new`, `/menu/:id/edit`, `/cart`) dengan navigasi SPA utuh.
- [ ] Saya dapat menggunakan satu komponen `ProductForm` untuk operasi Create (`POST`) dan Edit (`PUT`) beserta Delete (`DELETE`) terkonfirmasi.
- [ ] Saya mampu mengelola keranjang belanja global yang memperbarui badge Navbar, membatasi kuantitas sesuai `stock`, dan mengirim `POST /orders`.

---

[← Kembali ke Daftar Lessons](../README.md)
