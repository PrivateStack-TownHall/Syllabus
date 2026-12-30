# Assignment 6 - Compile Otomatis

## Gambaran Tugas

Menjalankan `tsc` berulang kali setiap kali mengedit satu baris kode sangat melelahkan. Mode *watch* (`tsc --watch` atau `tsc -w`) memantau perubahan file `.ts` secara otomatis dan langsung melakukan kompilasi ulang setiap kali kamu menekan Save.

## Persiapan & File Kerja

- Gunakan folder proyek yang sudah memiliki file `tsconfig.json` (dari Assignment 5).
- Buat minimal satu file sumber, misalnya `app.ts`, yang mencetak sebuah pesan ke console.

## Spesifikasi & Aturan

- Jalankan perintah `tsc --watch` (atau `npx tsc --watch`) di root folder yang memuat `tsconfig.json`.
- Biarkan terminal tetap terbuka dalam mode watch.
- Edit isi `app.ts` lalu simpan (`Ctrl+S`), dan perhatikan terminal melakukan kompilasi ulang otomatis.
- Coba buat satu kesalahan tipe di `app.ts` lalu simpan untuk melihat error muncul otomatis, kemudian perbaiki kembali agar kembali menjadi `Found 0 errors`.

## Langkah Pengerjaan

1. Pastikan di folder kerjamu sudah ada `tsconfig.json` dan file `app.ts`.
2. Jalankan `npx tsc --watch` di terminal.
3. Tunggu hingga muncul pesan `Starting compilation in watch mode...` diikuti `Found 0 errors. Watching for file changes.`.
4. Ubah teks di `app.ts`, tekan Save, lalu verifikasi file `app.js` ikut terbarui otomatis tanpa menjalankan `tsc` lagi.
5. Tekan `Ctrl+C` di terminal jika ingin menghentikan mode watch setelah selesai latihan.

## Hasil yang Diharapkan

Output terminal saat mode watch aktif dan tidak ada error:

```text
[HH:MM:SS] Starting compilation in watch mode...
Found 0 errors. Watching for file changes.
```

### Hal yang Perlu Diperhatikan

- Pastikan `tsc --watch` dijalankan di direktori yang sama dengan `tsconfig.json`; jika tidak, compiler tidak tahu daftar file proyek yang harus dipantau.

## Checklist Pengumpulan

- [ ] Mode watch berhasil dijalankan dengan `tsc --watch` atau `npx tsc -w`.
- [ ] Perubahan pada file `.ts` otomatis memicu kompilasi ulang dan memperbarui file `.js`.
- [ ] Status akhir kompilasi menunjukkan `Found 0 errors.`.

---

[← Kembali ke Daftar Assignment](../README.md)
