# Assignment 2 - String Enum

## Gambaran Tugas

Numeric enum terkadang membingungkan saat debugging atau menyimpan data ke database karena yang terlihat hanya angka (`0`, `1`, `2`). *String enum* mengatasi hal itu dengan memberi nilai teks eksplisit yang langsung terbaca seperti `"PENDING"` atau `"DIPROSES"`.

## Persiapan & File Kerja

- Buat file `string-enum.ts`.
- Validasi dengan `npx tsc string-enum.ts --noEmit` dan jalankan dengan `npx tsx string-enum.ts`.

## Spesifikasi & Aturan

- Buat string enum `StatusPesanan` dengan anggota:
  - `Pending = "PENDING"`
  - `Diproses = "DIPROSES"`
  - `Selesai = "SELESAI"`
- Deklarasikan variabel `status: StatusPesanan = StatusPesanan.Diproses;`.
- Cetak `status` menggunakan `console.log(status)`.

## Langkah Pengerjaan

1. Buat file `string-enum.ts`.
2. Definisikan `enum StatusPesanan { Pending = "PENDING", Diproses = "DIPROSES", Selesai = "SELESAI" }`.
3. Buat `const status: StatusPesanan = StatusPesanan.Diproses;`.
4. Cetak `console.log(status);`, validasi tipe, dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
DIPROSES
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Pada string enum, setiap anggota **wajib** diberi nilai string secara eksplisit (tidak bisa auto-increment seperti numeric enum).

## Checklist Pengumpulan

- [ ] Enum `StatusPesanan` menggunakan nilai string untuk setiap anggotanya.
- [ ] Variabel `status` bertipe `StatusPesanan` dan diisi `StatusPesanan.Diproses`.
- [ ] Output mencetak `DIPROSES` dan lolos `tsc --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
