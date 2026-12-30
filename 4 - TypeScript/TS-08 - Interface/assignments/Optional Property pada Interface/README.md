# Assignment 2 - Optional Property pada Interface

## Gambaran Tugas

Sama seperti pada inline object type, interface mendukung properti opsional dengan tanda `?` agar object tetap valid meski beberapa informasi tambahan (seperti `deskripsi`) belum diisi.

## Persiapan & File Kerja

- Buat file `interface-optional.ts`.
- Validasi dengan `npx tsc interface-optional.ts --strict --noEmit` dan jalankan dengan `npx tsx interface-optional.ts`.

## Spesifikasi & Aturan

- Buat `interface Produk { nama: string; harga: number; deskripsi?: string; }`.
- Buat variabel `produk1: Produk = { nama: "Mouse", harga: 150000 };` tanpa mengisi `deskripsi`.
- Cetak `produk1` menggunakan `console.log(produk1)`.

## Langkah Pengerjaan

1. Buat file `interface-optional.ts`.
2. Definisikan `interface Produk` dengan properti opsional `deskripsi?: string`.
3. Buat object `produk1` dengan `nama: "Mouse"` dan `harga: 150000`.
4. Cetak `console.log(produk1);`, validasi tipe, dan jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
{ nama: 'Mouse', harga: 150000 }
```

## Checklist Pengumpulan

- [ ] Interface `Produk` memiliki `deskripsi?: string`.
- [ ] Variabel `produk1` dibuat tanpa `deskripsi` dan lolos `tsc --strict --noEmit`.
- [ ] Output mencetak `{ nama: 'Mouse', harga: 150000 }`.

---

[← Kembali ke Daftar Assignment](../README.md)
