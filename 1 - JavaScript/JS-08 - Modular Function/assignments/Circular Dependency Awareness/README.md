# Assignment 5 - Circular Dependency Awareness (Hard)

## Tujuan Pembelajaran

- Memahami apa itu circular dependency antar module.
- Mampu mengidentifikasi masalah yang muncul akibat circular dependency.
- Mampu merestrukturisasi kode untuk menghindari circular dependency.

## Soal

Buat 2 file module (`a.js` dan `b.js`) yang saling import satu sama lain (circular dependency), jalankan, lalu jelaskan dalam komentar error atau perilaku aneh apa yang terjadi dan bagaimana cara memperbaikinya (misal dengan memindahkan logic yang dipakai bersama ke file ketiga `shared.js`).

## Result / Test Case

**Output (Contoh - sebelum diperbaiki)**

```text
undefined
```

**Output (Contoh - setelah diperbaiki dengan shared.js)**

```text
Hasil yang benar sesuai logic
```

Sertakan penjelasan tertulis (di dalam komentar kode) mengenai penyebab dan solusinya.

---

[← Kembali ke Daftar Assignment](../README.md)
