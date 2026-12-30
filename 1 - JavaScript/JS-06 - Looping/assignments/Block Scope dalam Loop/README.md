# Assignment 6 - Block Scope dalam Perulangan

## Tujuan Pembelajaran

- Memahami perbedaan scope pada `var` dan `let`.
- Memahami konsep block scope dalam JavaScript.
- Mampu menganalisis perilaku variabel di dalam perulangan (`loop`).
- Memahami hubungan antara closure dan scope pada function.

## Soal

Buatlah dua buah perulangan `for` dengan ketentuan berikut:

1. Perulangan pertama menggunakan `var`.
2. Perulangan kedua menggunakan `let`.

Pada setiap iterasi, simpan sebuah **function** ke dalam sebuah array. Setelah seluruh proses perulangan selesai, panggil setiap function yang telah disimpan, kemudian amati hasil yang ditampilkan.

Selanjutnya, jelaskan mengapa hasil yang diperoleh dari penggunaan `var` dan `let` berbeda.

> **Catatan:** Fokus utama assignment ini adalah memahami perbedaan **function scope** dan **block scope**, serta bagaimana keduanya memengaruhi nilai variabel yang diakses oleh sebuah function (closure).

## Result / Test Case

**Contoh Output**

```text
var: 3
var: 3
var: 3

let: 0
let: 1
let: 2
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
