# Final Study Case: Medieval AirBnB Frontend (Part 1)

![Medieval AirBnB Banner](./ma-banner.jpg)

## Tujuan Pembelajaran

Setelah mempelajari dan membangun tahap pertama proyek akhir ini, kamu diharapkan mampu:

- Merancang arsitektur aplikasi Front End berskala produksi (**Medieval AirBnB — Fantasy Property Marketplace**) yang mengintegrasikan seluruh materi `FE-01` sampai `FE-10`.
- Menyusun struktur folder modular berbasis fitur (`src/features/{auth,listings,cart,invoices,host,notifications}`) serta membangun sistem tema visual *Medieval Fantasy* yang konsisten dan responsif.
- Mengimplementasikan alur autentikasi pengguna, persistensi sesi, halaman profil bergelar bangsawan (`medievalTitle`), serta proteksi rute berlapis (`ProtectedRoute` & `RoleGuard` untuk `traveler`, `host`, dan `admin`).
- Membangun halaman **Listing Explore** (`/listings`) dengan multi-filter tersinkronisasi URL (`useSearchParams` + TanStack Query) serta **Listing Detail** (`/listings/:id`) lengkap dengan galeri gambar, kalender ketersediaan, dan kalkulator rencana menginap.

---

## Gambaran & Alur Konsep

**Medieval AirBnB** adalah marketplace penyewaan penginapan bertema abad pertengahan (*Castle*, *Wooden Hut*, *Mage Tower*, *War Tent*, *Arena*) yang melayani tiga peran pengguna: **Traveler** (penyewa penginapan), **Host / Lord** (pemilik kastel/properti), dan **Admin**.

Pada **Part 1 (`FE-11`)**, fokus pembangunan mencakup kerangka 15+ rute, identitas visual, autentikasi & otorisasi berbasis peran, eksplorasi katalog properti, hingga halaman detail properti siap pesan. Seluruh transaksi keranjang, invoice, dashboard Host CRUD, notifikasi, dan deployment akhir dilanjutkan pada **Part 2 (`FE-12`)**.

```mermaid
flowchart TB
    PUB["Public Routes (/, /listings, /listings/:id)"] --> AUTH["Auth Gate (/login, /register)"]
    AUTH --> GUARD["ProtectedRoute (Cek Sesi Token / User)"]
    GUARD --> PROF["Shared Auth (/profile, /notifications)"]
    GUARD --> TRV["RoleGuard: traveler (/cart, /checkout, /invoices)"]
    GUARD --> HST["RoleGuard: host | admin (/host/dashboard, /host/listings/*)"]
```

---

## Pembahasan Materi Inti

### 1. Feature-Based Folder Architecture & Identitas Tema Medieval

Pada aplikasi dengan belasan halaman, menumpuk semua komponen di satu folder `src/components/` akan cepat menjadi berantakan. Gunakan pendekatan **Feature-Based Structure**: komponen UI generik (seperti tombol Shadcn/ui, `EmptyState`, `ErrorBoundary`) diletakkan di `src/components/`, sedangkan halaman, hook query, schema Zod, dan komponen spesifik domain dikelompokkan di `src/features/<nama-fitur>/`.

Untuk tema visual Medieval yang elegan namun tetap modern dan mudah dibaca:
- Padukan palet warna hangat kertas perkamen / batu kastel (`stone-50`, `stone-900`) dengan aksen emas kerajaan (`amber-600`, `amber-500`).
- Gunakan font serif berkarakter (misalnya *Cinzel* atau *Playfair Display*) khusus untuk judul utama (`h1`, `h2`), dan tetap gunakan sans-serif bersih (*Inter* / *Plus Jakarta Sans*) untuk teks body, tabel, serta input form.

### 2. Autentikasi, Persistensi Sesi & Role-Based Route Guard

Sistem autentikasi menyimpan status pengguna aktif (`user: { id, email, displayName, role, medievalTitle, avatar }`) di dalam `AuthContext` (atau Zustand/Redux) yang dihidrasi saat aplikasi pertama kali dimuat (misalnya melalui `GET /auth/me` memakai token tersimpan atau listener Firebase Auth).

Penting untuk membedakan tiga kondisi pada `RoleGuard`:
1. **`isHydrating === true`:** Sesi masih diperiksa — tampilkan *loading spinner* halaman penuh, **jangan** langsung me-redirect ke `/login`!
2. **`!user`:** Pengguna belum login — arahkan ke `<Navigate to="/login" state={{ from: location }} replace />`.
3. **`!allowedRoles.includes(user.role)`:** Pengguna sudah login (mis. sebagai `traveler`) tetapi mengakses `/host/dashboard` — tampilkan halaman `403 Forbidden` atau redirect aman ke `/`.

```jsx
import { Navigate, Outlet, useLocation } from "react-router-dom";
import { useAuth } from "@/features/auth/useAuth";

export function RoleGuard({ allowedRoles = [] }) {
  const { user, isHydrating } = useAuth();
  const location = useLocation();

  if (isHydrating) {
    return <div className="p-12 text-center text-sm text-stone-500">Memeriksa segel kerajaan...</div>;
  }
  if (!user) {
    return <Navigate to="/login" replace state={{ from: location.pathname + location.search }} />;
  }
  if (allowedRoles.length > 0 && !allowedRoles.includes(user.role)) {
    return <Navigate to="/" replace />;
  }
  return <Outlet />;
}
```

