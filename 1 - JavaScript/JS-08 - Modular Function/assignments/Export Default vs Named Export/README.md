# Assignment 1 - Export Default vs Named Export

## Gambaran Tugas

ES6 Module menyediakan dua cara mengekspor kode dari sebuah file: **`export default`** (maksimal 1 per file, bisa di-import dengan nama bebas tanpa kurung kurawal) dan **`named export`** (boleh banyak per file, di-import memakai nama persis di dalam `{ ... }`).

## Persiapan & File Kerja

- Buat folder latihan `latihan-module-01` dan buat file `package.json` berisi `{ "type": "module" }` agar Node.js mendukung sintaks `import`/`export` ES6.
- Buat 2 file: `math.js` dan `main.js`.
- Jalankan dengan perintah `node main.js`.

## Spesifikasi & Aturan

- Di `math.js`, ekspor function `kalikan(a, b)` sebagai `export default` dan function `bagi(a, b)` sebagai `export function bagi(a, b)` (named export).
- Di `main.js`, impor keduanya dalam satu baris: `import kalikan, { bagi } from "./math.js";` (perhatikan ekstensi `.js` wajib ditulis pada ES Modules di Node.js!).
- Panggil `kalikan(10, 2)` dan `bagi(10, 2)`, lalu cetak kedua hasilnya dengan `console.log`.

**Contoh Struktur `math.js`:**

```js
// math.js
export default function kalikan(a, b) {
  return a * b;
}

export function bagi(a, b) {
  return a / b;
}
```

## Langkah Pengerjaan

1. Buat `package.json` dengan isi `{ "type": "module" }`.
2. Buat `math.js` yang berisi `export default function kalikan` dan `export function bagi`.
3. Buat `main.js` lalu tulis `import kalikan, { bagi } from "./math.js";`.
4. Tambahkan `console.log(kalikan(10, 2));` dan `console.log(bagi(10, 2));`.
5. Jalankan `node main.js` dan pastikan mencetak `20` dan `5`.

## Hasil yang Diharapkan

Output di terminal saat menjalankan `node main.js`:

```text
20
5
```

### Hal yang Perlu Diperhatikan

Jika muncul `SyntaxError: Cannot use import statement outside a module`, artinya file `package.json` belum memiliki `"type": "module"` (atau gunakan ekstensi `.mjs`).

## Checklist Pengumpulan

- [ ] File `package.json` mengaktifkan `"type": "module"`.
- [ ] `math.js` menggunakan `export default` untuk `kalikan` dan named `export` untuk `bagi`.
- [ ] `main.js` mengimpor keduanya dengan path `./math.js` dan mencetak `20` lalu `5`.

---

[← Kembali ke Daftar Assignment](../README.md)
