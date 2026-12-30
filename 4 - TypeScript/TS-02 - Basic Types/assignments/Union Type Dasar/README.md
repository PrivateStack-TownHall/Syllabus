# Assignment 5 - Union Type Dasar

## Gambaran Tugas

Sering kali sebuah data boleh memiliki lebih dari satu kemungkinan tipe — misalnya ID transaksi yang bisa berupa angka `101` atau kode string `"A101"`. TypeScript menyelesaikan ini secara aman dengan *union type* menggunakan operator `|`.

## Persiapan & File Kerja

- Buat file `union-basic.ts`.
- Validasi dengan `npx tsc union-basic.ts --noEmit` dan jalankan dengan `npx tsx union-basic.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `id` menggunakan `let` bertipe `string | number`.
- Isi awalnya dengan angka `101`, lalu cetak dengan `console.log(id)`.
- Ubah isi `id` menjadi string `"A101"`, lalu cetak lagi dengan `console.log(id)`.

## Langkah Pengerjaan

1. Buat file `union-basic.ts`.
2. Tulis `let id: string | number = 101;` lalu `console.log(id);`.
3. Di baris berikutnya, ubah nilainya: `id = "A101";` lalu `console.log(id);`.
4. Jalankan `npx tsc union-basic.ts --noEmit` dan eksekusi file-nya.

## Hasil yang Diharapkan

Output di terminal:

```text
101
A101
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba ubah sementara `id = true;` lalu jalankan `tsc --noEmit` — compiler akan menolak dengan `TS2322` karena `boolean` tidak termasuk dalam `string | number`.

## Checklist Pengumpulan

- [ ] Variabel memakai union type `string | number`.
- [ ] Berhasil menampung nilai `101` lalu diubah menjadi `"A101"`.
- [ ] Output menampilkan dua baris: `101` dan `A101`.

---

[← Kembali ke Daftar Assignment](../README.md)
