# Assignment 8 - Kombinasi Enum dan Utility Types

## Gambaran Tugas

Utility types di TypeScript bisa digabungkan (dikomposisikan) layaknya blok Lego! Pada kasus endpoint update pesanan, admin hanya boleh mengubah `status` atau `catatan` (keduanya opsional), sementara `id` dan `total` tidak boleh disentuh. Kombinasi `Partial<Pick<Pesanan, "status" | "catatan">>` mengekspresikan aturan bisnis tersebut dengan sangat presisi.

## Persiapan & File Kerja

- Buat file `enum-utility-combo.ts`.
- Validasi dengan `npx tsc enum-utility-combo.ts --strict --noEmit` dan jalankan dengan `npx tsx enum-utility-combo.ts`.

## Spesifikasi & Aturan

- Buat string enum `StatusPesanan` (`Pending = "PENDING"`, `Diproses = "DIPROSES"`, `Selesai = "SELESAI"`).
- Buat `interface Pesanan { id: number; total: number; status: StatusPesanan; catatan: string; }`.
- Buat tipe update: `type UpdatePesanan = Partial<Pick<Pesanan, "status" | "catatan">>;`.
- Buat variabel `payloadUpdate: UpdatePesanan = { status: StatusPesanan.Selesai };`.
- Cetak `payloadUpdate` menggunakan `console.log(payloadUpdate)`.

## Langkah Pengerjaan

1. Buat file `enum-utility-combo.ts`.
2. Definisikan `enum StatusPesanan` dan `interface Pesanan`.
3. Buat `type UpdatePesanan = Partial<Pick<Pesanan, "status" | "catatan">>;`.
4. Buat `const payloadUpdate: UpdatePesanan = { status: StatusPesanan.Selesai };` (mengisi `status` saja diperbolehkan berkat `Partial`, dan `id`/`total` dilarang berkat `Pick`).
5. Cetak `console.log(payloadUpdate);`, validasi dengan `--strict --noEmit`, dan jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
{ status: 'SELESAI' }
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba tambahkan `total: 0` ke dalam `payloadUpdate` sementara — compiler akan langsung menolak karena `total` tidak termasuk properti yang dipilih oleh `Pick<Pesanan, "status" | "catatan">`.

## Checklist Pengumpulan

- [ ] Interface `Pesanan` menggunakan enum `StatusPesanan`.
- [ ] Mengombinasikan `Partial` dan `Pick` untuk membentuk tipe `UpdatePesanan`.
- [ ] Lolos `tsc --strict --noEmit` dan mencetak `{ status: 'SELESAI' }`.

---

[← Kembali ke Daftar Assignment](../README.md)
