# Assignment 1 - Instalasi TypeScript

## Gambaran Tugas

Sebelum menulis kode TypeScript, kamu perlu memasang TypeScript Compiler (`tsc`) di lingkungan kerja. Compiler inilah yang memeriksa keamanan tipe data (static type checking) dan mengubah file `.ts` menjadi `.js` agar bisa dijalankan oleh Node.js maupun browser.

## Persiapan & File Kerja

- Pastikan Node.js dan `npm` sudah terpasang (cek dengan `node -v` dan `npm -v`).
- Buka terminal / Command Prompt / PowerShell.
- Opsional: simpan tangkapan layar output terminal atau catatan hasil versi di file `catatan-instalasi.txt` jika diminta instruktur.

## Spesifikasi & Aturan

- Install paket `typescript` secara global menggunakan `npm install -g typescript` (atau secara lokal di folder latihan dengan `npm install -D typescript` dan jalankan via `npx tsc`).
- Verifikasi instalasi dengan menjalankan perintah `tsc -v` (atau `npx tsc -v`).
- Pastikan versi yang tampil adalah TypeScript versi 5 (`Version 5.x.x`).

## Langkah Pengerjaan

1. Buka terminal dan periksa bahwa `npm` aktif dengan menjalankan `npm -v`.
2. Jalankan perintah `npm install -g typescript` untuk memasang compiler `tsc` secara global.
3. Jika mengalami kendala izin akses (permission error) di sistem, gunakan instalasi lokal di folder latihan: `npm init -y`, lalu `npm install -D typescript`.
4. Jalankan `tsc -v` (jika global) atau `npx tsc -v` (jika lokal) untuk memastikan compiler siap dipakai.

## Hasil yang Diharapkan

Terminal menampilkan versi TypeScript Compiler yang terpasang (angka minor/patch menyesuaikan rilis terbaru):

```text
Version 5.x.x
```

### Hal yang Perlu Diperhatikan

- Di Windows PowerShell, jika muncul pesan *running scripts is disabled* saat menjalankan `tsc`, gunakan `npx tsc -v` atau jalankan di Command Prompt / Git Bash.
- Browser dan Node.js versi standar tidak menjalankan syntax tipe TypeScript secara langsung — karena itu proses kompilasi lewat `tsc` (atau runner seperti `tsx`) selalu diperlukan.

## Checklist Pengumpulan

- [ ] Paket `typescript` berhasil terpasang tanpa error.
- [ ] Perintah `tsc -v` atau `npx tsc -v` menampilkan `Version 5.x.x`.
- [ ] Memahami peran `tsc` sebagai type-checker sekaligus compiler `.ts` ke `.js`.

---

[← Kembali ke Daftar Assignment](../README.md)
