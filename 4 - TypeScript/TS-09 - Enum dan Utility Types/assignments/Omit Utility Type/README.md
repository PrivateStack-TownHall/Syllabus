# Assignment 6 - Omit Utility Type

## Gambaran Tugas

`Omit<T, K>` adalah kebalikan dari `Pick<T, K>`: ia mengambil seluruh properti dari `T` **kecuali** properti yang disebutkan di `K`. Sangat berguna saat kita ingin menyembunyikan field tertentu (seperti `password` dari `User` atau `stok` dari `Produk`).

## Persiapan & File Kerja

- Buat file `utility-omit.ts`.
- Validasi dengan `npx tsc utility-omit.ts --noEmit` dan jalankan dengan `npx tsx utility-omit.ts`.

## Spesifikasi & Aturan

- Buat `interface Produk { nama: string; harga: number; stok: number; }`.
- Buat tipe baru `type ProdukTanpaStok = Omit<Produk, "stok">;`.
- Buat variabel `produk1: ProdukTanpaStok = { nama: "Keyboard", harga: 300000 };`.
- Cetak `produk1` menggunakan `console.log(produk1)`.

## Langkah Pengerjaan

1. Buat file `utility-omit.ts`.
2. Definisikan `interface Produk` berisi `nama`, `harga`, dan `stok`.
3. Buat `type ProdukTanpaStok = Omit<Produk, "stok">;`.
4. Buat `const produk1: ProdukTanpaStok = { nama: "Keyboard", harga: 300000 };`.
5. Cetak `console.log(produk1);`, validasi, dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
{ nama: 'Keyboard', harga: 300000 }
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba sertakan `stok: 10` pada `produk1` sementara — compiler akan menolak karena `stok` telah dibuang oleh `Omit<Produk, "stok">`.

## Checklist Pengumpulan

- [ ] Menggunakan `Omit<Produk, "stok">`.
- [ ] Object `produk1` tidak menyertakan `stok` dan lolos `tsc --noEmit`.
- [ ] Output mencetak `{ nama: 'Keyboard', harga: 300000 }`.

---

[← Kembali ke Daftar Assignment](../README.md)
