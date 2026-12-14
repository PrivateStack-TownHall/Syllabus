# Assignment 4 - CRUD Array of Object (Medium)

## Tujuan Pembelajaran

- Mampu menerapkan operasi Create, Read, Update, Delete pada array of object.
- Memahami penggunaan gabungan method `push`, `filter`, `map`, dan `find`.

## Soal

Buat program sederhana untuk mengelola array of object "buku" (`{id, judul, penulis}`) dengan fungsi:
- `tambahBuku(buku)` - menambah buku baru
- `hapusBuku(id)` - menghapus buku berdasarkan id
- `updateBuku(id, dataBaru)` - mengubah data buku berdasarkan id
- `cariBuku(id)` - mencari dan mengembalikan buku berdasarkan id

```js
let buku = [
  { id: 1, judul: "Laskar Pelangi", penulis: "Andrea Hirata" },
  { id: 2, judul: "Bumi Manusia", penulis: "Pramoedya Ananta Toer" },
];
```

## Result / Test Case

**Output (Contoh setelah tambahBuku, updateBuku, dan cariBuku(1))**

```text
{ id: 1, judul: "Laskar Pelangi (Edisi Revisi)", penulis: "Andrea Hirata" }
```

---

[← Kembali ke Daftar Assignment](../README.md)
