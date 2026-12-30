# Assignment 3 - Render Daftar Produk dengan Props dan Conditional UI

## Gambaran Tugas

Katalog e-commerce di dunia nyata selalu menghadapi variasi kondisi data: ada produk yang sedang diskon, ada yang stoknya tinggal sedikit, ada yang habis terjual, bahkan ada kondisi ketika daftar produk sedang kosong. Pada tugas ini, kamu akan membangun katalog produk statis yang merender seluruh variasi UI tersebut secara akurat menggunakan *conditional rendering* di React.

Fokus utama latihan ini adalah merancang komponen `ProductCard` yang bersih, menghitung harga diskon secara tepat, menghindari jebakan angka `0` nyasar akibat operator `&&`, serta menggunakan `key` berbasis ID produk.

---

## Prasyarat & Struktur Folder

Inisialisasi proyek Vite React baru untuk tugas katalog produk:

```bash
npm create vite@latest fe01-product-catalog -- --template react
cd fe01-product-catalog
npm install
npm run dev
```

Susun struktur folder di dalam `src/` seperti berikut:

```txt
src/
├── components/
│   ├── EmptyCatalog.jsx
│   ├── ProductCard.jsx
│   └── ProductList.jsx
├── data/
│   └── products.js
├── App.css
├── App.jsx
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan Dataset Minimal 8 Produk**
   - Buat `src/data/products.js` berisi minimal **8 objek produk** yang mencakup seluruh skenario pengujian:
     - Produk harga normal (`discountPercent: 0`, `stock: 15`)
     - Produk sedang diskon (`discountPercent: 20`, `stock: 10`)
     - Produk stok terbatas (`stock` bernilai antara `1` sampai `3`)
     - Produk habis terjual (`stock: 0`, baik yang berdiskon maupun`discountPercent: 0`)
2. **Langkah 2 — Buat Helper Format Rupiah & Komponen `ProductCard`**
   - Di dalam `src/components/ProductCard.jsx`, hitung `finalPrice = Math.round(price * (1 - discountPercent / 100))`.
   - Gunakan `discountPercent > 0 ? (...) : (...)` (bukan `{discountPercent && ...}`!) untuk merender harga coret + badge persentase diskon.
   - Tentukan status stok:
     - Jika `stock === 0`: tampilkan badge merah `"Stok Habis"` dan tombol `<button disabled>Stok Habis</button>`.
     - Jika `stock > 0 && stock <= 3`: tampilkan badge kuning `"Stok Terbatas (Sisa X)"` dan tombol aktif `"Tambah ke Keranjang"`.
     - Jika `stock > 3`: tampilkan informasi stok normal dan tombol aktif `"Tambah ke Keranjang"`.
3. **Langkah 3 — Buat Komponen `EmptyCatalog` & `ProductList`**
   - Buat `src/components/EmptyCatalog.jsx` untuk menampilkan ilustrasi/ikon sederhana dan pesan ketika array `products` kosong.
   - Buat `src/components/ProductList.jsx` yang menerima prop `products = []`. Jika `products.length === 0`, kembalikan `<EmptyCatalog />`; jika ada isi, render grid `ProductCard` dengan `key={product.id}`.
4. **Langkah 4 — Rakit di `App.jsx`**
   - Tampilkan header katalog beserta ringkasan jumlah total produk tersedia (`stock > 0`) dan hubungkan `products` ke `<ProductList products={products} />`.

---

## Spesifikasi Komponen & Contoh Data / UI

### Struktur Field Produk & Props `ProductCard`

| Field / Prop | Tipe Data | Contoh Nilai | Aturan UI Terkait |
| --- | --- | --- | --- |
| `id` | `string \| number` | `"prd-101"` | Dipakai sebagai `key` unik pada `.map()` di `ProductList` |
| `name` | `string` | `"Mechanical Keyboard K2"` | Ditampilkan sebagai judul utama kartu |
| `category` | `string` | `"Accessories"` | Ditampilkan sebagai label kategori di bagian atas kartu |
| `price` | `number` | `850000` | Harga asli dalam Rupiah |
| `discountPercent` | `number` | `0` atau `25` | Jika lebih besar dari `0`, tampilkan harga asli dicoret dan harga akhir |
| `stock` | `number` | `0`, `2`, `18` | Menentukan badge stok dan status `disabled` tombol beli |

### Contoh Data Produk (`src/data/products.js`)

```js
export const products = [
  {
    id: "prd-101",
    name: "Mechanical Keyboard Wireless 75%",
    category: "Peripherals",
    price: 950000,
    discountPercent: 20,
    stock: 12,
  },
  {
    id: "prd-102",
    name: "USB-C Hub Multiport 7-in-1",
    category: "Accessories",
    price: 350000,
    discountPercent: 0,
    stock: 2,
  },
  {
    id: "prd-103",
    name: "Monitor IPS 27 Inch 144Hz",
    category: "Display",
    price: 3200000,
    discountPercent: 15,
    stock: 0,
  },
  // Tambahkan minimal 5 produk lagi hingga berjumlah >= 8 item
];
```

### Aturan Perilaku UI

- **Bebas Angka `0` Nyasar:** Pada produk dengan `discountPercent: 0` atau `stock: 0`, **tidak boleh** ada karakter `0` liar tercetak di sebelah harga atau judul akibat ekspresi `{discountPercent && <span />}`.
- **Kondisi Stok Habis (`stock === 0`):** Kartu tetap tampil dengan gaya sedikit redup, menampilkan badge `"Stok Habis"`, dan tombol aksi berada dalam kondisi `disabled`.
- **Kondisi Empty State:** Ketika `<ProductList products={[]} />` dipanggil, halaman menampilkan pesan `"Belum ada produk di katalog saat ini"` tanpa error `.map()`.

---

## Panduan Pengujian Mandiri

1. Buka aplikasi di browser dan periksa kartu produk yang memiliki `discountPercent: 0`: pastikan hanya satu harga normal yang muncul dan **tidak ada angka `0`** menempel di layar.
2. Periksa kartu produk dengan `discountPercent > 0`: pastikan harga awal tampil tercoret (`<del>` atau `text-decoration: line-through`) dan perhitungan harga akhirnya benar.
3. Periksa kartu dengan `stock: 2` (muncul badge `"Stok Terbatas"`) dan kartu dengan `stock: 0` (muncul badge `"Stok Habis"` serta tombol tidak dapat diklik).
4. Ubah sementara prop di `App.jsx` menjadi `<ProductList products={[]} />` untuk memastikan komponen `EmptyCatalog` muncul rapi, lalu kembalikan ke `<ProductList products={products} />`.
5. Cek tab **Console** di Chrome DevTools untuk memastikan tidak ada warning `key` duplikat atau hilang.

---

## Checklist Pengumpulan

- [ ] Dataset `src/data/products.js` memiliki minimal 8 produk yang mencakup kondisi normal, diskon, stok terbatas (`1`–`3`), dan stok habis (`0`).
- [ ] Perhitungan harga akhir dan format mata uang Rupiah (`toLocaleString("id-ID")`) tampil akurat.
- [ ] Tidak ada angka `0` bocor ke UI pada kondisi `discountPercent === 0` atau `stock === 0`.
- [ ] Tombol beli otomatis `disabled` saat `stock === 0`.
- [ ] Komponen `ProductList` menggunakan `product.id` sebagai `key` dan menangani *empty state* saat array kosong.

---

[← Kembali ke Daftar Assignment](../README.md)
