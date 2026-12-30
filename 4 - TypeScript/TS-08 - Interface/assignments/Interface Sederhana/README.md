# Assignment 1 - Interface Sederhana

## Gambaran Tugas

`interface` adalah cara paling umum di TypeScript untuk mendefinisikan kontrak struktur sebuah object. Sama seperti blueprint bangunan, setiap object yang memakai interface wajib memenuhi properti yang dideklarasikan.

## Persiapan & File Kerja

- Buat file `interface-siswa.ts`.
- Validasi dengan `npx tsc interface-siswa.ts --noEmit` dan jalankan dengan `npx tsx interface-siswa.ts`.

## Spesifikasi & Aturan

- Buat `interface Siswa { nama: string; umur: number; }`.
- Buat variabel `siswa1: Siswa = { nama: "Vincent", umur: 25 };`.
- Cetak `siswa1` menggunakan `console.log(siswa1)`.

## Langkah Pengerjaan

1. Buat file `interface-siswa.ts`.
2. Definisikan `interface Siswa` dengan properti `nama: string` dan `umur: number`.
3. Deklarasikan variabel `siswa1: Siswa` dan isi nilainya.
4. Cetak `console.log(siswa1);`, validasi, dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
{ nama: 'Vincent', umur: 25 }
```

## Checklist Pengumpulan

- [ ] Interface `Siswa` memiliki properti `nama: string` dan `umur: number`.
- [ ] Variabel `siswa1` bertipe `Siswa` dan dicetak ke console.
- [ ] Lolos `tsc --noEmit` dan output sesuai ekspektasi.

---

[← Kembali ke Daftar Assignment](../README.md)
