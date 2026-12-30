# Assignment 1 - Class Sederhana

## Gambaran Tugas

Class di TypeScript memperluas class ES6 JavaScript dengan tipe eksplisit pada setiap properti dan parameter `constructor`. Latihan ini membangun class `Siswa` pertama beserta instansiasinya.

## Persiapan & File Kerja

- Buat file `class-siswa.ts`.
- Validasi dengan `npx tsc class-siswa.ts --strict --noEmit` dan jalankan dengan `npx tsx class-siswa.ts`.

## Spesifikasi & Aturan

- Buat `class Siswa` dengan properti `nama: string` dan `umur: number`.
- Buat `constructor(nama: string, umur: number)` yang menginisialisasi `this.nama` dan `this.umur` (boleh juga memakai parameter property `constructor(public nama: string, public umur: number)`).
- Buat instance `const siswa1 = new Siswa("Vincent", 25);`.
- Cetak propertinya dalam satu baris: `console.log(siswa1.nama, siswa1.umur)`.

## Langkah Pengerjaan

1. Buat file `class-siswa.ts`.
2. Deklarasikan `class Siswa` lengkap dengan tipe properti `nama: string` dan `umur: number`.
3. Tambahkan `constructor(nama: string, umur: number)` dan isi kedua properti dengan `this.nama = nama; this.umur = umur;`.
4. Buat instance `siswa1 = new Siswa("Vincent", 25)` dan cetak `console.log(siswa1.nama, siswa1.umur);`.
5. Validasi dengan `--strict --noEmit` dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
Vincent 25
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Dalam mode `strict`, setiap properti class wajib diinisialisasi di deklarasi atau di dalam `constructor` (`strictPropertyInitialization`).

## Checklist Pengumpulan

- [ ] Class `Siswa` memiliki properti `nama: string`, `umur: number`, dan `constructor`.
- [ ] Instance `siswa1` dibuat menggunakan kata kunci `new`.
- [ ] Lolos `tsc --strict --noEmit` dan mencetak `Vincent 25`.

---

[← Kembali ke Daftar Assignment](../README.md)
