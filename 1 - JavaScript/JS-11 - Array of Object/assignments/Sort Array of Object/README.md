# Assignment 2 - Sort Array of Object

## Gambaran Tugas

Secara default, `.sort()` di JavaScript mengurutkan berdasarkan urutan teks (alfabetis/UTF-16) dan **memutasi array aslinya**. Untuk mengurutkan array of objects berdasarkan properti angka seperti `harga`, kita wajib mengirim *compare function* `(a, b) => a.harga - b.harga`.

## Persiapan & File Kerja

- Buat file `sort-produk.js`.
- Jalankan dengan perintah `node sort-produk.js`.

## Spesifikasi & Aturan

- Gunakan array `produk` pada starter code di bawah.
- Urutkan produk dari **harga termurah ke termahal** (*ascending*) memakai `.sort((a, b) => a.harga - b.harga)`.
- Saran best practice: salin array terlebih dahulu dengan spread `[...produk].sort(...)` (atau `.toSorted(...)`) agar array asli `produk` tidak ikut berubah.
- Cetak array hasil pengurutan dengan `console.log`.

**Data Awal (`produk`):**

```js
const produk = [
  { nama: "Mouse", harga: 150000 },
  { nama: "Keyboard", harga: 400000 },
  { nama: "Monitor", harga: 1200000 },
  { nama: "Mousepad", harga: 50000 },
];
```

## Langkah Pengerjaan

1. Salin array `produk` ke `sort-produk.js`.
2. Buat `const produkTerurut = [...produk].sort((a, b) => a.harga - b.harga);`.
3. Cetak `console.log(produkTerurut);` dan jalankan `node sort-produk.js`.
4. Pastikan urutan mulai dari `Mousepad` (50000), `Mouse` (150000), `Keyboard` (400000), hingga `Monitor` (1200000).

## Hasil yang Diharapkan

Output di terminal:

```text
[
  { nama: "Mousepad", harga: 50000 },
  { nama: "Mouse", harga: 150000 },
  { nama: "Keyboard", harga: 400000 },
  { nama: "Monitor", harga: 1200000 }
]
```

### Hal yang Perlu Diperhatikan

Untuk mengurutkan dari termahal ke termurah (*descending*), cukup balik rumusnya menjadi `(a, b) => b.harga - a.harga`.

## Checklist Pengumpulan

- [ ] Menggunakan compare function `(a, b) => a.harga - b.harga`.
- [ ] Mengurutkan dengan benar secara numerik (bukan urutan string).
- [ ] Output menampilkan produk dari termurah ke termahal sesuai spesifikasi.

---

[← Kembali ke Daftar Assignment](../README.md)
