# Final Study Case: KarcisKu Event Ticketing API (Part 1)

## Tujuan Pembelajaran

- Mampu merancang dan membangun fondasi proyek akhir mandiri **KarcisKu — Event Ticketing REST API (Part 1)**
- Mampu mengimplementasikan skema 5 tabel berelasi, autentikasi JWT, dan RBAC 3 role (`admin`, `organizer`, `customer`)
- Mampu membangun CRUD Event & Ticket Types dengan ownership check serta Public Event Explorer ber-filter & ber-pagination

## Gambaran & Alur Konsep

**KarcisKu** adalah proyek akhir (*Capstone*) modul Back End yang menyatukan seluruh kompetensi dari `BE-01` hingga `BE-10` ke dalam satu produk portofolio utuh: platform penjualan tiket konser, seminar, dan workshop. Di **Part 1** ini kamu akan membangun skema 5 tabel, sistem akun 3 role, manajemen event & tier tiket oleh penyelenggara (*organizer*), serta katalog eksplorasi publik.

```mermaid
erDiagram
    USERS ||--o{ EVENTS : organizes
    EVENTS ||--o{ TICKET_TYPES : has_tiers
    USERS ||--o{ ORDERS : purchases
    ORDERS ||--o{ ORDER_ITEMS : includes
    TICKET_TYPES ||--o{ ORDER_ITEMS : references
    USERS {
        int id PK
        string name
        string email UK
        string password
        string role
    }
    EVENTS {
        int id PK
        int organizerId FK
        string title
        string category
        string city
        string venue
        datetime eventDate
        string posterUrl
        string status
    }
    TICKET_TYPES {
        int id PK
        int eventId FK
        string name
        int price
        int quota
    }
```

## Pembahasan Materi Inti

### 1. Pemisahan Entitas `Events` dan `TicketTypes`

Satu acara umumnya memiliki beberapa kelas tiket dengan harga dan kuota berbeda (mis. *Early Bird — Rp100.000 [50 kuota]*, *Regular — Rp175.000 [200 kuota]*, *VIP — Rp350.000 [30 kuota]*). Memisahkan `TicketTypes` dalam relasi `1:M` terhadap `Events` membuat pencatatan kuota dan histori pembelian jauh lebih fleksibel.

### 2. Aturan Bisnis Tiga Role (`admin`, `organizer`, `customer`)

- **`customer`**: menjelajahi event berstatus `published` dan membeli tiket (Part 2).
- **`organizer`**: membuat event baru (dimulai dari `draft` atau `published`), menambahkan tier tiket, dan hanya boleh mengubah/menghapus event **miliknya sendiri** (`event.organizerId === req.user.id`).
- **`admin`**: moderasi penuh lintas seluruh event dan pengguna.

### 3. Visibilitas Event Publik vs Internal

Endpoint publik `GET /api/events` **wajib** mengunci filter `status: "published"` agar acara yang masih `draft` atau sudah `cancelled` tidak bisa dilihat ataupun dibeli oleh publik. Sebaliknya, organizer dapat melihat seluruh event miliknya (termasuk `draft`) melalui endpoint khusus `GET /api/organizer/events`.

## Contoh Implementasi Lengkap

```js
// Helper verifikasi pemilik event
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

// Menambahkan tier tiket baru ke event milik organizer
exports.createTicketType = async (req, res, next) => {
  try {
    const event = await getOwnedEventOrThrow(req.params.eventId, req.user);
    const { name, price, quota } = req.body;

    const ticket = await TicketType.create({
      eventId: event.id,
      name: name.trim(),
      price: Number(price),
      quota: Number(quota),
    });

    res.status(201).json({ message: "Ticket tier created", data: ticket });
  } catch (err) {
    next(err);
  }
};
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Mengizinkan registrasi publik memilih `role: "admin"`**: batasi pilihan registrasi publik hanya `"customer"` (default) atau `"organizer"`.
- **Lupa mengecek kepemilikan event saat membuat/mengubah `TicketType`**: jika hanya mengecek `authorize("organizer")`, Organizer A bisa menyisipkan tiket palsu ke `eventId` milik Organizer B!
- **Mengizinkan penghapusan `TicketType` yang sudah pernah terjual**: gunakan `onDelete: "RESTRICT"` dari `OrderItems` ke `TicketTypes`.

## Checklist Pemahaman

- [ ] Memahami hubungan 5 tabel utama KarcisKu (`Users`, `Events`, `TicketTypes`, `Orders`, `OrderItems`)
- [ ] Pemisahan visibilitas event `published` (publik) vs `draft/cancelled` (organizer) diterapkan
- [ ] Setiap mutasi pada `Event` maupun `TicketType` memeriksa kepemilikan `organizerId`

---

[← Kembali ke Daftar Lessons](../README.md)
