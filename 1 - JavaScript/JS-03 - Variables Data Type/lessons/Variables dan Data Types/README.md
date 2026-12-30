# Variables, Data Types, Scope, Hoisting, dan Coercion

## Tujuan Pembelajaran

- Memahami seluruh tipe data primitif di JavaScript (`string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`) serta pengecekannya dengan `typeof`
- Memahami perbedaan *scope* (`global`, `function`, `block`), *hoisting* pada `var`, dan *Temporal Dead Zone (TDZ)* pada `let`/`const`
- Memahami *implicit type coercion* dan cara melakukan konversi eksplisit (`Number()`, `String()`, `Boolean()`)
- Memahami perbedaan kritis antara perbandingan longgar (`==`) dan perbandingan ketat (`===`)

## Gambaran & Alur Konsep

Memahami cara JavaScript menyimpan nilai primitif, mengatur ruang lingkup variabel (*scope*), mengangkat deklarasi (*hoisting*), dan mengonversi tipe secara otomatis (*coercion*) adalah fondasi utama untuk menghindari bug paling klasik di JavaScript.

```mermaid
flowchart TD
    JS["Nilai & Variabel JS"] --> PRIM["7 Tipe Primitif: string, number, boolean, null, undefined, symbol, bigint"]
    JS --> SCOPE["Scope & Hoisting"]
    JS --> COER["Coercion & Perbandingan"]
    SCOPE --> VAR["var: Function Scope + Hoisted (undefined)"]
    SCOPE --> LC["let / const: Block Scope + TDZ"]
    COER --> STRICT["Selalu utamakan === daripada =="]
```

## Pembahasan Materi Inti

### 1. Tipe Data Primitif, `null` vs `undefined`, dan Template String

Tipe data primitif menyimpan nilai tunggal secara langsung (*immutable*). Yang paling sering digunakan setiap hari adalah `string`, `number`, `boolean`, `null`, dan `undefined`.
- **`undefined`**: nilai default dari JavaScript saat variabel sudah dideklarasikan tetapi belum diisi (`let x;`).
- **`null`**: nilai kosong yang **sengaja ditetapkan** oleh programmer (`let diskon = null;`) untuk menandakan "tidak ada data".

Untuk menyisipkan variabel ke dalam string, gunakan *template literal* (backtick `` `...` ``) dan `${...}` alih-alih merangkai tanda `+` berulang:

```js
const nama = "Vincent";
const umur = 25;
console.log(`Nama saya ${nama}, umur ${umur} tahun.`);
console.log("Panjang nama:", nama.length); // 7
```

### 2. Scope, Hoisting `var`, dan Temporal Dead Zone (TDZ)

Saat JavaScript menjalankan kode, fase *creation* mengangkat deklarasi `var` ke puncak function/global scope dan langsung mengisinya dengan `undefined` (**hoisting**). Sebaliknya, `let` dan `const` terikat **block scope** (`{ ... }`) dan berada di dalam **Temporal Dead Zone (TDZ)** dari awal blok hingga baris deklarasinya — mengaksesnya lebih awal langsung memicu `ReferenceError`.

```js
console.log(pesanVar); // undefined (hoisted, tidak error)
var pesanVar = "Halo Sekolah Stack";
console.log(pesanVar); // "Halo Sekolah Stack"

// console.log(pesanLet); // ReferenceError: Cannot access 'pesanLet' before initialization (TDZ!)
let pesanLet = "Aman dengan let";
```

### 3. Implicit Type Coercion & Konversi Eksplisit

JavaScript sering mengonversi tipe data secara otomatis (*implicit coercion*) saat dua tipe berbeda dioperasikan:
- Operator `+` dengan salah satu sisi `string` berubah menjadi **penggabungan teks**: `"5" + 3 === "53"`.
- Operator aritmatika lain (`-`, `*`, `/`) mengubah string angka menjadi **number**: `"5" - 3 === 2`, `"6" / "3" === 2`.
- Boolean dikonversi menjadi angka (`true -> 1`, `false -> 0`) saat dijumlahkan dengan angka: `true + 1 === 2`.

