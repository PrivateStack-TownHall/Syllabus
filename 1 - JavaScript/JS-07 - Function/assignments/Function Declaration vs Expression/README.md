# Assignment 6 - Function Declaration vs Function Expression

## Tujuan Pembelajaran

- Memahami perbedaan antara _function declaration_ dan _function expression_.
- Mampu membuat function menggunakan kedua pendekatan tersebut.
- Memahami pengaruh _hoisting_ terhadap _function declaration_ dan _function expression_.
- Mampu menentukan kapan menggunakan _function declaration_ atau _function expression_.

## Soal

Buatlah dua buah function dengan ketentuan sebagai berikut:

1. Sebuah **function declaration**.
2. Sebuah **function expression**.

Kedua function harus menampilkan pesan yang berbeda ketika dipanggil.

Setelah itu, jelaskan perbedaan antara **function declaration** dan **function expression**, terutama dalam hal **hoisting** dan kapan masing-masing dapat dipanggil.

> **Catatan:** Fokus utama assignment ini adalah memahami perbedaan cara penulisan serta perilaku _hoisting_ pada **function declaration** dan **function expression**.

## Result / Test Case

**Input**

```javascript
declarationFunction();
expressionFunction();
```

**Output**

```text
Ini function declaration
Ini function expression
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
