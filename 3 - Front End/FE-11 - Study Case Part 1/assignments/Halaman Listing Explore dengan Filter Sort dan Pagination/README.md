# Assignment 3 - Halaman Listing Explore dengan Filter Sort dan Pagination

## Gambaran Tugas

Inti dari pengalaman Traveler di **Medieval AirBnB** adalah menjelajahi penginapan impian di berbagai penjuru kerajaan — mulai dari *Royal Castle* berkapasitas besar hingga *Mage Tower* terpencil.

Pada tugas ketiga ini, kamu akan membangun halaman **Listing Explore** (`/listings`) menggunakan perpaduan **TanStack Query** dan `useSearchParams()` yang mendukung pencarian kata kunci, multi-filter (kategori, rentang harga min/max, kapasitas tamu, lokasi, dan status tersedia), pengurutan (*sorting*), serta *pagination* yang seluruhnya tersimpan di URL.

---

## Prasyarat & Struktur Folder

Susun modul fitur eksplorasi properti di dalam `src/features/listings/`:

```txt
src/features/listings/
├── components/
│   ├── ListingCard.jsx
│   ├── ListingCardSkeleton.jsx
│   ├── ListingFiltersBar.jsx
│   └── ListingPagination.jsx
├── hooks/
│   └── useListingsExplorer.js
├── pages/
│   └── ListingsExplorePage.jsx
└── services/
    └── listing.service.js
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Bangun Hook `useListingsExplorer` (`useSearchParams` + `useQuery`)**
   - Baca parameter `search`, `category`, `location`, `minPrice`, `maxPrice`, `guests`, `availableOnly`, `sortBy` (`popular`, `price_asc`, `price_desc`, `rating_desc`), dan `page` langsung dari URL.
   - Setiap perubahan filter atau sorting wajib me-reset `page` ke `1`.
   - Gunakan `useQuery` dengan `queryKey: ["listings", filters]` dan `placeholderData: keepPreviousData` agar pergantian halaman terasa mulus.
2. **Langkah 2 — Rancang `ListingFiltersBar` Responsif**
   - Sediakan search bar ber-debounce `400ms`, tab/pill ke-5 kategori (*All*, *Castle*, *Wooden Hut*, *Mage Tower*, *War Tent*, *Arena*), input rentang harga minimum & maksimum, jumlah tamu (`guests`), lokasi, checkbox *Hanya yang Tersedia*, serta dropdown **Sort By**.
   - Di layar mobile, bungkus filter lanjutan (harga, lokasi, kapasitas) ke dalam panel *collapsible* atau drawer agar tidak memenuhi layar atas ponsel.
3. **Langkah 3 — Bangun Komponen `ListingCard` Informatif**
   - Setiap kartu wajib menampilkan gambar utama (`MedievalImage` rasio `aspect-[4/3]`), badge `category`, lokasi kerajaan, rating `★`, kapasitas maksimum tamu, judul properti, serta **harga per malam** (mis. `120 Gold / malam` atau `Rp ...`) dan membungkus navigasi ke `/listings/${listing.id}`.
4. **Langkah 4 — Lengkapi 4 State Tampilan & Pagination**
   - Sediakan **Loading Skeleton Grid** (minimal 6 kartu kerangka), **Error Banner + tombol Retry (`refetch()`)**, **Empty State + tombol Reset Filter**, serta komponen `ListingPagination`.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Kontrak Query Parameters `/listings`

| Query Param | Contoh Nilai | Fungsi pada Katalog |
| --- | --- | --- |
| `search` | `"eldoria"` | Mencari berdasarkan judul atau deskripsi properti |
| `category` | `"Mage Tower"` | Memfilter salah satu dari 5 kategori Medieval |
| `minPrice` / `maxPrice` | `100` / `500` | Batas bawah & batas atas harga sewa per malam |
| `guests` | `4` | Hanya menampilkan properti dengan `capacity >= guests` |
| `location` | `"Northrealm"` | Memfilter wilayah/kerajaan lokasi properti |
| `sortBy` | `"price_asc"` | `popular` | `price_asc` | `price_desc` | `rating_desc` |
| `page` | `2` | Nomor halaman aktif pada pagination |

### Contoh Komponen `ListingCard.jsx`

```jsx
import { Link } from "react-router-dom";
import { MapPin, Star, Users } from "lucide-react";
import MedievalImage from "@/components/MedievalImage";
import { Badge } from "@/components/ui/badge";

