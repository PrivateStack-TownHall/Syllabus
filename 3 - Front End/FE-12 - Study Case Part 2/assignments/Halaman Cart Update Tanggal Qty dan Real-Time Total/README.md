# Assignment 1 - Halaman Cart Update Tanggal Qty dan Real-Time Total

## Gambaran Tugas

Memasuki **Medieval AirBnB (Part 2)**, seorang Traveler yang telah menekan tombol *Add to Cart* pada beberapa halaman detail properti kini membutuhkan halaman **Keranjang Reservasi (`/cart`)** untuk meninjau, menyesuaikan tanggal menginap (`startDate` & `endDate`) maupun jumlah tamu (`qty`), menghapus rencana kunjungan yang batal, serta melihat kalkulasi **Grand Total** secara real-time sebelum melangkah ke proses Checkout.

Seluruh perubahan pada halaman ini dikelola menggunakan **TanStack Query** (`GET /cart`, `PUT /cart/items/:id`, `DELETE /cart/items/:id`) sehingga angka badge keranjang di `Navbar` selalu sinkron setiap saat.

---

## Prasyarat & Struktur Folder

Pastikan proyek `medieval-airbnb-fe` dari `FE-11` sudah berjalan lancar, lalu lengkapi modul `src/features/cart/`:

```txt
src/features/cart/
├── components/
│   ├── CartEmptyState.jsx
│   ├── CartItemCard.jsx
│   └── CartOrderSummary.jsx
├── hooks/
│   └── useCart.js
├── pages/
│   └── CartPage.jsx
└── services/
    └── cart.service.js
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Bangun Service & Hook `useCart` (`GET /cart`)**
   - Buat `cartService` dengan method `getCart()`, `updateItem(itemId, payload)`, dan `removeItem(itemId)`.
   - Buat custom hook `useCartQuery()` memakai `queryKey: ["cart"]` (hanya `enabled: Boolean(user)` ketika pengguna sudah login) dan gunakan hook yang sama untuk mengisi angka **Cart Badge** di `Navbar`.
2. **Langkah 2 — Bangun `CartItemCard` dengan Edit Tanggal, Qty, & Hapus Item**
   - Tampilkan thumbnail properti (`MedievalImage`), judul tautan ke `/listings/:listingId`, lokasi, jumlah malam terhitung, serta harga satuan dari `priceSnapshot` (fallback ke `listing.pricePerNight`).
   - Sediakan kontrol pengubah `startDate`, `endDate`, dan `qty` tamu:
     - Validasi sebelum memanggil mutasi `PUT /cart/items/:id`: pastikan `endDate > startDate` (minimal 1 malam) dan `1 <= qty <= listing.capacity`.
     - Kunci kontrol baris terkait saat mutasi pembaruan baris tersebut sedang `isPending`.
   - Sediakan tombol **Hapus** (`DELETE /cart/items/:id`) dengan indikator loading per-item.
3. **Langkah 3 — Bangun Panel Ringkasan `CartOrderSummary` Real-Time**
   - Hitung jumlah malam tiap item, subtotal per item (`malam × priceSnapshot`), total keseluruhan malam/properti, serta **Grand Total**.
   - Tampilkan tombol **Proceed to Checkout** (`navigate("/checkout")`) yang otomatis `disabled` apabila keranjang kosong, sedang memuat mutasi update, atau terdapat tanggal item yang tidak valid.
4. **Langkah 4 — Tangani Empty Cart State & Error State**
   - Jika `cartItems.length === 0`, tampilkan `CartEmptyState` bertema Medieval dengan tombol CTA `<Link to="/listings">Jelajahi Penginapan Kerajaan</Link>`.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Kontrak Mutasi & Sinkronisasi `src/features/cart/hooks/useCart.js`

| Hook / Fungsi | Endpoint API | Invalidasi Cache | Efek Langsung di UI |
| --- | --- | --- | --- |
| `useCartQuery()` | `GET /cart` | - | Menyediakan `items[]` untuk `/cart` & angka badge `Navbar` |
| `useUpdateCartItem()` | `PUT /cart/items/:id` | `["cart"]` | Memperbarui jumlah malam, subtotal item, & Grand Total |
| `useRemoveCartItem()` | `DELETE /cart/items/:id` | `["cart"]` | Menghapus kartu item & mengurangi angka badge `Navbar` |

### Contoh Hook `useCart.js`

```js
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { cartService } from "../services/cart.service";
import { useAuth } from "@/features/auth/useAuth";

export function useCartQuery() {
  const { user } = useAuth();
  return useQuery({
    queryKey: ["cart"],
    queryFn: cartService.getCart,
    enabled: Boolean(user),
  });
}

export function useUpdateCartItem() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: ({ id, payload }) => cartService.updateItem(id, payload),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ["cart"] }),
  });
}

export function useRemoveCartItem() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (id) => cartService.removeItem(id),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ["cart"] }),
  });
}
```

### Aturan Perilaku UI

- **Konsistensi Price Snapshot:** Gunakan nilai `item.priceSnapshot` dalam menampilkan harga per malam dan menghitung subtotal agar sesuai dengan angka yang kelak dicetak di Invoice.
- **Sinkronisasi Badge Navbar:** Saat item dihapus dari `/cart`, angka di pojok kanan atas `Navbar` langsung berkurang seketika tanpa perlu pindah halaman atau refresh.

---

## Panduan Pengujian Mandiri

1. Login sebagai **Traveler**, tambahkan 2 properti berbeda dari halaman `/listings/:id`, lalu buka `/cart`: pastikan angka badge `Navbar` menunjukkan `2` dan kedua item tampil lengkap.
2. Pada item pertama di `/cart`, perpanjang tanggal `endDate` sebanyak 2 malam tambahan: amati request `PUT /cart/items/:id` terkirim, jumlah malam bertambah, dan angka **Grand Total** langsung terhitung ulang secara akurat.
3. Coba ubah `endDate` menjadi lebih awal dari `startDate`: pastikan validasi UI menolak perubahan dan tombol **Proceed to Checkout** tidak dapat ditembus dalam keadaan tanggal tidak valid.
4. Hapus salah satu item, pastikan angka badge di `Navbar` turun menjadi `1`; hapus item terakhir dan pastikan `CartEmptyState` tampil dengan tombol **Proceed to Checkout** nonaktif/tersembunyi.

---

## Checklist Pengumpulan

- [ ] Halaman `/cart` dilindungi `ProtectedRoute` dan mengambil daftar `CartItems` via TanStack Query (`GET /cart`).
- [ ] Pengguna dapat mengubah `startDate`/`endDate`, mengubah `qty` sesuai batas kapasitas (`PUT /cart/items/:id`), serta menghapus item (`DELETE /cart/items/:id`).
- [ ] Kalkulasi jumlah malam, `priceSnapshot`, subtotal per item, dan **Grand Total** tampil akurat secara real-time.
- [ ] Badge jumlah item di `Navbar` selalu sinkron otomatis dan tombol **Proceed to Checkout** terkunci jika cart kosong.

---

[← Kembali ke Daftar Assignment](../README.md)
