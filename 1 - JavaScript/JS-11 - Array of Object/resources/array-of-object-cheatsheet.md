# Cheatsheet — Array of Objects

## 1. Peta Cepat Operasi pada Array of Objects

| Tujuan | Method | Contoh 1 Baris |
| --- | --- | --- |
| Ambil semua item sesuai syarat | `.filter()` | `siswa.filter((s) => s.nilai > 75)` |
| Ambil 1 item pertama yang cocok | `.find()` | `buku.find((b) => b.id === 2)` |
| Ambil indeks item yang cocok | `.findIndex()` | `buku.findIndex((b) => b.id === 2)` |
| Ekstrak 1 properti ke array | `.map()` | `karyawan.map((k) => k.nama)` |
| Urutkan angka ascending | `[...arr].sort()` | `[...produk].sort((a, b) => a.harga - b.harga)` |
| Urutkan angka descending | `[...arr].sort()` | `[...produk].sort((a, b) => b.harga - a.harga)` |
| Urutkan string A–Z | `[...arr].sort()` | `[...produk].sort((a, b) => a.nama.localeCompare(b.nama))` |
| Cek apakah ada minimal 1 cocok | `.some()` | `produk.some((p) => p.stok === 0)` |
| Cek apakah SEMUA cocok | `.every()` | `siswa.every((s) => s.nilai >= 60)` |
| Jumlahkan 1 properti angka | `.reduce()` | `cart.reduce((sum, i) => sum + i.harga * i.qty, 0)` |

---

## 2. Template CRUD Immutable (Siap Pakai untuk JS & React)

```js
// CREATE (tambah item baru)
const tambahItem = (list, itemBaru) => [...list, itemBaru];

// READ (cari berdasarkan id)
const cariItem = (list, id) => list.find((item) => item.id === id);

// UPDATE (ubah sebagian properti secara aman)
const updateItem = (list, id, patch) =>
  list.map((item) => (item.id === id ? { ...item, ...patch } : item));

// DELETE (hapus berdasarkan id)
const hapusItem = (list, id) => list.filter((item) => item.id !== id);
```

---

## 3. Dua Pola Grouping Populer dengan `.reduce()`

```js
// Pola A: Jumlahkan angka per kategori -> { makanan: 150000, transportasi: 50000 }
const totalPerKategori = transaksi.reduce((acc, item) => {
  acc[item.kategori] = (acc[item.kategori] || 0) + item.jumlah;
  return acc;
}, {});

// Pola B: Kelompokkan daftar object per kategori -> { makanan: [...], transportasi: [...] }
const grupPerKategori = transaksi.reduce((acc, item) => {
  if (!acc[item.kategori]) acc[item.kategori] = [];
  acc[item.kategori].push(item);
  return acc;
}, {});
```

---

## 4. Konversi Array of Objects ke Lookup Map (Akses Cepat $O(1)$)

```js
const byId = Object.fromEntries(karyawan.map((k) => [k.id, k]));
// Sekarang byId[2] langsung menemukan Sari tanpa loop ulang!
```

---

[← Kembali ke Daftar Resources](./README.md)
