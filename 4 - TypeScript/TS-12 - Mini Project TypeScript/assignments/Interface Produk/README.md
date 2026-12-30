# Assignment 2 - Interface Produk

## Gambaran Tugas

Latihan ini menggabungkan `interface`, array of objects (`Produk[]`), dan function bertipe untuk menampilkan katalog produk dalam format daftar harga yang rapi.

## Persiapan & File Kerja

- Buat file `katalog-produk.ts`.
- Validasi dengan `npx tsc katalog-produk.ts --strict --noEmit` dan jalankan dengan `npx tsx katalog-produk.ts`.

## Spesifikasi & Aturan

- Buat `interface Produk { nama: string; harga: number; }`.
- Buat array `daftarProduk: Produk[]` berisi:
  - `{ nama: "Mouse", harga: 150000 }`
  - `{ nama: "Keyboard", harga: 300000 }`
- Buat function `tampilkanProduk(produkList: Produk[]): void` yang me-loop array dan mencetak setiap item dengan format `` `${item.nama}: Rp${item.harga}` ``.
- Panggil `tampilkanProduk(daftarProduk)`.

## Langkah Pengerjaan

1. Buat file `katalog-produk.ts`.
2. Definisikan `interface Produk` dan array `daftarProduk: Produk[]`.
3. Buat function `tampilkanProduk(produkList: Produk[]): void` menggunakan `forEach` atau `for...of`.
4. Panggil `tampilkanProduk(daftarProduk);`, validasi tipe, dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
Mouse: Rp150000
Keyboard: Rp300000
```

## Checklist Pengumpulan

- [ ] Interface `Produk` digunakan pada array `Produk[]` dan parameter function.
- [ ] Format cetakan persis `<nama>: Rp<harga>` tanpa spasi setelah `Rp`.
- [ ] Lolos `tsc --strict --noEmit` dan mencetak kedua baris produk.

---

[← Kembali ke Daftar Assignment](../README.md)
