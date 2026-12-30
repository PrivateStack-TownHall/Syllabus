# Assignment 3 - Closure Counter

## Tujuan Pembelajaran

- Memahami konsep **closure** dalam JavaScript.
- Memahami hubungan antara function dan lexical scope.
- Mampu membuat function yang menyimpan state menggunakan closure.
- Mampu mengimplementasikan closure untuk menyelesaikan permasalahan sederhana.

## Soal

Buatlah sebuah **function** yang memanfaatkan konsep **closure** untuk membuat sebuah **counter**.

Counter harus tetap menyimpan nilai terakhirnya setiap kali function dipanggil, sehingga nilai counter akan terus bertambah pada setiap pemanggilan berikutnya.

> **Catatan:** Fokus utama assignment ini adalah memahami bagaimana **closure** memungkinkan sebuah function tetap mengakses variabel dari scope luarnya, meskipun function tersebut telah selesai dieksekusi.

## Result / Test Case

**Input**

```javascript
counter();
counter();
counter();
```

**Output**

```text
1
2
3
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
