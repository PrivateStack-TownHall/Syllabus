# Assignment 2 - Type Alias untuk Object

## Gambaran Tugas

Menulis inline object type berulang-ulang pada setiap variabel dan parameter function sangat merepotkan. Type alias membuat blueprint struktur object yang bersih dan bisa dipakai ulang di mana saja.

## Persiapan & File Kerja

- Buat file `type-alias-object.ts`.
- Validasi dengan `npx tsc type-alias-object.ts --noEmit` dan jalankan dengan `npx tsx type-alias-object.ts`.

## Spesifikasi & Aturan

- Buat type alias `type Siswa = { nama: string; umur: number };`.
- Buat variabel `siswa1: Siswa = { nama: "Vincent", umur: 25 };`.
- Cetak `siswa1` dengan `console.log(siswa1)`.

## Langkah Pengerjaan

1. Buat file `type-alias-object.ts`.
2. Deklarasikan `type Siswa = { nama: string; umur: number };`.
3. Buat object `siswa1` bertipe `Siswa` dengan data `Vincent` dan `25`.
4. Cetak `console.log(siswa1);`, lalu validasi dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
{ nama: 'Vincent', umur: 25 }
```

## Checklist Pengumpulan

- [ ] Type alias `Siswa` memiliki properti `nama: string` dan `umur: number`.
- [ ] Variabel `siswa1` menggunakan tipe `Siswa`.
- [ ] Lolos `tsc --noEmit` dan mencetak `{ nama: 'Vincent', umur: 25 }`.

---

[← Kembali ke Daftar Assignment](../README.md)
