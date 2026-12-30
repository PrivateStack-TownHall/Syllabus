# Assignment 4 - Interface untuk Function

## Gambaran Tugas

Selain mendeskripsikan object, `interface` juga dapat mendefinisikan *call signature* untuk tipe function menggunakan format `{ (a: number, b: number): number }`.

## Persiapan & File Kerja

- Buat file `interface-function.ts`.
- Validasi dengan `npx tsc interface-function.ts --strict --noEmit` dan jalankan dengan `npx tsx interface-function.ts`.

## Spesifikasi & Aturan

- Buat interface function `interface OperasiMatematika { (a: number, b: number): number; }`.
- Implementasikan ke sebuah variabel function, misalnya `const tambah: OperasiMatematika = (a, b) => a + b;` (atau `kali`).
- Panggil function tersebut agar menghasilkan `15` (misalnya `tambah(10, 5)` atau `kali(3, 5)`) dan cetak hasilnya.

## Langkah Pengerjaan

1. Buat file `interface-function.ts`.
2. Definisikan `interface OperasiMatematika { (a: number, b: number): number; }`.
3. Buat `const tambah: OperasiMatematika = (a, b) => a + b;`.
4. Cetak `console.log(tambah(10, 5));`, validasi tipe, dan jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
15
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Meskipun `type Operasi = (a: number, b: number) => number` lebih singkat untuk function biasa, syntax call signature pada `interface` tetap penting dikenali karena sering muncul di file definisi tipe (`.d.ts`) library besar.

## Checklist Pengumpulan

- [ ] Menggunakan `interface` dengan call signature `(a: number, b: number): number`.
- [ ] Variabel function mengimplementasikan interface tersebut.
- [ ] Lolos `tsc --strict --noEmit` dan mencetak `15`.

---

[← Kembali ke Daftar Assignment](../README.md)
