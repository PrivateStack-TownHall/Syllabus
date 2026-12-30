# Cheatsheet — Object JavaScript

## 1. Operasi CRUD Properti Object

```js
const produk = { nama: "Mouse", harga: 150000 };

produk.nama;            // Read (dot): "Mouse"
produk["harga"];        // Read (bracket): 150000
produk.stok = 10;       // Create properti baru
produk.harga = 175000;  // Update properti
delete produk.stok;     // Delete properti
"nama" in produk;       // Cek keberadaan key -> true
Object.hasOwn(produk, "nama"); // Cek properti milik sendiri -> true
```

---

## 2. Referensi Method Statis `Object.*`

| Method | Hasil Return | Contoh |
| --- | --- | --- |
| `Object.keys(obj)` | Array nama key | `["nama", "harga"]` |
| `Object.values(obj)` | Array semua value | `["Mouse", 150000]` |
| `Object.entries(obj)` | Array pasangan `[key, val]` | `[["nama", "Mouse"], ["harga", 150000]]` |
| `Object.fromEntries(arr)` | Kebalikan `entries` -> object | `Object.fromEntries([["a", 1]])` -> `{ a: 1 }` |
| `Object.assign({}, a, b)` | Gabung object (shallow) | Mirip `{ ...a, ...b }` |
| `Object.freeze(obj)` | Membekukan object (shallow) | Properti tidak bisa diubah/dihapus |
| `Object.hasOwn(obj, k)` | Boolean apakah key milik sendiri | Pengganti modern `hasOwnProperty` |

---

## 3. Perbandingan Cara Menyalin Object

| Cara | Tipe Salinan | Aman untuk Nested Object? | Keterangan |
| --- | --- | --- | --- |
| `const b = a` | **Bukan salinan** (referensi sama) | Tidak | Mengubah `b` mengubah `a` |
| `const b = { ...a }` | Shallow copy | Tidak | Cepat & bersih untuk object datar |
| `structuredClone(a)` | **Deep clone** | **Ya** | Mendukung `Date`, `Map`, `Set`, array; tidak bisa clone function |
| Fungsi rekursif `deepClone` | **Deep clone** | **Ya** | Fleksibel penuh untuk latihan & kasus kustom |

---

## 4. Akses Aman Properti Bersarang (`?.` & `??`)

```js
const user = { nama: "Vincent" }; // tidak punya properti alamat

// Tanpa optional chaining -> TypeError: Cannot read properties of undefined
// console.log(user.alamat.kota);

// Dengan optional chaining (?.) + nullish coalescing (??) -> aman!
const kota = user.alamat?.kota ?? "Belum diisi";
console.log(kota); // "Belum diisi"
```

---

## 5. Pola Iterasi Object yang Paling Bersih

```js
const nilai = { matematika: 90, bahasa: 85, ipa: 88 };

// Cara modern dengan destructuring Object.entries:
for (const [mapel, skor] of Object.entries(nilai)) {
  console.log(`${mapel}: ${skor}`);
}
```

---

[← Kembali ke Daftar Resources](./README.md)
