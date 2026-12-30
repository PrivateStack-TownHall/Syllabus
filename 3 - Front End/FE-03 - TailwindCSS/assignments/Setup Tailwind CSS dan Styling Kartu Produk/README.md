# Assignment 1 - Setup Tailwind CSS dan Styling Kartu Produk

## Gambaran Tugas

Pada tugas ini, kamu akan mengonfigurasi **Tailwind CSS** pada proyek React Vite baru dan membangun komponen `ProductCard` modern yang menerapkan prinsip *utility-first*, hierarki tipografi jelas, rasio gambar konsisten, serta state interaktif tombol (`hover:`, `active:`, `focus-visible:`, dan `disabled:`).

Kamu akan merender minimal 4 kartu produk ke dalam halaman katalog sederhana untuk memastikan kartu tetap tampak proporsional baik ketika produk tersedia, sedang diskon, maupun ketika stoknya habis.

---

## Prasyarat & Struktur Folder

Inisialisasi proyek Vite React dan pasang Tailwind CSS dengan perintah berikut:

```bash
npm create vite@latest fe03-tailwind-cards -- --template react
cd fe03-tailwind-cards
npm install
npm install tailwindcss @tailwindcss/vite
npm run dev
```

Susun struktur folder di dalam `src/` seperti berikut:

