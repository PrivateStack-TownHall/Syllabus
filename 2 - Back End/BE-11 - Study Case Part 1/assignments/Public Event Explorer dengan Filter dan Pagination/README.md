# Assignment 4 - Public Event Explorer dengan Filter dan Pagination

## Gambaran Tugas

Sediakan endpoint eksplorasi publik untuk pengunjung **KarcisKu** agar calon pembeli dapat mencari acara berdasarkan kata kunci, kota, kategori, rentang tanggal, dan urutan waktu dengan pagination yang rapi — tanpa pernah membocorkan acara yang masih berstatus `draft` atau `cancelled`.

## Prasyarat & Struktur Folder

```txt
karcisku-api/src/
├── controllers/
│   └── publicEvent.controller.js
└── routes/
    └── event.routes.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Implementasikan `GET /api/events` (Public)**:
   - Kunci kondisi dasar `where.status = "published"`.
   - Dukung filter query opsional:
     - `?search=` → `Op.iLike` pada `title` atau `venue`.
     - `?city=` → `Op.iLike` pada `city`.
     - `?category=` → `Op.iLike` pada `category`.
     - `?dateFrom=&dateTo=` → filter rentang `eventDate`.
   - Dukung sorting ter-whitelist: `?sortBy=eventDate|createdAt|title&order=asc|desc` (default `eventDate ASC`).
   - Dukung pagination `?page=1&limit=10` (cap `limit <= 50`, pasang `distinct: true`).
   - Sertakan `organizer` (`id`, `name`) dan `ticketTypes` (`id`, `name`, `price`, `quota`).
2. **Langkah 2 — Implementasikan `GET /api/events/:id` (Public)**:
   - Cari event dengan `where: { id, status: "published" }` beserta `organizer` dan `ticketTypes` (urut `price ASC`).
   - Jika event tidak ada atau berstatus `draft`/`cancelled`, kembalikan `404 Event not found`.

## Spesifikasi Teknis & Contoh Input / Output

Contoh Response `GET /api/events?city=Jakarta&page=1&limit=5`:

```json
{
  "message": "Events retrieved",
  "data": [
    {
      "id": 6,
      "title": "JavaScript Conf Indonesia 2027",
      "category": "Conference",
      "city": "Jakarta",
      "venue": "Balai Sidang Jakarta",
      "eventDate": "2027-05-20T09:00:00.000Z",
      "posterUrl": null,
      "organizer": { "id": 2, "name": "TechLive ID" },
      "ticketTypes": [
        { "id": 11, "name": "Early Bird", "price": 150000, "quota": 100 },
        { "id": 12, "name": "VIP", "price": 450000, "quota": 30 }
      ]
    }
  ],
  "meta": {
    "page": 1,
    "limit": 5,
    "total": 1,
    "totalPages": 1
  }
}
```

## Panduan Pengujian Mandiri

1. Pastikan ada minimal 1 event `draft` di database — panggil `GET /api/events` dan `GET /api/events/<id_draft>`, verifikasi event draft **tidak muncul** (`404`).
2. Uji kombinasi `GET /api/events?city=jakarta&search=conf&sortBy=eventDate&order=asc`.
3. Pastikan `meta.total` akurat tidak terkalikan jumlah `ticketTypes` (`distinct: true`).

## Checklist Pengumpulan

- [ ] Hanya event `published` yang tampil pada list maupun detail publik
- [ ] Filter `search`, `city`, `category`, `dateFrom/dateTo`, sorting whitelist, dan pagination berfungsi penuh
- [ ] Perhitungan `meta.total` akurat menggunakan `distinct: true`

---

[← Kembali ke Daftar Assignment](../README.md)
