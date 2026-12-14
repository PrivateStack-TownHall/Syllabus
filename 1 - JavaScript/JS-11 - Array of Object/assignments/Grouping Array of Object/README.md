# Assignment 5 - Grouping Array of Object (Hard)

## Tujuan Pembelajaran

- Memahami penggunaan `reduce()` untuk mengelompokkan (grouping) data.
- Mampu mengubah array of object menjadi object hasil agregasi.

## Soal

Diberikan array of object transaksi berikut, gunakan `reduce()` untuk mengelompokkan total `jumlah` berdasarkan `kategori` menjadi satu object.

```js
const transaksi = [
  { kategori: "makanan", jumlah: 50000 },
  { kategori: "transportasi", jumlah: 20000 },
  { kategori: "makanan", jumlah: 100000 },
  { kategori: "transportasi", jumlah: 30000 },
];
```

## Result / Test Case

**Output (Contoh)**

```text
{
  makanan: 150000,
  transportasi: 50000
}
```

---

[← Kembali ke Daftar Assignment](../README.md)
