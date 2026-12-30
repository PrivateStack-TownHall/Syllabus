# Assignment 1 - ERD dan Migrations KarcisKu Ticketing API

## Gambaran Tugas

Bangun fondasi proyek akhir **KarcisKu — Event Ticketing REST API** dari nol: siapkan struktur proyek modular, rancang ERD, dan buat 5 migration + model + seeder awal agar seluruh fitur di Part 1 dan Part 2 berdiri di atas skema database yang kokoh.

## Prasyarat & Struktur Folder

```txt
karcisku-api/
├── config/config.js
├── docs/erd.md
├── migrations/
│   ├── 01-create-users.js
│   ├── 02-create-events.js
│   ├── 03-create-ticket-types.js
│   ├── 04-create-orders.js
│   └── 05-create-order-items.js
├── models/
├── seeders/
└── src/
    ├── app.js
    ├── server.js
    ├── controllers/
    ├── middlewares/
    ├── routes/
    └── utils/AppError.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Inisialisasi Proyek**: Setup Express, Sequelize, `pg`, `dotenv`, `cors`, `helmet`, `AppError`, dan `errorHandler`.
2. **Langkah 2 — Buat 5 Migration & Model**: Ikuti spesifikasi kolom pada tabel di bawah. Pastikan urutan FK benar (`Users` → `Events` → `TicketTypes` → `Orders` → `OrderItems`).
3. **Langkah 3 — Buat Seeder Realistis**:
   - 1 `admin`, 2 `organizer`, dan 2 `customer` (semua password di-hash `bcrypt`).
   - Minimal 5 `Events` di beberapa kota (Jakarta, Bandung, Surabaya — 4 `published`, 1 `draft`).
   - Minimal 2–3 `TicketTypes` (*Early Bird*, *Regular*, *VIP*) untuk setiap event.
4. **Langkah 4 — Dokumentasikan ERD**: Simpan diagram Mermaid `erDiagram` kelima tabel di `docs/erd.md`.

## Spesifikasi Teknis & Contoh Input / Output

| Tabel | Kolom Wajib & Constraint |
| --- | --- |
| `Users` | `id (PK)`, `name`, `email (UNIQUE)`, `password`, `role (ENUM: admin, organizer, customer)` |
| `Events` | `id (PK)`, `organizerId (FK -> Users.id, RESTRICT)`, `title`, `description (TEXT)`, `category`, `city`, `venue`, `eventDate (DATE)`, `posterUrl (nullable)`, `status (ENUM: draft, published, cancelled; default draft)` |
| `TicketTypes` | `id (PK)`, `eventId (FK -> Events.id, CASCADE)`, `name`, `price (INT >= 0)`, `quota (INT >= 0)` |
| `Orders` | `id (PK)`, `customerId (FK -> Users.id, RESTRICT)`, `orderCode (STRING UNIQUE)`, `totalAmount (INT >= 0)`, `status (ENUM: pending, paid, cancelled; default paid)` |
| `OrderItems` | `id (PK)`, `orderId (FK -> Orders.id, CASCADE)`, `ticketTypeId (FK -> TicketTypes.id, RESTRICT)`, `qty (INT >= 1)`, `priceSnapshot (INT >= 0)` |

## Panduan Pengujian Mandiri

1. Jalankan `npx sequelize-cli db:create`, `db:migrate`, dan `db:seed:all` — pastikan kelima tabel terisi tanpa error.
2. Uji `db:seed:undo:all` dan `db:migrate:undo:all`, lalu jalankan migrate & seed kembali.

## Checklist Pengumpulan

- [ ] Kelima migration dan model memiliki relasi `associate()` yang lengkap
- [ ] Seeder menyediakan akun 3 role, minimal 5 event, dan tier tiketnya
- [ ] Endpoint `GET /api/health` mengembalikan status koneksi database `200 OK`

---

[← Kembali ke Daftar Assignment](../README.md)
