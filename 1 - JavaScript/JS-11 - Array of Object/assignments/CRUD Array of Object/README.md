# Assignment 4 - CRUD Array of Object

## Gambaran Tugas

Operasi CRUD (*Create, Read, Update, Delete*) pada array of objects adalah pola dasar yang dipakai hampir di setiap aplikasi web dan state management. Latihan ini menggabungkan `push`, `find`, `map`, dan `filter` dalam satu program manajemen daftar buku.

## Persiapan & File Kerja

- Buat file `crud-buku.js`.
- Jalankan dengan perintah `node crud-buku.js`.

## Spesifikasi & Aturan

- Mulai dari array `buku` pada starter code di bawah.
- Implementasikan 4 fungsi berikut:
  - `tambahBuku(bukuBaru)`: menambahkan object buku `{ id, judul, penulis }` ke array `buku` (mis. `buku.push(bukuBaru)`).
  - `cariBuku(id)`: mengembalikan object buku yang memiliki `item.id === id` menggunakan `.find()`.
  - `updateBuku(id, dataBaru)`: memperbarui buku ber-`id` tertentu menggunakan `.map()` + spread `{ ...item, ...dataBaru }` agar properti lain yang tidak diubah tetap aman.
  - `hapusBuku(id)`: menghapus buku ber-`id` tertentu menggunakan `.filter((item) => item.id !== id)`.
- Uji skenario: tambah 1 buku baru, update buku `id: 1` menjadi `{ judul: "Laskar Pelangi (Edisi Revisi)" }`, hapus buku `id: 2`, lalu cetak `cariBuku(1)`.

**Data Awal (`buku`):**

```js
let buku = [
  { id: 1, judul: "Laskar Pelangi", penulis: "Andrea Hirata" },
  { id: 2, judul: "Bumi Manusia", penulis: "Pramoedya Ananta Toer" },
];
```

## Langkah Pengerjaan

1. Salin data awal `buku` ke `crud-buku.js`.
2. Buat fungsi `tambahBuku(bukuBaru)` untuk menambahkan data ke `buku`.
3. Buat fungsi `cariBuku(id)` memakai `buku.find((item) => item.id === id)`.
4. Buat fungsi `updateBuku(id, dataBaru)` memakai `buku = buku.map((item) => (item.id === id ? { ...item, ...dataBaru } : item))`.
5. Buat fungsi `hapusBuku(id)` memakai `buku = buku.filter((item) => item.id !== id)`.
6. Jalankan skenario uji (`tambahBuku`, `updateBuku(1, { judul: "Laskar Pelangi (Edisi Revisi)" })`, `hapusBuku(2)`, lalu `console.log(cariBuku(1))`) dan jalankan `node crud-buku.js`.

## Hasil yang Diharapkan

Output di terminal untuk `console.log(cariBuku(1))` setelah update:

```text
{ id: 1, judul: "Laskar Pelangi (Edisi Revisi)", penulis: "Andrea Hirata" }
```

### Hal yang Perlu Diperhatikan

Saat `updateBuku(1, { judul: "..." })` memakai `{ ...item, ...dataBaru }`, properti `id` dan `penulis` tetap terjaga tanpa perlu dikirim ulang.

## Checklist Pengumpulan

- [ ] Keempat fungsi (`tambahBuku`, `cariBuku`, `updateBuku`, `hapusBuku`) bekerja sesuai spesifikasi.
- [ ] `updateBuku` mempertahankan properti lama yang tidak ikut diubah.
- [ ] Hasil `cariBuku(1)` menampilkan buku dengan judul edisi revisi.

---

[← Kembali ke Daftar Assignment](../README.md)
