# Assignment 14 - Operator Logika dan Perbandingan

## Tujuan Pembelajaran

- Memahami penggunaan operator perbandingan.
- Memahami penggunaan operator logika.
- Memahami perbedaan antara operator `==` dan `===`.
- Mampu menganalisis hasil evaluasi sebuah ekspresi dalam JavaScript.

## Soal

Perhatikan potongan kode berikut.

```javascript
let x = 1;
let y = "1";

let z = x == y;
let p = y + x;
let q = x === y;
let r = y - x;
let total = undefined == false || true;
```

Tentukan hasil dari variabel berikut:

- `z`
- `p`
- `q`
- `r`
- `total`

Kemudian jelaskan **alasan** mengapa setiap variabel menghasilkan nilai tersebut.

> **Catatan:** Fokus utama assignment ini adalah memahami cara kerja operator perbandingan, operator logika, serta proses konversi tipe data (type coercion) dalam JavaScript.

## Result / Test Case

**Output yang Diharapkan**

- Nilai dari setiap variabel (`z`, `p`, `q`, `r`, dan `total`).
- Penjelasan mengenai alasan mengapa setiap ekspresi menghasilkan nilai tersebut.


## Panduan Pengerjaan

1. Buat file `.js` baru untuk soal ini dan tulis kode dengan rapi menggunakan `const` / `let` (hindari `var` kecuali diminta secara khusus oleh soal).
2. Jalankan program lewat terminal dengan `node <nama-file>.js` dan cocokkan output-nya dengan bagian **Result / Test Case**.
3. Uji juga dengan 1–2 variasi nilai input lain untuk memastikan logika kodemu tidak di-*hardcode*.

## Checklist Pengumpulan

- [ ] Program berjalan tanpa error saat dieksekusi dengan Node.js.
- [ ] Output cocok dengan seluruh contoh pada bagian **Result / Test Case**.


---

[← Kembali ke Daftar Assignment](../README.md)
