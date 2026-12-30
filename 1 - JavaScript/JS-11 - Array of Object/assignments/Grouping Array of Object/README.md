# Assignment 5 - Grouping Array of Object

## Gambaran Tugas

Method `.reduce()` tidak hanya dipakai untuk menjumlahkan angka — ia juga sangat ampuh untuk mengubah array of objects menjadi satu **object ringkasan (grouping/agregasi)**, seperti total pengeluaran per kategori.

## Persiapan & File Kerja

- Buat file `grouping-transaksi.js`.
- Jalankan dengan perintah `node grouping-transaksi.js`.

## Spesifikasi & Aturan

- Gunakan array `transaksi` pada starter code di bawah.
- Gunakan `.reduce((acc, item) => ..., {})` dengan nilai awal accumulator berupa object kosong `{}`.
- Pada setiap iterasi, tambahkan `item.jumlah` ke `acc[item.kategori]` (inisialisasi dari `0` jika key kategori belum ada: `acc[item.kategori] = (acc[item.kategori] || 0) + item.jumlah`).
- Pastikan selalu mengembalikan `acc` di akhir callback `.reduce()`.
- Cetak object hasil grouping dengan `console.log`.

**Data Awal (`transaksi`):**

```js
const transaksi = [
  { kategori: "makanan", jumlah: 50000 },
  { kategori: "transportasi", jumlah: 20000 },
  { kategori: "makanan", jumlah: 100000 },
  { kategori: "transportasi", jumlah: 30000 },
];
```

## Langkah Pengerjaan

1. Salin array `transaksi` ke `grouping-transaksi.js`.
2. Tulis `const totalPerKategori = transaksi.reduce((acc, item) => { ... return acc; }, {});`.
3. Di dalam callback, tulis `acc[item.kategori] = (acc[item.kategori] || 0) + item.jumlah;`.
4. Cetak `console.log(totalPerKategori);` dan jalankan `node grouping-transaksi.js`.
5. Verifikasi hasil: `makanan: 150000` dan `transportasi: 50000`.

## Hasil yang Diharapkan

Output di terminal:

```text
{
  makanan: 150000,
  transportasi: 50000
}
```

### Hal yang Perlu Diperhatikan

Kesalahan paling sering saat memakai `.reduce()` untuk grouping adalah **lupa `return acc;`** atau **lupa nilai awal `{}`** sebagai argumen kedua `.reduce()`.

## Checklist Pengumpulan

- [ ] Menggunakan `.reduce()` dengan initial value `{}`.
- [ ] Berhasil menjumlahkan `jumlah` untuk setiap `kategori` secara dinamis.
- [ ] Output mencetak `{ makanan: 150000, transportasi: 50000 }`.

---

[← Kembali ke Daftar Assignment](../README.md)
