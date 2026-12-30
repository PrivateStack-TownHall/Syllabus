# Cheatsheet — Blueprint KarcisKu Ticketing API (Part 1)

## 1. Ringkasan Skema 5 Tabel KarcisKu

| Tabel | Primary Key | Foreign Keys & Constraint | Kolom Utama |
| --- | --- | --- | --- |
| `Users` | `id` | `email UNIQUE` | `name`, `email`, `password`, `role (admin / organizer / customer)` |
| `Events` | `id` | `organizerId -> Users.id (RESTRICT)` | `title`, `description`, `category`, `city`, `venue`, `eventDate`, `posterUrl`, `status (draft / published / cancelled)` |
| `TicketTypes` | `id` | `eventId -> Events.id (CASCADE)` | `name`, `price (>= 0)`, `quota (>= 0)` |
| `Orders` | `id` | `customerId -> Users.id (RESTRICT)` | `orderCode (UNIQUE)`, `totalAmount (>= 0)`, `status (pending / paid / cancelled)` |
| `OrderItems` | `id` | `orderId -> Orders.id (CASCADE)`, `ticketTypeId -> TicketTypes.id (RESTRICT)` | `qty (>= 1)`, `priceSnapshot (>= 0)` |

---

## 2. Peta Lengkap Endpoint KarcisKu (Part 1)

| Method | Path | Akses | Deskripsi |
| --- | --- | --- | --- |
| `GET` | `/api/health` | Public | Cek status server & koneksi database |
| `POST` | `/api/auth/register` | Public | Registrasi `customer` atau `organizer` *(tolak `admin`!)* |
| `POST` | `/api/auth/login` | Public | Login JWT (dilindungi `authLimiter`) |
| `GET` | `/api/auth/me` | Auth | Profil pengguna yang sedang login |
| `GET` | `/api/events` | Public | Eksplorasi event `published` (search, city, category, date, sort, page) |
| `GET` | `/api/events/:id` | Public | Detail 1 event `published` + daftar `ticketTypes` |
| `GET` | `/api/organizer/events` | Organizer / Admin | Seluruh event milik organizer aktif (`draft`, `published`, `cancelled`) |
| `POST` | `/api/events` | Organizer / Admin | Buat event baru (`organizerId = req.user.id`) |
| `PUT` | `/api/events/:id` | Owner / Admin | Perbarui informasi event |
| `PATCH` | `/api/events/:id/status` | Owner / Admin | Ubah status event (wajib punya `>= 1` tiket sebelum `published`) |
| `DELETE` | `/api/events/:id` | Owner / Admin | Hapus event yang belum memiliki transaksi tiket |
| `POST` | `/api/events/:eventId/tickets` | Owner / Admin | Tambah tier tiket baru ke event |
| `PUT` | `/api/tickets/:ticketId` | Owner / Admin | Ubah nama, harga, atau kuota tier tiket |
| `DELETE` | `/api/tickets/:ticketId` | Owner / Admin | Hapus tier tiket (selama belum ada di `OrderItems`) |

---

## 3. Helper Verifikasi Kepemilikan (`Ownership Guard`)

```js
const { Event, TicketType } = require("../../models");
const AppError = require("../utils/AppError");

async function getOwnedEventOrThrow(eventId, currentUser) {
  const event = await Event.findByPk(eventId);
  if (!event) {
    throw new AppError("Event not found", 404);
  }
  if (event.organizerId !== currentUser.id && currentUser.role !== "admin") {
    throw new AppError("Forbidden: you do not own this event", 403);
  }
  return event;
}

async function getOwnedTicketOrThrow(ticketId, currentUser) {
  const ticket = await TicketType.findByPk(ticketId, {
    include: [{ model: Event, as: "event" }],
  });
  if (!ticket) {
    throw new AppError("Ticket tier not found", 404);
  }
  if (ticket.event.organizerId !== currentUser.id && currentUser.role !== "admin") {
    throw new AppError("Forbidden: you do not own this event", 403);
  }
  return ticket;
}

module.exports = { getOwnedEventOrThrow, getOwnedTicketOrThrow };
```

---

## 4. Query Public Event Explorer (Filter + Sort Whitelist + Pagination)

```js
const { Op } = require("sequelize");
const ALLOWED_EVENT_SORT = new Set(["eventDate", "createdAt", "title"]);

exports.listPublishedEvents = async (req, res, next) => {
  try {
    const page = Math.max(1, Number(req.query.page) || 1);
    const limit = Math.min(50, Math.max(1, Number(req.query.limit) || 10));
    const offset = (page - 1) * limit;

    // Kunci hanya event yang sudah published!
    const where = { status: "published" };

    if (req.query.search) {
      where[Op.or] = [
        { title: { [Op.iLike]: `%${req.query.search}%` } },
        { venue: { [Op.iLike]: `%${req.query.search}%` } },
      ];
    }
    if (req.query.city) {
      where.city = { [Op.iLike]: req.query.city.trim() };
    }
    if (req.query.category) {
      where.category = { [Op.iLike]: req.query.category.trim() };
    }
    if (req.query.dateFrom || req.query.dateTo) {
      where.eventDate = {};
      if (req.query.dateFrom) where.eventDate[Op.gte] = new Date(req.query.dateFrom);
      if (req.query.dateTo) where.eventDate[Op.lte] = new Date(req.query.dateTo);
    }

    const sortBy = ALLOWED_EVENT_SORT.has(req.query.sortBy) ? req.query.sortBy : "eventDate";
    const sortDir = req.query.order?.toUpperCase() === "DESC" ? "DESC" : "ASC";

    const { rows, count } = await Event.findAndCountAll({
      where,
      include: [
        { model: User, as: "organizer", attributes: ["id", "name"] },
        { model: TicketType, as: "ticketTypes", attributes: ["id", "name", "price", "quota"] },
      ],
      order: [[sortBy, sortDir]],
      limit,
      offset,
      distinct: true, // Wajib agar count tidak terduplikasi jumlah ticketTypes!
    });

    res.json({
      message: "Events retrieved",
      data: rows,
      meta: { page, limit, total: count, totalPages: Math.ceil(count / limit) },
    });
  } catch (err) {
    next(err);
  }
};
```

---

## 5. Checklist Validasi Bisnis Part 1

- [ ] `POST /api/auth/register` hanya mengizinkan `role` bernilai `"customer"` atau `"organizer"`
- [ ] `PATCH /api/events/:id/status` menolak perubahan ke `"published"` jika jumlah `TicketTypes` masih `0`
- [ ] Endpoint publik tidak pernah menampilkan event berstatus `"draft"` atau `"cancelled"`
