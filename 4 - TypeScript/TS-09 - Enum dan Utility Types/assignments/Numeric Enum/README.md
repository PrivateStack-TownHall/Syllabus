# Assignment 1 - Numeric Enum

## Gambaran Tugas

`enum` memungkinkan kita memberi nama deskriptif pada sekumpulan nilai konstan. Secara default, TypeScript membuat *numeric enum* yang otomatis memulai penomoran dari `0` (misalnya `Senin = 0`, `Selasa = 1`, `Rabu = 2`, dst.).

## Persiapan & File Kerja

- Buat file `numeric-enum.ts`.
- Validasi dengan `npx tsc numeric-enum.ts --noEmit` dan jalankan dengan `npx tsx numeric-enum.ts`.

## Spesifikasi & Aturan

- Buat numeric enum `Hari` berisi 7 hari: `Senin`, `Selasa`, `Rabu`, `Kamis`, `Jumat`, `Sabtu`, `Minggu` (tanpa menetapkan angka manual sehingga `Senin = 0`, `Selasa = 1`, `Rabu = 2`).
- Deklarasikan variabel `hariIni: Hari = Hari.Rabu;` (bernilai `2`).
- Cetak `hariIni` dengan `console.log(hariIni)`.

## Langkah Pengerjaan

1. Buat file `numeric-enum.ts`.
2. Definisikan `enum Hari { Senin, Selasa, Rabu, Kamis, Jumat, Sabtu, Minggu }`.
3. Buat `const hariIni: Hari = Hari.Rabu;` dan cetak `console.log(hariIni);`.
4. Validasi dengan `npx tsc numeric-enum.ts --noEmit` lalu jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
2
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Jika kamu ingin penomoran dimulai dari `1` (misalnya `Senin = 1`), cukup tulis `Senin = 1` dan anggota berikutnya otomatis menjadi `2, 3, ...`. Namun untuk menghasilkan `2` dari `Hari.Rabu`, biarkan penomoran default mulai dari `0` (atau cetak `Hari.Selasa` jika mulai dari `1`).

## Checklist Pengumpulan

- [ ] Enum `Hari` berisi daftar hari dalam seminggu sebagai numeric enum.
- [ ] Variabel menggunakan tipe `Hari` dan mengakses anggota enum-nya.
- [ ] Lolos `tsc --noEmit` dan mencetak `2`.

---

[← Kembali ke Daftar Assignment](../README.md)
