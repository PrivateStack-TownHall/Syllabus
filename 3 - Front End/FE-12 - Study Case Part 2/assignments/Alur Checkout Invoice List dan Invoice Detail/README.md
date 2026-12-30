# Assignment 2 - Alur Checkout Invoice List dan Invoice Detail

## Gambaran Tugas

Setelah keranjang reservasi siap, langkah berikutnya adalah menuntaskan alur transaksi Traveler dari konfirmasi akhir pemesanan hingga pencetakan bukti tagihan kerajaan: **Checkout Page** (`/checkout`), **Invoice List Page** (`/invoices`), dan **Invoice Detail Page** (`/invoices/:id`).

Pada tugas ini, kamu akan mempraktikkan pola **Multi-Key Cache Invalidation** (`cart`, `invoices`, `notifications`, `listings`), penguncian tombol anti *double-booking* (`isPending`), penanganan respons **HTTP `409 Conflict`** bila tanggal mendadak terisi orang lain, serta penampilan badge status invoice (`pending`, `paid`, `canceled`).

---

## Prasyarat & Struktur Folder

Bangun fitur checkout dan manajemen invoice Traveler di dalam `src/features/invoices/`:

```txt
src/features/invoices/
├── components/
│   ├── CheckoutItemSummary.jsx
│   └── InvoiceStatusBadge.jsx
├── hooks/
│   └── useInvoices.js
├── pages/
│   ├── CheckoutPage.jsx
│   ├── InvoiceDetailPage.jsx
│   └── InvoiceListPage.jsx
└── services/
    └── invoice.service.js
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Bangun Halaman `/checkout` dengan Info Traveler & Penanganan Konflik**
   - Tampilkan informasi pemesan secara *readonly* dari sesi `user` aktif (`medievalTitle`, `displayName`, `email`) beserta daftar item dari `useCartQuery()` lengkap dengan tanggal check-in/out, jumlah malam, `priceSnapshot`, dan **Total Pembayaran**.
   - Jika keranjang ternyata kosong saat `/checkout` dibuka, tampilkan arahan kembali ke `/listings` atau redirect otomatis ke `/cart`.
   - Saat tombol **Confirm Booking** diklik, jalankan mutasi `POST /cart/checkout` (kunci tombol `disabled={isPending}` selama request berjalan).
   - Apabila server mengembalikan error (khususnya `409 Conflict` akibat bentrok jadwal), tampilkan alert merah yang jelas di atas halaman beserta tombol **Kembali ke Keranjang untuk Ubah Tanggal**.
2. **Langkah 2 — Jalankan Multi-Key Invalidation & Redirect ke `/invoices/:id`**
   - Di dalam `onSuccess` mutasi checkout, invalidate `["cart"]`, `["invoices"]`, `["notifications"]`, dan `["listings"]`, lalu panggil ``navigate(`/invoices/${newInvoice.id}`, { replace: true })``.
3. **Langkah 3 — Bangun Halaman Riwayat `/invoices`**
   - Fetch daftar invoice Traveler (`GET /invoices`, `queryKey: ["invoices"]`).
   - Tampilkan nomor kode invoice, tanggal penerbitan, jumlah properti, total tagihan, komponen `InvoiceStatusBadge` (`pending`, `paid`, `canceled`), filter tab status opsional, dan tautan **Lihat Rincian** menuju `/invoices/:id`.
4. **Langkah 4 — Bangun Halaman Rincian `/invoices/:id`**
   - Fetch detail invoice berdasarkan `useParams().id` (`GET /invoices/:id`, `queryKey: ["invoices", id]`).
   - Tampilkan kop tagihan bergaya *Royal Scroll / Official Decree*, status invoice, data pemesan, tabel/daftar rincian tiap `invoiceItem` (nama properti, lokasi, rentang tanggal, jumlah malam, `priceSnapshot`, subtotal), total akhir, serta tombol `window.print()` opsional atau kembali ke `/invoices`.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Pemetaan `InvoiceStatusBadge`

| Nilai `status` | Gaya Visual Badge | Arti Status |
| --- | --- | --- |
| `"pending"` | Kuning/Amber (`bg-amber-100 text-amber-800`) | Pesanan tercatat, menunggu penyelesaian pembayaran |
| `"paid"` | Hijau/Emerald (`bg-emerald-100 text-emerald-800`) | Reservasi lunas & terkonfirmasi |
| `"canceled"` | Merah/Rose (`bg-rose-100 text-rose-800`) | Reservasi dibatalkan |

### Contoh Komponen `InvoiceStatusBadge.jsx`

```jsx
const STATUS_STYLES = {
  pending: { label: "Pending", cls: "bg-amber-100 text-amber-800 border-amber-200" },
  paid: { label: "Paid", cls: "bg-emerald-100 text-emerald-800 border-emerald-200" },
  canceled: { label: "Canceled", cls: "bg-rose-100 text-rose-800 border-rose-200" },
};

export default function InvoiceStatusBadge({ status = "pending" }) {
  const cfg = STATUS_STYLES[status] || STATUS_STYLES.pending;
  return (
    <span className={`inline-flex items-center rounded-full border px-2.5 py-0.5 text-xs font-semibold ${cfg.cls}`}>
      {cfg.label}
    </span>
  );
}
```

### Aturan Perilaku UI

- **Transisi Checkout Bersih:** Tepat setelah checkout sukses, pengguna mendarat di `/invoices/:id` (dengan `replace: true` sehingga menekan tombol Back tidak men-submit ulang checkout), dan badge keranjang di `Navbar` sudah berubah menjadi `0`.
- **Proteksi Kepemilikan / 404 Invoice:** Jika pengguna mengakses `/invoices/id-tidak-valid` (`404` / `403`), tampilkan pesan *Invoice Tidak Ditemukan* dengan tautan kembali ke `/invoices`.

---

## Panduan Pengujian Mandiri

1. Dari halaman `/cart` yang berisi minimal 1 properti, klik **Proceed to Checkout** menuju `/checkout`: periksa kesesuaian nama pemesan readonly, tanggal, `priceSnapshot`, dan Grand Total.
2. Klik **Confirm Booking**: pastikan tombol segera nonaktif (`"Memproses Reservasi..."`), halaman otomatis berpindah ke `/invoices/:id`, rincian `invoiceItems` tampil akurat, dan angka Cart Badge di `Navbar` menjadi `0`.
3. Buka halaman `/invoices` dan pastikan invoice yang baru dibuat muncul paling atas dengan badge status yang tepat.
4. Buka kembali halaman detail properti (`/listings/:id`) yang baru saja di-checkout tadi: verifikasi bahwa tanggal yang sudah dipesan kini berstatus tidak tersedia (`reserved`), dan uji skenario tanggal bentrok untuk memastikan pesan error di `/checkout` tampil jelas.

---

## Checklist Pengumpulan

- [ ] Halaman `/checkout` menampilkan ringkasan pesanan + profil user readonly, mengunci tombol **Confirm Booking** saat `isPending`, dan menampilkan pesan error ramah bila terjadi bentrok tanggal (`409`).
- [ ] Mutasi checkout sukses otomatis meng-invalidate cache `cart`, `invoices`, `notifications`, dan `listings` lalu mengarahkan pengguna ke `/invoices/:id`.
- [ ] Halaman `/invoices` menampilkan daftar riwayat transaksi lengkap dengan badge status (`pending`, `paid`, `canceled`) dan empty state.
- [ ] Halaman `/invoices/:id` merender rincian lengkap tiap `invoiceItem` termasuk rentang tanggal, `priceSnapshot`, dan total tagihan.

---

[← Kembali ke Daftar Assignment](../README.md)
