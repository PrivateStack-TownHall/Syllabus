# Assignment 6 - Intersection Type

## Gambaran Tugas

Jika union (`|`) berarti "salah satu dari", maka *intersection* (`&`) berarti "**gabungan keduanya**". Dengan `&`, kamu bisa menyusun tipe baru `Karyawan` dari gabungan properti `Manusia` dan `Pekerjaan` tanpa menyalin ulang properti secara manual.

## Persiapan & File Kerja

- Buat file `intersection-type.ts`.
- Validasi dengan `npx tsc intersection-type.ts --noEmit` dan jalankan dengan `npx tsx intersection-type.ts`.

## Spesifikasi & Aturan

- Buat type alias `type Manusia = { nama: string; umur: number };`.
- Buat type alias `type Pekerjaan = { jabatan: string; gaji: number };`.
- Gabungkan keduanya dengan intersection: `type Karyawan = Manusia & Pekerjaan;`.
- Buat variabel `karyawan1: Karyawan` dengan nilai `{ nama: "Vincent", umur: 25, jabatan: "Frontend Developer", gaji: 8000000 }`.
- Cetak `karyawan1` dengan `console.log(karyawan1)`.

## Langkah Pengerjaan

1. Buat file `intersection-type.ts`.
2. Definisikan `type Manusia` dan `type Pekerjaan`.
3. Buat `type Karyawan = Manusia & Pekerjaan;`.
4. Buat variabel `karyawan1: Karyawan` yang wajib mengisi keempat properti (`nama`, `umur`, `jabatan`, `gaji`).
5. Cetak `console.log(karyawan1);`, validasi, dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
{ nama: 'Vincent', umur: 25, jabatan: 'Frontend Developer', gaji: 8000000 }
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba hilangkan salah satu properti (misalnya `gaji`) dari `karyawan1` — compiler langsung menolak karena intersection `Manusia & Pekerjaan` mewajibkan **seluruh** properti dari kedua tipe hadir.

## Checklist Pengumpulan

- [ ] Terdapat `type Manusia`, `type Pekerjaan`, dan `type Karyawan = Manusia & Pekerjaan`.
- [ ] Objek `karyawan1` memuat keempat properti dengan nilai sesuai spesifikasi.
- [ ] Lolos `tsc --noEmit` dan mencetak output sesuai ekspektasi.

---

[← Kembali ke Daftar Assignment](../README.md)
