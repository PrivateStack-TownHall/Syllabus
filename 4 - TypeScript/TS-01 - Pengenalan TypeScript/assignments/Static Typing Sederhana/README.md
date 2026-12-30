# Assignment 3 - Static Typing Sederhana

## Gambaran Tugas

Keunggulan utama TypeScript dibanding JavaScript adalah *static typing*: kesalahan tipe data langsung tertangkap sebelum program dijalankan. Di tugas ini kamu akan membuktikan secara langsung bagaimana compiler menolak nilai yang tidak sesuai tipe variabelnya.

## Persiapan & File Kerja

- Buat file `static-typing.ts` di folder latihanmu.
- Jalankan pemeriksaan tipe dengan `tsc static-typing.ts --noEmit` (atau `npx tsc static-typing.ts --noEmit`).

## Spesifikasi & Aturan

- Deklarasikan sebuah variabel `angka` (atau `umur`) dengan anotasi tipe eksplisit `: number`, misalnya `let angka: number = 10;`.
- Pada baris berikutnya, coba ubah isi variabel tersebut menjadi sebuah `string`, misalnya `angka = "sepuluh";`.
- Jalankan compiler `tsc` dan amati pesan error yang muncul beserta nomor baris dan kode error-nya (`TS2322`).

## Langkah Pengerjaan

1. Buat file `static-typing.ts`.
2. Tulis deklarasi variabel bertipe `number`: `let angka: number = 25;`.
3. Tambahkan baris assignment yang sengaja salah tipe: `angka = "dua puluh lima";`.
4. Jalankan `npx tsc static-typing.ts --noEmit` di terminal.
5. Amati pesan error `TS2322` yang dilaporkan compiler. Setelah berhasil mengamati error tersebut, tambahkan komentar penjelasan di atas baris salah (atau perbaiki nilainya ke tipe `number` bila ingin menguji kondisi lolos kompilasi).

## Hasil yang Diharapkan

Pesan error yang dihasilkan compiler TypeScript saat baris salah tipe diperiksa:

```text
error TS2322: Type 'string' is not assignable to type 'number'.
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Dalam JavaScript biasa, `let angka = 25; angka = "dua puluh lima";` tidak akan memunculkan error sama sekali sampai bug muncul di runtime (misalnya hasil `NaN` atau penggabungan string tak terduga). TypeScript mencegah bug itu sejak sebelum kode dijalankan.

## Checklist Pengumpulan

- [ ] Variabel dideklarasikan dengan anotasi tipe eksplisit `: number`.
- [ ] Berhasil mereproduksi error `TS2322` saat memasukkan nilai bertipe `string`.
- [ ] Memahami bahwa `tsc --noEmit` memeriksa tipe tanpa menghasilkan file `.js`.

---

[← Kembali ke Daftar Assignment](../README.md)
