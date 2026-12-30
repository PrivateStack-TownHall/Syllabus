# Assignment 3 - Partial Utility Type

## Gambaran Tugas

Saat membuat fitur edit/update data (seperti `PATCH /produk/:id`), pengguna biasanya hanya mengirim satu field yang ingin diubah (misalnya hanya `harga`), bukan seluruh properti `Produk`. Utility type bawaan `Partial<T>` otomatis mengubah semua properti `T` menjadi opsional tanpa harus menduplikasi interface.

## Persiapan & File Kerja

- Buat file `utility-partial.ts`.
- Validasi dengan `npx tsc utility-partial.ts --strict --noEmit` dan jalankan dengan `npx tsx utility-partial.ts`.

## Spesifikasi & Aturan

- Buat `interface Produk { nama: string; harga: number; stok: number; }`.
- Buat variabel `updateProduk: Partial<Produk> = { harga: 200000 };` yang hanya mengisi properti `harga`.
- Cetak `updateProduk` menggunakan `console.log(updateProduk)`.

## Langkah Pengerjaan

1. Buat file `utility-partial.ts`.
2. Definisikan `interface Produk` dengan properti wajib `nama`, `harga`, dan `stok`.
3. Buat variabel `const updateProduk: Partial<Produk> = { harga: 200000 };`.
4. Cetak `console.log(updateProduk);`, validasi, dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
{ harga: 200000 }
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Meski semua properti menjadi opsional lewat `Partial<Produk>`, keamanan tipe tetap terjaga: mengisi `{ harga: "mahal" }` atau properti tak dikenal `{ warna: "hitam" }` tetap akan ditolak compiler!

## Checklist Pengumpulan

- [ ] Menggunakan utility type `Partial<Produk>`.
- [ ] Object `updateProduk` hanya memuat `{ harga: 200000 }` dan lolos `tsc --strict --noEmit`.
- [ ] Output mencetak `{ harga: 200000 }`.

---

[← Kembali ke Daftar Assignment](../README.md)
