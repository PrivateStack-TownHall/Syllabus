# Assignment 5 - Interface untuk Array of Object

## Gambaran Tugas

Saat bekerja dengan daftar data dari database atau API (seperti daftar siswa), kita mendefinisikan `interface` untuk satu item lalu memakainya sebagai `Siswa[]` untuk seluruh daftar.

## Persiapan & File Kerja

- Buat file `interface-array.ts`.
- Validasi dengan `npx tsc interface-array.ts --noEmit` dan jalankan dengan `npx tsx interface-array.ts`.

## Spesifikasi & Aturan

- Buat `interface Siswa { nama: string; umur: number; }`.
- Deklarasikan `const daftarSiswa: Siswa[]` berisi:
  - `{ nama: "Vincent", umur: 25 }`
  - `{ nama: "Budi", umur: 22 }`
- Cetak `daftarSiswa` menggunakan `console.log(daftarSiswa)`.

## Langkah Pengerjaan

1. Buat file `interface-array.ts`.
2. Definisikan `interface Siswa`.
3. Buat array `daftarSiswa: Siswa[]` dengan kedua data siswa tersebut.
4. Cetak `console.log(daftarSiswa);`, validasi, dan jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
[ { nama: 'Vincent', umur: 25 }, { nama: 'Budi', umur: 22 } ]
```

## Checklist Pengumpulan

- [ ] Interface `Siswa` didefinisikan dengan properti `nama` dan `umur`.
- [ ] Array menggunakan tipe `Siswa[]` dan berisi 2 object sesuai spesifikasi.
- [ ] Output sesuai dan lolos `tsc --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
