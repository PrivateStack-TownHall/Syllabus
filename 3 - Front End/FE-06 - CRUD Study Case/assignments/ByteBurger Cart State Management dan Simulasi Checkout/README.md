# Assignment 4 - ByteBurger Cart State Management dan Simulasi Checkout

## Gambaran Tugas

Pada tahap puncak studi kasus **ByteBurger**, kamu akan menyatukan ke-6 halaman aplikasi dengan **manajemen state keranjang belanja global** (menggunakan `CartContext` + `useReducer`/`useState`, atau Redux Toolkit `cartSlice`) serta membangun alur **Simulasi Checkout** ke endpoint `POST /orders` pada `json-server`.

Setelah tugas ini selesai, pelanggan dapat menambahkan burger dari halaman daftar maupun halaman detail, memantau total item secara real-time lewat **Cart Bubble Badge** di `Navbar`, mengatur kuantitas item tanpa melampaui `stock` di halaman `/cart`, hingga menyelesaikan pesanan dan melihat struk konfirmasi order.

---

## Prasyarat & Struktur Folder

Pastikan seluruh fitur dari Assignment 1–3 sudah berjalan bersama `json-server` di port `4000`:

```bash
npx json-server@0.17.4 --watch data.json --port 4000
npm run dev
```

Lengkapi struktur proyek `byte-burger-app` seperti berikut:

