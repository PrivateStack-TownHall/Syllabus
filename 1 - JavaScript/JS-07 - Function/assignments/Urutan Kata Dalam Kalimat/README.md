# Assignment 12 - Membalik Urutan Kata dalam Kalimat

## Tujuan Pembelajaran

- Memahami function yang memproses data bertipe string.
- Mampu memanipulasi string menggunakan method JavaScript.
- Mampu mengolah data menjadi bentuk yang diinginkan menggunakan function.
- Mampu mengembalikan hasil menggunakan `return`.

## Soal

Buatlah sebuah **function** bernama `reverseSentence` yang menerima **satu parameter** berupa kalimat.

Function harus mengembalikan kalimat tersebut dengan **urutan kata yang dibalik**, tanpa mengubah susunan huruf pada setiap katanya.

Sebagai contoh:

```text
saya belajar javascript
```

menjadi

```text
javascript belajar saya
```

> **Catatan:** Fokus utama assignment ini adalah memahami cara memanipulasi string dengan memisahkan kata, membalik urutannya, kemudian menggabungkannya kembali menjadi sebuah kalimat.

## Result / Test Case

**Input**

```javascript
reverseSentence("saya belajar javascript");
```

**Output**

```text
javascript belajar saya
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
