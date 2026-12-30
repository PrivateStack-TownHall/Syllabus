# Cheatsheet — Function JavaScript

## 1. Perbandingan Gaya Penulisan Function

| Bentuk | Sintaks | Hoisted? | Punya `this` Sendiri? |
| --- | --- | --- | --- |
| Function Declaration | `function fn(a) { return a; }` | **Ya** | Ya |
| Function Expression | `const fn = function(a) { return a; };` | Tidak (TDZ) | Ya |
| Arrow Function | `const fn = (a) => a;` | Tidak (TDZ) | Tidak (mewarisi scope luar) |

---

## 2. Variasi Sintaks Arrow Function

```js
const tanpaParam = () => "Halo";
const satuParam = x => x * 2;                     // kurung boleh dihilangkan jika 1 param
const multiParam = (a, b) => a + b;               // implicit return 1 baris
const returnObject = (nama) => ({ nama, aktif: true }); // wajib bungkus () untuk object!
const multiBaris = (a, b) => {
  const hasil = a + b;
  return hasil;                                   // wajib tulis return jika pakai {}
};
```

---

## 3. Parameter: Default & Rest

```js
// Default parameter (aktif saat argumen tidak dikirim atau undefined)
function hitungDiskon(harga, persen = 10) {
  return harga - (harga * persen) / 100;
}

// Rest parameter (wajib di posisi terakhir, selalu menghasilkan array)
function cetakPemenang(juara1, ...pesertaLain) {
  console.log("Juara 1:", juara1);
  console.log("Lainnya:", pesertaLain);
}
```

---

## 4. Template Closure (Enkapsulasi State)

```js
function buatPenghitung(langkah = 1) {
  let total = 0;
  return () => {
    total += langkah;
    return total;
  };
}

const hitungPer2 = buatPenghitung(2);
hitungPer2(); // 2
hitungPer2(); // 4
```

---

## 5. Pure Function vs Side Effect

| Konsep | Ciri | Contoh |
| --- | --- | --- |
| **Pure Function** | Input sama selalu menghasilkan output sama, tidak mengubah data luar | `(a, b) => a + b` |
| **Impure / Side Effect** | Mengubah variabel global, menulis file, `console.log`, atau `Math.random()` | `totalGlobal += 5` |

> **Best Practice:** Usahakan sebanyak mungkin function bisnis ditulis sebagai *pure function* agar mudah diprediksi, dipakai ulang, dan diuji.

---

[← Kembali ke Daftar Resources](./README.md)
