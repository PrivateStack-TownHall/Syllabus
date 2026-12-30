# Assignment 2 - Halaman Menu List Filter Kategori dan Detail Produk

## Gambaran Tugas

Melanjutkan fondasi **ByteBurger** dari Assignment 1, kini kamu akan membangun pengalaman eksplorasi menu pelanggan: **Menu List Page** (`/menu`) untuk melihat seluruh 12+ menu dengan filter kategori dan pencarian nama, serta **Menu Detail Page** (`/menu/:id`) untuk melihat rincian lengkap satu menu.

Kedua halaman wajib menangani kondisi *loading skeleton*, *error + retry*, dan *empty state* hasil filter secara mulus.

---

## Prasyarat & Struktur Folder

Pastikan `json-server` tetap berjalan pada port `4000` di proyek `byte-burger-app`:

```bash
# Terminal 1
npx json-server@0.17.4 --watch data.json --port 4000

# Terminal 2
npm run dev
```

Tambahkan komponen dan halaman berikut ke struktur `src/`:

```txt
src/
├── components/
│   ├── CategoryTabs.jsx
│   ├── MenuCard.jsx
│   └── MenuImage.jsx
├── pages/
│   ├── HomePage.jsx
│   ├── MenuDetailPage.jsx
│   └── MenuListPage.jsx
└── services/
    └── product.service.js
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Bangun Halaman Daftar Menu (`/menu`)**
   - Ambil data produk melalui `productService.getAll()` di `MenuListPage.jsx`.
   - Sediakan **5 tab filter kategori**: `all` (*Semua*), `burger`, `snack`, `hotdog`, dan `drink` (disarankan disinkronkan ke `useSearchParams` agar filter bertahan saat kembali dari halaman Detail).
   - Tambahkan input pencarian untuk memfilter menu berdasarkan kecocokan `name` (*case-insensitive*).
2. **Langkah 2 — Lengkapi Kartu `MenuCard` dengan Tombol Aksi**
   - Tampilkan gambar (`MenuImage`), badge `category`, `rating` bintang, `name`, `price` dalam format `Rp ...`, serta indikator sisa `stock`.
   - Sediakan tombol aksi pada kartu: **Detail** (``<Link to={`/menu/${product.id}`}>``), **Edit** (``<Link to={`/menu/${product.id}/edit`}>``), **Delete** (callback `onDelete`), dan **Add to Cart** (disabled jika `stock === 0`).
3. **Langkah 3 — Bangun Halaman Detail Menu (`/menu/:id`)**
   - Gunakan `useParams()` untuk membaca `id` dan panggil `productService.getById(id, controller.signal)`.
   - Tampilkan gambar ukuran besar, nama menu, badge kategori, rating `★`, sisa stok, deskripsi lengkap, harga Rupiah, kontrol pemilih kuantitas awal (`1` s/d `stock`), tombol **Add to Cart**, tombol **Edit Menu**, serta tombol **← Kembali ke Menu**.
4. **Langkah 4 — Tangani 404 Produk & Empty Search State**
   - Jika pengguna membuka `/menu/999` yang tidak ditemukan di `json-server`, tampilkan kotak *Menu Tidak Ditemukan* dengan tautan kembali ke `/menu`.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Daftar Kategori Sesuai `byte-burger-data.json`

| Nilai `category` | Label Tab UI | Jumlah Item Awal di `data.json` |
| --- | --- | --- |
| `"all"` | Semua Menu (`12`) | 12 produk |
| `"burger"` | Burgers | 4 produk (*Byte Classic*, *AI Cheese*, *Binary Beef*, *Mega Chicken*) |
| `"snack"` | Snacks | 4 produk (*Quantum Fries*, *Neural Nuggets*, *Crispy Onion Rings*, *Cheese Loaded Fries*) |
| `"hotdog"` | Hotdogs | 1 produk (*Fusion Hotdog*) |
| `"drink"` | Drinks | 3 produk (*Quantum Soda*, *Zero Sugar Tea*, *Meta Milkshake*) |

### Contoh Snippet Filter Kombinasi di `MenuListPage.jsx`

```jsx
const filteredProducts = useMemo(() => {
  return products.filter((item) => {
    const matchCategory = activeCategory === "all" || item.category === activeCategory;
    const matchSearch = item.name.toLowerCase().includes(searchQuery.trim().toLowerCase());
    return matchCategory && matchSearch;
  });
}, [products, activeCategory, searchQuery]);
```

### Aturan Perilaku UI

- **Kondisi Loading:** Menampilkan skeleton kartu beranimasi `animate-pulse` selama data diambil dari `localhost:4000`.
- **Kondisi Empty Filter:** Jika kata kunci pencarian tidak cocok dengan menu mana pun pada kategori terpilih, tampilkan pesan `"Menu tidak ditemukan"` beserta tombol **Reset Filter**.
- **Kondisi Stok Habis:** Jika sebuah menu memiliki `stock === 0`, tampilkan label merah `"Sold Out"` dan kunci tombol **Add to Cart** menjadi `disabled`.

---

## Panduan Pengujian Mandiri

1. Buka `http://localhost:5173/menu` dan pastikan ke-12 produk dari `data.json` tampil rapi dalam grid responsif (`1` kolom di HP, `2` di tablet, `3–4` di desktop).
2. Klik masing-masing tab kategori (`Burger`, `Snack`, `Hotdog`, `Drink`) dan ketik `"Cheese"` pada kotak pencarian: pastikan daftar menyempit secara akurat (*AI Cheese Burger* & *Cheese Loaded Fries* saat kategori *Semua*).
3. Klik tombol **Detail** pada salah satu kartu untuk berpindah ke `/menu/:id`, verifikasi seluruh atribut (`name`, `price`, `category`, `stock`, `rating`, `description`) tampil lengkap, lalu uji akses langsung ke `/menu/999` untuk memastikan halaman *Menu Tidak Ditemukan* tampil aman.

---

## Checklist Pengumpulan

- [ ] Halaman `/menu` merender seluruh produk dari `GET /products` dalam grid responsif.
- [ ] Filter kategori (`all`, `burger`, `snack`, `hotdog`, `drink`) dan pencarian `name` dapat dikombinasikan dengan tombol *Reset Filter*.
- [ ] Setiap kartu memiliki tombol **Detail**, **Edit**, **Delete**, dan **Add to Cart**.
- [ ] Halaman `/menu/:id` menampilkan informasi lengkap produk dan menangani kondisi loading, error, serta ID `404` tidak ditemukan.

---

[← Kembali ke Daftar Assignment](../README.md)
