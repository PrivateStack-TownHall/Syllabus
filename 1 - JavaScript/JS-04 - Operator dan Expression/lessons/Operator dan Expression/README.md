# Operator dan Expression di JavaScript

## Tujuan Pembelajaran

- Mampu menggunakan operator aritmatika (`+`, `-`, `*`, `/`, `%`, `**`) termasuk operator modulus (`%`) untuk pengecekan ganjil/genap dan kelipatan
- Memahami perbedaan *prefix increment* (`++x`) dan *postfix increment* (`x++`)
- Mampu menggabungkan kondisi menggunakan operator perbandingan dan logika (`&&`, `||`, `!`) beserta konsep *short-circuit evaluation*
- Memahami *operator precedence* (prioritas eksekusi operator) dan penggunaan tanda kurung `()` agar ekspresi tidak ambigu

## Gambaran & Alur Konsep

Operator memproses satu atau lebih nilai (*operand*) menjadi nilai baru (*expression*). Memahami urutan prioritas operator (*precedence*) serta perilaku khusus seperti `++x` vs `x++` dan *short-circuit* pada `&&` / `||` mencegah kesalahan perhitungan yang sangat halus.

```mermaid
flowchart LR
    EXP["Expression"] --> ARIT["Aritmatika: + - * / % **"]
    EXP --> INC["Increment: ++x (Prefix) vs x++ (Postfix)"]
    EXP --> CMP["Perbandingan: === !== > < >= <="]
    EXP --> LOG["Logika: && || ! (Short-Circuit)"]
    ARIT --> PREC["Operator Precedence & Kurung ()"]
    LOG --> PREC
```

## Pembahasan Materi Inti

### 1. Operator Aritmatika & Kekuatan Modulus (`%`)

Selain `+`, `-`, `*`, `/`, dan pangkat `**`, operator **modulus (`%`)** mengembalikan **sisa pembagian**. Modulus adalah salah satu operator paling serbaguna di pemrograman:
- Cek genap: `angka % 2 === 0`
- Cek ganjil: `angka % 2 !== 0`
- Cek kelipatan 3 dan 5: `angka % 3 === 0 && angka % 5 === 0`
- Mengambil digit terakhir angka: `127 % 10 === 7`

```js
console.log(10 + 3, 10 - 3, 10 * 3, 10 / 4, 10 % 3, 2 ** 3);
// 13 7 30 2.5 1 8
```

### 2. Increment Prefix (`++x`) vs Postfix (`x++`)

Keduanya menaikkan nilai variabel sebesar `1`, tetapi **nilai yang dikembalikan ekspresinya berbeda**:
- **Prefix (`++x`)**: naikkan nilai `x` **dulu**, baru kembalikan nilai barunya.
- **Postfix (`x++`)**: kembalikan nilai lama `x` **dulu**, baru naikkan nilai `x` setelahnya.

```js
let a = 5;
const hasilPrefix = ++a;  // a jadi 6, hasilPrefix = 6

let b = 5;
const hasilPostfix = b++; // hasilPostfix = 5, lalu b jadi 6
console.log({ a, hasilPrefix, b, hasilPostfix });
```

### 3. Operator Logika (`&&`, `||`, `!`) & Short-Circuit

- **`&&` (AND)**: bernilai `true` hanya jika **semua** kondisi `true`. Berhenti evaluasi begitu menemukan nilai *falsy* pertama (*short-circuit*).
- **`||` (OR)**: bernilai `true` jika **minimal satu** kondisi `true`. Berhenti evaluasi begitu menemukan nilai *truthy* pertama.
- **`!` (NOT)**: membalik nilai boolean (`!true === false`).
- **`??` (Nullish Coalescing)**: memilih nilai fallback hanya bila sisi kiri `null` atau `undefined` (aman untuk angka `0` dan string `""`).

```js
const umur = 20;
const punyaSIM = true;
const bolehMenyetir = umur >= 17 && punyaSIM; // true
```

