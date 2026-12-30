# Assignment 3 - Host Dashboard CRUD Listing dan Notification Center

## Gambaran Tugas

Sebuah marketplace tidak akan hidup tanpa sisi penyedia properti (**Lord / Host**) serta sistem pemberitahuan lintas pengguna. Pada tugas ketiga ini, kamu akan membangun **Host Portal** yang dilindungi `RoleGuard` (`host` & `admin`) — mencakup **Host Dashboard** (`/host/dashboard`) dan **Host Listing Management** (`/host/listings`, `/host/listings/new`, `/host/listings/:id/edit`) — sekaligus melengkapi **Notification Center** (`/notifications`) beserta badge angka belum dibaca di `Navbar` untuk seluruh pengguna terautentikasi.

---

## Prasyarat & Struktur Folder

Lengkapi kedua modul fitur `src/features/host/` dan `src/features/notifications/`:

```txt
src/features/
├── host/
│   ├── components/
│   │   ├── BlockedDatesEditor.jsx
│   │   ├── HostKpiCards.jsx
│   │   └── HostListingForm.jsx
│   ├── hooks/
│   │   └── useHostListings.js
│   ├── pages/
│   │   ├── HostCreateListingPage.jsx
│   │   ├── HostDashboardPage.jsx
│   │   ├── HostEditListingPage.jsx
│   │   └── HostListingsPage.jsx
│   └── schemas/
│       └── hostListing.schema.js
└── notifications/
    ├── hooks/
    │   └── useNotifications.js
    └── pages/
        └── NotificationsPage.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Bangun `HostDashboardPage` (`/host/dashboard`)**
   - Tampilkan minimal **3 kartu statistik KPI** milik Host: *Total Listings*, *Active Listings*, dan *Total Bookings* (beserta estimasi pendapatan atau pintasan cepat ke *+ Create New Listing* dan *Manage Listings*).
2. **Langkah 2 — Bangun Tabel Manajemen Properti (`/host/listings`)**
   - Render tabel responsif (`overflow-x-auto`) daftar properti milik Host lengkap dengan foto mini, judul, kategori, harga/malam, kapasitas, dan badge status (`active` / `inactive`).
   - Sediakan tiga aksi pada setiap baris: **Edit** (`/host/listings/:id/edit`), **Toggle Status** (`active` ↔ `inactive`), serta **Delete** yang didahului Shadcn `Dialog` konfirmasi hapus.
3. **Langkah 3 — Bangun Reusable `HostListingForm` (Create & Edit dengan RHF + Zod)**
   - Gunakan satu komponen `HostListingForm` ber-validasi **React Hook Form + Zod** untuk halaman `/host/listings/new` dan `/host/listings/:id/edit`.
   - Cakup seluruh atribut properti: `title`, `description`, `location`, `pricePerNight` (`z.coerce.number().positive()`), `capacity` (`z.coerce.number().int().min(1)`), `category` (5 kategori Medieval), pengelolaan foto multi-gambar (upload file atau input daftar URL dengan live preview thumbnail), serta editor **Blokir Tanggal** (`blocked dates`) agar Host dapat menutup tanggal tertentu.
   - Saat mutasi Create/Update/Toggle/Delete sukses, invalidate `["host-listings"]`, `["host-stats"]`, dan `["listings"]` agar katalog publik langsung ikut terbarui!
4. **Langkah 4 — Bangun `NotificationsPage` (`/notifications`) & Unread Badge Navbar**
   - Ambil daftar notifikasi melalui `useNotificationsQuery()` (`GET /notifications`, `queryKey: ["notifications"]`).
   - Hitung `unreadCount = notifications.filter((n) => !n.isRead).length` untuk ditampilkan pada ikon lonceng di `Navbar`.
   - Di halaman `/notifications`, bedakan tampilan visual item yang belum dibaca vs sudah dibaca, dan sediakan tombol **Mark as Read** (`PUT /notifications/:id/read`) yang langsung meng-invalidate `["notifications"]`.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Kontrak Field `HostListingForm` (Zod Schema)

| Field | Tipe & Validasi Zod | Keterangan UI |
| --- | --- | --- |
| `title` | `string`, min 5 karakter | Nama properti (mis. *"Ironkeep Citadel"*) |
| `category` | `enum` 5 kategori Medieval | Dropdown `Castle`, `Wooden Hut`, `Mage Tower`, `War Tent`, `Arena` |
| `location` | `string`, min 3 karakter | Wilayah kerajaan |
| `pricePerNight` | `coerce.number > 0` | Harga sewa per malam |
| `capacity` | `coerce.number int >= 1` | Maksimum jumlah tamu |
| `description` | `string`, min 20 karakter | Deskripsi fasilitas & suasana penginapan |
| `images` | Minimal 1 gambar valid | Multi-image upload / daftar URL dengan preview hapus/tambah |
| `blockedDates` | Array tanggal / rentang | Tanggal yang sengaja dikunci Host (`status: "blocked"`) |

### Contoh Hook Notifikasi & Mark as Read (`useNotifications.js`)

```js
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { notificationService } from "../services/notification.service";
import { useAuth } from "@/features/auth/useAuth";

