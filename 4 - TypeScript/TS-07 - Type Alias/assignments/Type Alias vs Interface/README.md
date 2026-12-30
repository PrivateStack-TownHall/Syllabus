# Assignment 7 - Type Alias vs Interface

## Gambaran Tugas

Di TypeScript, bentuk object bisa didefinisikan memakai `type` maupun `interface`. Memahami kemiripan dan perbedaan keduanya — seperti kemampuan `type` untuk union/primitive dan kemampuan `interface` untuk declaration merging — sangat penting saat memilih gaya penulisan di proyek tim.

## Persiapan & File Kerja

- Buat file `type-vs-interface.ts`.
- Validasi dengan `npx tsc type-vs-interface.ts --noEmit` dan jalankan dengan `npx tsx type-vs-interface.ts`.

## Spesifikasi & Aturan

- Buat satu type alias `type ProdukType = { nama: string; harga: number };`.
- Buat satu interface `interface ProdukInterface { nama: string; harga: number; }`.
- Buat `produk1: ProdukType = { nama: "Mouse", harga: 150000 };` dan `produk2: ProdukInterface = { nama: "Keyboard", harga: 300000 };`.
- Tuliskan komentar di dalam file yang menjelaskan minimal 2 perbedaan utama antara `type` dan `interface` (misalnya: `type` mendukung union/tuple/primitive, sedangkan `interface` mendukung declaration merging dan `extends` antar interface).
- Cetak kedua object dalam satu baris: `console.log(produk1, produk2)`.

## Langkah Pengerjaan

1. Buat file `type-vs-interface.ts`.
2. Definisikan `ProdukType` dengan `type` dan `ProdukInterface` dengan `interface` yang sama-sama memiliki `nama: string` dan `harga: number`.
3. Tuliskan komentar perbandingan singkat di bagian atas atau tengah file.
4. Buat dua variabel `produk1` (`Mouse`, `150000`) dan `produk2` (`Keyboard`, `300000`).
5. Cetak `console.log(produk1, produk2);`, validasi tipe, dan jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
{ nama: 'Mouse', harga: 150000 } { nama: 'Keyboard', harga: 300000 }
```

## Checklist Pengumpulan

- [ ] Terdapat satu `type` alias dan satu `interface` dengan struktur properti sama.
- [ ] Komentar penjelasan perbedaan keduanya sudah ditulis dengan jelas di dalam file.
- [ ] Output menampilkan kedua object dalam satu baris dan lolos `tsc --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
