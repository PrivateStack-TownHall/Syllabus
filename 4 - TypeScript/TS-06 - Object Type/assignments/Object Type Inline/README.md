# Assignment 1 - Object Type Inline

## Gambaran Tugas

Object adalah struktur data paling umum di JavaScript/TypeScript. Dengan mendefinisikan *inline object type*, kamu memaksa object memiliki properti dan tipe nilai yang tepat sejak deklarasi.

## Persiapan & File Kerja

- Buat file `object-inline.ts`.
- Validasi dengan `npx tsc object-inline.ts --noEmit` dan jalankan dengan `npx tsx object-inline.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `siswa` dengan inline object type `{ nama: string; umur: number }`.
- Isi dengan `{ nama: "Vincent", umur: 25 }`.
- Cetak object tersebut menggunakan `console.log(siswa)`.

## Langkah Pengerjaan

1. Buat file `object-inline.ts`.
2. Tulis `const siswa: { nama: string; umur: number } = { nama: "Vincent", umur: 25 };`.
3. Cetak `console.log(siswa);`, lalu validasi dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
{ nama: 'Vincent', umur: 25 }
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Di TypeScript, pemisah antar properti dalam tipe object bisa berupa titik koma `;` atau koma `,` (konvensi standar biasanya memakai `;`).

## Checklist Pengumpulan

- [ ] Object diberi tipe inline `{ nama: string; umur: number }`.
- [ ] Nilai properti sesuai spesifikasi.
- [ ] Lolos `tsc --noEmit` dan mencetak `{ nama: 'Vincent', umur: 25 }`.

---

[← Kembali ke Daftar Assignment](../README.md)
