# Assignment 2 - Tipe Array

## Gambaran Tugas

Di TypeScript, array diberi tipe elemen agar seluruh item di dalamnya konsisten. Dengan `number[]` atau `string[]`, kamu mencegah tercampurnya data berbeda tipe di dalam satu daftar.

## Persiapan & File Kerja

- Buat file `basic-array.ts`.
- Validasi dengan `npx tsc basic-array.ts --noEmit` dan jalankan dengan `npx tsx basic-array.ts`.

## Spesifikasi & Aturan

- Buat variabel `angka` bertipe `number[]` berisi `[1, 2, 3]`.
- Buat variabel `nama` bertipe `string[]` berisi `["Ani", "Budi"]`.
- Tampilkan kedua array dalam satu pemanggilan `console.log(angka, nama)`.

## Langkah Pengerjaan

1. Buat file `basic-array.ts`.
2. Deklarasikan `const angka: number[] = [1, 2, 3];`.
3. Deklarasikan `const nama: string[] = ["Ani", "Budi"];`.
4. Cetak keduanya dengan `console.log(angka, nama);` dan jalankan program.

## Hasil yang Diharapkan

Output di terminal:

```text
[ 1, 2, 3 ] [ 'Ani', 'Budi' ]
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba masukkan string `"empat"` ke array `angka` (misalnya `angka.push("empat")`) — compiler harus menolak dengan `TS2345`. Hapus baris uji tersebut setelah melihat error-nya.

## Checklist Pengumpulan

- [ ] Array angka memakai tipe `number[]` dan berisi `[1, 2, 3]`.
- [ ] Array nama memakai tipe `string[]` dan berisi `["Ani", "Budi"]`.
- [ ] Program lolos `tsc --noEmit` dan mencetak `[ 1, 2, 3 ] [ 'Ani', 'Budi' ]`.

---

[← Kembali ke Daftar Assignment](../README.md)
