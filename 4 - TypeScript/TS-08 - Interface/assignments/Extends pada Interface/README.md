# Assignment 6 - Extends pada Interface

## Gambaran Tugas

Interface mendukung pewarisan (*inheritance*) dengan kata kunci `extends`. Dengan `interface Karyawan extends Manusia`, `Karyawan` otomatis mewarisi seluruh properti `Manusia` dan cukup menambahkan properti spesifik miliknya sendiri.

## Persiapan & File Kerja

- Buat file `interface-extends.ts`.
- Validasi dengan `npx tsc interface-extends.ts --noEmit` dan jalankan dengan `npx tsx interface-extends.ts`.

## Spesifikasi & Aturan

- Buat `interface Manusia { nama: string; umur: number; }`.
- Buat `interface Karyawan extends Manusia { jabatan: string; gaji: number; }`.
- Buat variabel `karyawan1: Karyawan` dengan nilai `{ nama: "Vincent", umur: 25, jabatan: "Frontend Developer", gaji: 8000000 }`.
- Cetak `karyawan1` dengan `console.log(karyawan1)`.

## Langkah Pengerjaan

1. Buat file `interface-extends.ts`.
2. Definisikan `interface Manusia` terlebih dahulu.
3. Definisikan `interface Karyawan extends Manusia` dengan tambahan `jabatan: string` dan `gaji: number`.
4. Buat variabel `karyawan1: Karyawan` dengan keempat properti lengkap.
5. Cetak `console.log(karyawan1);`, validasi, dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
{ nama: 'Vincent', umur: 25, jabatan: 'Frontend Developer', gaji: 8000000 }
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Sebuah interface bahkan boleh mewarisi lebih dari satu interface sekaligus dengan pemisah koma, misalnya `interface Manager extends Manusia, Pekerjaan`.

## Checklist Pengumpulan

- [ ] Menggunakan `interface Karyawan extends Manusia`.
- [ ] Object `karyawan1` mengisi properti warisan (`nama`, `umur`) dan properti baru (`jabatan`, `gaji`).
- [ ] Lolos `tsc --noEmit` dan mencetak output sesuai ekspektasi.

---

[← Kembali ke Daftar Assignment](../README.md)
