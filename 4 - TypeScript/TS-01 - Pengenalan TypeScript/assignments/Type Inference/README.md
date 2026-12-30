# Assignment 7 - Type Inference

## Gambaran Tugas

Kamu tidak selalu wajib menuliskan tipe data di setiap variabel. TypeScript memiliki fitur *type inference* — kemampuan menebak tipe variabel secara otomatis dari nilai awalnya, lalu tetap menjaga keamanan tipe tersebut di baris-baris berikutnya.

## Persiapan & File Kerja

- Buat file `type-inference.ts`.
- Periksa tipe dengan `npx tsc type-inference.ts --noEmit`.

## Spesifikasi & Aturan

- Deklarasikan sebuah variabel `nama` **tanpa** menulis anotasi `: string`, tetapi langsung beri nilai awal string: `let nama = "Vincent";`.
- Arahkan kursor (hover) ke variabel `nama` di VS Code dan amati bahwa editor mendeteksi `let nama: string`.
- Di baris berikutnya, coba isi `nama` dengan nilai bertipe `number`, misalnya `nama = 123;`.
- Jalankan `npx tsc type-inference.ts --noEmit` untuk membuktikan bahwa TypeScript tetap menolak assignment tersebut.

## Langkah Pengerjaan

1. Buat file `type-inference.ts`.
2. Tulis `let nama = "Vincent";` tanpa anotasi tipe eksplisit.
3. Tambahkan baris `nama = 123;` di bawahnya.
4. Jalankan `npx tsc type-inference.ts --noEmit` dan amati error `TS2322` yang persis muncul meski kamu tidak menulis `: string`.
5. Tambahkan komentar singkat menjelaskan kenapa TypeScript tetap tahu tipe `nama` adalah `string`.

## Hasil yang Diharapkan

Error yang dilaporkan compiler saat variabel hasil inferensi `string` diisi dengan `number`:

```text
error TS2322: Type 'number' is not assignable to type 'string'.
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Best practice TypeScript: andalkan *type inference* untuk variabel lokal yang langsung diberi nilai awal, dan tuliskan anotasi tipe eksplisit terutama pada parameter function, return value, atau variabel yang belum memiliki nilai awal.

## Checklist Pengumpulan

- [ ] Variabel dideklarasikan tanpa anotasi tipe eksplisit dengan nilai awal string.
- [ ] Berhasil membuktikan bahwa memasukkan `number` memunculkan `error TS2322`.
- [ ] Memahami kapan cukup memakai type inference dan kapan perlu anotasi eksplisit.

---

[← Kembali ke Daftar Assignment](../README.md)
