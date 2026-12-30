# Assignment 5 - Hoisting pada `var`

## Tujuan Pembelajaran

- Memahami konsep hoisting pada JavaScript.
- Memahami perilaku variabel yang dideklarasikan menggunakan `var`.
- Mampu membedakan proses deklarasi dan inisialisasi variabel.
- Mampu menjelaskan hasil yang ditampilkan akibat mekanisme hoisting.

## Soal

Buatlah sebuah program yang membuktikan konsep **hoisting** pada variabel yang dideklarasikan menggunakan `var`.

Cobalah mengakses variabel **sebelum** variabel tersebut dideklarasikan, kemudian tampilkan kembali nilainya **setelah** variabel diberikan nilai.

Selanjutnya, jelaskan mengapa hasil yang ditampilkan sebelum dan sesudah deklarasi berbeda.

> **Catatan:** Fokus utama assignment ini adalah memahami bahwa deklarasi variabel dengan `var` akan diangkat (_hoisted_) ke bagian atas scope, sedangkan proses pemberian nilai (inisialisasi) tetap dilakukan pada baris tempat variabel tersebut ditulis.

## Result / Test Case

**Contoh Output**

```text
undefined
Halo Sekolah Stack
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
