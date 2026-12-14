# Assignment 1 - Export Default vs Named Export (Easy)

## Tujuan Pembelajaran

- Memahami perbedaan antara `export default` dan `named export`.
- Mampu membuat dan mengimpor function dari file module terpisah.

## Soal

Buat file `math.js` yang meng-export satu function secara `default` (misal `kalikan`) dan satu function secara `named export` (misal `bagi`). Lalu import keduanya di file lain (`main.js`) dan panggil dengan angka 10 dan 2.

```js
// math.js
export default function kalikan(a, b) {
  return a * b;
}

export function bagi(a, b) {
  return a / b;
}
```

## Result / Test Case

**Output (Contoh)**

```text
20
5
```

---

[← Kembali ke Daftar Assignment](../README.md)
