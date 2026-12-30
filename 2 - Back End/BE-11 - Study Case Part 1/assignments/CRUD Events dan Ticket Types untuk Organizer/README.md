# Assignment 3 - CRUD Events dan Ticket Types untuk Organizer

## Gambaran Tugas

Bangun seluruh fitur manajemen acara untuk **Organizer**: membuat event, melihat daftar event miliknya sendiri (termasuk yang masih `draft`), mengubah/menghapus event, serta mengelola tier tiket (`TicketTypes`) dengan proteksi kepemilikan ketat.

## Prasyarat & Struktur Folder

```txt
karcisku-api/src/
├── controllers/
│   ├── organizerEvent.controller.js
│   └── ticketType.controller.js
└── routes/
    ├── organizer.routes.js
    └── event.routes.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Endpoint Manajemen Event Organizer**:
   - `GET /api/organizer/events` (`organizer`, `admin`): menampilkan seluruh event milik `req.user.id` (semua status: `draft`, `published`, `cancelled`) beserta `ticketTypes`.
   - `POST /api/events` (`organizer`, `admin`): membuat event baru dengan `organizerId = req.user.id` (validasi `title`, `category`, `city`, `venue`, `eventDate`).
   - `PUT /api/events/:id` & `DELETE /api/events/:id` (`organizer`, `admin`): wajib memverifikasi `event.organizerId === req.user.id || req.user.role === "admin"` (`403` jika bukan pemilik!).
   - `PATCH /api/events/:id/status` (`organizer`, `admin`): mengubah status antara `draft`, `published`, atau `cancelled` (tolak transisi ke `published` jika event belum punya minimal 1 `TicketType`!).
2. **Langkah 2 — Endpoint Manajemen Ticket Types**:
   - `POST /api/events/:eventId/tickets`: menambah tier tiket (`name`, `price >= 0`, `quota >= 0`) setelah memverifikasi kepemilikan event.
   - `PUT /api/tickets/:ticketId` & `DELETE /api/tickets/:ticketId`: mengambil tiket beserta `event`, memverifikasi kepemilikan `event.organizerId`, lalu mengubah/menghapus tier tiket.

## Spesifikasi Teknis & Contoh Input / Output

Contoh Request `POST /api/events`:

```json
{
  "title": "JavaScript Conf Indonesia 2027",
  "description": "Konferensi tahunan ekosistem JavaScript & Web.",
  "category": "Conference",
  "city": "Jakarta",
  "venue": " Balai Sidang Jakarta",
  "eventDate": "2027-05-20T09:00:00.000Z"
}
```

Contoh Request `POST /api/events/6/tickets`:

```json
{
  "name": "Early Bird",
  "price": 150000,
  "quota": 100
}
```

## Panduan Pengujian Mandiri

1. Login sebagai Organizer 1 → buat event baru (`status: "draft"`), lalu coba publish sebelum menambah tiket → wajib ditolak `400` (*"Event must have at least one ticket tier before publishing"*).
2. Tambahkan 2 tier tiket, lalu publish event → sukses `200`.
3. Login sebagai Organizer 2 → coba edit event atau tambah tiket ke event milik Organizer 1 → wajib ditolak `403 Forbidden`.

## Checklist Pengumpulan

- [ ] `organizerId` selalu diisi dari `req.user.id`
- [ ] Organizer A tidak dapat memodifikasi event maupun tiket milik Organizer B (`403`)
- [ ] Event tidak dapat di-`publish` jika belum memiliki minimal 1 `TicketType`

---

[← Kembali ke Daftar Assignment](../README.md)
