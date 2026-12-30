# Assignment 8 - Object Type Kompleks

## Gambaran Tugas

Struktur payload JSON dari REST API umumnya menggabungkan object dengan array of objects — contohnya data pesanan yang memiliki `idPesanan` dan daftar `items`, di mana setiap item memiliki `nama`, `jumlah`, dan `harga`.

## Persiapan & File Kerja

- Buat file `object-pesanan.ts`.
- Validasi dengan `npx tsc object-pesanan.ts --strict --noEmit` dan jalankan dengan `npx tsx object-pesanan.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `pesanan` dengan struktur tipe object:
  - `idPesanan: number`
  - `items: { nama: string; jumlah: number; harga: number }[]`
- Isi `pesanan` dengan `idPesanan: 1` dan 2 item:
  - `{ nama: "Kopi", jumlah: 2, harga: 20000 }`
  - `{ nama: "Roti", jumlah: 1, harga: 15000 }`
- Cetak `pesanan` menggunakan `console.log(pesanan)`.

## Langkah Pengerjaan

1. Buat file `object-pesanan.ts`.
2. Definisikan tipe variabel `pesanan` yang memuat `idPesanan: number` dan `items: { nama: string; jumlah: number; harga: number }[]`.
3. Isi kedua data item (`Kopi` dan `Roti`) sesuai spesifikasi.
4. Cetak `console.log(pesanan);` dan jalankan validasi serta eksekusi file.

## Hasil yang Diharapkan

Output di terminal:

```text
{
  idPesanan: 1,
  items: [
    { nama: 'Kopi', jumlah: 2, harga: 20000 },
    { nama: 'Roti', jumlah: 1, harga: 15000 }
  ]
}
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba hilangkan properti `harga` pada salah satu item di dalam array `items` sementara — compiler langsung menangkap elemen array yang tidak lengkap sebelum kode berjalan.

## Checklist Pengumpulan

- [ ] Tipe `pesanan` memiliki `idPesanan: number` dan nested array of object `items`.
- [ ] Setiap elemen `items` memiliki tipe `{ nama: string; jumlah: number; harga: number }`.
- [ ] Lolos `tsc --strict --noEmit` dan mencetak struktur pesanan sesuai ekspektasi.

---

[← Kembali ke Daftar Assignment](../README.md)
