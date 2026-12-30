# Assignment 4 - Type Alias Union Literal

## Gambaran Tugas

Menggabungkan `type` alias dengan *union literal* adalah pola paling populer di TypeScript modern (termasuk di React & Next.js) sebagai alternatif ringan dari `enum`.

## Persiapan & File Kerja

- Buat file `type-alias-status.ts`.
- Validasi dengan `npx tsc type-alias-status.ts --noEmit` dan jalankan dengan `npx tsx type-alias-status.ts`.

## Spesifikasi & Aturan

- Buat type alias `type StatusPesanan = "pending" | "diproses" | "selesai";`.
- Deklarasikan variabel `statusSaatIni: StatusPesanan = "diproses";`.
- Cetak `statusSaatIni` menggunakan `console.log(statusSaatIni)`.

## Langkah Pengerjaan

1. Buat file `type-alias-status.ts`.
2. Definisikan `type StatusPesanan = "pending" | "diproses" | "selesai";`.
3. Buat `const statusSaatIni: StatusPesanan = "diproses";`.
4. Cetak `console.log(statusSaatIni);`, validasi, dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
diproses
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba ubah nilai menjadi `"batal"` sementara — compiler langsung menolak karena hanya 3 nilai literal tersebut yang valid untuk `StatusPesanan`.

## Checklist Pengumpulan

- [ ] Type alias `StatusPesanan` menggunakan union literal string.
- [ ] Variabel bertipe `StatusPesanan` diisi `"diproses"`.
- [ ] Output mencetak `diproses` dan lolos `tsc --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
