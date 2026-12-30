# Assignment 2 - Import Module Antar File

## Gambaran Tugas

Module tidak hanya dipakai untuk mengekspor function — kita juga sering memisahkan data konstan, konfigurasi, atau array katalog ke file terpisah agar mudah dipakai ulang oleh banyak file lain.

## Persiapan & File Kerja

- Gunakan folder latihan dengan `package.json` berisi `{ "type": "module" }`.
- Buat 2 file: `data.js` dan `main.js`.
- Jalankan dengan perintah `node main.js`.

## Spesifikasi & Aturan

- Di `data.js`, ekspor array `buah` dengan named export: `export const buah = ["Apel", "Jeruk", "Mangga", "Pisang", "Anggur"];`.
- Di `main.js`, impor `{ buah }` dari `"./data.js"`.
- Cetak jumlah total elemen array (`buah.length`) menggunakan `console.log`.

**Isi File `data.js`:**

```js
// data.js
export const buah = ["Apel", "Jeruk", "Mangga", "Pisang", "Anggur"];
```

## Langkah Pengerjaan

1. Pastikan `package.json` berisi `{ "type": "module" }`.
2. Buat file `data.js` dan ekspor array `buah`.
3. Buat file `main.js`, tulis `import { buah } from "./data.js";`, lalu `console.log(buah.length);`.
4. Jalankan `node main.js` dan pastikan tampil angka `5`.

## Hasil yang Diharapkan

Output di terminal:

```text
5
```

## Checklist Pengumpulan

- [ ] Array `buah` diekspor dari `data.js` menggunakan `export const`.
- [ ] `main.js` mengimpor `{ buah }` dari `./data.js` dan mencetak `5`.

---

[← Kembali ke Daftar Assignment](../README.md)