```txt
src/
├── components/
│   ├── CartItemRow.jsx
│   ├── ConfirmDeleteModal.jsx
│   ├── MenuCard.jsx
│   ├── Navbar.jsx
│   └── ProductForm.jsx
├── context/
│   └── CartContext.jsx
├── layouts/
│   └── MainLayout.jsx
├── pages/
│   ├── CartPage.jsx
│   ├── CreateMenuPage.jsx
│   ├── EditMenuPage.jsx
│   ├── HomePage.jsx
│   ├── MenuDetailPage.jsx
│   └── MenuListPage.jsx
└── services/
    ├── order.service.js
    └── product.service.js
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Bangun Global Cart Store (`CartContext` atau `cartSlice`)**
   - Sediakan aksi inti: `addItem(product, qty)`, `updateQty(productId, nextQty)`, `removeItem(productId)`, dan `clearCart()`.
   - Hitung turunan `totalItems` (jumlah seluruh `qty` untuk badge `Navbar`) dan `grandTotal` (jumlah `price * qty`).
   - Opsional nilai tambah: sinkronkan isi `items` ke `localStorage` (`"byteburger_cart"`) agar isi keranjang tidak hilang saat pengguna menekan `F5`.
2. **Langkah 2 — Hubungkan Tombol Add to Cart & Cart Bubble di `Navbar`**
   - Tampilkan angka `totalItems` pada bubble merah/amber di samping ikon keranjang di `Navbar`.
   - Hubungkan tombol **Add to Cart** di `MenuListPage` dan `MenuDetailPage` ke `addItem()`. Batasi agar total kuantitas sebuah produk di keranjang tidak bisa melebihi `product.stock`.
3. **Langkah 3 — Bangun Halaman Keranjang (`/cart`)**
   - Jika keranjang kosong, tampilkan *Empty Cart State* lengkap dengan ilustrasi/ikon dan tombol `<Link to="/menu">Mulai Pesan Menu</Link>`.
   - Jika berisi item, tampilkan setiap baris produk dengan tombol `-` dan `+` (tombol `+` otomatis `disabled` ketika `item.qty >= item.stock`), tombol hapus item, subtotal per baris (`Rp (item.price * item.qty).toLocaleString("id-ID")`), serta panel ringkasan **Grand Total**.
4. **Langkah 4 — Kirim Transaksi Checkout ke `POST /orders`**
   - Buat `orderService.create(payload)` di `src/services/order.service.js`.
   - Saat tombol **Checkout Sekarang** diklik, kirim payload sesuai skema `orders` di `byte-burger-data.json`, kosongkan keranjang (`clearCart()`), dan tampilkan kartu **Ringkasan Pesanan Berhasil (Order Receipt)** berisi nomor ID order, daftar item, waktu transaksi, dan total pembayaran.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Kontrak Aksi Cart Store & Payload `POST /orders`

| Aksi Store | Parameter | Aturan Bisnis |
| --- | --- | --- |
| `addItem` | `(product, qty = 1)` | Jika sudah ada di cart, tambahkan `qty` maksimal sebesar `product.stock` |
| `updateQty` | `(productId, nextQty)` | Jika `nextQty <= 0` hapus item; jika `nextQty > stock` tahan di nilai `stock` |
| `removeItem` | `(productId)` | Menghapus baris produk dari keranjang |
| `clearCart` | `()` | Mengosongkan seluruh item setelah `POST /orders` sukses |

### Contoh Handler Checkout di `CartPage.jsx`

```jsx
const handleCheckout = async () => {
  if (items.length === 0 || isCheckingOut) return;
  setIsCheckingOut(true);
  setCheckoutError(null);

  try {
    const payload = {
      userId: 2, // Simulasi John Member dari byte-burger-data.json
      items: items.map((item) => ({
        productId: item.productId,
        name: item.name,
        qty: item.qty,
        price: Number(item.price),
      })),
      total: grandTotal,
      status: "completed",
      createdAt: new Date().toISOString(),
    };

    const createdOrder = await orderService.create(payload);
    clearCart();
    setCompletedOrder(createdOrder);
  } catch (err) {
    setCheckoutError("Checkout gagal diproses. Pastikan json-server pada port 4000 masih aktif.");
  } finally {
    setIsCheckingOut(false);
  }
};
```

### Aturan Perilaku UI

- **Sinkronisasi Real-Time:** Menekan tombol **Add to Cart** sebanyak 3 kali pada halaman `/menu` langsung menaikkan angka badge `Navbar` menjadi `3` seketika.
- **Batas Maksimum Stok:** Jika stok *Binary Beef Burger* adalah `10`, tombol `+` di `/cart` terkunci saat kuantitas menyentuh `10` dan menampilkan keterangan kecil `"Maks. stok tercapai"`.
- **Sinkronisasi saat Produk Dihapus Admin:** Jika sebuah produk dihapus melalui fitur Delete CRUD, pastikan item tersebut juga dibersihkan dari keranjang bila sebelumnya sudah dimasukkan.

---

## Panduan Pengujian Mandiri

1. Uji ke-6 rute aplikasi secara berurutan: `/` → `/menu` → `/menu/1` → `/menu/new` → `/menu/1/edit` → `/cart` baik di layar desktop (`1280px`) maupun mobile (`375px`).
2. Tambahkan 2 jenis burger dan 1 minuman ke keranjang: verifikasi angka pada **Cart Bubble Navbar** sama dengan penjumlahan seluruh `qty`, dan periksa perhitungan subtotal serta **Grand Total** di `/cart`.
3. Tekan tombol `+` terus-menerus pada produk berstok kecil hingga mencapai batas `stock`: pastikan tombol `+` menjadi `disabled`.
4. Klik **Checkout Sekarang**: pastikan request `POST http://localhost:4000/orders` mengembalikan status `201 Created`, badge keranjang di Navbar kembali `0`, struk pesanan tampil di layar, dan record baru tercatat di `http://localhost:4000/orders`.

---

## Checklist Pengumpulan

- [ ] Keranjang belanja dikelola secara terpusat (`CartContext` atau Redux Toolkit) dan menampilkan total kuantitas di **Cart Bubble Navbar**.
- [ ] Halaman `/cart` mendukung tambah/kurang `qty` dengan batas `stock`, hapus item, subtotal per item, dan **Grand Total** akurat.
- [ ] Tombol **Checkout** mengirim `POST /orders` ke `json-server`, mengosongkan keranjang, dan menampilkan ringkasan order berhasil.
- [ ] Seluruh 6 halaman (`/`, `/menu`, `/menu/:id`, `/menu/new`, `/menu/:id/edit`, `/cart`) berjalan end-to-end responsif tanpa error Console.

---

[← Kembali ke Daftar Assignment](../README.md)
