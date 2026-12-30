# Assignment 5 - Nested Object Type

## Gambaran Tugas

Data dunia nyata sering berbentuk bertingkat (*nested*), misalnya profil pengguna yang memiliki properti `alamat` berisi `kota` dan `provinsi`. Kamu dapat menuliskan tipe object di dalam tipe object lainnya.

## Persiapan & File Kerja

- Buat file `nested-object.ts`.
- Validasi dengan `npx tsc nested-object.ts --noEmit` dan jalankan dengan `npx tsx nested-object.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `user` bertipe `{ nama: string; alamat: { kota: string; provinsi: string } }`.
- Isi dengan `{ nama: "Vincent", alamat: { kota: "Bekasi", provinsi: "Jawa Barat" } }`.
- Cetak `user` menggunakan `console.log(user)`.

## Langkah Pengerjaan

1. Buat file `nested-object.ts`.
2. Tulis deklarasi variabel `user` lengkap dengan nested object type untuk `alamat`.
3. Cetak `console.log(user);`.
4. Validasi tipe dan jalankan program.

## Hasil yang Diharapkan

Output di terminal:

```text
{ nama: 'Vincent', alamat: { kota: 'Bekasi', provinsi: 'Jawa Barat' } }
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Jika tipe nested mulai terlalu panjang, di modul berikutnya kamu akan memecahnya menjadi `type Alamat` atau `interface Alamat` terpisah agar jauh lebih bersih dan bisa dipakai ulang.

## Checklist Pengumpulan

- [ ] Object memiliki properti nested `alamat` dengan tipe `{ kota: string; provinsi: string }`.
- [ ] Nilai properti sesuai ekspektasi.
- [ ] Lolos `tsc --noEmit` dan mencetak output sesuai spesifikasi.

---

[← Kembali ke Daftar Assignment](../README.md)
