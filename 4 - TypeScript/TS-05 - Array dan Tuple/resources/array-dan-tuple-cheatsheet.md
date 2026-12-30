# Cheatsheet — Array & Tuple

## 1. Perbandingan Sintaks Array & Tuple

| Kebutuhan | Sintaks TypeScript | Contoh Valid |
| --- | --- | --- |
| Array angka (shorthand) | `number[]` | `[1, 2, 3]` |
| Array angka (generic) | `Array<number>` | `[80, 90, 100]` |
| Array union | `(string \| number)[]` atau `Array<string \| number>` | `["A", 1, "B"]` |
| Readonly array | `readonly string[]` atau `ReadonlyArray<string>` | `["merah", "biru"]` |
| Tuple sederhana | `[string, number]` | `["Vincent", 25]` |
| Labeled tuple | `[nama: string, umur: number]` | `["Vincent", 25]` |
| Readonly tuple | `readonly [number, number]` | `[10, 20]` |
| Tuple optional element | `[string, number, string?]` | `["Vincent", 25]` atau `["Budi", 22, "b@e.com"]` |
| Array of tuple | `[string, number][]` | `[["Vincent", 90], ["Budi", 85]]` |
| Tuple dengan rest element | `[string, ...number[]]` | `["Vincent", 90, 85, 88]` |

---

## 2. Method Array: Mutating vs Non-Mutating pada `readonly`

| Method | Memutasi Array Asli? | Boleh di `readonly T[]`? | Alternatif Aman (Immutable) |
| --- | --- | --- | --- |
| `.push()` / `.pop()` | Ya | Tidak | `[...arr, itemBaru]` / `arr.slice(0, -1)` |
| `.splice()` | Ya | Tidak | `.toSpliced()` atau `.filter()` |
| `.sort()` / `.reverse()` | Ya | Tidak | `[...arr].sort()` atau `.toSorted()` |
| `.map()` / `.filter()` | Tidak | **Ya** | — |
| `.reduce()` / `.find()` | Tidak | **Ya** | — |
| `.slice()` / `.includes()` | Tidak | **Ya** | — |

---

## 3. Destructuring & Pola Umum Tuple

```ts
// Destructuring tuple otomatis membawa tipe masing-masing elemen
const koordinat: [number, number] = [10, 20];
const [x, y] = koordinat; // x: number, y: number

// Destructuring tuple dengan rest element
const nilaiSiswa: [string, ...number[]] = ["Vincent", 90, 85, 88];
const [nama, ...daftarSkor] = nilaiSiswa;
// nama: string, daftarSkor: number[]

// Function yang mengembalikan lebih dari satu nilai (seperti useState di React)
function bagiDenganSisa(a: number, b: number): [hasil: number, sisa: number] {
  return [Math.floor(a / b), a % b];
}
const [hasil, sisa] = bagiDenganSisa(17, 5); // hasil = 3, sisa = 2
```

---

## 4. Kapan Pakai Array, Tuple, atau Object?

| Struktur | Ciri Data | Contoh Kasus Nyata |
| --- | --- | --- |
| `T[]` (Array) | Banyak item bertipe sama, panjang berubah-ubah | Daftar produk, antrean tugas, daftar skor |
| `[T, U]` (Tuple) | Jumlah elemen tetap (2–3), urutan bermakna | Koordinat `[lat, lng]`, pasangan `[key, val]`, `[state, setState]` |
| `Object` / `interface` | Banyak atribut dengan nama bermakna | Data user, produk, pesanan e-commerce |

---

## 5. Kode Error Umum Array & Tuple

| Kode | Penyebab | Solusi |
| --- | --- | --- |
| `TS2322` | Jumlah elemen atau urutan tipe tuple tidak cocok | Pastikan jumlah & posisi tipe sesuai deklarasi tuple |
| `TS2339` | Memanggil `.push()` pada `readonly T[]` | Gunakan spread `[...arr, baru]` untuk membuat array baru |
| `TS2542` | Menimpa elemen `arr[0] = ...` pada `readonly T[]` | Gunakan `.map()` untuk menghasilkan salinan yang diperbarui |
| `TS1257` | Elemen wajib diletakkan setelah elemen opsional tuple | Pindahkan elemen `?` ke posisi akhir |
| `TS2345` | Memasukkan elemen salah tipe lewat `.push()` | Samakan tipe elemen dengan tipe array `T` |

---

## 6. Tips Cepat

1. Selalu beri tipe eksplisit pada array kosong: `const hasil: number[] = [];`.
2. Gunakan `readonly [T, U]` untuk tuple yang tidak boleh diubah setelah dibuat.
3. Aktifkan `"noUncheckedIndexedAccess": true` di proyek serius agar `arr[0]` bertipe `T | undefined` sehingga mencegah bug akses indeks di luar batas.

---

[← Kembali ke Daftar Resources](./README.md)
