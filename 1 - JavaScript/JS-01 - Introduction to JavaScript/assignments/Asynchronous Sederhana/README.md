# Assignment 8 - Asynchronous Sederhana

## Gambaran Tugas

JavaScript berjalan secara *single-threaded* (satu jalur eksekusi utama), tetapi mampu menangani proses yang membutuhkan waktu (seperti timer, fetch API, atau baca file) secara **non-blocking** melalui mekanisme *Event Loop*. Latihan ini membuktikan mengapa callback di dalam `setTimeout` dieksekusi belakangan meski jedanya pendek.

## Persiapan & File Kerja

- Buat file `async-dasar.js`.
- Jalankan dengan perintah `node async-dasar.js`.

## Spesifikasi & Aturan

- Cetak `"Mulai"` secara langsung (sinkron).
- Jadwalkan pencetakan `"Proses async selesai"` menggunakan `setTimeout(..., 1000)` (atau `0` ms — keduanya tetap berjalan setelah kode sinkron selesai!).
- Cetak `"Selesai"` di baris setelah `setTimeout`.
- Tulis komentar penjelasan singkat mengapa `"Selesai"` muncul **lebih dulu** daripada `"Proses async selesai"`.

## Langkah Pengerjaan

1. Buat file `async-dasar.js`.
2. Tulis `console.log("Mulai");`.
3. Tulis `setTimeout(() => { console.log("Proses async selesai"); }, 1000);`.
4. Tulis `console.log("Selesai");` di bawahnya.
5. Sebelum menjalankan, tebak urutan output-nya, lalu jalankan `node async-dasar.js` dan tulis penjelasan alur Event Loop di komentar kode.

## Hasil yang Diharapkan

Output di terminal:

```text
Mulai
Selesai
Proses async selesai
```

### Hal yang Perlu Diperhatikan

Coba ubah durasi `1000` menjadi `0` ms lalu jalankan lagi! Urutannya tetap sama karena callback `setTimeout` masuk ke *Task Queue* dan baru diambil oleh Event Loop setelah seluruh *Call Stack* sinkron kosong.

## Checklist Pengumpulan

- [ ] Menggunakan `setTimeout` bersama perintah sinkron `console.log`.
- [ ] Output tampil dalam urutan: `Mulai`, `Selesai`, lalu `Proses async selesai`.
- [ ] Terdapat komentar yang menjelaskan konsep single-threaded dan non-blocking async.

---

[← Kembali ke Daftar Assignment](../README.md)