### 4. Operator Precedence (Prioritas Eksekusi)

Sama seperti matematika, tidak semua operator dieksekusi dari kiri ke kanan begitu saja. Kurung `()` selalu diprioritaskan paling tinggi, diikuti `!` / `++`, pangkat `**`, perkalian/pembagian/modulus (`*`, `/`, `%`), penjumlahan/pengurangan (`+`, `-`), perbandingan (`<`, `===`), lalu `&&` lebih tinggi daripada `||`!

```js
console.log(2 + 3 * 4);       // 14 (bukan 20! karena * lebih tinggi dari +)
console.log((2 + 3) * 4);     // 20 (kurung memaksa + jalan dulu)
console.log(true || false && false); // true (karena && jalan dulu -> true || false)
```

## Contoh Implementasi Lengkap

Contoh program evaluasi kelayakan promo belanja yang menggabungkan aritmatika, modulus, prefix/postfix, logika `&&`/`||`/`!`, dan precedence dengan tanda kurung:

```js
const totalBelanja = 250000;
const isMember = true;
const punyaKupon = false;
let jumlahItem = 4;

// Postfix & Prefix
const itemSebelumBonus = jumlahItem++; // 4, lalu jumlahItem jadi 5
const itemSetelahBonus = ++jumlahItem; // jumlahItem jadi 6, bernilai 6

// Modulus: cek apakah jumlahItem genap
const isGenap = itemSetelahBonus % 2 === 0;

// Logika + Precedence dengan kurung eksplisit
const dapatDiskon = totalBelanja >= 200000 && (isMember || punyaKupon);
const potongan = dapatDiskon ? totalBelanja * 0.1 : 0;
const totalBayar = totalBelanja - potongan;

console.log({ itemSebelumBonus, itemSetelahBonus, isGenap, dapatDiskon, totalBayar });
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Mengandalkan ingatan precedence untuk ekspresi panjang tanpa tanda kurung `()`:**
  *Penyebab:* Ekspresi seperti `a || b && c` atau `2 + 3 * 4 ** 2` mudah disalahpahami pembaca kode.
  *Solusi:* Tambahkan tanda kurung eksplisit `(a || b) && c` atau `2 + (3 * (4 ** 2))` agar niat kode 100% jelas.
- **Menggunakan `||` untuk nilai default padahal `0` atau `""` adalah nilai sah:**
  *Penyebab:* `const skor = inputSkor || 10;` akan menimpa `0` menjadi `10` karena `0` bersifat falsy.
  *Solusi:* Gunakan nullish coalescing `const skor = inputSkor ?? 10;` agar hanya `null`/`undefined` yang memakai nilai default.
- **Menulis perbandingan berantai seperti matematika (`10 < x < 20`):**
  *Penyebab:* Di JS, `10 < x` dievaluasi jadi boolean (`true`/`false`), lalu dibandingkan `< 20` (`true < 20` -> `1 < 20` -> selalu `true`!).
  *Solusi:* Pisahkan dengan `&&`: `x > 10 && x < 20`.
- **Menggunakan `=` (assignment) alih-alih `===` (perbandingan) di dalam kondisi:**
  *Penyebab:* `if (status = "aktif")` tidak membandingkan, melainkan mengubah variabel `status` dan selalu bernilai truthy.
  *Solusi:* Selalu gunakan `===` untuk perbandingan kesetaraan.

## Checklist Pemahaman

- [ ] Mampu memakai seluruh operator aritmatika termasuk `%` (modulus) dan `**` (pangkat)
- [ ] Dapat memprediksi output ekspresi yang melibatkan `++x` (prefix) dan `x++` (postfix)
- [ ] Memahami tabel kebenaran dan *short-circuit* pada `&&`, `||`, `!`, serta perbedaan `||` vs `??`
- [ ] Memahami hierarki *operator precedence* dan membiasakan tanda kurung `()` untuk kejelasan

---

[← Kembali ke Daftar Lessons](../README.md)
