# Assignment 13 - Operasi Campuran Tipe Data

## Tujuan Pembelajaran

- Memahami konsep _implicit type coercion_ pada JavaScript.
- Memahami perbedaan perilaku operator aritmatika terhadap tipe data yang berbeda.
- Mampu menganalisis hasil operasi yang melibatkan tipe data `string` dan `number`.
- Mampu menjelaskan alasan di balik hasil yang diperoleh dari suatu operasi.

## Soal

Prediksikan terlebih dahulu hasil dari operasi berikut tanpa menjalankan program.

```javascript
"5" + 3;
"5" - 3;
```

Setelah itu, buktikan prediksimu menggunakan `console.log()`, kemudian jelaskan melalui komentar mengapa kedua operasi tersebut menghasilkan nilai yang berbeda.

> **Catatan:** Fokus utama assignment ini adalah memahami bagaimana JavaScript melakukan _implicit type coercion_ saat melakukan operasi dengan tipe data yang berbeda.

## Result / Test Case

**Input**

```javascript
console.log("5" + 3);
console.log("5" - 3);
```

**Output**

```text
53
2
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
