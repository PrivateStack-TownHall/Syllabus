# Modular JavaScript (ES6 Modules, IIFE, & Arsitektur File)

## Tujuan Pembelajaran

- Memahami pentingnya memecah kode menjadi beberapa file module (*Separation of Concerns*)
- Mampu mengaktifkan ES6 Modules di Node.js (`"type": "module"`) serta memakai `export default` dan *named export*
- Memahami perbandingan enkapsulasi klasik (*IIFE*) dengan *module scope* pada ES6 Module
- Mampu mengenali dan mencegah *circular dependency* dengan memindahkan kode bersama ke module terpisah

## Gambaran & Alur Konsep

Aplikasi nyata terdiri dari puluhan hingga ribuan file. Sistem **ES6 Modules** (`import` / `export`) memungkinkan kita membagi program menjadi potongan kecil yang masing-masing punya satu tanggung jawab jelas dan scope variabel privat sendiri.

```mermaid
flowchart LR
    M1["luas.js (export hitungLuas)"] --> IDX["index.js (Entry Point)"]
    M2["keliling.js (export hitungKeliling)"] --> IDX
    M3["volume.js (export hitungVolume)"] --> IDX
    SH["shared.js (Util Bersama)"] --> M1
    SH --> M2
```

## Pembahasan Materi Inti

### 1. Mengaktifkan ES6 Modules di Node.js (`package.json`)

Secara bawaan, Node.js masih menganggap file `.js` sebagai CommonJS (`require`/`module.exports`). Untuk menggunakan sintaks modern `import`/`export` di file `.js`, tambahkan `"type": "module"` di file `package.json` pada root folder proyekmu (atau beri ekstensi `.mjs`):

```json
{
  "name": "latihan-module",
  "version": "1.0.0",
  "type": "module"
}
```

Catatan penting di Node.js ESM: saat mengimpor file lokal, **ekstensi `.js` wajib ditulis** (`import { bagi } from "./math.js";`), bukan `"./math"`.

### 2. `export default` vs Named Export

Satu file module dapat memiliki **banyak named export** dan maksimal **1 default export**:
- **Named export**: `export function bagi(a, b) { ... }` atau `export const PI = 3.14;`. Saat diimpor, nama harus sama di dalam `{ ... }` (bisa diganti nama pakai `as`).
- **Default export**: `export default function kalikan(a, b) { ... }`. Saat diimpor, tidak memakai `{}` dan boleh diberi nama apa saja.

```js
// math.js
export default function kalikan(a, b) { return a * b; }
export function bagi(a, b) { return a / b; }

// main.js
import kalikan, { bagi } from "./math.js";
console.log(kalikan(10, 2), bagi(10, 2)); // 20 5
```

### 3. Enkapsulasi: IIFE Klasik vs ES6 Module Scope

Dulu sebelum ES6 hadir, semua `<script>` di browser berbagi satu scope `window` global. Developer terpaksa membungkus kode dalam **IIFE** (`(function () { ... })()`) agar variabel internal tidak bertabrakan.

Pada ES6 Modules, setiap file otomatis terisolasi dalam **module scope** dan berjalan dalam *strict mode*. Variabel apa pun yang **tidak diberi `export`** otomatis bersifat privat di dalam file itu saja.

### 4. Mengenali & Memutus Circular Dependency

*Circular dependency* terjadi saat `a.js` mengimpor `b.js` dan `b.js` juga mengimpor `a.js`. Akibatnya, saat salah satu file dieksekusi, binding dari file pasangannya mungkin belum selesai diinisialisasi sehingga menghasilkan `undefined` atau `ReferenceError`.

**Solusi arsitektur terbaik:** buat ketergantungan selalu mengalir **satu arah** (*Directed Acyclic Graph*). Ekstrak fungsi/konstanta yang dipakai bersama ke file ketiga (`shared.js` atau `utils.js`), lalu impor `shared.js` dari `a.js` dan `b.js`.

## Contoh Implementasi Lengkap

Contoh pemecahan modul geometri yang bersih dengan `shared.js` untuk validasi bersama, 2 modul rumus terpisah, dan 1 entry point `index.js`:

```js
// --- shared.js ---
export function validasiPositif(nilai, nama) {
  if (typeof nilai !== "number" || nilai <= 0) {
    throw new Error(`${nama} harus berupa angka positif`);
  }
}

// --- luas.js ---
import { validasiPositif } from "./shared.js";
export function hitungLuas(sisi) {
  validasiPositif(sisi, "Sisi");
  return sisi * sisi;
}

// --- volume.js ---
import { validasiPositif } from "./shared.js";
export function hitungVolume(sisi) {
  validasiPositif(sisi, "Sisi");
  return sisi ** 3;
}

// --- index.js ---
import { hitungLuas } from "./luas.js";
import { hitungVolume } from "./volume.js";
const sisi = 4;
console.log(`Luas: ${hitungLuas(sisi)} | Volume: ${hitungVolume(sisi)}`);
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **`SyntaxError: Cannot use import statement outside a module` di Node.js:**
  *Penyebab:* Node.js belum diberi tahu bahwa proyek menggunakan ES Modules.
  *Solusi:* Tambahkan `"type": "module"` di `package.json`, atau ubah ekstensi file menjadi `.mjs`.
- **`ERR_MODULE_NOT_FOUND` saat menulis `import { x } from "./math"`:**
  *Penyebab:* Di Node.js ES Modules murni, ekstensi file `.js` wajib disertakan secara eksplisit.
  *Solusi:* Tulis path lengkap dengan ekstensi: `import { x } from "./math.js"`.
- **Memakai `{}` saat mengimpor `export default` atau lupa `{}` untuk named export:**
  *Penyebab:* `import { kalikan } from "./math.js"` akan gagal jika `kalikan` diekspor lewat `export default`.
  *Solusi:* Ingat pasangan: `export default` → tanpa `{}`; named `export` → wajib `{ ... }`.
- **Membiarkan file `a.js` dan `b.js` saling impor bolak-balik:**
  *Penyebab:* Memicu nilai `undefined` atau `ReferenceError` yang sulit dilacak saat proyek membesar.
  *Solusi:* Pindahkan logika/konstanta bersama ke file baru `shared.js` agar grafik impor tetap satu arah.

## Checklist Pemahaman

- [ ] Mampu mengonfigurasi `"type": "module"` di `package.json` untuk menjalankan ES6 Modules di Node.js
- [ ] Memahami aturan dan perbedaan antara `export default` dan named `export`
- [ ] Mampu memecah kumpulan fungsi ke file-file terpisah yang fokus pada satu tanggung jawab
- [ ] Memahami cara kerja enkapsulasi IIFE vs ES6 Module serta cara memutus *circular dependency*

---

[← Kembali ke Daftar Lessons](../README.md)
