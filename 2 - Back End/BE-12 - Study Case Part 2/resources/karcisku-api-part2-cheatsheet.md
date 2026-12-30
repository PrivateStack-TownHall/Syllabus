# Cheatsheet — Transaksi Checkout, Agregasi & Final Checklist KarcisKu

## 1. Peta Lengkap Endpoint KarcisKu (Part 2)

| Method | Path | Akses | Deskripsi |
| --- | --- | --- | --- |
| `PATCH` | `/api/events/:id/poster` | Owner / Admin | Upload gambar poster event (Multer maks 2 MB) |
| `POST` | `/api/orders` | Customer / Admin | Checkout tiket multi-item secara atomik |
| `GET` | `/api/orders/me` | Auth | Daftar riwayat pesanan milik user aktif |
| `GET` | `/api/orders/:id` | Owner / Admin | Detail lengkap 1 pesanan |
| `PATCH` | `/api/orders/:id/cancel` | Owner / Admin | Batalkan pesanan & kembalikan kuota tiket |
| `GET` | `/api/organizer/summary` | Organizer / Admin | Laporan tiket terjual, sisa kuota, & pendapatan per event |

---

## 2. Pola Pembatalan Order + Restorasi Kuota Aman

```js
exports.cancelOrder = async (req, res, next) => {
  try {
    const result = await sequelize.transaction(async (t) => {
      const order = await Order.findByPk(req.params.id, {
        include: [{ model: OrderItem, as: "items" }],
        transaction: t,
        lock: t.LOCK.UPDATE,
      });

      if (!order) throw new AppError("Order not found", 404);
      if (order.customerId !== req.user.id && req.user.role !== "admin") {
        throw new AppError("Forbidden", 403);
      }
      if (order.status === "cancelled") {
        throw new AppError("Order is already cancelled", 400);
      }

      // Urutkan ticketTypeId sebelum increment agar urutan lock konsisten
      const sortedItems = [...order.items].sort((a, b) => a.ticketTypeId - b.ticketTypeId);
      for (const item of sortedItems) {
        await TicketType.increment("quota", {
          by: item.qty,
          where: { id: item.ticketTypeId },
          transaction: t,
        });
      }

      await order.update({ status: "cancelled" }, { transaction: t });
      return order;
    });

    res.status(200).json({ message: "Order cancelled and quota restored", data: result });
  } catch (err) {
    next(err);
  }
};
```

---

## 3. Query Agregasi Pendapatan Organizer (Hanya Order `paid`)

```js
const { QueryTypes } = require("sequelize");

const rows = await sequelize.query(
  `
  SELECT
    e.id AS "eventId",
    e.title,
    e.status,
    COALESCE((SELECT SUM(tt.quota) FROM "TicketTypes" tt WHERE tt."eventId" = e.id), 0)::INT AS "remainingQuota",
    COALESCE(SUM(CASE WHEN o.status = 'paid' THEN oi.qty ELSE 0 END), 0)::INT AS "ticketsSold",
    COALESCE(SUM(CASE WHEN o.status = 'paid' THEN oi.qty * oi."priceSnapshot" ELSE 0 END), 0)::INT AS "grossRevenue"
  FROM "Events" e
  LEFT JOIN "TicketTypes" t ON t."eventId" = e.id
  LEFT JOIN "OrderItems" oi ON oi."ticketTypeId" = t.id
  LEFT JOIN "Orders" o ON o.id = oi."orderId"
  WHERE e."organizerId" = :organizerId
  GROUP BY e.id
  ORDER BY e."createdAt" DESC
  `,
  {
    replacements: { organizerId: req.user.id },
    type: QueryTypes.SELECT,
  },
);
```

> Menggunakan *parameterized replacement* `:organizerId` pada `sequelize.query` tetap 100% aman dari SQL Injection sekaligus menghindari bug duplikasi jumlah `remainingQuota` pada multi-join!

---

## 4. Checklist Kelulusan Proyek Akhir Back End

- [ ] **Database & ERD**: 5 tabel termigrasi bersih dengan FK & constraint lengkap
- [ ] **Auth & RBAC**: Password di-hash `bcrypt`, JWT valid, registrasi memblokir `admin`, ownership check mencegah IDOR
- [ ] **Transaksi Atomik**: Checkout mengunci kuota (`FOR UPDATE`), mengambil harga dari DB (`priceSnapshot`), dan cancel mengembalikan kuota
- [ ] **Keamanan & Upload**: `helmet`, `cors` allowlist, `express-rate-limit`, dan `multer` tervalidasi
- [ ] **Deployment & Docs**: URL Render live (`/api/health` `200`), `README.md` lengkap, dan Postman Collection siap diuji

---

## 5. Snippet Otomatisasi Token & Pengujian Cepat di Postman

Tempel script berikut pada tab **Scripts → Post-response** di request `POST /api/auth/login` Postman agar `accessToken` otomatis tersimpan ke variabel collection `{{token}}`:

```js
if (pm.response.code === 200) {
  const body = pm.response.json();
  const token = body?.data?.accessToken;
  if (token) {
    pm.collectionVariables.set("token", token);
    console.log("JWT saved to {{token}}");
  }
}
```
