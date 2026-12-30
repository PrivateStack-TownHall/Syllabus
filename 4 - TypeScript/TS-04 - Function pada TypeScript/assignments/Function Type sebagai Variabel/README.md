# Assignment 5 - Function Type sebagai Variabel

## Gambaran Tugas

Di TypeScript, sebuah function bisa didefinisikan kontrak tipenya terlebih dahulu memakai `type` alias. Kontrak ini berguna saat kita menyimpan function di dalam variabel atau mengirim callback ke function lain.

## Persiapan & File Kerja

- Buat file `function-type.ts`.
- Validasi dengan `npx tsc function-type.ts --strict --noEmit` dan jalankan dengan `npx tsx function-type.ts`.

## Spesifikasi & Aturan

- Buat type alias bernama `OperasiMatematika` dengan signature `(a: number, b: number) => number`.
- Buat variabel `kurang: OperasiMatematika` (atau `kali: OperasiMatematika`) yang mengimplementasikan operasi matematika, misalnya `(a, b) => a - b` atau `(a, b) => a * b`.
- Panggil variabel function tersebut sehingga mengembalikan `6` (misalnya `kurang(10, 4)` atau `kali(2, 3)`), lalu cetak hasilnya.

## Langkah Pengerjaan

1. Buat file `function-type.ts`.
2. Definisikan `type OperasiMatematika = (a: number, b: number) => number;`.
3. Buat variabel `const kurang: OperasiMatematika = (a, b) => a - b;` (perhatikan `a` dan `b` otomatis terinfer sebagai `number` dari type alias).
4. Cetak `console.log(kurang(10, 4));`.
5. Validasi tipe dan jalankan program.

## Hasil yang Diharapkan

Output di terminal:

```text
6
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba ubah sementara implementasi `kurang` agar mengembalikan string (`(a, b) => "hasil"`) — compiler akan menolak karena melanggar return type `number` pada `OperasiMatematika`.

## Checklist Pengumpulan

- [ ] Type alias untuk function sudah dibuat dengan format `(a: number, b: number) => number`.
- [ ] Variabel function menggunakan type alias tersebut.
- [ ] Output mencetak `6` dan lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
