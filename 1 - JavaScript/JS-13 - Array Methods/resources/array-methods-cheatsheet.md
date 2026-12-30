# Cheatsheet — Array Methods (Higher-Order Functions)

## 1. Matriks Pemilihan Array Method (Non-Mutating)

| Method | Input Callback | Return Value | Mengubah Array Asli? |
| --- | --- | --- | --- |
| `.forEach(fn)` | `(item, idx, arr) => void` | `undefined` | Tidak |
| `.map(fn)` | `(item, idx, arr) => newItem` | Array baru (panjang sama) | Tidak |
| `.filter(fn)` | `(item, idx, arr) => boolean` | Array baru (panjang ≤ asli) | Tidak |
| `.find(fn)` | `(item, idx, arr) => boolean` | 1 elemen pertama / `undefined` | Tidak |
| `.findIndex(fn)` | `(item, idx, arr) => boolean` | Indeks pertama / `-1` | Tidak |
| `.reduce(fn, init)` | `(acc, item, idx, arr) => nextAcc` | Nilai tunggal / Object / Array | Tidak |
| `.concat(...arrs)` | Array / nilai tambahan | Array gabungan baru | Tidak |
| `.some(fn)` | `(item) => boolean` | `boolean` (minimal 1 true) | Tidak |
| `.every(fn)` | `(item) => boolean` | `boolean` (semua true) | Tidak |
| `.flat(depth)` | kedalaman (default `1`) | Array baru yang diratakan | Tidak |

---

## 2. Contoh Cepat Setiap Method

```js
const angka = [1, 2, 3, 4, 5, 6];

angka.forEach((n) => console.log(n));                // cetak 1..6
const kuadrat = angka.map((n) => n * n);             // [1, 4, 9, 16, 25, 36]
const genap   = angka.filter((n) => n % 2 === 0);    // [2, 4, 6]
const gt3     = angka.find((n) => n > 3);            // 4
const idxGt3  = angka.findIndex((n) => n > 3);       // 3
const jumlah  = angka.reduce((acc, n) => acc + n, 0);// 21
const gabung  = [1, 2].concat([3, 4]);               // [1, 2, 3, 4]
```

---

## 3. Method Chaining yang Efisien

```js
// Tips performa: jalankan .filter() DULU baru .map() agar elemen yang diproses lebih sedikit!
const hasil = produk
  .filter((p) => p.stok > 0)
  .map((p) => ({ nama: p.nama, hargaDiskon: p.harga * 0.9 }));
```

---

## 4. Membedakan Method Mutating vs Non-Mutating

| Hati-Hati (MEMUTASI Array Asli) | Alternatif Aman (NON-MUTATING) |
| --- | --- |
| `.sort()` | `[...arr].sort()` atau `.toSorted()` |
| `.reverse()` | `[...arr].reverse()` atau `.toReversed()` |
| `.splice()` | `.filter()` / `.slice()` / `.toSpliced()` |
| `.push(x)` | `[...arr, x]` atau `.concat(x)` |

---

## 5. Checklist Debugging `.reduce()`

1. Apakah `initialValue` (argumen ke-2) sudah ditulis (`0`, `[]`, atau `{}`)?
2. Apakah setiap cabang di dalam callback melakukan `return acc`?
3. Apakah urutan parameter callback sudah benar: `(accumulator, currentItem)` — bukan terbalik?

---

[← Kembali ke Daftar Resources](./README.md)
