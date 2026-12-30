# Final Study Case: KarcisKu Event Ticketing API (Part 2)

## Tujuan Pembelajaran

- Mampu melengkapi **KarcisKu — Event Ticketing REST API (Part 2)** dengan upload poster event dan transaksi pembelian tiket anti-overselling
- Mampu menyajikan riwayat pemesanan customer serta ringkasan penjualan agregasi SQL untuk organizer
- Mampu men-deploy proyek akhir KarcisKu secara live ke **Render** lengkap dengan dokumentasi API siap portofolio

## Gambaran & Alur Konsep

Di bagian penutup program Back End ini, kamu akan membangun jantung bisnis platform ticketing **KarcisKu**: proses **pembelian tiket multi-tier secara atomik** yang tahan dari *overselling*, pembatalan pesanan yang mengembalikan kuota, unggah poster visual acara, analitik pendapatan organizer, hingga publikasi live ke Render.

```mermaid
flowchart TD
    ORD["POST /api/orders<br/>items: [{ ticketTypeId, qty }]"] --> TX["Start Sequelize Transaction (t)"]
    TX --> SORT["Urutkan items by ticketTypeId ASC<br/>(Cegah Deadlock!)"]
    SORT --> LOCK["Lock TicketType (FOR UPDATE) + Cek Event published"]
    LOCK --> QCHK{"quota >= qty?"}
    QCHK -- "Tidak" --> RB["Throw AppError -> Rollback Semua Item"]
    QCHK -- "Ya" --> DEC["Decrement quota & Hitung subtotal dari DB"]
    DEC --> SAVE["Create Order (orderCode) + bulkCreate OrderItems (priceSnapshot)"]
    SAVE --> DONE["Commit -> 201 Created"]
```

## Pembahasan Materi Inti

### 1. Tiga Prinsip Transaksi Ticketing Anti-Overselling

1. **Jangan percaya harga dari `req.body`**: client hanya mengirim `[{ ticketTypeId, qty }]`. Harga satuan **wajib** dibaca dari `ticket.price` di database lalu disalin ke `OrderItems.priceSnapshot`.
2. **Urutkan `ticketTypeId` sebelum mengunci baris**: ketika satu order membeli beberapa tier tiket sekaligus (mis. Regular + VIP), mengurutkan array berdasarkan `ticketTypeId ASC` sebelum melakukan `lock: t.LOCK.UPDATE` mencegah potensi *database deadlock* antar dua transaksi bersamaan.
3. **Deduplikasi item yang sama**: jika client mengirim `[{ ticketTypeId: 1, qty: 2 }, { ticketTypeId: 1, qty: 1 }]`, gabungkan dulu menjadi `qty: 3` sebelum validasi kuota!

### 2. Pembatalan Order & Restorasi Kuota

Saat customer membatalkan order (`PATCH /api/orders/:id/cancel`):

- Pastikan peminta adalah pemilik order (`order.customerId === req.user.id`) atau `admin`.
- Kunci baris `Order` di dalam transaksi dan tolak dengan `400` jika `order.status === "cancelled"` agar kuota tidak dikembalikan dua kali.
- Kembalikan `quota` setiap `TicketType` sesuai `item.qty` lalu ubah `order.status = "cancelled"`.

### 3. Laporan Penjualan Organizer dengan Agregasi SQL

Organizer membutuhkan angka akurat per event: total tiket terjual dan total pendapatan kotor (`SUM(qty * priceSnapshot)`) yang **hanya menghitung order berstatus `paid`** (mengabaikan `cancelled`).

## Contoh Implementasi Lengkap

```js
const crypto = require("node:crypto");
const { sequelize, Event, TicketType, Order, OrderItem } = require("../../models");
const AppError = require("../utils/AppError");

function normalizeOrderItems(rawItems) {
  if (!Array.isArray(rawItems) || rawItems.length === 0) {
    throw new AppError("items must be a non-empty array", 400);
  }
  const merged = new Map();
  for (const entry of rawItems) {
    const id = Number(entry?.ticketTypeId);
    const qty = Number(entry?.qty);
    if (!Number.isInteger(id) || id <= 0 || !Number.isInteger(qty) || qty < 1) {
      throw new AppError("Each item must have positive integer ticketTypeId and qty", 400);
    }
    merged.set(id, (merged.get(id) || 0) + qty);
  }
  return [...merged.entries()]
    .sort(([a], [b]) => a - b)
    .map(([ticketTypeId, qty]) => ({ ticketTypeId, qty }));
}

exports.createOrder = async (req, res, next) => {
  try {
    const items = normalizeOrderItems(req.body.items);

    const created = await sequelize.transaction(async (t) => {
      let totalAmount = 0;
      const orderItemsPayload = [];

      for (const item of items) {
        const ticket = await TicketType.findByPk(item.ticketTypeId, {
          include: [{ model: Event, as: "event" }],
          transaction: t,
          lock: t.LOCK.UPDATE,
        });

        if (!ticket || ticket.event.status !== "published") {
          throw new AppError(`Ticket tier ${item.ticketTypeId} is not available`, 404);
        }
        if (ticket.quota < item.qty) {
          throw new AppError(`Insufficient quota for "${ticket.name}"`, 400);
        }

        await ticket.decrement("quota", { by: item.qty, transaction: t });
        totalAmount += ticket.price * item.qty;
        orderItemsPayload.push({
          ticketTypeId: ticket.id,
          qty: item.qty,
          priceSnapshot: ticket.price,
        });
      }

      const orderCode = `KRC-${Date.now()}-${crypto.randomBytes(3).toString("hex").toUpperCase()}`;
      const order = await Order.create(
        { customerId: req.user.id, orderCode, totalAmount, status: "paid" },
        { transaction: t },
      );

      await OrderItem.bulkCreate(
        orderItemsPayload.map((row) => ({ ...row, orderId: order.id })),
        { transaction: t },
      );

      return Order.findByPk(order.id, {
        include: [{ model: OrderItem, as: "items" }],
        transaction: t,
      });
    });

    res.status(201).json({ message: "Order completed", data: created });
  } catch (err) {
    next(err);
  }
};
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Tidak menggabungkan `ticketTypeId` duplikat di array `items`**: user yang mengirim 2 baris dengan `ticketTypeId` sama bisa mengecoh validasi awal jika tidak dikunci & dikurangi secara berurutan.
- **Menghitung omzet organizer termasuk order `cancelled`**: pastikan query agregasi menyaring `Orders.status = 'paid'`.
- **Memakai `Date.now()` saja sebagai `orderCode`**: tambahkan suffix random hex agar tidak bentrok ketika 2 order masuk di milidetik yang sama.

## Checklist Pemahaman

- [ ] Pembelian tiket multi-item berjalan atomik, mengurutkan lock ID, dan mencatat `priceSnapshot`
- [ ] Pembatalan order mengembalikan kuota tiket secara aman dan mencegah cancel berulang
- [ ] Laporan penjualan organizer dihitung lewat agregasi SQL dan proyek siap di-deploy ke Render

---

[← Kembali ke Daftar Lessons](../README.md)
