# ES6+ Modern JavaScript

## Tujuan Pembelajaran

- Mampu menulis kode lebih ringkas dan ekspresif dengan *Template Literals*, *Arrow Function*, serta *Default & Rest Parameter*
- Mampu menerapkan *Object & Array Destructuring* termasuk *renaming*, *default value*, dan nested destructuring
- Mampu menggunakan *Spread Operator* (`...`) untuk menyalin dan menggabungkan array maupun object secara immutable
- Mampu memanfaatkan *Enhanced Object Literals* (property shorthand, method shorthand, computed property names)

## Gambaran & Alur Konsep

Standar **ES6 (ECMAScript 2015)** dan versi setelahnya mengubah cara developer menulis JavaScript menjadi jauh lebih ringkas, aman, dan deklaratif. Seluruh framework modern (React, Next.js, Express, TypeScript) sangat bergantung pada fitur-fitur ES6 ini.

```mermaid
flowchart TD
    ES6["ES6+ Modern JavaScript"] --> STR["Template Literals & Arrow Function"]
    ES6 --> DEST["Destructuring (Object / Array / Renaming)"]
    ES6 --> SPR["Spread & Rest Operator (...)"]
    ES6 --> ENH["Enhanced Object Literals (Shorthand & Method)"]
```

## Pembahasan Materi Inti

### 1. Template Literals, Arrow Function, Default & Rest Parameter

Template literal menggunakan backtick (`` `...` ``) untuk interpolasi variabel `${...}` dan teks multi-baris tanpa karakter `\n`. Dikombinasikan dengan arrow function, default parameter, dan rest parameter, kode fungsi menjadi jauh lebih bersih:

```js
const ringkasNilai = (nama = "Siswa", ...nilai) => {
  const total = nilai.reduce((sum, n) => sum + n, 0);
  return `Peserta: ${nama} | Jumlah mapel: ${nilai.length} | Total: ${total}`;
};
console.log(ringkasNilai("Vincent", 85, 90, 95));
```

### 2. Object Destructuring, Default Value, dan Renaming

Destructuring membongkar properti object atau elemen array langsung menjadi variabel terpisah. Kamu juga bisa memberi **nama alias (*renaming*)** sekaligus **nilai default** dalam satu baris:

```js
const produk = { nama: "Laptop", harga: 10000000 };

// Destructuring + Renaming + Default Value
const { nama: namaProduk, harga, diskon = 0 } = produk;
console.log(namaProduk, harga, diskon); // "Laptop" 10000000 0
```

### 3. Spread Operator (`...`) untuk Menyalin & Menggabungkan Array/Object

Tanda `...` di sisi **pemanggilan / literal** adalah **Spread** (membentangkan isi), sedangkan di sisi **parameter / destructuring** adalah **Rest** (mengumpulkan sisa). Saat menggabungkan dua object `{ ...a, ...b }`, jika ada properti bernama sama, nilai dari object yang di **sebelah kanan (`b`)** akan menang menimpa `a`:

```js
const buahA = ["Apel", "Jeruk"];
const buahB = ["Mangga", "Pisang"];
const semuaBuah = [...buahA, ...buahB];

const defaultConfig = { theme: "light", lang: "id" };
const userConfig = { theme: "dark" };
const finalConfig = { ...defaultConfig, ...userConfig };
// { theme: "dark", lang: "id" }
```

### 4. Enhanced Object Literals

ES6 memangkas penulisan object yang berulang lewat tiga fitur:
- **Property shorthand**: `{ nama, umur }` menggantikan `{ nama: nama, umur: umur }`.
- **Method shorthand**: `sapa() { ... }` menggantikan `sapa: function() { ... }`.
- **Computed property name**: `{ [namaField]: nilai }` untuk key dinamis saat membuat object.

## Contoh Implementasi Lengkap

Contoh factory object modern yang memadukan enhanced object literal, destructuring + renaming, default/rest parameter, spread merge, dan template literal:

```js
const defaultPreferensi = { tema: "light", notifikasi: true, bahasa: "id" };

const buatProfil = ({ nama: namaLengkap, peran = "Member" }, preferensiBaru = {}, ...keahlian) => {
  const preferensi = { ...defaultPreferensi, ...preferensiBaru };

  return {
    namaLengkap,
    peran,
    preferensi,
    keahlian,
    perkenalan() {
      return `${this.namaLengkap} (${this.peran}) | Tema: ${this.preferensi.tema} | Skill: ${this.keahlian.join(", ")}`;
    },
  };
};

const dev = buatProfil({ nama: "Vincent", peran: "Frontend Dev" }, { tema: "dark" }, "JS", "TS", "React");
console.log(dev.perkenalan());
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Tertukar arah sintaks renaming pada destructuring (`{ nama: namaProduk }`):**
  *Penyebab:* Banyak pemula mengira kiri adalah nama variabel baru, padahal formatnya selalu `{ propertiAsli: namaVariabelBaru }`.
  *Solusi:* Ingat patokan: **kiri = key di object sumber**, **kanan = nama variabel baru** yang ingin kamu pakai.
- **Salah urutan saat merge object dengan spread (`{ ...userOverride, ...defaults }`):**
  *Penyebab:* Properti di sebelah kanan selalu menimpa yang di kiri, sehingga `defaults` justru menimpa pilihan user.
  *Solusi:* Letakkan nilai dasar di kiri dan nilai penimpa di kanan: `{ ...defaults, ...userOverride }`.
- **Destructuring pada nilai `null` atau `undefined` (`TypeError`):**
  *Penyebab:* `const { nama } = data;` langsung crash jika `data` bernilai `null` atau `undefined`.
  *Solusi:* Berikan fallback object kosong: `const { nama = "Anonim" } = data ?? {};`.
- **Bingung membedakan Spread vs Rest karena simbolnya sama (`...`):**
  *Penyebab:* Keduanya menggunakan tiga titik `...`.
  *Solusi:* **Rest** = mengumpulkan sisa (di parameter fungsi / sisi kiri `=`). **Spread** = membentangkan isi (di array/object literal / argumen fungsi).

## Checklist Pemahaman

- [ ] Mampu memakai template literal, arrow function, default parameter, dan rest parameter secara alami
- [ ] Mampu melakukan object & array destructuring beserta renaming dan default value
- [ ] Mampu menggabungkan dan menyalin array/object secara immutable memakai spread operator (`...`)
- [ ] Mampu menulis *enhanced object literal* (property shorthand dan method shorthand)

---

[← Kembali ke Daftar Lessons](../README.md)
