# Cheatsheet — Blueprint Medieval AirBnB Frontend (Part 1)

## 1. CLI Inisialisasi Stack Lengkap `medieval-airbnb-fe`

```bash
# 1. Buat proyek Vite React
npm create vite@latest medieval-airbnb-fe -- --template react
cd medieval-airbnb-fe

# 2. Install Routing, HTTP, Server State, Form, Schema & Icons
npm install react-router-dom axios @tanstack/react-query @tanstack/react-query-devtools
npm install react-hook-form zod @hookform/resolvers lucide-react

# 3. Install Tailwind CSS & Shadcn/ui
npm install tailwindcss @tailwindcss/vite
npx shadcn@latest init
npx shadcn@latest add button input label card badge dialog select tabs avatar dropdown-menu skeleton
```

---

## 2. Struktur Folder Feature-Based yang Direkomendasikan

```txt
src/
├── components/
│   ├── ui/                    # Komponen Shadcn/ui
│   ├── EmptyState.jsx
│   ├── ErrorBoundary.jsx
│   └── MedievalImage.jsx
├── config/
│   └── env.js
├── features/
│   ├── auth/                  # AuthContext, Login, Register, Profile, RoleGuard
│   ├── listings/              # Explore, Detail, Gallery, AvailabilityCalendar
│   ├── cart/                  # (Part 2) CartPage, useCartQuery
│   ├── invoices/              # (Part 2) CheckoutPage, InvoiceList, InvoiceDetail
│   ├── host/                  # (Part 2) HostDashboard, HostListingForm
│   └── notifications/         # (Part 2) NotificationCenter, UnreadBadge
├── layouts/
│   ├── HostLayout.jsx
│   └── MainLayout.jsx
├── lib/
│   ├── apiClient.js
│   └── queryClient.js
├── App.jsx
└── main.jsx
```

---

## 3. Peta Lengkap 15 Route & Matriks Hak Akses Role

| Route URL | Akses Role | Target Tahap | Deskripsi Halaman |
| --- | --- | --- | --- |
| `/` | Public | **Part 1** | Home (Medieval Hero, Kategori Ikonik, Popular Castles & Towers) |
| `/login` | Guest Only | **Part 1** | Login akun Traveler / Host / Admin |
| `/register` | Guest Only | **Part 1** | Registrasi akun + pilih role awal (`traveler` / `host`) |
| `/listings` | Public | **Part 1** | Listing Explore (Search, Multi-Filter, Sort, Pagination URL) |
| `/listings/:id` | Public | **Part 1** | Listing Detail (Carousel Foto, Host Info, Kalender & Booking Widget) |
| `/profile` | Semua Auth | **Part 1** | Lihat & edit `displayName`, `avatar`, dan `medievalTitle` |
| `/cart` | `traveler` | Part 2 | Keranjang reservasi, ubah tanggal/tamu, real-time total |
| `/checkout` | `traveler` | Part 2 | Ringkasan akhir, price snapshot, & tombol Confirm Booking |
| `/invoices` | `traveler` | Part 2 | Riwayat invoice dengan filter badge status |
| `/invoices/:id` | `traveler` | Part 2 | Rincian item invoice & rincian malam menginap |
| `/notifications` | Semua Auth | Part 2 | Pusat notifikasi kerajaan & aksi *Mark as Read* |
| `/host/dashboard` | `host`, `admin` | Part 2 | Statistik performa properti milik Lord/Host |
| `/host/listings` | `host`, `admin` | Part 2 | Tabel daftar properti milik Host + Toggle Active/Delete |
| `/host/listings/new` | `host`, `admin` | Part 2 | Form pembuatan properti baru + upload gambar |
| `/host/listings/:id/edit` | `host`, `admin` | Part 2 | Form pembaruan properti & blokir tanggal ketersediaan |

---

## 4. Referensi Domain: Kategori, Gelar Bangsawan & Kontrak Endpoint Part 1

### Kategori Properti & Gelar Medieval (`medievalTitle`)

| Kategori Properti (`category`) | Contoh Nuansa Visual | Pilihan `medievalTitle` User |
| --- | --- | --- |
| `Castle` | Benteng batu megah & aula perjamuan | `Lord` |
| `Wooden Hut` | Pondok kayu hangat di tepi hutan | `Lady` |
| `Mage Tower` | Menara penyihir penuh perpustakaan kuno | `Knight` |
| `War Tent` | Tenda komando perkemahan ksatria | `Squire` |
| `Arena` | Penginapan gladiator dekat koloseum | `Archmage` *(opsional)* |

### Endpoint REST API Utama Part 1

| Method | Endpoint | Query / Payload Utama | Kegunaan |
| --- | --- | --- | --- |
| `POST` | `/auth/register` | `{ email, password, displayName, role, medievalTitle }` | Registrasi pengguna baru |
| `POST` | `/auth/login` | `{ email, password }` | Login & menerima access token + profil |
| `GET` | `/auth/me` | Header `Authorization: Bearer <token>` | Hidrasi sesi pengguna saat refresh |
| `PUT` | `/users/profile` | `{ displayName, avatar, medievalTitle }` | Update profil pengguna aktif |
| `GET` | `/listings` | `?search=&category=&minPrice=&maxPrice=&guests=&sortBy=&page=` | Eksplorasi properti terfilter |
| `GET` | `/listings/:id` | - | Detail properti + `images[]` + `availabilities[]` + `host` |
| `POST` | `/cart/items` | `{ listingId, startDate, endDate, qty }` | Menambahkan rencana menginap ke Cart |

---

## 5. Pola Copy-Paste Schema Zod Booking Widget (`endDate > startDate`)

```js
import { z } from "zod";

export const createBookingSchema = (maxCapacity = 10) =>
  z
    .object({
      startDate: z.string().min(1, "Tanggal check-in wajib dipilih"),
      endDate: z.string().min(1, "Tanggal check-out wajib dipilih"),
      qty: z.coerce
        .number()
        .int()
        .min(1, "Minimal 1 tamu")
        .max(maxCapacity, `Maksimal kapasitas properti ini adalah ${maxCapacity} tamu`),
    })
    .refine((d) => new Date(d.endDate) > new Date(d.startDate), {
      path: ["endDate"],
      message: "Tanggal check-out harus setelah tanggal check-in (minimal 1 malam)",
    });
```

---

## 6. Troubleshooting Umum Part 1

| Masalah | Penyebab | Solusi |
| --- | --- | --- |
| Token hilang atau `401` saat buka tab baru | Interceptor Axios belum melampirkan token dari `localStorage` | Pasang `apiClient.interceptors.request.use(...)` |
| Filter harga `minPrice > maxPrice` mengosongkan hasil tanpa pesan | Input angka tidak divalidasi sebelum dikirim | Beri peringatan validasi jika `Number(minPrice) > Number(maxPrice)` |
| Perhitungan selisih malam meleset 1 hari karena zona waktu | `new Date("YYYY-MM-DD")` diparse UTC sedangkan jam lokal berbeda | Normalisasi kedua tanggal ke `T00:00:00` lokal sebelum menghitung selisih hari |

---

[← Kembali ke Resources](./README.md)
