# Assignment 7 - Generic Repository Sederhana

## Gambaran Tugas

*Repository Pattern* adalah pola arsitektur Backend yang memisahkan logika penyimpanan data dari logika bisnis. Dengan membuat `class Repository<T>`, kamu membangun penyimpanan in-memory generik yang bisa dipakai untuk `User`, `Produk`, maupun `Buku` tanpa menulis ulang operasi tambah, cari, dan hapus.

## Persiapan & File Kerja

- Buat file `generic-repository.ts`.
- Validasi dengan `npx tsc generic-repository.ts --strict --noEmit` dan jalankan dengan `npx tsx generic-repository.ts`.

## Spesifikasi & Aturan

- Buat `class Repository<T>` dengan penyimpanan `private data: T[] = [];`.
- Implementasikan method berikut:
  - `tambah(item: T): void` — menambahkan item ke `this.data`.
  - `semua(): T[]` — mengembalikan seluruh daftar data (`[...this.data]` atau `this.data`).
  - `cari(kondisi: (item: T) => boolean): T | undefined` — mencari satu item yang memenuhi `kondisi`.
  - `hapus(kondisi: (item: T) => boolean): void` — menghapus semua item yang memenuhi `kondisi`.
- Uji `Repository<T>` dengan `interface User { nama: string; }`:
  1. Buat `const userRepo = new Repository<User>();`.
  2. Tambah `{ nama: "Vincent" }` dan `{ nama: "Budi" }`.
  3. Uji `userRepo.cari((u) => u.nama === "Vincent")` (opsional, pastikan menemukan Vincent).
  4. Hapus Budi: `userRepo.hapus((u) => u.nama === "Budi");`.
  5. Cetak `console.log(userRepo.semua())`.

## Langkah Pengerjaan

1. Buat file `generic-repository.ts` dan definisikan `class Repository<T>` dengan `private data: T[] = []`.
2. Implementasikan `tambah`, `semua`, `cari` (pakai `.find(kondisi)`), dan `hapus` (pakai `.filter((item) => !kondisi(item))`).
3. Buat `interface User { nama: string; }` dan instansiasi `const userRepo = new Repository<User>();`.
4. Jalankan skenario tambah 2 user, cari, hapus `"Budi"`, lalu cetak `console.log(userRepo.semua());`.
5. Validasi dengan `npx tsc generic-repository.ts --strict --noEmit` dan jalankan file.

## Hasil yang Diharapkan

Output akhir di terminal setelah menghapus `Budi`:

```text
[ { nama: 'Vincent' } ]
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Menggunakan callback predicate `(item: T) => boolean` pada `cari` dan `hapus` membuat `Repository<T>` fleksibel untuk tipe apa pun tanpa memaksakan nama field `id` tertentu.

## Checklist Pengumpulan

- [ ] Class `Repository<T>` memiliki method `tambah`, `semua`, `cari`, dan `hapus` dengan tipe generic penuh.
- [ ] Diujikan dengan `Repository<User>` tanpa menggunakan `any`.
- [ ] Output mencetak `[ { nama: 'Vincent' } ]` dan lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
