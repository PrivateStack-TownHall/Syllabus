# Assignment 5 - Operator Precedence

## Tujuan Pembelajaran

- Memahami konsep _operator precedence_ pada JavaScript.
- Memahami urutan evaluasi operator dalam sebuah expression.
- Mampu menganalisis expression yang terdiri dari beberapa jenis operator.
- Mampu memprediksi hasil evaluasi sebuah expression sebelum program dijalankan.

## Soal

Perhatikan expression berikut.

```javascript
(3 + 4 * 2 > 10 && 5 < 6) || false;
```

Sebelum menjalankan program, **prediksikan terlebih dahulu** hasil dari expression tersebut beserta urutan proses evaluasinya.

Setelah itu, buktikan jawabanmu menggunakan `console.log()`, lalu jelaskan mengapa expression tersebut menghasilkan nilai tersebut berdasarkan aturan **operator precedence** di JavaScript.

> **Catatan:** Fokus utama assignment ini adalah memahami urutan prioritas operator (_operator precedence_) saat JavaScript mengevaluasi sebuah expression yang terdiri dari operator aritmatika, perbandingan, dan logika.

## Result / Test Case

**Input**

```javascript
console.log((3 + 4 * 2 > 10 && 5 < 6) || false);
```

**Output**

```text
true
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
