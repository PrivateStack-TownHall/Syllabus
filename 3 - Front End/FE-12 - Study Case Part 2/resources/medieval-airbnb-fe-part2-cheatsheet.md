# Cheatsheet — Checkout, Host CRUD & Final Demo Medieval AirBnB

## 1. Standar Query Keys & Matriks Cache Invalidation (TanStack Query)

Menjaga konsistensi nama `queryKey` di seluruh folder `src/features/` memastikan UI selalu reaktif setiap terjadi mutasi tanpa satu pun `window.location.reload()`:

| Fitur / Domain | Query Key Standar | Wajib Di-invalidate Ketika... |
| --- | --- | --- |
| **Listing Explore** | `["listings", filters]` | Host Create / Update / Toggle Status / Delete Listing, atau Checkout berhasil |
| **Listing Detail** | `["listings", listingId]` | Host Update Listing / Blokir Tanggal, atau Checkout berhasil |
| **Host Own Listings** | `["host-listings"]` | Host Create / Update / Toggle Status / Delete Listing |
| **Host Stats** | `["host-stats"]` | Host CRUD Listing atau ada Booking baru |
| **Cart** | `["cart"]` | Add Item (`POST`), Update Tanggal/Qty (`PUT`), Delete Item (`DELETE`), & Checkout |
| **Invoice List** | `["invoices"]` | Checkout berhasil (`POST /cart/checkout`) |
| **Invoice Detail** | `["invoices", invoiceId]` | Perubahan status pembayaran/pembatalan invoice |
| **Notifications** | `["notifications"]` | Checkout berhasil, Mark One as Read, atau Mark All as Read |

---

## 2. Referensi Endpoint REST API Utama Part 2

| Method | Endpoint | Role | Kegunaan |
| --- | --- | --- | --- |
| `GET` | `/cart` | Traveler | Mengambil daftar item keranjang beserta `priceSnapshot` |
| `PUT` | `/cart/items/:id` | Traveler | Mengubah `startDate`, `endDate`, atau `qty` item di keranjang |
| `DELETE` | `/cart/items/:id` | Traveler | Menghapus satu item dari keranjang |
| `POST` | `/cart/checkout` | Traveler | Mengonversi isi keranjang menjadi Invoice & mengunci tanggal |
| `GET` | `/invoices` | Traveler | Mengambil daftar riwayat invoice milik pengguna |
| `GET` | `/invoices/:id` | Traveler | Mengambil rincian lengkap satu invoice beserta `invoiceItems[]` |
| `GET` | `/host/dashboard` *(atau `/host/stats`)* | Host / Admin | Statistik *Total Listings*, *Active Listings*, & *Total Bookings* |
| `GET` | `/host/listings` | Host / Admin | Daftar properti yang dikelola oleh Host yang sedang login |
| `POST` | `/listings` | Host / Admin | Membuat properti baru beserta gambar & ketersediaan |
| `PUT` | `/listings/:id` | Host / Admin | Memperbarui data properti / status `active`-`inactive` / blokir tanggal |
| `DELETE` | `/listings/:id` | Host / Admin | Menghapus properti milik Host |
| `GET` | `/notifications` | Semua Auth | Mengambil daftar notifikasi & status `isRead` |
| `PUT` | `/notifications/:id/read` | Semua Auth | Menandai satu notifikasi sudah dibaca |

---

## 3. Pola Copy-Paste Siap Pakai

### A. Rumus Kalkulasi Subtotal Cart & Invoice Berbasis `priceSnapshot`

```js
const MS_PER_DAY = 1000 * 60 * 60 * 24;

export function getItemSummary(item) {
  const start = new Date(item.startDate);
  const end = new Date(item.endDate);
  const nights = Math.max(1, Math.round((end - start) / MS_PER_DAY));
  const unitPrice = Number(item.priceSnapshot ?? item.listing?.pricePerNight ?? 0);
  const roomsOrGuestsFactor = 1; // Sesuaikan kontrak API: umumnya harga per malam properti * nights
  const subtotal = nights * unitPrice * roomsOrGuestsFactor;

  return { nights, unitPrice, subtotal };
}

export function getCartGrandTotal(items = []) {
  return items.reduce((acc, item) => acc + getItemSummary(item).subtotal, 0);
}
```

### B. Schema Zod Form Host Listing (`src/features/host/schemas/listing.schema.js`)

```js
import { z } from "zod";

export const CATEGORIES = ["Castle", "Wooden Hut", "Mage Tower", "War Tent", "Arena"];

export const hostListingSchema = z.object({
  title: z.string().trim().min(5, "Judul properti minimal 5 karakter"),
  description: z.string().trim().min(20, "Deskripsi minimal 20 karakter agar informatif bagi Traveler"),
  category: z.enum(["Castle", "Wooden Hut", "Mage Tower", "War Tent", "Arena"], {
    message: "Pilih kategori properti yang valid",
  }),
  location: z.string().trim().min(3, "Nama wilayah/kerajaan wajib diisi"),
  pricePerNight: z.coerce.number().positive("Harga per malam harus lebih besar dari 0"),
  capacity: z.coerce.number().int().min(1, "Kapasitas minimal 1 tamu").max(100, "Maksimal 100 tamu"),
  status: z.enum(["active", "inactive"]).default("active"),
  images: z
    .array(z.string().trim().url("Setiap gambar harus berupa URL valid"))
    .min(1, "Sertakan minimal 1 foto properti"),
});
```

### C. Pemetaan Warna Badge Status Invoice

| Status Invoice | Class Badge | Label Tampilan |
| --- | --- | --- |
| `"pending"` | `bg-amber-100 text-amber-800 border-amber-200` | `Menunggu Konfirmasi` |
| `"paid"` | `bg-emerald-100 text-emerald-800 border-emerald-200` | `Lunas / Terkonfirmasi` |
| `"canceled"` | `bg-rose-100 text-rose-800 border-rose-200` | `Dibatalkan` |

---

## 4. Troubleshooting & Checklist Demo Kelulusan Front End

| Gejala Masalah | Penyebab Umum | Solusi Cepat |
| --- | --- | --- |
| Upload file foto gagal dengan `415` / body kosong | Mengirim header `application/json` paksa pada objek `FormData` | Biarkan browser mengatur boundary `multipart/form-data` otomatis saat mengirim `FormData` |
| Listing baru buatan Host tidak langsung tampil di `/listings` | Hanya meng-invalidate `["host-listings"]` tanpa `["listings"]` | Panggil `invalidateQueries` untuk `["host-listings"]` dan `["listings"]` |
| Angka unread di lonceng Navbar negatif atau tidak berkurang | Menghitung unread dari state terpisah yang tidak ikut di-refetch | Hitung langsung `notifications.filter((n) => !n.isRead).length` dari data cache `["notifications"]` |

### Checklist Final Demo End-to-End

- [ ] **Alur Traveler:** Login Traveler → Explore + Filter URL → Listing Detail → Add to Cart → Edit Tanggal/Qty di Cart → Checkout → Lihat Invoice Detail → Cek & Mark as Read Notification.
- [ ] **Alur Host (Lord):** Login Host → Cek Statistik Host Dashboard → Create Listing Baru + Gambar + Blokir Tanggal → Edit / Toggle Status → Verifikasi listing tampil di Explore publik.
- [ ] **Kesiapan Production Vercel:** URL live HTTPS aktif, refresh langsung (`F5`) di `/invoices/:id` dan `/host/listings` tidak `404`, responsif di mobile `375px`, serta 0 error di Console.

---

[← Kembali ke Resources](./README.md)
