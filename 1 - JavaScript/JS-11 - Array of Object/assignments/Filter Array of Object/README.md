# Assignment 1 - Filter Array of Object

## Gambaran Tugas

Data dari API atau database hampir selalu berbentuk *array of objects* (misalnya daftar siswa, produk, atau transaksi). Method `.filter()` membuat array baru yang hanya berisi object yang memenuhi syarat tertentu tanpa mengubah array aslinya.

## Persiapan & File Kerja

- Buat file `filter-siswa.js`.
- Jalankan dengan perintah `node filter-siswa.js`.

## Spesifikasi & Aturan

- Gunakan array `siswa` pada starter code di bawah.
- Gunakan method `.filter()` untuk menyaring hanya siswa dengan `item.nilai > 75`.
- Simpan hasilnya ke variabel baru `siswaLulus` (jangan memutasi array `siswa` asli) lalu cetak dengan `console.log(siswaLulus)`.

**Data Awal (`siswa`):**

```js
const siswa = [
  { nama: "Andi", nilai: 80 },
  { nama: "Budi", nilai: 65 },
  { nama: "Citra", nilai: 90 },
  { nama: "Dedi", nilai: 70 },
];
```

## Langkah Pengerjaan

1. Salin array `siswa` ke `filter-siswa.js`.
2. Tulis `const siswaLulus = siswa.filter((item) => item.nilai > 75);`.
3. Cetak `console.log(siswaLulus);` dan jalankan `node filter-siswa.js`.
4. Verifikasi bahwa hanya `Andi` (80) dan `Citra` (90) yang tampil.

## Hasil yang Diharapkan

Output di terminal:

```text
[
  { nama: "Andi", nilai: 80 },
  { nama: "Citra", nilai: 90 }
]
```

### Hal yang Perlu Diperhatikan

Perhatikan perbedaan `> 75` vs `>= 75`: soal meminta nilai **di atas 75**, jadi siswa dengan nilai tepat `75` tidak ikut tersaring.

## Checklist Pengumpulan

- [ ] Menggunakan method `.filter()` dengan kondisi `nilai > 75`.
- [ ] Array `siswa` asli tidak dimodifikasi.
- [ ] Output menampilkan Andi dan Citra sesuai ekspektasi.

---

[← Kembali ke Daftar Assignment](../README.md)
