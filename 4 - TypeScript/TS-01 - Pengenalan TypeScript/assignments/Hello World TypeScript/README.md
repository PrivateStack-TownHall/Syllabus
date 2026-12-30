# Assignment 2 - Hello World TypeScript

## Gambaran Tugas

Latihan ini memandu alur kerja paling dasar dalam pengembangan TypeScript: menulis file sumber berekstensi `.ts`, mengompilasinya menjadi file JavaScript `.js` dengan `tsc`, lalu menjalankan file hasil kompilasi menggunakan Node.js.

## Persiapan & File Kerja

- Buat folder latihan (misalnya `latihan-ts01`) dan buat file bernama `hello.ts`.
- Kompilasi dengan perintah `tsc hello.ts` (atau `npx tsc hello.ts`).
- Jalankan file hasil kompilasi dengan `node hello.js`.

## Spesifikasi & Aturan

- Nama file sumber wajib `hello.ts`.
- Deklarasikan variabel pesan bertipe `string` dengan nilai `"Hello, TypeScript!"`.
- Cetak variabel tersebut ke terminal menggunakan `console.log(...)`.
- Pastikan proses kompilasi menghasilkan file `hello.js` di folder yang sama tanpa error.

## Langkah Pengerjaan

1. Buat file `hello.ts` di folder latihanmu.
2. Tulis deklarasi variabel `const pesan: string = "Hello, TypeScript!";` lalu tampilkan dengan `console.log(pesan);`.
3. Buka terminal di folder tersebut dan jalankan `tsc hello.ts` untuk mengompilasi file.
4. Bandingkan isi `hello.ts` dengan `hello.js` yang baru terbentuk — perhatikan bahwa anotasi `: string` hilang di file JavaScript hasilnya.
5. Jalankan `node hello.js` dan verifikasi teks yang tampil di terminal.

## Hasil yang Diharapkan

Output saat menjalankan `node hello.js`:

```text
Hello, TypeScript!
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Perhatikan bahwa TypeScript tidak menambah beban runtime: seluruh anotasi tipe (`: string`) dihapus saat dikompilasi ke `hello.js`, dan pengecekan tipe hanya terjadi pada tahap kompilasi.

## Checklist Pengumpulan

- [ ] File `hello.ts` menggunakan anotasi tipe `: string`.
- [ ] Perintah `tsc hello.ts` selesai dengan 0 error dan menghasilkan `hello.js`.
- [ ] Perintah `node hello.js` mencetak `Hello, TypeScript!` persis sesuai spesifikasi.

---

[← Kembali ke Daftar Assignment](../README.md)
