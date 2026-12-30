# Cheatsheet — Introduction to JavaScript

## 1. Menjalankan JavaScript di Terminal & Browser

```bash
node -v              # Cek versi Node.js
node app.js          # Jalankan file JavaScript di Node.js
node                 # Masuk ke mode interaktif REPL (keluar: Ctrl+C dua kali)
```

```html
<!-- Menjalankan JS di browser (client-side) -->
<script src="app.js" defer></script>
```

---

## 2. Perbandingan Client-Side (Browser) vs Server-Side (Node.js)

| Aspek | Browser (Client-Side) | Node.js (Server-Side) |
| --- | --- | --- |
| Global Object | `window` / `globalThis` | `global` / `globalThis` |
| Interaksi UI / DOM | `document`, `alert()`, `addEventListener()` | Tidak tersedia |
| Akses File & OS | Sangat dibatasi demi keamanan | Penuh (`fs`, `path`, `os`, `process`) |
| Peran Utama | UI interaktif, validasi form, fetch API | REST API, CLI tool, database, SSR |

---

## 3. Perbandingan `var` vs `let` vs `const`

| Fitur | `var` (Lama) | `let` | `const` (Default) |
| --- | --- | --- | --- |
| Scope | Function-scoped | Block-scoped (`{ ... }`) | Block-scoped (`{ ... }`) |
| Bisa diubah nilainya (reassign)? | Ya | Ya | **Tidak** (`TypeError`) |
| Bisa dideklarasi ulang di scope sama? | Ya (rawan bug) | Tidak (`SyntaxError`) | Tidak (`SyntaxError`) |
| Perilaku sebelum deklarasi | `undefined` (hoisted) | `ReferenceError` (TDZ) | `ReferenceError` (TDZ) |

---

## 4. Referensi Output Operator `typeof`

| Ekspresi | Output `typeof` | Catatan |
| --- | --- | --- |
| `typeof "Halo"` | `"string"` | Semua teks |
| `typeof 42` / `typeof NaN` | `"number"` | Termasuk angka desimal & `NaN` |
| `typeof true` | `"boolean"` | `true` / `false` |
| `typeof undefined` | `"undefined"` | Variabel belum diisi |
| `typeof null` | `"object"` | Quirks historis JS — cek pakai `x === null` |
| `typeof {}` / `typeof []` | `"object"` | Cek array dengan `Array.isArray(x)` |
| `typeof (() => {})` | `"function"` | Semua fungsi |

---

## 5. Statement vs Expression

- **Expression** (menghasilkan nilai — bisa ditaruh di kanan `=` atau di dalam `${...}`):
  - `10 + 5`, `"Halo" + " JS"`, `x > 0 ? "Positif" : "Non-positif"`, `Math.max(3, 7)`
- **Statement** (menjalankan instruksi/kontrol alur):
  - `const total = 15;`, `if (total > 10) { ... }`, `for (let i = 0; i < 5; i++) { ... }`

---

## 6. Komentar & Debugging Cepat dengan `console`

```js
// Komentar satu baris
/* Komentar
   banyak baris */

console.log("Pesan standar:", nilai);
console.table([{ nama: "Andi", nilai: 90 }, { nama: "Budi", nilai: 85 }]);
console.warn("Peringatan");
console.error("Terjadi kesalahan");
```

---

[← Kembali ke Daftar Resources](./README.md)
