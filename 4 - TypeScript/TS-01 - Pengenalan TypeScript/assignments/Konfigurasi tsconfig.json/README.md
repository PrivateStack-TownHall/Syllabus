# Assignment 5 - Konfigurasi tsconfig.json

## Gambaran Tugas

File `tsconfig.json` adalah pusat konfigurasi proyek TypeScript. Di dalamnya kita mengatur folder sumber, folder output JavaScript, target versi ECMAScript, hingga seberapa ketat pemeriksaan tipe (`strict`).

## Persiapan & File Kerja

- Buat folder proyek latihan baru, misalnya `proyek-tsconfig`, lalu buka terminal di dalam folder tersebut.
- Jalankan perintah inisialisasi `tsc --init` (atau `npx tsc --init`).

## Spesifikasi & Aturan

- Generate file `tsconfig.json` menggunakan perintah `tsc --init`.
- Buka `tsconfig.json` dan periksa opsi `"strict": true` serta opsi penting lain seperti `target`, `rootDir`, dan `outDir`.
- Buat file catatan `penjelasan-strict.md` (atau komentar di `index.ts`) yang menjelaskan minimal 3 hal yang diaktifkan oleh `"strict": true`, antara lain `noImplicitAny` dan `strictNullChecks`.

## Langkah Pengerjaan

1. Masuk ke folder proyek kosong lewat terminal.
2. Jalankan `tsc --init` (atau `npx tsc --init`) dan amati pesan sukses `TS6071` di terminal.
3. Buka file `tsconfig.json` yang baru terbentuk dan temukan bagian `"strict": true`.
4. Pelajari efek `"strict": true`: melarang parameter tanpa tipe (`noImplicitAny`), memaksa pengecekan `null`/`undefined` (`strictNullChecks`), dan memastikan properti class diinisialisasi (`strictPropertyInitialization`).
5. Tuliskan ringkasan fungsi opsi `strict` dengan bahasamu sendiri di file `penjelasan-strict.md`.

## Hasil yang Diharapkan

Output terminal saat menjalankan `tsc --init`:

```text
message TS6071: Successfully created a tsconfig.json file.
```

### Hal yang Perlu Diperhatikan

- Jangan mematikan `"strict": true` hanya untuk menghilangkan error merah; mode `strict` justru merupakan standar industri agar manfaat TypeScript benar-benar terasa.

## Checklist Pengumpulan

- [ ] File `tsconfig.json` berhasil dibuat menggunakan `tsc --init`.
- [ ] Opsi `"strict": true` aktif di dalam `tsconfig.json`.
- [ ] Penjelasan fungsi opsi `strict` (termasuk `noImplicitAny` dan `strictNullChecks`) sudah ditulis dengan jelas.

---

[← Kembali ke Daftar Assignment](../README.md)
