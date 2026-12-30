# Cheatsheet — Array JavaScript

## 1. Operasi Dasar Mutasi Array (Ujung Awal vs Ujung Akhir)

| Method | Posisi | Aksi | Nilai Return |
| --- | --- | --- | --- |
| `arr.push(x)` | Akhir | Menambah elemen di akhir | Panjang array baru |
| `arr.pop()` | Akhir | Menghapus elemen terakhir | Elemen yang dihapus |
| `arr.unshift(x)` | Awal | Menambah elemen di indeks `0` | Panjang array baru |
| `arr.shift()` | Awal | Menghapus elemen di indeks `0` | Elemen yang dihapus |
| `arr.splice(idx, del, ...add)` | Bebas | Hapus/sisip di posisi mana saja | Array elemen yang dihapus |

---

## 2. Operasi Non-Mutating (Aman, Tidak Mengubah Array Asli)

| Method / Ekspresi | Kegunaan | Contoh |
| --- | --- | --- |
| `[...arr]` / `arr.slice()` | Menyalin array (shallow copy) | `const copy = [...angka];` |
| `arr.slice(start, end)` | Mengambil potongan (end eksklusif) | `[10, 20, 30, 40].slice(1, 3)` -> `[20, 30]` |
| `arr.includes(val)` | Cek apakah nilai ada (`true`/`false`) | `[1, 2, 3].includes(2)` -> `true` |
| `arr.indexOf(val)` | Indeks kemunculan pertama (`-1` jika tak ada) | `["a", "b"].indexOf("b")` -> `1` |
| `arr.join(sep)` | Gabungkan elemen jadi string | `["A", "B"].join(" - ")` -> `"A - B"` |
| `arr.at(-1)` | Ambil elemen terakhir dengan bersih | `[10, 20, 30].at(-1)` -> `30` |
| `Array.isArray(x)` | Memastikan `x` benar-benar array | `Array.isArray([])` -> `true` |

---

## 3. Resep Cepat Algoritma Array

```js
// 1. Swap dua elemen tanpa variabel temp
[arr[i], arr[j]] = [arr[j], arr[i]];

// 2. Membalik array secara manual
function balikManual(arr) {
  const hasil = [];
  for (let i = arr.length - 1; i >= 0; i--) hasil.push(arr[i]);
  return hasil;
}

// 3. Rotasi array ke kanan sebanyak k langkah
function rotasiKanan(arr, k) {
  if (arr.length === 0) return [];
  const geser = k % arr.length;
  return [...arr.slice(-geser), ...arr.slice(0, arr.length - geser)];
}

// 4. Hapus duplikat (cara modern 1 baris)
const unik = [...new Set([1, 2, 2, 3, 1])]; // [1, 2, 3]
```

---

## 4. Membandingkan Isi Array

Di JavaScript, `[1, 2] === [1, 2]` bernilai **`false`** karena yang dibandingkan adalah alamat referensi memorinya! Untuk membandingkan isi array primitif, cek panjang dan bandingkan tiap elemen dengan `.every((v, i) => v === arr2[i])`.

---

[← Kembali ke Daftar Resources](./README.md)