Agar kode mudah diprediksi, biasakan melakukan **konversi eksplisit**: `Number("5") + 3 === 8` atau `String(100)`.

### 4. Perbandingan `==` (Loose) vs `===` (Strict) & `Math.random()`

Operator `==` melakukan type coercion terlebih dahulu sebelum membandingkan (`"5" == 5` menghasilkan `true`, `0 == false` menghasilkan `true`), yang sering menimbulkan bug tersembunyi. Operator **`===`** membandingkan **nilai sekaligus tipe data** tanpa konversi otomatis (`"5" === 5` menghasilkan `false`).

Untuk menghasilkan bilangan bulat acak dalam rentang `1` sampai `10`, gunakan rumus standar:
```js
const angkaAcak = Math.floor(Math.random() * 10) + 1; // 1..10 inklusif
```

## Contoh Implementasi Lengkap

Contoh program berikut mendemonstrasikan pengecekan tipe, perbedaan `==` vs `===`, implicit coercion vs konversi eksplisit, block scope, dan generator angka acak `1–10`:

```js
const produk = "Keyboard Mechanical";
const harga = 750000;
const tersedia = true;
const diskon = null;
let catatan;

console.log(typeof produk, typeof harga, typeof tersedia, diskon === null, typeof catatan);

// Implicit coercion vs konversi eksplisit
console.log(""5" + 3 =", "5" + 3);               // "53" (penggabungan string)
console.log(""5" - 3 =", "5" - 3);               // 2    (konversi ke number)
console.log("Number("5") + 3 =", Number("5") + 3); // 8  (eksplisit, aman)

// Loose (==) vs Strict (===)
console.log("5 == "5" :", 5 == "5");   // true
console.log("5 === "5":", 5 === "5");  // false

// Block scope let/const
if (tersedia) {
  const pesanBlok = `Produk ${produk} (${produk.length} karakter) siap dipesan!`;
  console.log(pesanBlok);
}

// Angka acak 1 sampai 10
const undian = Math.floor(Math.random() * 10) + 1;
console.log("Nomor undian (1-10):", undian);
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Menggunakan `==` untuk membandingkan input form atau ID:**
  *Penyebab:* `"" == 0` dan `false == "0"` bernilai `true` karena coercion otomatis.
  *Solusi:* Selalu gunakan `===` dan `!==`, dan konversi tipe input secara eksplisit dengan `Number(...)` bila perlu.
- **Membuat rumus angka acak `Math.floor(Math.random() * 10)` untuk rentang `1–10`:**
  *Penyebab:* `Math.random()` menghasilkan `[0, 1)`, sehingga dikali `10` dan di-`floor` menghasilkan `0..9`, bukan `1..10`.
  *Solusi:* Tambahkan `+ 1`: `Math.floor(Math.random() * 10) + 1`.
- **Salah mengira `NaN === NaN` bernilai `true`:**
  *Penyebab:* Menurut standar IEEE-754, `NaN` tidak pernah sama dengan apa pun, termasuk dirinya sendiri.
  *Solusi:* Gunakan `Number.isNaN(nilai)` untuk mengecek apakah suatu nilai adalah `NaN`.
- **Menggunakan `var` di dalam blok `if` atau `for` lalu bocor keluar blok:**
  *Penyebab:* `var` mengabaikan kurung kurawal `{ ... }` milik `if`/`for` karena hanya mengenal function scope.
  *Solusi:* Gunakan `const` dan `let` di seluruh kode JavaScript modern.

## Checklist Pemahaman

- [ ] Mampu membedakan semua tipe primitif termasuk perbedaan `null` dan `undefined`
- [ ] Memahami *block scope*, *hoisting* `var`, dan *Temporal Dead Zone (TDZ)* pada `let`/`const`
- [ ] Mampu memprediksi hasil *implicit type coercion* pada `+`, `-`, `*`, `/` dan mengutamakan konversi eksplisit
- [ ] Selalu menggunakan `===` / `!==` dibandingkan `==` / `!=`

---

[← Kembali ke Daftar Lessons](../README.md)
