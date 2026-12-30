# Assignment 4 - Readonly Utility Type

## Gambaran Tugas

Alih-alih menulis kata kunci `readonly` satu per satu pada setiap properti interface, kamu bisa membungkus seluruh interface dengan `Readonly<T>` untuk menciptakan versi immutable (tidak bisa diubah) dari tipe tersebut.

## Persiapan & File Kerja

- Buat file `utility-readonly.ts`.
- Validasi dengan `npx tsc utility-readonly.ts --noEmit` dan jalankan dengan `npx tsx utility-readonly.ts`.

## Spesifikasi & Aturan

- Buat `interface User { nama: string; email: string; }`.
- Buat variabel `user: Readonly<User> = { nama: "Vincent", email: "vincent@email.com" };`.
- Uji sementara mengubah `user.nama = "Budi";` untuk memverifikasi error `TS2540`, lalu hapus/komentari baris uji tersebut.
- Cetak `user` dengan `console.log(user)`.

## Langkah Pengerjaan

1. Buat file `utility-readonly.ts`.
2. Definisikan `interface User { nama: string; email: string; }`.
3. Buat `const user: Readonly<User> = { nama: "Vincent", email: "vincent@email.com" };`.
4. Uji bahwa `user.nama = "Budi"` memicu error `TS2540`, lalu komentari baris uji dan cetak `console.log(user);`.

## Hasil yang Diharapkan

Output di terminal:

```text
{ nama: 'Vincent', email: 'vincent@email.com' }
```

## Checklist Pengumpulan

- [ ] Menggunakan utility type `Readonly<User>`.
- [ ] Sudah memverifikasi bahwa mengubah properti `user` memunculkan error kompilasi `TS2540`.
- [ ] Output mencetak `{ nama: 'Vincent', email: 'vincent@email.com' }`.

---

[← Kembali ke Daftar Assignment](../README.md)
