# Assignment 4 - IIFE vs Module Pattern

## Gambaran Tugas

Sebelum ES6 Module (`import`/`export`) hadir, developer JavaScript memakai **IIFE** (*Immediately Invoked Function Expression*) untuk membuat variabel privat agar tidak mencemari scope global. Kini setiap file ES6 Module otomatis memiliki *module scope* privat sendiri.

## Persiapan & File Kerja

- Gunakan folder dengan `package.json` berisi `{ "type": "module" }`.
- Buat file `iife-counter.js` untuk versi IIFE, serta `counterModule.js` + `main.js` untuk versi ES6 Module.
- Jalankan keduanya dengan `node iife-counter.js` dan `node main.js`.

## Spesifikasi & Aturan

- **Versi 1 (`iife-counter.js`)**: gunakan IIFE `(function () { let counter = 0; return { increment: () => ++counter }; })()`, lalu panggil `counterModule.increment()` dua kali dan cetak hasilnya (`1`, `2`).
- **Versi 2 (`counterModule.js` + `main.js`)**: di `counterModule.js`, deklarasikan `let counter = 0;` **tanpa** `export`, lalu ekspor hanya `export function increment() { return ++counter; }`. Di `main.js`, impor `increment` dan panggil dua kali (`1`, `2`).
- Tulis komentar penjelasan di kode tentang bagaimana keduanya sama-sama menyembunyikan `counter` dari akses langsung luar scope, namun ES6 Module jauh lebih bersih dan native antar file.

**Referensi Versi IIFE:**

```js
// Versi IIFE
const counterModule = (function () {
  let counter = 0;
  return {
    increment: () => ++counter,
  };
})();

console.log(counterModule.increment()); // 1
console.log(counterModule.increment()); // 2
```

## Langkah Pengerjaan

1. Buat `iife-counter.js` dengan pola IIFE di atas dan jalankan `node iife-counter.js`.
2. Buat `counterModule.js` dengan `let counter = 0;` privat (tidak di-export) dan `export function increment() { return ++counter; }`.
3. Buat `main.js`, impor `{ increment } from "./counterModule.js"`, lalu panggil dua kali dengan `console.log(increment())`.
4. Tulis komentar perbandingan antara enkapsulasi IIFE (function scope) vs ES6 Module (file/module scope).

## Hasil yang Diharapkan

Output di terminal (kedua versi menghasilkan output identik):

```text
1
2
```

### Hal yang Perlu Diperhatikan

Variabel `counter` di `counterModule.js` tetap hidup di memori (*closure* level module) namun tidak bisa diakses atau ditimpa langsung dari `main.js`.

## Checklist Pengumpulan

- [ ] Versi IIFE dan versi ES6 Module keduanya berfungsi dan mencetak `1` lalu `2`.
- [ ] Variabel `counter` tidak diekspos langsung ke luar scope pada kedua versi.
- [ ] Terdapat komentar perbandingan IIFE vs ES6 Module.

---

[← Kembali ke Daftar Assignment](../README.md)
