# Assignment 3 - Map ke Property Tertentu

## Gambaran Tugas

Method `.map()` mentransformasi setiap elemen di array menjadi bentuk baru dengan jumlah elemen yang sama persis. Kasus paling umum di frontend adalah mengekstrak satu properti (misalnya `nama` karyawan) dari array of objects untuk ditampilkan pada dropdown atau daftar label.

## Persiapan & File Kerja

- Buat file `map-karyawan.js`.
- Jalankan dengan perintah `node map-karyawan.js`.

## Spesifikasi & Aturan

- Gunakan array `karyawan` pada starter code di bawah.
- Gunakan `.map()` untuk menghasilkan array baru `namaKaryawan` yang hanya berisi string properti `nama`.
- Cetak `namaKaryawan` dengan `console.log(namaKaryawan)`.

**Data Awal (`karyawan`):**

```js
const karyawan = [
  { id: 1, nama: "Budi", gaji: 5000000 },
  { id: 2, nama: "Sari", gaji: 6000000 },
  { id: 3, nama: "Andi", gaji: 5500000 },
];
```

## Langkah Pengerjaan

1. Salin array `karyawan` ke `map-karyawan.js`.
2. Tulis `const namaKaryawan = karyawan.map((item) => item.nama);`.
3. Cetak `console.log(namaKaryawan);` dan jalankan `node map-karyawan.js`.
4. Pastikan hasilnya array berisi 3 string: `["Budi", "Sari", "Andi"]`.

## Hasil yang Diharapkan

Output di terminal:

```text
["Budi", "Sari", "Andi"]
```

## Checklist Pengumpulan

- [ ] Menggunakan `.map()` untuk mengambil properti `nama`.
- [ ] Array `karyawan` asli tetap utuh.
- [ ] Output menampilkan `["Budi", "Sari", "Andi"]`.

---

[← Kembali ke Daftar Assignment](../README.md)