```txt
src/
├── components/
│   └── ProductCard.jsx
├── data/
│   └── products.js
├── App.jsx
├── index.css
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Aktifkan Tailwind CSS di Vite**
   - Tambahkan plugin `tailwindcss()` dari `@tailwindcss/vite` ke dalam `vite.config.js` (atau konfigurasikan `tailwind.config.js` jika memakai Tailwind v3).
   - Buka `src/index.css`, hapus seluruh CSS bawaan Vite, lalu tulis `@import "tailwindcss";`. Pastikan `src/main.jsx` mengimpor `./index.css`.
2. **Langkah 2 — Siapkan Data Produk Statis**
   - Buat `src/data/products.js` berisi minimal **4 produk** dengan variasi: produk stok normal, produk dengan `discountPercent > 0`, produk berjudul panjang (2+ baris), dan produk dengan `stock: 0`.
3. **Langkah 3 — Bangun Komponen `ProductCard`**
   - Gunakan pembungkus `<article>` dengan class `group flex flex-col justify-between overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-sm transition hover:shadow-md`.
   - Tampilkan gambar dalam kontainer `aspect-video overflow-hidden bg-slate-100` memakai `object-cover` dan efek zoom halus `group-hover:scale-105`.
   - Pasang badge kategori di pojok kiri atas gambar serta judul dengan `line-clamp-2` agar tinggi teks terjaga.
   - Tampilkan harga dalam format Rupiah tebal, dan tambahkan tombol **Add to Cart** dengan variasi `hover:bg-indigo-700 active:scale-95 disabled:cursor-not-allowed disabled:bg-slate-300`.
4. **Langkah 4 — Rakit Halaman Katalog di `App.jsx`**
   - Tampilkan header halaman di dalam kontainer `max-w-6xl mx-auto px-4 py-10` pada latar `min-h-screen bg-slate-50`.
   - Render daftar `ProductCard` menggunakan `grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-4` beserta *toast/counter* sederhana di atas halaman saat tombol *Add to Cart* diklik.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Kontrak Props `ProductCard`

| Nama Prop | Tipe Data | Wajib | Default | Deskripsi |
| --- | --- | --- | --- | --- |
| `product` | `object` | Ya | - | Objek produk (`id`, `name`, `category`, `price`, `stock`, `rating`, `image`, `discountPercent`) |
| `onAddToCart` | `(product) => void` | Ya | - | Callback ketika tombol *Add to Cart* ditekan |

### Contoh Snippet Kartu & State Tombol

```jsx
export default function ProductCard({ product, onAddToCart }) {
  const isOutOfStock = product.stock === 0;

  return (
    <article className="group flex flex-col justify-between overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-sm transition hover:-translate-y-0.5 hover:shadow-md">
      <div>
        <div className="relative aspect-video overflow-hidden bg-slate-100">
          <img
            src={product.image}
            alt={product.name}
            className="h-full w-full object-cover transition duration-300 group-hover:scale-105"
          />
          <span className="absolute left-3 top-3 rounded-full bg-slate-900/80 px-2.5 py-1 text-xs font-medium text-white">
            {product.category}
          </span>
        </div>
        <div className="p-4">
          <h3 className="line-clamp-2 text-base font-semibold text-slate-900">{product.name}</h3>
          <p className="mt-1 text-xs text-slate-500">Rating ★ {product.rating} • Stok: {product.stock}</p>
        </div>
      </div>

      <div className="flex items-center justify-between border-t border-slate-100 p-4">
        <span className="text-base font-bold text-indigo-600">
          Rp {product.price.toLocaleString("id-ID")}
        </span>
        <button
          type="button"
          disabled={isOutOfStock}
          onClick={() => onAddToCart(product)}
          className="rounded-lg bg-indigo-600 px-3.5 py-2 text-xs font-semibold text-white transition hover:bg-indigo-700 active:scale-95 disabled:cursor-not-allowed disabled:bg-slate-300"
        >
          {isOutOfStock ? "Stok Habis" : "Add to Cart"}
        </button>
      </div>
    </article>
  );
}
```

### Aturan Perilaku UI

- **Kondisi Normal (Tersedia):** Gambar produk memiliki rasio `16:9` yang seragam, kursor di atas kartu memicu bayangan dan zoom gambar halus, tombol *Add to Cart* mengecil sedikit (`active:scale-95`) saat ditekan.
- **Kondisi Stok Habis (`stock === 0`):** Tombol otomatis nonaktif (`disabled`), berwarna abu-abu, tidak memicu `onAddToCart`, dan label berubah menjadi `"Stok Habis"`.
- **Kondisi Empty State:** Jika daftar produk kosong (`[]`), tampilkan kotak border putus-putus (`border-dashed`) bertuliskan `"Belum ada produk yang tersedia."` di tengah kontainer.
- **Kondisi Gambar Gagal Muat:** Elemen `<img />` memiliki latar `bg-slate-100` pada induknya dan atribut `alt` deskriptif sehingga layout kartu tidak runtuh.

---

## Panduan Pengujian Mandiri

1. Jalankan `npm run dev`, buka `http://localhost:5173`, dan periksa di tab **Elements** Chrome DevTools bahwa utility Tailwind terkompilasi menjadi deklarasi CSS aktif.
2. Arahkan kursor (*hover*) ke setiap kartu dan klik-tahan tombol **Add to Cart** untuk memverifikasi transisi `group-hover:scale-105` dan `active:scale-95`.
3. Coba klik kartu yang memiliki `stock: 0` dan pastikan angka indikator keranjang **tidak bertambah**.
4. Aktifkan **Device Toolbar** (`Ctrl+Shift+M`), geser lebar layar dari `375px` → `640px` → `1280px`, dan pastikan tombol di bagian bawah semua kartu tetap sejajar rata.

---

## Checklist Pengumpulan

- [ ] Tailwind CSS terpasang dengan benar tanpa menyisakan CSS boilerplate Vite yang berkonflik.
- [ ] Komponen `ProductCard` menampilkan gambar `aspect-video object-cover`, badge kategori, judul `line-clamp-2`, dan harga Rupiah.
- [ ] Tombol *Add to Cart* memiliki efek `hover:`, `active:scale-95`, serta penanganan state `disabled` saat `stock === 0`.
- [ ] Tidak ada interpolasi nama class Tailwind dinamis yang terpotong dan Console bersih dari warning React.

---

[← Kembali ke Daftar Assignment](../README.md)
