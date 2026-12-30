# Assignment 3 - Type Alias untuk Function

## Gambaran Tugas

Type alias sangat sering digunakan untuk mendefinisikan kontrak callback atau operasi matematika. Dengan satu definisi type alias, berbagai implementasi function (`tambah`, `kali`, `kurang`) bisa berbagi kontrak tipe yang sama.

## Persiapan & File Kerja

- Buat file `type-alias-function.ts`.
- Validasi dengan `npx tsc type-alias-function.ts --strict --noEmit` dan jalankan dengan `npx tsx type-alias-function.ts`.

## Spesifikasi & Aturan

- Buat type alias `type Operasi = (a: number, b: number) => number;`.
- Buat variabel function `tambah: Operasi = (a, b) => a + b;` (atau operasi lain seperti `kali`).
- Panggil function tersebut sehingga menghasilkan `15` (misalnya `tambah(7, 8)` atau `kali(3, 5)`), lalu cetak dengan `console.log`.

## Langkah Pengerjaan

1. Buat file `type-alias-function.ts`.
2. Definisikan `type Operasi = (a: number, b: number) => number;`.
3. Buat `const tambah: Operasi = (a, b) => a + b;`.
4. Cetak `console.log(tambah(7, 8));` lalu validasi dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
15
```

## Checklist Pengumpulan

- [ ] Type alias function menerima dua `number` dan mengembalikan `number`.
- [ ] Variabel function mengimplementasikan type alias tersebut.
- [ ] Output mencetak `15` dan lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
