# Assignment 4 - IIFE vs Module Pattern (Medium)

## Tujuan Pembelajaran

- Memahami konsep IIFE (Immediately Invoked Function Expression).
- Memahami bagaimana ES6 Module menyembunyikan variabel dari scope global.
- Mampu membandingkan dua pendekatan encapsulation dalam JavaScript.

## Soal

Buat satu contoh kode menggunakan IIFE `(function(){...})()` untuk membungkus variabel privat (misal `counter`), lalu buat ulang versi yang sama menggunakan ES6 Module (`export`/`import`). Jelaskan dalam komentar perbedaan cara keduanya menyembunyikan variabel dari scope global.

```js
// Versi IIFE
const counterModule = (function () {
  let counter = 0;
  return {
    increment: () => ++counter,
  };
})();
```

## Result / Test Case

**Output (Contoh)**

```text
1
2
```

Kedua versi (IIFE dan ES6 Module) harus menghasilkan output yang sama, namun variabel `counter` tidak bisa diakses langsung dari luar function/module.

---

[← Kembali ke Daftar Assignment](../README.md)
