# Assignments - OM-05 - MVC Advanced

## Tujuan Pembelajaran
- Mampu membangun aplikasi CLI interaktif menggunakan package eksternal prompt-sync
- Mampu menggabungkan OOP dan MVC dalam studi kasus yang bervariasi dan kompleks
- Mampu merancang alur program dengan banyak validasi, percabangan, dan perulangan
- Mampu mengelola state aplikasi yang berubah secara dinamis berdasarkan input pengguna

## Cara Install
Sebelum mengerjakan soal-soal di folder ini, install package `prompt-sync` terlebih dahulu:
```bash
npm init -y
npm i prompt-sync
```
Lalu import di bagian paling atas file kamu:
```js
const prompt = require("prompt-sync")();
```

> **Cara Mengerjakan:** Pastikan `prompt-sync` sudah terpasang (`npm i prompt-sync`), lalu jalankan program interaktif dengan `node index.js` dan uji seluruh skenario valid maupun tidak valid.

---

## Daftar Assignment

- [Assignment 1 - Booking Tiket Bioskop Interaktif](./Booking%20Tiket%20Bioskop%20Interaktif/README.md)
- [Assignment 2 - Kuis Interaktif dengan Skor dan Level](./Kuis%20Interaktif%20dengan%20Skor%20dan%20Level/README.md)
- [Assignment 3 - Manajemen Perpustakaan dengan Denda Keterlambatan](./Manajemen%20Perpustakaan%20dengan%20Denda%20Keterlambatan/README.md)
- [Assignment 4 - Sistem Antrian Rumah Sakit dengan Prioritas](./Sistem%20Antrian%20Rumah%20Sakit%20dengan%20Prioritas/README.md)
- [Assignment 5 - Sistem Parkir dengan Tarif Bertingkat](./Sistem%20Parkir%20dengan%20Tarif%20Bertingkat/README.md)
- [Soal Teori - MVC Advanced](./teori/README.md)

---

[← Kembali ke OM-05 - MVC Advanced](../README.md)
