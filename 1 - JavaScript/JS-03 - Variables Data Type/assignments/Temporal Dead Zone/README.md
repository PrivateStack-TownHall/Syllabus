# Assignment 17 - Temporal Dead Zone

## Tujuan Pembelajaran

- Memahami konsep _Temporal Dead Zone_ (TDZ) pada JavaScript.
- Memahami perilaku variabel yang dideklarasikan menggunakan `let` dan `const`.
- Mampu membedakan hoisting pada `var` dengan `let` dan `const`.
- Mampu menjelaskan penyebab terjadinya `ReferenceError` akibat TDZ.

## Soal

Buatlah sebuah program yang membuktikan konsep **Temporal Dead Zone (TDZ)** dengan mencoba mengakses sebuah variabel yang dideklarasikan menggunakan `let` **sebelum** variabel tersebut dideklarasikan.

Jalankan program tersebut, amati error yang muncul, kemudian jelaskan mengapa error tersebut dapat terjadi.

> **Catatan:** Fokus utama assignment ini adalah memahami bahwa variabel yang dideklarasikan menggunakan `let` dan `const` memang mengalami _hoisting_, tetapi tidak dapat diakses sebelum proses deklarasi selesai karena berada di dalam **Temporal Dead Zone (TDZ)**.

## Result / Test Case

**Contoh Output**

```text
ReferenceError: Cannot access 'skor' before initialization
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
