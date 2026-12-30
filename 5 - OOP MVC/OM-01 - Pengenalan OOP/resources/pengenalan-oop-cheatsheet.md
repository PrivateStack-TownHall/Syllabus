# Cheatsheet — Pengenalan OOP JavaScript

## 1. Anatomi Lengkap Class di JavaScript

```js
class Produk {
  // 1. Static property (milik class)
  static pajak = 0.11;

  // 2. Constructor (jalan otomatis saat `new`)
  constructor(nama, harga = 0) {
    this.nama = nama;
    this._harga = harga;
  }

  // 3. Getter (dibaca seperti property: p.harga)
  get harga() {
    return this._harga;
  }

  // 4. Setter (diisi seperti property: p.harga = 50000)
  set harga(nilai) {
    if (nilai < 0) return console.log("Harga tidak boleh negatif");
    this._harga = nilai;
  }

  // 5. Instance method (dipanggil via p.info())
  info() {
    return `${this.nama}: Rp${this._harga}`;
  }

  // 6. Static method (dipanggil via Produk.hitungPajak(100000))
  static hitungPajak(nominal) {
    return nominal * Produk.pajak;
  }
}
```

---

## 2. Perbandingan Konsep Dasar OOP

| Istilah | Penjelasan Singkat | Contoh |
| --- | --- | --- |
| `class` | Cetak biru / template struktur data & perilaku | `class Mobil { ... }` |
| `object` / instance | Wujud nyata hasil dari `new Class()` | `const m1 = new Mobil("Toyota", "Merah")` |
| `constructor` | Method inisialisasi awal saat `new` dijalankan | `constructor(nama, saldo = 0)` |
| `property` | Data / atribut yang disimpan pada object | `this.nama`, `this.saldo` |
| `method` | Fungsi di dalam class yang mengolah data object | `tambahSaldo(jumlah) { ... }` |
| `this` | Referensi ke object yang sedang memanggil method | `this.saldo += jumlah` |
| `static` | Anggota milik class, dipanggil tanpa `new` | `MathHelper.kuadrat(5)` |
| `get` / `set` | Akses & validasi properti dengan sintaks properti biasa | `produk.harga = 150000` |

---

## 3. Object Literal vs Class

| Aspek | Object Literal (`{ ... }`) | Class (`class X { ... }`) |
| --- | --- | --- |
| Cocok untuk | 1 object konfigurasi / data sekali pakai | Banyak object serupa dengan method bersama |
| Efisiensi memori method | Method diduplikasi di tiap object | Method disimpan sekali di prototype (hemat memori) |
| Dukungan OOP lanjut | Terbatas | Penuh (`#private`, `extends`, `super`, `static`) |

---

## 4. Kesalahan Umum & Solusi Cepat

| Error | Penyebab | Solusi |
| --- | --- | --- |
| `Class constructor cannot be invoked without 'new'` | Memanggil `Mobil()` tanpa `new` | Gunakan `new Mobil(...)` |
| `Maximum call stack size exceeded` di setter | Menulis `this.harga = v` di dalam `set harga(v)` | Pakai `this._harga = v` atau `this.#harga = v` |
| `obj.staticFn is not a function` | Memanggil static method dari instance | Panggil dari nama class: `NamaClass.staticFn()` |
| `ReferenceError: prop is not defined` | Lupa awalan `this.` di dalam method | Tulis `this.prop` |

---

[← Kembali ke Daftar Resources](./README.md)
