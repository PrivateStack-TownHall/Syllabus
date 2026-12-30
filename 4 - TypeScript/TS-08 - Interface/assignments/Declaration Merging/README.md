# Assignment 8 - Declaration Merging

## Gambaran Tugas

Fitur unik yang hanya dimiliki `interface` (dan tidak dimiliki `type` alias) adalah *declaration merging*: jika dua atau lebih `interface` dideklarasikan dengan nama yang sama dalam scope yang sama, TypeScript otomatis menggabungkan seluruh propertinya menjadi satu interface utuh.

## Persiapan & File Kerja

- Buat file `declaration-merging.ts`.
- Validasi dengan `npx tsc declaration-merging.ts --noEmit` dan jalankan dengan `npx tsx declaration-merging.ts`.

## Spesifikasi & Aturan

- Deklarasikan `interface Produk { nama: string; }`.
- Deklarasikan lagi `interface Produk { harga: number; }` dengan nama yang **sama persis** di file yang sama.
- Buat variabel `produk1: Produk = { nama: "Mouse", harga: 150000 };` yang membuktikan bahwa `Produk` kini mewajibkan **kedua** properti (`nama` dan `harga`).
- Cetak `produk1` dengan `console.log(produk1)`.

## Langkah Pengerjaan

1. Buat file `declaration-merging.ts`.
2. Tulis deklarasi pertama `interface Produk { nama: string; }`.
3. Tulis deklarasi kedua `interface Produk { harga: number; }` di bawahnya.
4. Buat `const produk1: Produk = { nama: "Mouse", harga: 150000 };`.
5. Uji sementara dengan menghapus `harga` — compiler akan melaporkannya hilang karena kedua deklarasi telah tergabung. Kembalikan `harga: 150000`, cetak `console.log(produk1);`, dan jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
{ nama: 'Mouse', harga: 150000 }
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Jika kamu mencoba hal yang sama dengan `type Produk = ...` dua kali, compiler langsung menolak dengan `TS2300: Duplicate identifier 'Produk'`. Di dunia nyata, declaration merging banyak dipakai untuk memperluas tipe global seperti `Express.Request` atau `Window`.

## Checklist Pengumpulan

- [ ] Dua blok `interface Produk` terpisah dideklarasikan dalam scope yang sama.
- [ ] Variabel `produk1: Produk` mengisi properti dari kedua deklarasi (`nama` dan `harga`).
- [ ] Lolos `tsc --noEmit` dan mencetak `{ nama: 'Mouse', harga: 150000 }`.

---

[← Kembali ke Daftar Assignment](../README.md)
