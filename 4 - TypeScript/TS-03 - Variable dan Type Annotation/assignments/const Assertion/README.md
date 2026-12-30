# Assignment 6 - const Assertion

## Gambaran Tugas

Secara default, `const warna = ["merah", "hijau", "biru"]` tetap diinfer sebagai `string[]` yang elemennya masih bisa diubah atau di-`push`. Dengan menambahkan `as const`, array berubah menjadi *readonly tuple* berisi literal type persis seperti nilai aslinya.

## Persiapan & File Kerja

- Buat file `const-assertion.ts`.
- Validasi dengan `npx tsc const-assertion.ts --noEmit` dan jalankan dengan `npx tsx const-assertion.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `warna` dengan nilai `["merah", "hijau", "biru"] as const`.
- Periksa tipe hasil inferensi di editor — harus terbaca `readonly ["merah", "hijau", "biru"]`.
- Cetak `warna` menggunakan `console.log(warna)`.

## Langkah Pengerjaan

1. Buat file `const-assertion.ts`.
2. Tulis `const warna = ["merah", "hijau", "biru"] as const;`.
3. Uji sementara dengan mencoba `warna.push("kuning")` atau `warna[0] = "hitam"` dan jalankan `npx tsc const-assertion.ts --noEmit` — pastikan compiler menolak karena array bersifat `readonly`.
4. Hapus/komentari baris uji error, lalu tambahkan `console.log(warna);` dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
[ 'merah', 'hijau', 'biru' ]
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

`as const` juga sering digunakan pada konfigurasi konstan atau daftar status agar kita bisa mengambil union type otomatis dari nilainya dengan `typeof warna[number]`.

## Checklist Pengumpulan

- [ ] Array menggunakan `as const` sehingga bertipe `readonly ["merah", "hijau", "biru"]`.
- [ ] Sudah membuktikan bahwa `.push()` atau mengubah indeks memunculkan error kompilasi.
- [ ] Output menampilkan `[ 'merah', 'hijau', 'biru' ]`.

---

[← Kembali ke Daftar Assignment](../README.md)
