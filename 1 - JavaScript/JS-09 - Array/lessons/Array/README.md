# Array, Manipulasi Dasar, dan Algoritma Array

## Tujuan Pembelajaran

- Mampu membuat array, mengakses/mengubah elemen berbasis indeks `0`, dan memanfaatkan properti `.length`
- Mampu menambah dan menghapus elemen di akhir (`push`/`pop`) maupun di awal (`unshift`/`shift`)
- Mampu menyusuri array dengan loop untuk menjumlahkan elemen, mencari nilai min/max, menyaring angka genap, dan menghapus duplikat
- Mampu mengimplementasikan algoritma manipulasi array manual seperti **Rotasi/Membalik Array** dan **Bubble Sort**

## Gambaran & Alur Konsep

**Array** menyimpan banyak data secara berurutan di bawah satu nama variabel dengan indeks berbasis nol (`0` hingga `length - 1`). Menguasai operasi dasar dan algoritma manual pada array (mencari max/min, hapus duplikat, rotasi, dan sorting) membangun insting pemecahan masalah sebelum memakai method tingkat tinggi.

```mermaid
flowchart LR
    START["unshift() / shift() (Awal Indeks 0)"] --> ARR["Array: [idx 0 | idx 1 | idx 2 | idx n-1]"]
    ARR --> END["push() / pop() (Akhir Indeks n-1)"]
    ARR --> ALG["Algoritma: Sum, Min/Max, Dedup, Rotasi, Bubble Sort"]
```

## Pembahasan Materi Inti

### 1. Indeks Berbasis Nol, `.length`, dan Akses Elemen

Elemen pertama array selalu berada di indeks `0`, dan elemen terakhir di indeks `arr.length - 1` (atau cara modern `arr.at(-1)`). Jika mengakses indeks di luar jangkauan, JavaScript mengembalikan `undefined`:

```js
const buah = ["Apel", "Jeruk", "Mangga"];
console.log(buah[0]);               // "Apel"
console.log(buah[buah.length - 1]); // "Mangga"
console.log(buah.at(-1));           // "Mangga"
console.log(buah.length);           // 3
```

### 2. Menambah & Menghapus Elemen: `push`/`pop` vs `unshift`/`shift`

Keempat method ini **memutasi** (mengubah langsung) array asli:
- **`push(item)`**: tambah ke **akhir** (cepat, $O(1)$).
- **`pop()`**: hapus & kembalikan elemen **akhir** (cepat, $O(1)$).
- **`unshift(item)`**: tambah ke **awal** (menggeser semua indeks ke kanan, $O(n)$).
- **`shift()`**: hapus & kembalikan elemen **awal** (menggeser semua indeks ke kiri, $O(n)$).

### 3. Pola Algoritma Array: Total, Min/Max, Genap, dan Hapus Duplikat

Saat mencari nilai terbesar/terkecil dalam array, **selalu inisialisasi `max = arr[0]` dan `min = arr[0]`** (jangan inisialisasi dengan `0`, karena akan salah jika semua angka di array bernilai negatif!).

Untuk menghapus duplikat secara manual, simpan elemen unik di array baru `unik` dengan mengecek `!unik.includes(item)` (atau shorthand modern `[...new Set(arr)]`):

```js
function hapusDuplikat(arr) {
  const unik = [];
  for (let i = 0; i < arr.length; i++) {
    if (!unik.includes(arr[i])) unik.push(arr[i]);
  }
  return unik;
}
```

### 4. Algoritma Bubble Sort & Rotasi Array

**Bubble Sort** membandingkan dua elemen bersebelahan (`arr[j]` dan `arr[j + 1]`) lalu menukarnya (*swap*) jika urutannya salah. Setelah setiap putaran loop luar, elemen terbesar "mengapung" ke posisi paling kanan:

```js
function bubbleSort(input) {
  const arr = [...input]; // salin agar input asli aman
  for (let i = 0; i < arr.length - 1; i++) {
    for (let j = 0; j < arr.length - 1 - i; j++) {
      if (arr[j] > arr[j + 1]) {
        [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]]; // swap modern
      }
    }
  }
  return arr;
}
```

## Contoh Implementasi Lengkap

Contoh program analisis array lengkap: hitung total, selisih terbesar–terkecil, hapus duplikat, dan urutkan dengan Bubble Sort:

```js
const dataAngka = [12, 5, 8, 12, 3, 20, 5];

function statistikArray(arr) {
  let total = 0;
  let max = arr[0];
  let min = arr[0];
  const genap = [];
  const unik = [];

  for (let i = 0; i < arr.length; i++) {
    const n = arr[i];
    total += n;
    if (n > max) max = n;
    if (n < min) min = n;
    if (n % 2 === 0) genap.push(n);
    if (!unik.includes(n)) unik.push(n);
  }

  return { total, max, min, selisih: max - min, genap, unik };
}

console.log(statistikArray(dataAngka));
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Menginisialisasi `let max = 0` saat mencari nilai terbesar:**
  *Penyebab:* Jika array berisi `[-10, -5, -2]`, hasil `max` akan salah menjadi `0` (padahal `0` tidak ada di array).
  *Solusi:* Selalu mulai dari elemen pertama: `let max = arr[0];` (setelah memastikan `arr.length > 0`).
- **Menggunakan `typeof arr` untuk mengecek apakah variabel adalah array:**
  *Penyebab:* `typeof [1, 2, 3]` mengembalikan `"object"`, bukan `"array"`.
  *Solusi:* Gunakan `Array.isArray(arr)`.
- **Menyalin array dengan `const salinan = arrAsli`:**
  *Penyebab:* Array adalah tipe referensi: mengubah `salinan.push(99)` otomatis mengubah `arrAsli` juga!
  *Solusi:* Buat salinan baru memakai spread `[...arrAsli]` atau `arrAsli.slice()`.
- **Akses indeks `arr[arr.length]` (off-by-one):**
  *Penyebab:* Indeks terakhir adalah `arr.length - 1`, sehingga `arr[arr.length]` selalu bernilai `undefined`.
  *Solusi:* Gunakan kondisi `i < arr.length` pada `for` dan `arr[arr.length - 1]` untuk elemen terakhir.

## Checklist Pemahaman

- [ ] Mampu mengakses elemen dengan indeks berbasis `0` dan mengecek panjang array via `.length`
- [ ] Memahami perbedaan `push`/`pop` (ujung akhir) dan `unshift`/`shift` (ujung awal)
- [ ] Mampu menulis loop manual untuk total, nilai max/min, selisih, filter genap, dan hapus duplikat
- [ ] Memahami alur perbandingan & pertukaran (*swap*) pada algoritma Bubble Sort dan rotasi array

---

[← Kembali ke Daftar Lessons](../README.md)
