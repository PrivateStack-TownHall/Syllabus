# Assignment 7 - Data Type Check

## Gambaran Tugas

Karena JavaScript bertipe dinamis (*dynamically typed*), operator `typeof` sangat berguna untuk memeriksa tipe data suatu nilai saat program berjalan.

## Persiapan & File Kerja

- Buat file `cek-tipe.js`.
- Jalankan dengan perintah `node cek-tipe.js`.

## Spesifikasi & Aturan

- Deklarasikan 4 variabel dengan tipe berbeda:
  - `teks` bertipe string (mis. `"Halo"`)
  - `angka` bertipe number (mis. `42`)
  - `status` bertipe boolean (mis. `true`)
  - `kosong` belum diberi nilai (`let kosong;`, sehingga bernilai `undefined`)
- Cetak hasil `typeof` keempatnya dalam satu baris: `console.log(typeof teks, typeof angka, typeof status, typeof kosong)`.

## Langkah Pengerjaan

1. Buat file `cek-tipe.js`.
2. Deklarasikan keempat variabel sesuai spesifikasi tipe masing-masing.
3. Panggil `console.log(typeof teks, typeof angka, typeof status, typeof kosong);`.
4. Jalankan `node cek-tipe.js` dan periksa hasilnya.

## Hasil yang Diharapkan

Output di terminal:

```text
string number boolean undefined
```

### Hal yang Perlu Diperhatikan

Fakta menarik JS: jika kamu mencoba `typeof null`, hasilnya adalah `"object"` (bug historis JavaScript sejak 1995), bukan `"null"`.

## Checklist Pengumpulan

- [ ] Empat variabel dengan tipe `string`, `number`, `boolean`, dan `undefined` telah dibuat.
- [ ] Menggunakan operator `typeof` pada keempatnya.
- [ ] Output mencetak `string number boolean undefined`.

---

[← Kembali ke Daftar Assignment](../README.md)