### 3. Listing Explore (`useSearchParams` + TanStack Query) & Validasi Tanggal Detail

Halaman `/listings` wajib menyinkronkan seluruh parameter pencarian (`search`, `category`, `minPrice`, `maxPrice`, `guests`, `sortBy`, `page`) ke URL melalui `useSearchParams()` lalu menjadikannya bagian dari `queryKey: ["listings", filters]`.

Pada halaman `/listings/:id`, widget pemesanan perlu menghitung jumlah malam secara akurat dan mencegah pemilihan rentang tanggal yang bertabrakan dengan slot `reserved` atau `blocked` milik properti tersebut.

---

## Contoh Implementasi Lengkap

Berikut contoh custom hook `useListingsExplorer` beserta fungsi pengecekan bentrok tanggal (*date overlap check*) dan kalkulasi malam menginap untuk halaman Detail Listing:

```js
// src/features/listings/hooks/useListingsExplorer.js
import { keepPreviousData, useQuery } from "@tanstack/react-query";
import { useSearchParams } from "react-router-dom";
import { listingService } from "../services/listing.service";

export function useListingsExplorer() {
  const [searchParams, setSearchParams] = useSearchParams();

  const filters = {
    search: searchParams.get("search") || "",
    category: searchParams.get("category") || "",
    location: searchParams.get("location") || "",
    minPrice: searchParams.get("minPrice") || "",
    maxPrice: searchParams.get("maxPrice") || "",
    guests: searchParams.get("guests") || "",
    sortBy: searchParams.get("sortBy") || "popular",
    page: Math.max(1, Number(searchParams.get("page")) || 1),
  };

  const updateFilters = (patch) => {
    const next = new URLSearchParams(searchParams);
    Object.entries(patch).forEach(([k, v]) => {
      if (v === "" || v === null || v === undefined) next.delete(k);
      else next.set(k, String(v));
    });
    if (!("page" in patch)) next.set("page", "1");
    setSearchParams(next);
  };

  const resetFilters = () => setSearchParams({});

  const query = useQuery({
    queryKey: ["listings", filters],
    queryFn: ({ signal }) => listingService.getAll(filters, signal),
    placeholderData: keepPreviousData,
    staleTime: 60 * 1000,
  });

  return { filters, updateFilters, resetFilters, ...query };
}
```

```js
// src/features/listings/utils/bookingDate.js
const MS_PER_DAY = 1000 * 60 * 60 * 24;

export function calculateNights(startDateStr, endDateStr) {
  if (!startDateStr || !endDateStr) return 0;
  const start = new Date(startDateStr);
  const end = new Date(endDateStr);
  const diff = Math.round((end - start) / MS_PER_DAY);
  return diff > 0 ? diff : 0;
}

// Mengecek apakah rentang [startDate, endDate) bertabrakan dengan slot unavailable
export function hasUnavailableOverlap(startDateStr, endDateStr, unavailableSlots = []) {
  if (!startDateStr || !endDateStr) return false;
  const reqStart = new Date(startDateStr).getTime();
  const reqEnd = new Date(endDateStr).getTime();

  return unavailableSlots.some((slot) => {
    if (slot.status === "available") return false;
    const slotStart = new Date(slot.startDate || slot.date).getTime();
    const slotEnd = new Date(slot.endDate || slot.date).getTime() + MS_PER_DAY;
    return reqStart < slotEnd && reqEnd > slotStart;
  });
}
```

---

## Kesalahan Umum & Solusinya

- **Terlempar ke `/login` setiap kali menekan `F5` di halaman terproteksi:** `ProtectedRoute` mengecek `!user` sebelum proses verifikasi token awal (`isHydrating`) selesai. **Solusi:** Tunggu hingga `isHydrating === false` sebelum memutuskan redirect.
- **Mengizinkan `endDate <= startDate` atau `0` malam pada Booking Widget:** Menghasilkan subtotal `0` atau bernilai negatif di keranjang. **Solusi:** Validasi dengan schema Zod bahwa `new Date(endDate) > new Date(startDate)` (minimal 1 malam) dan `qty <= listing.capacity`.
- **Gambar kastel gagal dimuat merusak tinggi kartu:** URL eksternal dari seed data kadang mati. **Solusi:** Buat komponen `<MedievalImage />` dengan fallback ilustrasi kastel default dan rasio `aspect-[4/3] object-cover`.
- **Lupa meneruskan tujuan awal saat pengguna belum login menekan *Add to Cart*:** Setelah login pengguna malah kembali ke Home dan kehilangan properti yang tadi dilihat. **Solusi:** Kirim `navigate("/login", { state: { from: location.pathname } })` lalu kembalikan pengguna ke `state.from` seusai login.

---

## Checklist Pemahaman

- [ ] Saya memahami pembagian 3 role (**Traveler**, **Host / Lord**, **Admin**) serta peta 15+ halaman Medieval AirBnB.
- [ ] Saya mampu menyusun struktur folder modular `src/features/` dengan konfigurasi Shadcn/ui, TanStack Query, React Router, RHF, dan Zod.
- [ ] Saya dapat mengimplementasikan `ProtectedRoute` dan `RoleGuard` yang tahan terhadap refresh halaman (`isHydrating`).
- [ ] Saya mampu membangun halaman Explore tersinkronisasi URL dan halaman Detail Listing dengan kalkulasi malam serta validasi ketersediaan tanggal.

---

[← Kembali ke Daftar Lessons](../README.md)
