# Assignment 3 - Riwayat Order Customer dan Ringkasan Penjualan Organizer

## Gambaran Tugas

Sediakan halaman riwayat tiket untuk **Customer** serta endpoint analitik penjualan berbasis agregasi database untuk **Organizer** agar penyelenggara dapat memantau jumlah tiket terjual, sisa kuota, dan pendapatan setiap acaranya.

## Prasyarat & Struktur Folder

```txt
karcisku-api/src/
├── controllers/
│   ├── order.controller.js
│   └── organizerSummary.controller.js
└── routes/
    ├── order.routes.js
    └── organizer.routes.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Riwayat & Detail Order Customer**:
   - `GET /api/orders/me` (`authenticate`): menampilkan daftar order milik `req.user.id` terurut terbaru, menyertakan `items` → `ticketType` (`id`, `name`) → `event` (`id`, `title`, `city`, `venue`, `eventDate`). Mendukung filter opsional `?status=paid|cancelled`.
   - `GET /api/orders/:id` (`authenticate`): detail 1 order, wajib cek `order.customerId === req.user.id || req.user.role === "admin"` (`403` jika bukan).
2. **Langkah 2 — Ringkasan Penjualan Organizer (`GET /api/organizer/summary`)**:
   - Terproteksi `authenticate` dan `authorize("organizer", "admin")`.
   - Untuk seluruh event milik `req.user.id`, hitung menggunakan query agregasi SQL (`SUM` / `COALESCE`):
     - `ticketsSold`: total `OrderItems.qty` dari order yang berstatus `"paid"`.
     - `grossRevenue`: total `OrderItems.qty * OrderItems.priceSnapshot` dari order berstatus `"paid"`.
     - `remainingQuota`: total `TicketTypes.quota` yang tersisa pada event tersebut.

## Spesifikasi Teknis & Contoh Input / Output

Contoh Response `GET /api/organizer/summary`:

```json
{
  "message": "Organizer sales summary retrieved",
  "data": {
    "totalEvents": 2,
    "totalTicketsSold": 5,
    "totalRevenue": 1050000,
    "events": [
      {
        "eventId": 6,
        "title": "JavaScript Conf Indonesia 2027",
        "status": "published",
        "ticketsSold": 5,
        "remainingQuota": 125,
        "grossRevenue": 1050000
      }
    ]
  }
}
```

## Panduan Pengujian Mandiri

1. Buat 2 order pada event Organizer 1, lalu batalkan 1 order di antaranya.
2. Panggil `GET /api/organizer/summary` sebagai Organizer 1 — pastikan hanya order yang masih `paid` yang dihitung ke `ticketsSold` dan `grossRevenue`.
3. Pastikan Customer B mendapat `403` saat mencoba membuka `GET /api/orders/:id` milik Customer A.

## Checklist Pengumpulan

- [ ] `GET /api/orders/me` dan `GET /api/orders/:id` terlindungi ownership check
- [ ] `GET /api/organizer/summary` menghitung omzet akurat dari order `paid` saja
- [ ] Event yang belum memiliki penjualan tetap tampil dengan angka `0` (bukan `null`)

---

[← Kembali ke Daftar Assignment](../README.md)
