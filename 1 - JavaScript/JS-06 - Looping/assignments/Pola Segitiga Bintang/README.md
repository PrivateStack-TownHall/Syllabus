# Assignment 2 - Pola Segitiga Bintang

## Gambaran Tugas

Membuat pola segitiga bintang adalah latihan klasik untuk memahami *nested loop* (perulangan bersarang): loop luar mengontrol nomor baris (`i = 1..5`), sedangkan loop dalam mengontrol jumlah bintang `*` yang dicetak pada baris tersebut (`j = 1..i`).

## Persiapan & File Kerja

- Buat file `segitiga-bintang.js`.
- Jalankan dengan perintah `node segitiga-bintang.js`.

## Spesifikasi & Aturan

- Tentukan jumlah baris `const tinggi = 5;`.
- Gunakan **nested loop** (`for` di dalam `for`):
  - Loop luar (`i` dari `1` sampai `tinggi`): siapkan string kosong `let baris = "";`.
  - Loop dalam (`j` dari `1` sampai `i`): tambahkan `"*"` ke `baris` (`baris += "*"`).
  - Setelah loop dalam selesai, cetak `console.log(baris)`.

## Langkah Pengerjaan

1. Buat file `segitiga-bintang.js` dan deklarasikan `const tinggi = 5;`.
2. Buat loop luar `for (let i = 1; i <= tinggi; i++)`.
3. Di dalam loop luar, inisialisasi `let baris = "";`, lalu buat loop dalam `for (let j = 1; j <= i; j++) { baris += "*"; }`.
4. Cetak `console.log(baris);` di akhir iterasi loop luar.
5. Jalankan `node segitiga-bintang.js` dan verifikasi 5 baris segitiga bintang tampil rapi.

## Hasil yang Diharapkan

Output di terminal untuk `tinggi = 5`:

```text
*
**
***
****
*****
```

### Hal yang Perlu Diperhatikan

Jangan lupa meletakkan `let baris = "";` **di dalam** loop luar agar isi baris selalu di-reset setiap berpindah ke baris baru.

## Checklist Pengumpulan

- [ ] Menggunakan nested loop (`for` di dalam `for`).
- [ ] Menghasilkan 5 baris bintang dari 1 sampai 5 bintang secara berurutan.
- [ ] Berjalan tanpa error dengan `node segitiga-bintang.js`.

---

[← Kembali ke Daftar Assignment](../README.md)
