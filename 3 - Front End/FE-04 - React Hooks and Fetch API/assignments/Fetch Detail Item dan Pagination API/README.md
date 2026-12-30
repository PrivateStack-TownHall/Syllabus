# Assignment 3 - Fetch Detail Item dan Pagination API

## Gambaran Tugas

Aplikasi dunia nyata jarang memuat ribuan baris data sekaligus dalam satu request. Sebagai gantinya, frontend meminta data per halaman (*server-side pagination*) menggunakan parameter `limit` dan `skip` (atau `page`), lalu mengambil detail lengkap sebuah item (`/products/:id`) hanya ketika pengguna mengklik item tersebut.

Pada tugas ini, kamu akan membangun katalog produk ber-navigasi halaman (**Previous / Next** + indikator `Page X of Y`) yang terintegrasi dengan **Panel / Modal Detail Produk** independen lengkap dengan loading dan error state-nya sendiri.

---

## Prasyarat & Struktur Folder

Inisialisasi proyek Vite React + Tailwind CSS:

```bash
npm create vite@latest fe04-pagination-detail -- --template react
cd fe04-pagination-detail
npm install tailwindcss @tailwindcss/vite
npm run dev
```

Susun struktur folder di dalam `src/` seperti berikut:

```txt
src/
├── components/
│   ├── PaginationBar.jsx
│   ├── ProductDetailPanel.jsx
│   └── ProductListCard.jsx
├── App.jsx
├── index.css
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Hitung Parameter Server-Side Pagination**
   - Tetapkan konstanta `LIMIT = 6` dan state `page` (dimulai dari `1`) serta `totalItems` (`0`).
   - Hitung `const skip = (page - 1) * LIMIT` dan `const totalPages = Math.max(1, Math.ceil(totalItems / LIMIT))`.
   - Di dalam `useEffect(..., [page])`, ambil daftar produk dari `https://dummyjson.com/products?limit=${LIMIT}&skip=${skip}` menggunakan `AbortController`.
2. **Langkah 2 — Bangun Komponen `PaginationBar`**
   - Tampilkan tombol **Previous**, label `Page ${page} of ${totalPages}` (beserta info total item), dan tombol **Next**.
   - Nonaktifkan (`disabled`) tombol **Previous** saat `page === 1` atau `isLoading === true`, dan nonaktifkan tombol **Next** saat `page >= totalPages` atau `isLoading === true`.
3. **Langkah 3 — Bangun Fetch Detail Independen di `ProductDetailPanel`**
   - Simpan `selectedId` (`null` secara awal) di `App.jsx`. Saat user mengklik kartu produk, set `setSelectedId(product.id)`.
   - Di dalam `ProductDetailPanel`, jalankan `useEffect(..., [productId])` yang memanggil `https://dummyjson.com/products/${productId}` hanya jika `productId` tidak `null`.
   - Kelola `detailData`, `isDetailLoading`, dan `detailError` secara terpisah dari state list utama agar halaman daftar tidak berkedip hilang saat user berganti pilihan produk!
4. **Langkah 4 — Tampilkan Layout Master-Detail Responsif**
   - Tampilkan grid produk + `PaginationBar` di kolom kiri (`lg:col-span-2`) dan `ProductDetailPanel` di kolom kanan (`lg:col-span-1`) atau sebagai modal overlay di layar mobile, lengkap dengan galeri thumbnail, deskripsi lengkap, brand, stok, rating, dan tombol **Tutup Detail**.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Kontrak Props `PaginationBar` & `ProductDetailPanel`

| Komponen | Props Utama | Deskripsi |
| --- | --- | --- |
| `PaginationBar` | `page`, `totalPages`, `isLoading`, `onPrev`, `onNext` | Mengontrol perpindahan halaman dengan proteksi batas halaman |
| `ProductDetailPanel` | `productId`, `onClose` | Mengambil & merender detail `/products/:id` saat `productId` aktif |

### Contoh Kalkulasi & Kontrol Pagination

```jsx
const LIMIT = 6;

export function PaginationBar({ page, totalPages, totalItems, isLoading, onPrev, onNext }) {
  return (
    <div className="flex flex-col items-center justify-between gap-3 rounded-xl border border-slate-200 bg-white px-4 py-3 sm:flex-row">
      <p className="text-xs text-slate-500">
        Total <strong className="text-slate-800">{totalItems}</strong> produk ditemukan
      </p>
      <div className="flex items-center gap-3">
        <button
          type="button"
          onClick={onPrev}
          disabled={page <= 1 || isLoading}
          className="rounded-lg border border-slate-300 px-3.5 py-1.5 text-sm font-medium text-slate-700 hover:bg-slate-50 disabled:cursor-not-allowed disabled:opacity-40"
        >
          ← Previous
        </button>
        <span className="text-sm font-semibold text-slate-800">
          Page {page} of {totalPages}
        </span>
        <button
          type="button"
          onClick={onNext}
          disabled={page >= totalPages || isLoading}
          className="rounded-lg border border-slate-300 px-3.5 py-1.5 text-sm font-medium text-slate-700 hover:bg-slate-50 disabled:cursor-not-allowed disabled:opacity-40"
        >
          Next →
        </button>
      </div>
    </div>
  );
}
```

### Aturan Perilaku UI

- **Belum Ada Item Dipilih (`selectedId === null`):** Panel detail menampilkan placeholder ramah `"Klik salah satu produk di daftar untuk melihat spesifikasi lengkapnya."`.
- **Isolasi Loading State:** Ketika user mengklik produk A lalu produk B, hanya area `ProductDetailPanel` yang menampilkan skeleton loading detail; daftar 6 kartu di kiri tetap stabil.
- **Batas Pagination Aman:** Tombol **Previous** tidak pernah membiarkan `page < 1`, dan tombol **Next** terkunci tepat saat `page === totalPages`.

---

## Panduan Pengujian Mandiri

1. Saat halaman pertama kali terbuka (`Page 1`), pastikan tombol **Previous** berstatus `disabled` dan tab Network memanggil `products?limit=6&skip=0`.
2. Klik **Next** beberapa kali dan amati tab Network: nilai `skip` harus bertambah kelipatan 6 (`skip=6`, `skip=12`, dst.). Lompat ke halaman terakhir (atau batasi sementara untuk uji cepat) guna memastikan tombol **Next** ikut `disabled` di `page === totalPages`.
3. Klik salah satu kartu produk, lalu klik kartu produk lain dengan cepat di jaringan *Fast 3G*: pastikan request detail produk sebelumnya dibatalkan (`canceled`) dan panel detail menampilkan produk yang terakhir diklik.

---

## Checklist Pengumpulan

- [ ] Daftar produk mengambil data per halaman menggunakan `limit=6` dan `skip=(page - 1) * 6`.
- [ ] Komponen `PaginationBar` menampilkan `Page X of Y` dengan tombol *Previous* disabled di halaman 1 dan *Next* disabled di halaman terakhir.
- [ ] Klik pada item memicu fetch detail `/products/:id` dengan loading & error state terpisah di panel/modal detail.
- [ ] Kedua `useEffect` (list & detail) telah dilengkapi cleanup `AbortController`.

---

[← Kembali ke Daftar Assignment](../README.md)
