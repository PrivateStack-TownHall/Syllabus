# Assignment 3 - Readonly Property

## Gambaran Tugas

Beberapa field seperti `id` produk atau `createdAt` hanya boleh ditetapkan sekali saat object dibuat dan tidak boleh diubah setelahnya. Kata kunci `readonly` mencegah modifikasi tidak sengaja pada properti tersebut.

## Persiapan & File Kerja

- Buat file `object-readonly.ts`.
- Validasi dengan `npx tsc object-readonly.ts --noEmit` dan jalankan dengan `npx tsx object-readonly.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `produk` bertipe `{ readonly id: number; nama: string }`.
- Isi dengan `{ id: 1, nama: "Mouse" }`.
- Uji sementara mengubah `produk.id = 2;` untuk memastikan compiler menolak dengan `TS2540` (*Cannot assign to 'id' because it is a read-only property*), lalu hapus/komentari baris uji tersebut.
- Cetak `produk` dengan `console.log(produk)`.

## Langkah Pengerjaan

1. Buat file `object-readonly.ts`.
2. Tulis `const produk: { readonly id: number; nama: string } = { id: 1, nama: "Mouse" };`.
3. Coba tambahkan `produk.id = 2;` dan jalankan `npx tsc object-readonly.ts --noEmit` untuk memverifikasi error `TS2540`.
4. Komentari baris error tersebut, tambahkan `console.log(produk);`, lalu jalankan program.

## Hasil yang Diharapkan

Output di terminal:

```text
{ id: 1, nama: 'Mouse' }
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Properti `nama` tidak diberi `readonly`, sehingga `produk.nama = "Mouse Wireless"` tetap diperbolehkan, sedangkan `produk.id` terkunci.

## Checklist Pengumpulan

- [ ] Properti `id` diberi modifier `readonly`.
- [ ] Berhasil membuktikan bahwa mengubah `produk.id` menghasilkan error `TS2540`.
- [ ] Output mencetak `{ id: 1, nama: 'Mouse' }`.

---

[← Kembali ke Daftar Assignment](../README.md)
