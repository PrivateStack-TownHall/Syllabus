# Cheatsheet — Variables & Data Types

## 1. 7 Tipe Data Primitif JavaScript

| Tipe | Contoh | `typeof` | Falsy? |
| --- | --- | --- | --- |
| `string` | `"VICA"`, `""` | `"string"` | `""` adalah falsy |
| `number` | `42`, `3.14`, `NaN`, `Infinity` | `"number"` | `0`, `-0`, `NaN` adalah falsy |
| `boolean` | `true`, `false` | `"boolean"` | `false` adalah falsy |
| `undefined` | `undefined` | `"undefined"` | Selalu falsy |
| `null` | `null` | `"object"` (quirk!) | Selalu falsy |
| `bigint` | `9007199254740993n` | `"bigint"` | `0n` adalah falsy |
| `symbol` | `Symbol("id")` | `"symbol"` | Tidak pernah falsy |

> **Semua 8 Nilai Falsy di JS:** `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`. Selain 8 nilai itu (termasuk `[]`, `{}`, `"0"`, `"false"`), semuanya **truthy**!

---

## 2. Tabel Perbandingan `==` vs `===`

| Ekspresi | Hasil `==` | Hasil `===` | Penjelasan |
| --- | --- | --- | --- |
| `5` dan `"5"` | `true` | `false` | `==` mengubah `"5"` menjadi `5` |
| `0` dan `false` | `true` | `false` | `==` mengubah `false` menjadi `0` |
| `""` dan `0` | `true` | `false` | `==` mengubah `""` menjadi `0` |
| `null` dan `undefined` | `true` | `false` | Pengecualian khusus pada `==` |
| `NaN` dan `NaN` | `false` | `false` | Cek pakai `Number.isNaN(x)` |

---

## 3. Aturan Implicit Coercion yang Wajib Diingat

```js
"5" + 3      // "53"  (jika ada string, + melakukan concatenasi)
"5" - 3      // 2     (-, *, /, % selalu mengonversi ke number)
"5" * "2"    // 10
true + 1     // 2     (true -> 1, false -> 0)
false + 1    // 1
null + 5     // 5     (null -> 0)
undefined + 5 // NaN  (undefined -> NaN)
```

### Konversi Eksplisit (Best Practice)
```js
Number("42")      // 42
parseInt("42px")  // 42
parseFloat("3.14")// 3.14
String(123)       // "123"
Boolean("teks")   // true
Boolean("")       // false
```

---

## 4. Ringkasan Scope, Hoisting, & TDZ

```js
{
  var a = 1;   // Bocor keluar blok { ... }!
  let b = 2;   // Hanya hidup di dalam blok ini
  const c = 3; // Hanya hidup di dalam blok ini
}
console.log(a); // 1
// console.log(b); // ReferenceError: b is not defined
```

---

## 5. Rumus Utilitas Cepat (`Math` & `String`)

```js
// Bilangan bulat acak antara min dan max (inklusif)
const randomInt = (min, max) => Math.floor(Math.random() * (max - min + 1)) + min;
randomInt(1, 10); // 1..10

// Massa jenis: rho = massa / volume
const massaJenis = massa / volume;

// Jumlah karakter string
"Sekolah Stack".length; // 13
```

---

[← Kembali ke Daftar Resources](./README.md)
