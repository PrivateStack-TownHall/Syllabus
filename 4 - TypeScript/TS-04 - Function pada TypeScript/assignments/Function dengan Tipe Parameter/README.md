# Assignment 1 - Function dengan Tipe Parameter

## Gambaran Tugas

Menambahkan tipe pada parameter dan return value adalah fondasi paling penting saat menulis function di TypeScript. Dengan kontrak yang jelas, siapa pun yang memanggil function langsung tahu tipe argumen yang diminta dan tipe hasil yang dikembalikan.

## Persiapan & File Kerja

- Buat file `fn-tambah.ts`.
- Validasi dengan `npx tsc fn-tambah.ts --strict --noEmit` dan jalankan dengan `npx tsx fn-tambah.ts`.

## Spesifikasi & Aturan

- Buat function `tambah(a: number, b: number): number` yang mengembalikan hasil `a + b`.
- Panggil function dengan argumen yang berjumlah `12`, misalnya `tambah(5, 7)`.
- Cetak hasil pemanggilan dengan `console.log`.

## Langkah Pengerjaan

1. Buat file `fn-tambah.ts`.
2. Tulis `function tambah(a: number, b: number): number { return a + b; }`.
3. Panggil `console.log(tambah(5, 7));`.
4. Jalankan `npx tsc fn-tambah.ts --strict --noEmit` lalu eksekusi file.

## Hasil yang Diharapkan

Output di terminal:

```text
12
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba panggil `tambah(5)` (kurang argumen) atau `tambah(5, "7")` (tipe salah) — TypeScript langsung menangkap kedua kesalahan itu pada tahap kompilasi.

## Checklist Pengumpulan

- [ ] Kedua parameter bertipe `number` dan return type eksplisit `: number`.
- [ ] Lolos `tsc --strict --noEmit`.
- [ ] Output menampilkan `12`.

---

[← Kembali ke Daftar Assignment](../README.md)
