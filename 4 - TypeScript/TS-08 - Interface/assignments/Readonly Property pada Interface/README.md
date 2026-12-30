# Assignment 3 - Readonly Property pada Interface

## Gambaran Tugas

Menandai `id` sebagai `readonly` di dalam interface menjaga integritas data sehingga tidak ada bagian kode lain yang tidak sengaja menimpa ID setelah object dibuat.

## Persiapan & File Kerja

- Buat file `interface-readonly.ts`.
- Validasi dengan `npx tsc interface-readonly.ts --noEmit` dan jalankan dengan `npx tsx interface-readonly.ts`.

## Spesifikasi & Aturan

- Buat `interface User { readonly id: number; nama: string; }`.
- Buat variabel `user1: User = { id: 1, nama: "Vincent" };`.
- Uji sementara `user1.id = 2;` untuk memastikan compiler menolak dengan error `TS2540`, lalu hapus/komentari baris uji tersebut.
- Cetak `user1` dengan `console.log(user1)`.

## Langkah Pengerjaan

1. Buat file `interface-readonly.ts`.
2. Definisikan `interface User` dengan `readonly id: number` dan `nama: string`.
3. Buat `user1` dengan `{ id: 1, nama: "Vincent" }`.
4. Uji error `TS2540` pada `user1.id = 2`, komentari baris uji, lalu cetak `console.log(user1);`.

## Hasil yang Diharapkan

Output di terminal:

```text
{ id: 1, nama: 'Vincent' }
```

## Checklist Pengumpulan

- [ ] Interface memiliki properti `readonly id: number`.
- [ ] Sudah memverifikasi bahwa mengubah `id` menghasilkan error kompilasi `TS2540`.
- [ ] Output mencetak `{ id: 1, nama: 'Vincent' }`.

---

[← Kembali ke Daftar Assignment](../README.md)
