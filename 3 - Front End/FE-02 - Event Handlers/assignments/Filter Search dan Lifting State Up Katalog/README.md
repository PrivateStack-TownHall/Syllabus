# Assignment 4 - Filter Search dan Lifting State Up Katalog

## Gambaran Tugas

Pada aplikasi React modular, sering kali dua atau lebih komponen *sibling* (sejajar) membutuhkan akses ke state yang sama — misalnya komponen `FilterToolbar` mengubah kata kunci pencarian, `ProductGrid` menampilkan hasil produknya, dan `WishlistSummary` merangkum produk mana saja yang ditandai favorit (❤️).

Pada tugas ini, kamu akan menerapkan pola arsitektur **Lifting State Up**: mengangkat seluruh state bersama ke komponen induk `CatalogPage`, lalu menurunkan nilai state dan callback pengubahnya ke komponen-komponen anak secara terstruktur dan sinkron.

---

## Prasyarat & Struktur Folder

Inisialisasi proyek Vite React baru:

```bash
npm create vite@latest fe02-lifting-state-catalog -- --template react
cd fe02-lifting-state-catalog
npm install
npm run dev
```

Susun struktur folder di dalam `src/` minimal menjadi komponen-komponen berikut:

```txt
src/
├── components/
│   ├── CatalogPage.jsx
│   ├── FilterToolbar.jsx
│   ├── ProductCard.jsx
│   ├── ProductGrid.jsx
│   └── WishlistSummary.jsx
├── data/
│   └── catalogProducts.js
├── App.css
├── App.jsx
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan Dataset Katalog (`catalogProducts.js`)**
   - Buat minimal **8 produk** dengan properti `id`, `name`, `category` (minimal 3 kategori, mis. `"Laptop"`, `"Audio"`, `"Accessory"`), `price`, dan `rating`.
2. **Langkah 2 — Kelola State Terpusat di `CatalogPage.jsx`**
   - Simpan 4 state utama di `CatalogPage`:
     - `search` (`""`)
     - `category` (`"ALL"`)
     - `sortBy` (`"default"` | `"price-asc"` | `"price-desc"`)
     - `wishlistIds` (`[]` — array berisi `id` produk yang difavoritkan)
   - Buat fungsi `handleToggleWishlist(productId)` yang menghapus `productId` jika sudah ada di `wishlistIds`, atau menambahkannya jika belum ada.
   - Buat fungsi `handleResetFilters()` untuk mengembalikan `search`, `category`, dan `sortBy` ke nilai awal.
3. **Langkah 3 — Turunkan Data & Handler ke `FilterToolbar` dan `ProductGrid`**
   - Di `CatalogPage`, hitung `visibleProducts` secara berurutan: filter berdasarkan `category`, filter berdasarkan `search` (case-insensitive menggunakan `.toLowerCase()`), lalu urutkan pada **salinan array baru** (`[...filtered].sort(...)`) sesuai `sortBy`.
   - Kirim nilai filter dan handler perubahannya ke `FilterToolbar`.
   - Kirim `visibleProducts`, `wishlistIds`, dan `onToggleWishlist` ke `ProductGrid` → `ProductCard`.
4. **Langkah 4 — Sinkronkan Panel `WishlistSummary`**
   - Turunkan `wishlistItems = products.filter((p) => wishlistIds.includes(p.id))` ke `WishlistSummary`, lengkap dengan total estimasi harga item favorit dan tombol hapus item dari wishlist.

---

## Spesifikasi Komponen & Contoh Data / UI

### Pembagian Tanggung Jawab Komponen

| Komponen | Peran Utama | Props yang Diterima |
| --- | --- | --- |
| `CatalogPage` | Parent pemegang *single source of truth* state & perhitungan *derived list* | - |
| `FilterToolbar` | Kontrol input pencarian, dropdown kategori, dropdown urutan harga, tombol reset | `search`, `onSearchChange`, `category`, `onCategoryChange`, `sortBy`, `onSortChange`, `onReset` |
| `ProductGrid` | Merender grid `ProductCard` atau *empty state* hasil pencarian | `products`, `wishlistIds`, `onToggleWishlist`, `onResetFilters` |
| `ProductCard` | Menampilkan info produk & tombol toggle Wishlist (❤️ Aktif / 🤍 Nonaktif) | `product`, `isWishlisted`, `onToggleWishlist` |
| `WishlistSummary` | Panel samping/atas berisi jumlah, daftar nama item favorit, total harga, & tombol hapus | `items`, `onRemoveWishlist`, `onClearWishlist` |

### Contoh Perhitungan Filter + Sort Tanpa Mutasi (`CatalogPage.jsx`)

```jsx
const visibleProducts = [...catalogProducts]
  .filter((item) => (category === "ALL" ? true : item.category === category))
  .filter((item) => item.name.toLowerCase().includes(search.trim().toLowerCase()))
  .sort((a, b) => {
    if (sortBy === "price-asc") return a.price - b.price;
    if (sortBy === "price-desc") return b.price - a.price;
    return 0;
  });

function handleToggleWishlist(id) {
  setWishlistIds((prev) =>
    prev.includes(id) ? prev.filter((itemId) => itemId !== id) : [...prev, id],
  );
}
```

### Aturan Perilaku UI

- **Sinkronisasi Dua Arah Wishlist:** Mengklik tombol ❤️ pada `ProductCard` seketika menambah item ke `WishlistSummary`; sebaliknya mengklik tombol `"Hapus"` di `WishlistSummary` seketika mengembalikan ikon di `ProductCard` menjadi belum difavoritkan.
- **Wishlist Tetap Utuh Saat Difilter:** Meskipun pengguna sedang memfilter kategori `"Audio"`, item kategori `"Laptop"` yang sebelumnya sudah masuk wishlist **tetap tercatat** di dalam `WishlistSummary`.
- **Empty State Pencarian:** Jika kombinasi `search` dan `category` menghasilkan 0 produk, tampilkan pesan `"Produk tidak ditemukan"` disertai tombol `"Reset Filter"`.

---

## Panduan Pengujian Mandiri

1. Ketik kata kunci pencarian (dengan huruf besar/kecil acak) di `FilterToolbar`: pastikan `ProductGrid` langsung menyaring produk secara *case-insensitive*.
2. Ganti pengurutan ke *Harga Termurah* lalu *Harga Termahal*, kemudian kembalikan ke *Default*: pastikan urutan kembali normal karena `.sort()` dilakukan pada salinan array (`[...array]`), bukan memutasi data asli.
3. Tandai 3 produk dari kategori berbeda ke Wishlist: pastikan `WishlistSummary` menampilkan 3 item beserta total harganya.
4. Hapus 1 item langsung dari tombol hapus di `WishlistSummary`: pastikan status tombol favorit pada kartu produk yang bersangkutan di `ProductGrid` ikut mati seketika.

---

## Checklist Pengumpulan

- [ ] Terdiri dari minimal 5 komponen terpisah (`CatalogPage`, `FilterToolbar`, `ProductGrid`, `ProductCard`, `WishlistSummary`).
- [ ] Seluruh state bersama (`search`, `category`, `sortBy`, `wishlistIds`) berada di `CatalogPage` (*Lifting State Up*).
- [ ] Pengurutan `.sort()` tidak memutasi array asli (`[...arr].sort(...)`).
- [ ] Status Wishlist sinkron secara real-time antara `ProductCard` dan `WishlistSummary`.
- [ ] Tersedia tombol *Reset Filter* dan penanganan *empty state* saat hasil pencarian kosong.

---

[← Kembali ke Daftar Assignment](../README.md)
