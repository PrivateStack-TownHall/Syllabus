# Assignment 5 - Circular Dependency Awareness

## Gambaran Tugas

*Circular dependency* terjadi ketika file `a.js` mengimpor `b.js`, sementara `b.js` juga mengimpor kembali `a.js`. Akibatnya, salah satu module belum selesai dievaluasi saat nilainya dibutuhkan sehingga muncul nilai `undefined` atau `ReferenceError` (Temporal Dead Zone).

## Persiapan & File Kerja

- Buat folder latihan `circular-demo/` dengan `package.json` berisi `{ "type": "module" }`.
- Tahap 1 (simulasi masalah): buat `a.js` dan `b.js` yang saling import.
- Tahap 2 (solusi): buat `shared.js` agar `a.js` dan `b.js` hanya bergantung satu arah ke `shared.js`.

## Spesifikasi & Aturan

- **Tahap 1 (Simulasi)**: buat `a.js` dan `b.js` yang saling mengimpor satu sama lain lalu jalankan `node a.js` untuk mengamati perilaku tidak normal (`undefined` atau `ReferenceError: Cannot access ... before initialization`).
- **Tahap 2 (Perbaikan)**: ekstrak nilai atau fungsi yang dipakai bersama ke file ketiga `shared.js`, sehingga alur ketergantungan menjadi satu arah: `a.js -> shared.js` dan `b.js -> shared.js` (atau `a.js -> b.js -> shared.js`).
- Tuliskan komentar di file yang menjelaskan penyebab masalah circular dependency dan bagaimana `shared.js` memutus siklusnya.

**Contoh Pola Perbaikan Satu Arah dengan `shared.js`:**

```text
SEBELUM (Bermasalah - Siklus):
  a.js <---> b.js

SESUDAH (Bersih - Satu Arah / Acyclic):
  a.js ---> shared.js <--- b.js
```

## Langkah Pengerjaan

1. Buat `a.js` dan `b.js` yang saling `import` dan cetak nilai yang diimpor dari file pasangannya, lalu jalankan `node a.js` untuk melihat error/`undefined`.
2. Catat perilaku yang terjadi dalam komentar.
3. Buat file `shared.js` untuk menampung konstanta/helper yang sama-sama dibutuhkan `a.js` dan `b.js`.
4. Ubah `a.js` dan `b.js` agar hanya mengimpor dari `shared.js` (tidak lagi saling mengimpor bolak-balik).
5. Jalankan kembali `node a.js` dan pastikan program berjalan mulus dengan hasil sesuai logika.

## Hasil yang Diharapkan

Perbandingan output sebelum vs sesudah circular dependency diperbaiki:

```text
Sebelum diperbaiki: undefined (atau ReferenceError before initialization)
Sesudah diperbaiki dengan shared.js: Hasil yang benar sesuai logic
```

## Checklist Pengumpulan

- [ ] Berhasil mensimulasikan circular dependency antara `a.js` dan `b.js`.
- [ ] Memutus siklus ketergantungan dengan memindahkan logika bersama ke `shared.js`.
- [ ] Terdapat komentar tertulis yang menjelaskan penyebab masalah dan solusinya.

---

[← Kembali ke Daftar Assignment](../README.md)