export function useNotifications() {
  const { user } = useAuth();
  const query = useQuery({
    queryKey: ["notifications"],
    queryFn: notificationService.getAll,
    enabled: Boolean(user),
  });

  const list = query.data || [];
  const unreadCount = list.filter((item) => !item.isRead).length;

  return { ...query, notifications: list, unreadCount };
}

export function useMarkNotificationRead() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (id) => notificationService.markAsRead(id),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["notifications"] });
    },
  });
}
```

### Aturan Perilaku UI

- **Sinkronisasi Lintas Role:** Ketika Host membuat kastel baru berstatus `active`, kastel tersebut langsung dapat ditemukan di halaman publik `/listings`; ketika Host mengubah statusnya menjadi `inactive` atau menghapusnya, kastel hilang dari hasil pencarian Traveler.
- **Reaktivitas Badge Notifikasi:** Mengklik **Mark as Read** pada sebuah notifikasi langsung menurunkan angka merah pada ikon lonceng `Navbar` tanpa me-reload halaman.

---

## Panduan Pengujian Mandiri

1. Login menggunakan akun **Host / Lord**, buka `/host/dashboard` untuk memverifikasi kartu statistik KPI, lalu masuk ke `/host/listings/new`.
2. Buat 1 listing baru kategori **Mage Tower** lengkap dengan 2+ gambar dan 1 rentang tanggal diblokir: simpan, pastikan muncul di tabel `/host/listings`, lalu buka `/listings` untuk memverifikasi properti baru tampil di katalog publik dan tanggal yang diblokir tidak bisa dipilih.
3. Uji aksi **Edit**, **Toggle Status (`active`/`inactive`)**, serta **Delete** (beserta pembatalan dan konfirmasi dialog) pada tabel `/host/listings`.
4. Buka `/notifications` (setelah terjadi aktivitas booking/notifikasi), perhatikan angka badge belum dibaca di `Navbar`, klik **Mark as Read**, dan pastikan angka badge langsung berkurang.

---

## Checklist Pengumpulan

- [ ] `/host/dashboard` menampilkan kartu statistik (*Total Listings*, *Active Listings*, *Total Bookings*) dan dilindungi `RoleGuard`.
- [ ] `/host/listings` menyajikan tabel manajemen properti dengan aksi Edit, Toggle Status (`active`/`inactive`), dan Delete ber-konfirmasi.
- [ ] Form Create & Edit (`/host/listings/new` & `/host/listings/:id/edit`) memakai **React Hook Form + Zod**, mendukung upload/preview gambar serta blokir tanggal.
- [ ] `/notifications` menampilkan daftar notifikasi, badge unread di `Navbar`, dan aksi **Mark as Read** yang otomatis meng-invalidate cache TanStack Query.

---

[← Kembali ke Daftar Assignment](../README.md)