export default function ListingCard({ listing }) {
  return (
    <Link
      to={`/listings/${listing.id}`}
      className="group flex flex-col justify-between overflow-hidden rounded-2xl border border-stone-200 bg-white shadow-sm transition hover:-translate-y-0.5 hover:shadow-md"
    >
      <div>
        <div className="relative aspect-[4/3] overflow-hidden bg-stone-100">
          <MedievalImage
            src={listing.thumbnail || listing.images?.[0]?.url}
            alt={listing.title}
            className="h-full w-full object-cover transition duration-300 group-hover:scale-105"
          />
          <Badge className="absolute left-3 top-3 bg-stone-900/85 text-amber-300">
            {listing.category}
          </Badge>
        </div>

        <div className="p-4">
          <div className="flex items-center justify-between text-xs text-stone-500">
            <span className="flex items-center gap-1 truncate">
              <MapPin className="h-3.5 w-3.5 shrink-0 text-amber-600" />
              {listing.location}
            </span>
            <span className="flex items-center gap-1 font-semibold text-stone-800">
              <Star className="h-3.5 w-3.5 fill-amber-400 text-amber-500" />
              {Number(listing.rating || 4.8).toFixed(1)}
            </span>
          </div>
          <h3 className="mt-1.5 line-clamp-1 font-serif text-base font-bold text-stone-900">
            {listing.title}
          </h3>
          <p className="mt-1 flex items-center gap-1 text-xs text-stone-500">
            <Users className="h-3.5 w-3.5" /> Maks. {listing.capacity} tamu
          </p>
        </div>
      </div>

      <div className="flex items-baseline justify-between border-t border-stone-100 px-4 py-3">
        <div>
          <span className="text-base font-extrabold text-amber-700">
            Rp {Number(listing.pricePerNight).toLocaleString("id-ID")}
          </span>
          <span className="text-xs text-stone-500"> / malam</span>
        </div>
        <span className="text-xs font-semibold text-amber-700 group-hover:underline">
          Lihat Detail →
        </span>
      </div>
    </Link>
  );
}
```

### Aturan Perilaku UI

- **Kombinasi Multi-Filter:** Pengguna dapat memilih kategori `Castle`, mengisi `guests=6`, mengurutkan `Harga Termurah`, lalu berpindah ke `page=2` — semua parameter tersebut berpadu di URL dan dapat di-bookmark.
- **Validasi Rentang Harga:** Jika pengguna memasukkan `minPrice` lebih besar daripada `maxPrice`, tampilkan pesan peringatan kecil di bawah filter harga dan tahan pengiriman parameter yang terbalik.

---

## Panduan Pengujian Mandiri

1. Buka `/listings`, aktifkan kategori `Castle`, atur urutan ke **Harga Termurah**, dan ketik kata kunci pencarian: periksa bahwa address bar memuat seluruh query parameter tersebut secara rapi.
2. Salin URL hasil filter dari langkah 1 dan buka di tab browser baru: pastikan kontrol input filter, urutan kartu, dan hasil yang dirender sama persis.
3. Masukkan filter harga sangat sempit (mis. `maxPrice=1`) hingga hasil kosong: pastikan komponen **Empty State** muncul lengkap dengan tombol **Reset Semua Filter** yang langsung mengembalikan seluruh katalog saat diklik.

---

## Checklist Pengumpulan

- [ ] Halaman `/listings` mengambil data melalui **TanStack Query** dengan `queryKey` yang menyertakan seluruh objek filter.
- [ ] Search, filter kategori (5 kategori Medieval), harga min/max, kapasitas tamu, lokasi, sorting, dan pagination tersinkronisasi penuh dengan `useSearchParams`.
- [ ] Tersedia tampilan **Loading Skeleton**, **Error + Retry**, dan **Empty State + Reset Filter**.
- [ ] Setiap `ListingCard` menampilkan foto utama, judul, kategori, lokasi, kapasitas, rating, dan harga per malam secara responsif.

---

[← Kembali ke Daftar Assignment](../README.md)
