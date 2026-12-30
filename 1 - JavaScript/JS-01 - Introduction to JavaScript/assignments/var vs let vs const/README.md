# Assignment 4 - var vs let vs const

## Gambaran Tugas

Memahami perbedaan `var`, `let`, dan `const` sangat penting agar kamu terhindar dari bug variabel berubah tanpa sengaja. Di tugas ini kamu akan membuktikan langsung bahwa variabel `const` tidak dapat di-reassign setelah diberi nilai awal.

## Persiapan & File Kerja

- Buat file `const-error.js`.
- Jalankan dengan perintah `node const-error.js`.

## Spesifikasi & Aturan

- Deklarasikan sebuah variabel menggunakan `const`, misalnya `const pi = 3.14;` (atau `const nama = "Vincent";`).
- Pada baris berikutnya, coba ubah nilainya secara langsung (misalnya `pi = 3.14159;`).
- Jalankan file dengan Node.js dan amati error `TypeError: Assignment to constant variable.`.
- Tambahkan komentar singkat di dalam file yang menjelaskan perbedaan utama `var`, `let`, dan `const`.

## Langkah Pengerjaan

1. Buat file `const-error.js`.
2. Deklarasikan `const pi = 3.14;` lalu tambahkan baris `pi = 3.14159;`.
3. Jalankan `node const-error.js` dan amati pesan `TypeError` beserta nomor barisnya.
4. Tulis komentar penjelasan singkat perbedaan `var` (function-scoped, bisa redeclare), `let` (block-scoped, bisa reassign), dan `const` (block-scoped, tidak bisa reassign).

## Hasil yang Diharapkan

Error yang muncul di terminal saat variabel `const` dicoba diubah:

```text
TypeError: Assignment to constant variable.
```

### Hal yang Perlu Diperhatikan

Jika ingin program bisa mengeksekusi kode setelah percobaan error, kamu juga boleh membungkus baris reassignment di dalam blok `try { pi = 3.14159; } catch (err) { console.log(err.name + ": " + err.message); }`.

## Checklist Pengumpulan

- [ ] Variabel dideklarasikan menggunakan `const` dan dicoba diubah nilainya.
- [ ] Berhasil membuktikan munculnya `TypeError: Assignment to constant variable.`.
- [ ] Terdapat komentar ringkas yang membedakan `var`, `let`, dan `const`.

---

[← Kembali ke Daftar Assignment](../README.md)
