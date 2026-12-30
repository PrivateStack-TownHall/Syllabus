# Assignment 3 - Enum Status Pesanan

## Gambaran Tugas

Menggabungkan `enum` dengan `interface` memastikan properti `status` pada entitas `Pesanan` selalu konsisten di seluruh aplikasi.

## Persiapan & File Kerja

- Buat file `pesanan-enum.ts`.
- Validasi dengan `npx tsc pesanan-enum.ts --noEmit` dan jalankan dengan `npx tsx pesanan-enum.ts`.

## Spesifikasi & Aturan

- Buat string enum `StatusPesanan` (`Pending = "PENDING"`, `Diproses = "DIPROSES"`, `Selesai = "SELESAI"`).
- Buat `interface Pesanan { id: number; status: StatusPesanan; }`.
- Buat variabel `pesanan1: Pesanan = { id: 1, status: StatusPesanan.Pending };`.
- Cetak `pesanan1` menggunakan `console.log(pesanan1)`.

## Langkah Pengerjaan

1. Buat file `pesanan-enum.ts`.
2. Definisikan `enum StatusPesanan` dan `interface Pesanan`.
3. Buat object `pesanan1: Pesanan` dengan `id: 1` dan `status: StatusPesanan.Pending`.
4. Cetak `console.log(pesanan1);`, validasi tipe, dan jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
{ id: 1, status: 'PENDING' }
```

## Checklist Pengumpulan

- [ ] Interface `Pesanan` memakai enum `StatusPesanan` pada properti `status`.
- [ ] Object `pesanan1` valid dan lolos `tsc --noEmit`.
- [ ] Output mencetak `{ id: 1, status: 'PENDING' }`.

---

[← Kembali ke Daftar Assignment](../README.md)
