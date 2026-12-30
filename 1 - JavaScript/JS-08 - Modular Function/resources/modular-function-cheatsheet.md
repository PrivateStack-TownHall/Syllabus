# Cheatsheet — Modular Function & ES6 Modules

## 1. Perbandingan Sintaks Export & Import (ESM)

| Pola | Di File Sumber (`math.js`) | Di File Pemanggil (`main.js`) |
| --- | --- | --- |
| Named Export | `export function bagi(a, b) {}` | `import { bagi } from "./math.js";` |
| Named Export + Alias | `export const PI = 3.14;` | `import { PI as nilaiPi } from "./math.js";` |
| Default Export | `export default function kali(a, b) {}` | `import kali from "./math.js";` |
| Gabungan Default + Named | Keduanya di file yang sama | `import kali, { bagi } from "./math.js";` |
| Namespace Import (semua) | Banyak named export | `import * as MathUtil from "./math.js";` |
| Re-export (Barrel file) | Di `utils/index.js` | `export { hitungLuas } from "./luas.js";` |

---

## 2. ES Modules (ESM) vs CommonJS (CJS)

| Aspek | ES Modules (Modern / Standar) | CommonJS (Node.js Lama) |
| --- | --- | --- |
| Sintaks | `import` / `export` | `require()` / `module.exports` |
| Konfigurasi Node | `"type": "module"` atau `.mjs` | Default Node atau `.cjs` |
| Berjalan di Browser? | Ya (native `<script type="module">`) | Tidak (butuh bundler) |
| Tree-shaking (hapus kode mati) | Didukung penuh (analisis statis) | Terbatas |
| Ekstensi `.js` di path relatif | **Wajib** di Node ESM | Opsional |

---

## 3. Enkapsulasi: IIFE vs ES6 Module

```js
// IIFE (Pola lama dalam 1 file)
const counter = (() => {
  let nilai = 0;
  return { next: () => ++nilai };
})();

// ES6 Module (counter.js) — jauh lebih bersih
let nilai = 0; // otomatis privat!
export const next = () => ++nilai;
```

---

## 4. Memutus Circular Dependency

```text
HINDARI:  userService.js <---> orderService.js
SOLUSI :  userService.js ---> sharedHelpers.js <--- orderService.js
```

---

## 5. Error Umum ES Modules & Perbaikannya

| Error | Penyebab | Perbaikan |
| --- | --- | --- |
| `Cannot use import statement outside a module` | Belum ada `"type": "module"` | Tambahkan `"type": "module"` di `package.json` |
| `ERR_MODULE_NOT_FOUND` | Lupa ekstensi `.js` atau salah path `./` | Tulis `./namaFile.js` dengan huruf besar/kecil tepat |
| `does not provide an export named ...` | Salah memilih `{}` vs tanpa `{}` atau typo nama | Cocokkan default vs named export |
| `Cannot access 'X' before initialization` | Circular dependency terkena TDZ | Ekstrak kode bersama ke `shared.js` |

---

[← Kembali ke Daftar Resources](./README.md)
