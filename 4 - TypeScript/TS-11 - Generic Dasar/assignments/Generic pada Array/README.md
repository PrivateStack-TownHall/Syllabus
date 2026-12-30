# Assignment 2 - Generic pada Array

## Gambaran Tugas

Function utilitas untuk array (seperti mengambil elemen pertama) harus bisa bekerja untuk `number[]`, `string[]`, maupun array of objects tanpa perlu menulis ulang function untuk tiap tipe. Generic `T[]` menyelesaikan kebutuhan ini dengan bersih.

## Persiapan & File Kerja

- Buat file `generic-array.ts`.
- Validasi dengan `npx tsc generic-array.ts --strict --noEmit` dan jalankan dengan `npx tsx generic-array.ts`.

## Spesifikasi & Aturan

- Buat function generic `function ambilPertama<T>(arr: T[]): T | undefined { return arr[0]; }`.
- Panggil dengan array angka `[10, 20, 30]` dan cetak hasilnya (`10`).
- Panggil dengan array string `["Ani", "Budi", "Citra"]` dan cetak hasilnya (`Ani`).

## Langkah Pengerjaan

1. Buat file `generic-array.ts`.
2. Tulis `function ambilPertama<T>(arr: T[]): T | undefined { return arr[0]; }`.
3. Panggil `console.log(ambilPertama([10, 20, 30]));` dan `console.log(ambilPertama(["Ani", "Budi", "Citra"]));`.
4. Validasi dengan `--strict --noEmit` dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
10
Ani
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Menambahkan `| undefined` pada return type adalah kebiasaan aman di TypeScript karena array yang diterima bisa saja kosong (`[]`).

## Checklist Pengumpulan

- [ ] Function generic menerima `arr: T[]` dan mengembalikan `T | undefined` (atau `T`).
- [ ] Diujikan pada array `number[]` dan `string[]`.
- [ ] Output mencetak `10` dan `Ani` serta lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
