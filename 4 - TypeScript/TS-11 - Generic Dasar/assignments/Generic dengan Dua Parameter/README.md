# Assignment 3 - Generic dengan Dua Parameter

## Gambaran Tugas

Generic tidak terbatas pada satu parameter tipe `<T>` saja. Kamu bisa memakai dua parameter tipe `<T, U>` (misalnya untuk menggabungkan dua nilai dengan tipe berbeda menjadi sebuah tuple `[T, U]`).

## Persiapan & File Kerja

- Buat file `generic-pair.ts`.
- Validasi dengan `npx tsc generic-pair.ts --strict --noEmit` dan jalankan dengan `npx tsx generic-pair.ts`.

## Spesifikasi & Aturan

- Buat function generic `function buatPasangan<T, U>(pertama: T, kedua: U): [T, U] { return [pertama, kedua]; }`.
- Panggil `buatPasangan("Vincent", 25)` — hasilnya otomatis bertipe tuple `[string, number]`.
- Cetak hasilnya dengan `console.log`.

## Langkah Pengerjaan

1. Buat file `generic-pair.ts`.
2. Definisikan `function buatPasangan<T, U>(pertama: T, kedua: U): [T, U] { return [pertama, kedua]; }`.
3. Simpan `const pasangan = buatPasangan("Vincent", 25);` dan cetak `console.log(pasangan);`.
4. Validasi tipe dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
[ 'Vincent', 25 ]
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Hover pada variabel `pasangan` di editor: pastikan tipenya terdeteksi persis `[string, number]`, bukan `(string | number)[]`!

## Checklist Pengumpulan

- [ ] Function menggunakan dua parameter generic `<T, U>` dan mengembalikan tuple `[T, U]`.
- [ ] Pemanggilan `buatPasangan("Vincent", 25)` menghasilkan tuple `[ 'Vincent', 25 ]`.
- [ ] Lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
