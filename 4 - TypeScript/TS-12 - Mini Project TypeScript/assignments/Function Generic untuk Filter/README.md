# Assignment 4 - Function Generic untuk Filter

## Gambaran Tugas

Di balik layar, method bawaan `Array.prototype.filter` bekerja menggunakan konsep generic dan callback *predicate* `(item: T) => boolean`. Membangun function `filterData<T>` sendiri melatih pemahaman cara kerja higher-order function generic di TypeScript.

## Persiapan & File Kerja

- Buat file `generic-filter.ts`.
- Validasi dengan `npx tsc generic-filter.ts --strict --noEmit` dan jalankan dengan `npx tsx generic-filter.ts`.

## Spesifikasi & Aturan

- Buat function generic `function filterData<T>(data: T[], kondisi: (item: T) => boolean): T[]`.
- Di dalamnya, kumpulkan semua elemen `item` yang membuat `kondisi(item)` bernilai `true` ke array hasil (boleh menggunakan perulangan `for...of` atau `data.filter(kondisi)`).
- Uji pada array `[1, 2, 3, 4, 5, 6]` dengan callback kondisi angka genap `(n) => n % 2 === 0`.
- Cetak hasil filter menggunakan `console.log`.

## Langkah Pengerjaan

1. Buat file `generic-filter.ts`.
2. Definisikan `function filterData<T>(data: T[], kondisi: (item: T) => boolean): T[]`.
3. Implementasikan logika filter di dalam body function.
4. Panggil `const genap = filterData([1, 2, 3, 4, 5, 6], (n) => n % 2 === 0);` (perhatikan parameter `n` otomatis bertipe `number`).
5. Cetak `console.log(genap);`, validasi, dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
[ 2, 4, 6 ]
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba juga memanggil `filterData(["Apel", "Mangga", "Alpukat"], (buah) => buah.startsWith("A"))` untuk melihat bahwa function yang sama persis langsung bekerja pada `string[]`!

## Checklist Pengumpulan

- [ ] Signature function menggunakan generic `<T>` dan callback `(item: T) => boolean`.
- [ ] Mengembalikan array hasil bertipe `T[]`.
- [ ] Output mencetak `[ 2, 4, 6 ]` dan lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
