# Assignment 8 - Generic dengan Default Type

## Gambaran Tugas

Sama seperti default parameter pada function, generic juga mendukung *default type parameter* (misalnya `interface Respons<T = string>`). Jika pemanggil tidak menuliskan argumen tipe (`Respons`), TypeScript otomatis memakai `string`; jika ingin tipe lain, tinggal tuliskan secara eksplisit seperti `Respons<number[]>`.

## Persiapan & File Kerja

- Buat file `generic-default-type.ts`.
- Validasi dengan `npx tsc generic-default-type.ts --noEmit` dan jalankan dengan `npx tsx generic-default-type.ts`.

## Spesifikasi & Aturan

- Buat `interface Respons<T = string> { success: boolean; data: T; }`.
- Buat variabel pertama **tanpa** menyebutkan argumen tipe: `const resDefault: Respons = { success: true, data: "OK" };`.
- Buat variabel kedua **dengan** argumen tipe eksplisit: `const resAngka: Respons<number[]> = { success: true, data: [1, 2, 3] };`.
- Cetak `resDefault` dan `resAngka` masing-masing pada baris terpisah.

## Langkah Pengerjaan

1. Buat file `generic-default-type.ts`.
2. Definisikan `interface Respons<T = string> { success: boolean; data: T; }`.
3. Deklarasikan `resDefault: Respons` (memanfaatkan default `string`) dan `resAngka: Respons<number[]>`.
4. Cetak `console.log(resDefault);` dan `console.log(resAngka);`.
5. Validasi tipe dan jalankan program.

## Hasil yang Diharapkan

Output di terminal:

```text
{ success: true, data: 'OK' }
{ success: true, data: [ 1, 2, 3 ] }
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba isi `resDefault` dengan `{ success: true, data: 123 }` — compiler langsung menolak karena tanpa argumen tipe eksplisit, `Respons` otomatis memakai default `T = string`.

## Checklist Pengumpulan

- [ ] Interface `Respons<T = string>` mendefinisikan default type `string`.
- [ ] Digunakan tanpa argumen tipe (`Respons`) dan dengan argumen tipe eksplisit (`Respons<number[]>`).
- [ ] Output sesuai ekspektasi dan lolos `tsc --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
