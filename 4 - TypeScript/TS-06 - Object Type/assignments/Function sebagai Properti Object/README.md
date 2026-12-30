# Assignment 4 - Function sebagai Properti Object

## Gambaran Tugas

Sebuah object tidak hanya menyimpan data, tetapi juga bisa memiliki method (function sebagai properti). Di TypeScript, kamu bisa mendefinisikan tipe method langsung di dalam tipe object.

## Persiapan & File Kerja

- Buat file `object-method.ts`.
- Validasi dengan `npx tsc object-method.ts --strict --noEmit` dan jalankan dengan `npx tsx object-method.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `kalkulator` bertipe `{ tambah: (a: number, b: number) => number }` (atau syntax method `{ tambah(a: number, b: number): number }`).
- Implementasikan properti `tambah` untuk menjumlahkan `a + b`.
- Panggil `kalkulator.tambah(3, 5)` (atau pasangan angka lain yang menghasilkan `8`) dan cetak hasilnya.

## Langkah Pengerjaan

1. Buat file `object-method.ts`.
2. Deklarasikan `const kalkulator: { tambah: (a: number, b: number) => number } = { tambah: (a, b) => a + b };`.
3. Panggil `console.log(kalkulator.tambah(3, 5));`.
4. Validasi tipe dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
8
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba panggil sementara `kalkulator.tambah("3", 5)` — TypeScript akan menolak karena signature method di tipe object mewajibkan kedua argumen bertipe `number`.

## Checklist Pengumpulan

- [ ] Tipe object mendefinisikan properti function lengkap dengan tipe parameter dan return value.
- [ ] Pemanggilan method pada object mengembalikan `8`.
- [ ] Lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
