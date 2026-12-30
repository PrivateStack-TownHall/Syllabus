# Assignment 5 - Pick Utility Type

## Gambaran Tugas

Kadang sebuah tampilan kartu produk hanya membutuhkan `nama` dan `harga` dari `interface Produk` yang memiliki banyak field (`id`, `nama`, `harga`, `stok`, `deskripsi`). Utility type `Pick<T, K>` memilih properti tertentu saja dari tipe sumbernya.

## Persiapan & File Kerja

- Buat file `utility-pick.ts`.
- Validasi dengan `npx tsc utility-pick.ts --noEmit` dan jalankan dengan `npx tsx utility-pick.ts`.

## Spesifikasi & Aturan

- Buat `interface Produk { id: number; nama: string; harga: number; stok: number; }`.
- Buat tipe baru `type RingkasanProduk = Pick<Produk, "nama" | "harga">;`.
- Buat variabel `produkRingkas: RingkasanProduk = { nama: "Mouse", harga: 150000 };`.
- Cetak `produkRingkas` menggunakan `console.log(produkRingkas)`.

## Langkah Pengerjaan

1. Buat file `utility-pick.ts`.
2. Definisikan `interface Produk` lengkap dengan `id`, `nama`, `harga`, dan `stok`.
3. Bentuk `type RingkasanProduk = Pick<Produk, "nama" | "harga">;`.
4. Buat `const produkRingkas: RingkasanProduk = { nama: "Mouse", harga: 150000 };`.
5. Cetak `console.log(produkRingkas);`, validasi, dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
{ nama: 'Mouse', harga: 150000 }
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Keunggulan `Pick` dibanding membuat interface baru secara manual: jika suatu saat tipe `harga` pada `Produk` berubah, `RingkasanProduk` otomatis ikut tersinkronisasi!

## Checklist Pengumpulan

- [ ] Menggunakan `Pick<Produk, "nama" | "harga">`.
- [ ] Object `produkRingkas` hanya memuat `nama` dan `harga`.
- [ ] Lolos `tsc --noEmit` dan mencetak `{ nama: 'Mouse', harga: 150000 }`.

---

[← Kembali ke Daftar Assignment](../README.md)
