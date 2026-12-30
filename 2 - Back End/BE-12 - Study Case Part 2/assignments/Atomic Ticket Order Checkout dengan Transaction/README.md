# Assignment 2 - Atomic Ticket Order Checkout dengan Transaction

## Gambaran Tugas

Bangun alur transaksi inti **KarcisKu**: pembelian tiket multi-item (`POST /api/orders`) dan pembatalan pesanan (`PATCH /api/orders/:id/cancel`). Seluruh perubahan kuota tiket dan pembuatan catatan order wajib berjalan di dalam **Sequelize Managed Transaction** dengan *row-level locking*.

## Prasyarat & Struktur Folder

```txt
karcisku-api/src/
├── controllers/
│   └── order.controller.js
└── routes/
    └── order.routes.js
```

## Langkah Pengerjaan

1. **Langkah 1 — Implementasikan `POST /api/orders` (`customer`, `admin`)**:
   - Terima `{ "items": [{ "ticketTypeId": 11, "qty": 2 }, { "ticketTypeId": 12, "qty": 1 }] }` (maksimal mis. 10 tiket per item).
   - Gabungkan duplikat `ticketTypeId` dan urutkan berdasarkan `ticketTypeId ASC`.
   - Di dalam `sequelize.transaction`:
     - Kunci tiap `TicketType` dengan `lock: t.LOCK.UPDATE` dan muat `event`.
     - Tolak jika tiket tidak ditemukan atau `ticket.event.status !== "published"` (`404`).
     - Tolak jika `ticket.quota < item.qty` (`400 Insufficient quota`).
     - Kurangi `ticket.quota` dan akumulasikan `totalAmount` dari `ticket.price * item.qty`.
     - Buat `Order` dengan `orderCode` unik (`KRC-...`) dan simpan `OrderItems` beserta `priceSnapshot`.
2. **Langkah 2 — Implementasikan `PATCH /api/orders/:id/cancel`**:
   - Kunci `Order` beserta `items` di dalam transaksi.
   - Verifikasi pemilik order (`order.customerId === req.user.id || req.user.role === "admin"`, tolak `403` jika bukan).
   - Tolak `400` jika `order.status === "cancelled"`.
   - Ubah `order.status = "cancelled"` dan kembalikan `quota` masing-masing `TicketType`.

## Spesifikasi Teknis & Contoh Input / Output

Contoh Request `POST /api/orders`:

```json
{
  "items": [
    { "ticketTypeId": 11, "qty": 2 },
    { "ticketTypeId": 12, "qty": 1 }
  ]
}
```

Contoh Response `201 Created`:

```json
{
  "message": "Order completed",
  "data": {
    "id": 1,
    "orderCode": "KRC-1735462000000-4A9F1C",
    "customerId": 4,
    "totalAmount": 750000,
    "status": "paid",
    "items": [
      { "ticketTypeId": 11, "qty": 2, "priceSnapshot": 150000 },
      { "ticketTypeId": 12, "qty": 1, "priceSnapshot": 450000 }
    ]
  }
}
```

## Panduan Pengujian Mandiri

1. Beli 2 tiket Early Bird (kuota awal `100`) + 1 tiket VIP (kuota awal `30`) → cek `GET /api/events/6`, pastikan kuota menjadi `98` dan `29`.
2. Uji *partial failure*: kirim 1 order berisi `[{ ticketTypeId: 11, qty: 1 }, { ticketTypeId: 12, qty: 999 }]` → order harus gagal `400` dan pastikan kuota tiket `11` **tetap `98`** (bukti rollback berhasil!).
3. Batalkan order pertama lewat `PATCH /api/orders/1/cancel` → kuota kembali ke `100` dan `30`. Coba cancel sekali lagi → wajib tertolak `400`.

## Checklist Pengumpulan

- [ ] Harga diambil murni dari database dan tersimpan sebagai `priceSnapshot`
- [ ] Gagalnya salah satu item membatalkan pemotongan kuota seluruh item lain dalam order tersebut
- [ ] Pembatalan order mengembalikan kuota dan menolak pembatalan ganda

---

[← Kembali ke Daftar Assignment](../README.md)
