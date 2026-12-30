# Assignment 1 - Function Generic Sederhana

## Gambaran Tugas

Jika kamu membuat function `identitas(nilai: any): any`, informasi tipe inputnya hilang. *Generic* (`<T>`) berperan seperti variabel untuk tipe data: saat kamu mengirim `string`, return-nya otomatis `string`; saat kamu mengirim `number`, return-nya otomatis `number`.

## Persiapan & File Kerja

- Buat file `generic-identity.ts`.
- Validasi dengan `npx tsc generic-identity.ts --strict --noEmit` dan jalankan dengan `npx tsx generic-identity.ts`.

## Spesifikasi & Aturan

- Buat function generic `function identitas<T>(nilai: T): T { return nilai; }`.
- Panggil dengan input string `"Vincent"` (boleh eksplisit `identitas<string>("Vincent")` atau otomatis `identitas("Vincent")`) dan cetak hasilnya.
- Panggil dengan input angka `25` (`identitas<number>(25)` atau `identitas(25)`) dan cetak hasilnya.

## Langkah Pengerjaan

1. Buat file `generic-identity.ts`.
2. Definisikan `function identitas<T>(nilai: T): T { return nilai; }`.
3. Panggil `const nama = identitas<string>("Vincent");` dan `const umur = identitas<number>(25);`.
4. Arahkan kursor ke `nama` dan `umur` di editor untuk memastikan tipenya benar-benar `string` dan `number` (bukan `any`).
5. Cetak `console.log(nama)` dan `console.log(umur)`, lalu validasi dan jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
Vincent
25
```

## Checklist Pengumpulan

- [ ] Function menggunakan type parameter `<T>` pada parameter dan return value.
- [ ] Berhasil dipanggil dengan tipe `string` dan `number` tanpa memakai `any`.
- [ ] Output mencetak `Vincent` dan `25` serta lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
