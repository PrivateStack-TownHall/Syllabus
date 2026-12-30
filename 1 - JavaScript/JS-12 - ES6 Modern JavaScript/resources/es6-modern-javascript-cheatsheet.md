# Cheatsheet — ES6+ Modern JavaScript

## 1. Perbandingan Gaya Lama (ES5) vs Modern (ES6+)

| Fitur | Gaya Lama (ES5) | Gaya Modern (ES6+) |
| --- | --- | --- |
| Variabel | `var x = 10;` | `const x = 10;` / `let y = 20;` |
| Gabung String | `"Halo " + nama + "!"` | `` `Halo ${nama}!` `` |
| Function | `function(a, b) { return a + b; }` | `(a, b) => a + b` |
| Default Param | `a = a !== undefined ? a : 1` | `function fn(a = 1) {}` |
| Ambil Properti | `var n = u.nama; var e = u.email;` | `const { nama: n, email: e } = u;` |
| Gabung Array | `arr1.concat(arr2)` | `[...arr1, ...arr2]` |
| Gabung Object | `Object.assign({}, a, b)` | `{ ...a, ...b }` |
| Object Shorthand | `{ nama: nama, sapa: function() {} }` | `{ nama, sapa() {} }` |

---

## 2. Semua Pola Destructuring

```js
// Object destructuring dasar + renaming + default
const { nama: namaUser, umur, kota = "Jakarta" } = user;

// Nested destructuring
const { alamat: { provinsi } } = user;

// Object rest (ambil sebagian, kumpulkan sisanya)
const { password, ...userAman } = dataUser;

// Array destructuring + skip elemen + rest
const [pertama, , ketiga, ...sisanya] = [10, 20, 30, 40, 50];

// Destructuring langsung di parameter function
const cetakKartu = ({ nama, harga = 0 }) => `${nama}: Rp${harga}`;
```

---

## 3. Spread vs Rest (`...`)

```js
// REST: mengumpulkan argumen sisa menjadi array
const total = (...angka) => angka.reduce((a, b) => a + b, 0);

// SPREAD: membentangkan array ke argumen function
Math.max(...[12, 45, 7, 89]); // 89

// SPREAD: menyisipkan elemen di tengah array tanpa mutasi
const baru = [1, ...[2, 3], 4]; // [1, 2, 3, 4]

// SPREAD: update 1 properti object secara immutable
const updated = { ...produk, harga: 200000 };
```

---

## 4. Enhanced Object Literals

```js
const keyDinamis = "skor";
const nama = "Vincent";

const pemain = {
  nama,                   // property shorthand
  [keyDinamis]: 100,      // computed property name
  naikSkor(poin) {        // method shorthand
    this.skor += poin;
  },
};
```

---

## 5. Bonus ES2020+ yang Wajib Dikuasai

- **Optional Chaining (`?.`)**: `user?.profil?.avatar` (aman bila properti tengah `null`/`undefined`).
- **Nullish Coalescing (`??`)**: `nilai ?? 0` (hanya fallback untuk `null`/`undefined`, bukan `0` atau `""`).
- **Numeric Separator (`_`)**: `const harga = 1_500_000;` (identik dengan `1500000`, jauh lebih terbaca).

---

[← Kembali ke Daftar Resources](./README.md)
