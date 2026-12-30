# Assignment 12 - Menambah dan Menghapus Elemen di Awal Array

## Tujuan Pembelajaran

- Memahami fungsi method `shift()` dan `unshift()` pada array.
- Mampu menambahkan elemen ke awal array menggunakan `unshift()`.
- Mampu menghapus elemen pertama dari array menggunakan `shift()`.
- Mampu memanipulasi isi array menggunakan method bawaan JavaScript.

## Soal

Diberikan sebuah array yang berisi beberapa angka.

Buatlah sebuah program dengan langkah-langkah berikut:

1. Tambahkan sebuah elemen baru ke **awal array** menggunakan method `unshift()`.
2. Tampilkan isi array setelah proses penambahan.
3. Hapus elemen pertama menggunakan method `shift()`.
4. Tampilkan kembali isi array setelah proses penghapusan.

> **Catatan:** Fokus utama assignment ini adalah memahami cara kerja method `shift()` dan `unshift()` dalam memanipulasi elemen pada array.

## Result / Test Case

**Input**

```javascript
const numbers = [2, 3, 4];

numbers.unshift(1);
numbers.shift();
```

**Output**

```text
[1, 2, 3, 4]
[2, 3, 4]
```


## Panduan Pengerjaan

1. Buat file `.js` baru untuk soal ini dan tulis kode dengan rapi menggunakan `const` / `let` (hindari `var` kecuali diminta secara khusus oleh soal).
2. Jalankan program lewat terminal dengan `node <nama-file>.js` dan cocokkan output-nya dengan bagian **Result / Test Case**.
3. Uji juga dengan 1–2 variasi nilai input lain untuk memastikan logika kodemu tidak di-*hardcode*.

## Checklist Pengumpulan

- [ ] Program berjalan tanpa error saat dieksekusi dengan Node.js.
- [ ] Output cocok dengan seluruh contoh pada bagian **Result / Test Case**.


---

[← Kembali ke Daftar Assignment](../README.md)
