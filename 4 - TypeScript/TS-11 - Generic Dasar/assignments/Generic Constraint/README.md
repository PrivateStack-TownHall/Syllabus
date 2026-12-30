# Assignment 7 - Generic Constraint

## Gambaran Tugas

Generic `<T>` biasa menerima tipe apa saja — termasuk `number` yang tidak memiliki properti `.length`. Jika function kamu mengakses `nilai.length`, kamu harus membatasi `T` menggunakan *generic constraint* `<T extends { length: number }>` agar hanya tipe yang punya `.length` (seperti `string` atau array) yang boleh masuk.

## Persiapan & File Kerja

- Buat file `generic-constraint.ts`.
- Validasi dengan `npx tsc generic-constraint.ts --strict --noEmit` dan jalankan dengan `npx tsx generic-constraint.ts`.

## Spesifikasi & Aturan

- Buat constraint (boleh inline atau lewat interface `interface PunyaPanjang { length: number; }`).
- Buat function `function cetakPanjang<T extends { length: number }>(item: T): number { return item.length; }` (atau `: void` jika langsung `console.log`).
- Panggil pertama dengan string sepanjang 13 karakter (misalnya `"Sekolah Stack"` → `13`) dan cetak hasilnya.
- Panggil kedua dengan array berisi 4 elemen (misalnya `[1, 2, 3, 4]` → `4`) dan cetak hasilnya.

## Langkah Pengerjaan

1. Buat file `generic-constraint.ts`.
2. Tulis `function hitungPanjang<T extends { length: number }>(item: T): number { return item.length; }`.
3. Panggil `console.log(hitungPanjang("Sekolah Stack"));` dan `console.log(hitungPanjang([1, 2, 3, 4]));`.
4. Uji sementara memanggil `hitungPanjang(123)` — pastikan compiler menolaknya dengan `TS2345` karena `number` tidak memiliki properti `length`, lalu hapus baris uji tersebut.
5. Validasi dengan `--strict --noEmit` dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
13
4
```

## Checklist Pengumpulan

- [ ] Function generic membatasi `T` dengan `extends { length: number }`.
- [ ] Sudah memverifikasi bahwa memanggil dengan `number` (`123`) ditolak oleh compiler.
- [ ] Output mencetak `13` dan `4` serta lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
