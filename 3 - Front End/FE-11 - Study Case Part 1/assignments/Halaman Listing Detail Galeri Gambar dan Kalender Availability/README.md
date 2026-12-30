# Assignment 4 - Halaman Listing Detail Galeri Gambar dan Kalender Availability

## Gambaran Tugas

Penutup **Part 1 (`FE-11`)** adalah halaman konversi terpenting bagi seorang Traveler: **Listing Detail Page** (`/listings/:id`). Di halaman ini, Traveler mengamati foto-foto sudut kastel melalui galeri gambar, memeriksa profil **Lord / Host** pemilik properti, mengecek kalender tanggal mana saja yang masih tersedia (`available`) maupun sudah terpesan/diblokir (`reserved` / `blocked`), melihat estimasi biaya otomatis, lalu memasukkan rencana menginap ke keranjang (`POST /cart/items`).

---

## Prasyarat & Struktur Folder

Tambahkan komponen halaman detail dan widget reservasi ke dalam `src/features/listings/`:

```txt
src/features/listings/
├── components/
│   ├── AvailabilityCalendar.jsx
│   ├── BookingWidget.jsx
│   ├── HostInfoCard.jsx
│   └── ListingImageGallery.jsx
├── hooks/
│   └── useListingDetail.js
├── pages/
│   └── ListingDetailPage.jsx
└── utils/
    └── bookingDate.js
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Fetch Detail Properti dengan `useListingDetail(id)`**
   - Baca `id` dari `useParams()` dan gunakan `useQuery({ queryKey: ["listings", id], queryFn: () => listingService.getById(id), enabled: Boolean(id) })`.
   - Tangani tampilan skeleton saat memuat, serta halaman *Properti Tidak Ditemukan* apabila ID listing tidak valid (`404`).
2. **Langkah 2 — Bangun `ListingImageGallery` / Carousel & Info Lord/Host**
   - Tampilkan foto utama berukuran besar disertai deretan thumbnail `ListingImages` (klik thumbnail atau tombol panah kiri/kanan mengganti foto aktif, lengkap dengan indikator `Foto 1 / N`).
   - Tampilkan judul, badge kategori, lokasi, rating, kapasitas maksimum tamu, deskripsi lengkap properti, serta kartu **Host / Lord** (`avatar`, `medievalTitle`, `displayName`).
3. **Langkah 3 — Bangun Visualisasi `AvailabilityCalendar`**
   - Tampilkan daftar/kalender tanggal ketersediaan dengan pembeda warna yang jelas antara tanggal **Available** (dapat dipilih), **Reserved** (sudah dipesan Traveler lain — terkunci/dicoret), dan **Blocked** (ditutup oleh Host — terkunci).
4. **Langkah 4 — Bangun `BookingWidget` Ber-validasi Zod & Mutasi `POST /cart/items`**
   - Gunakan **React Hook Form + Zod** untuk input `startDate`, `endDate`, dan `qty` tamu:
     - Validasi `startDate` tidak boleh di masa lalu, `endDate > startDate` (minimal 1 malam), `qty >= 1 && qty <= listing.capacity`, dan rentang tanggal **tidak boleh melintasi** tanggal berstatus `reserved` atau `blocked`.
   - Tampilkan kalkulasi real-time: `jumlahMalam × pricePerNight` menggunakan `watch(["startDate", "endDate"])`.
   - Saat tombol **Add to Cart** diklik:
     - Jika belum login, arahkan ke ``navigate("/login", { state: { from: `/listings/${id}` } })``.
     - Jika sudah login, jalankan `useMutation` ke `POST /cart/items`, invalidate `["cart"]` agar angka badge keranjang di `Navbar` bertambah, dan tampilkan notifikasi sukses dengan tombol pintas menuju `/cart`.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Aturan Validasi `BookingWidget`

| Kondisi Input | Status Validasi | Respon Antarmuka |
| --- | --- | --- |
| `endDate <= startDate` | Tidak Valid | Pesan error Zod: *"Check-out minimal 1 malam setelah check-in"* |
| `qty > listing.capacity` | Tidak Valid | Pesan error Zod: *"Melebihi kapasitas maksimum properti"* |
| Rentang mencakup tanggal `reserved` / `blocked` | Tidak Valid | Alert merah: *"Terdapat tanggal tidak tersedia pada rentang pilihanmu"* |
| Belum login klik *Add to Cart* | Redirect Auth | Pindah ke `/login` membawa `state.from` halaman listing ini |
| Valid & sudah login | Sukses Mutasi | `POST /cart/items` → invalidate `["cart"]` → tampilkan konfirmasi |

### Contoh Kalkulasi Real-Time di `BookingWidget.jsx`

```jsx
const startDate = watch("startDate");
const endDate = watch("endDate");

const nights = calculateNights(startDate, endDate);
const hasConflict = hasUnavailableOverlap(startDate, endDate, listing.availabilities);
const estimatedTotal = nights * Number(listing.pricePerNight || 0);
```

```jsx
{nights > 0 ? (
  <div className="space-y-2 rounded-xl bg-stone-50 p-4 text-sm">
    <div className="flex justify-between text-stone-600">
      <span>Rp {Number(listing.pricePerNight).toLocaleString("id-ID")} × {nights} malam</span>
      <span>Rp {estimatedTotal.toLocaleString("id-ID")}</span>
    </div>
    <div className="flex justify-between border-t border-stone-200 pt-2 font-bold text-stone-900">
      <span>Estimasi Total</span>
      <span className="text-amber-700">Rp {estimatedTotal.toLocaleString("id-ID")}</span>
    </div>
  </div>
) : null}
```

### Aturan Perilaku UI

- **Galeri Responsif:** Tetap nyaman dilihat sekalipun sebuah listing hanya memiliki 1 gambar ataupun 5+ gambar.
- **Anti Double-Submit:** Tombol **Add to Cart** terkunci (`disabled`) saat `addToCartMutation.isPending === true` atau ketika `hasConflict === true`.

---

## Panduan Pengujian Mandiri

1. Buka halaman detail salah satu kastel (`/listings/:id`), klik thumbnail ke-2 dan ke-3 pada galeri foto untuk memastikan pergantian gambar utama berjalan halus.
2. Uji validasi `BookingWidget`: pilih `endDate` yang sama atau lebih awal dari `startDate`, serta isi `qty` melebihi kapasitas kastel — pastikan pesan error muncul dan request tidak dikirim.
3. Pilih rentang 3 malam yang sengaja melewati salah satu tanggal `reserved`/`blocked`: pastikan peringatan bentrok tanggal aktif menahan tombol submit.
4. Pilih rentang 2 malam yang benar-benar `available`: periksa bahwa estimasi total tepat `2 × pricePerNight`, lalu klik **Add to Cart** dan pastikan angka badge keranjang di `Navbar` langsung bertambah!

---

## Checklist Pengumpulan

- [ ] Halaman `/listings/:id` menampilkan **Image Gallery / Carousel** untuk multi-foto beserta fallback gambar aman.
- [ ] Informasi deskripsi, kategori, lokasi, kapasitas, harga/malam, dan kartu profil **Lord / Host** tampil lengkap.
- [ ] Status ketersediaan tanggal (`available` / `reserved` / `blocked`) divisualisasikan dengan jelas dan menolak rentang tanggal bentrok.
- [ ] **Booking Widget** memvalidasi `endDate > startDate` & `qty <= capacity` dengan Zod, menghitung total otomatis, dan terhubung ke `POST /cart/items` (serta redirect login bagi guest).

---

[← Kembali ke Daftar Assignment](../README.md)
