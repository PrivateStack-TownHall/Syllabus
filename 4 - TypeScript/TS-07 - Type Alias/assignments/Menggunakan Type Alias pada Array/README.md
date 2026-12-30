# Assignment 5 - Menggunakan Type Alias pada Array

## Gambaran Tugas

Saat mengelola koleksi data seperti daftar siswa, kamu cukup menggabungkan type alias `Siswa` dengan tanda `[]` (`Siswa[]`) atau `Array<Siswa>`. Ini jauh lebih rapi dibandingkan menuliskan bentuk object di setiap elemen.

## Persiapan & File Kerja

- Buat file `type-alias-array.ts`.
- Validasi dengan `npx tsc type-alias-array.ts --noEmit` dan jalankan dengan `npx tsx type-alias-array.ts`.

## Spesifikasi & Aturan

- Buat type alias `type Siswa = { nama: string; umur: number };`.
- Deklarasikan array `daftarSiswa: Siswa[]` berisi 2 object:
  - `{ nama: "Vincent", umur: 25 }`
  - `{ nama: "Budi", umur: 22 }`
- Cetak `daftarSiswa` menggunakan `console.log(daftarSiswa)`.

## Langkah Pengerjaan

1. Buat file `type-alias-array.ts`.
2. Definisikan `type Siswa = { nama: string; umur: number };`.
3. Deklarasikan `const daftarSiswa: Siswa[] = [{ nama: "Vincent", umur: 25 }, { nama: "Budi", umur: 22 }];`.
4. Cetak `console.log(daftarSiswa);`, validasi tipe, dan jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
[ { nama: 'Vincent', umur: 25 }, { nama: 'Budi', umur: 22 } ]
```

## Checklist Pengumpulan

- [ ] Type alias `Siswa` dibuat dan digunakan sebagai tipe array `Siswa[]`.
- [ ] Memuat dua object siswa sesuai spesifikasi.
- [ ] Lolos `tsc --noEmit` dan mencetak output sesuai ekspektasi.

---

[← Kembali ke Daftar Assignment](../README.md)
