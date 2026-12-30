# Assignment 1 - Tipe String, Number, Boolean

## Gambaran Tugas

Tiga tipe primitif paling sering digunakan di TypeScript adalah `string` (teks), `number` (bilangan bulat maupun desimal), dan `boolean` (`true`/`false`). Tugas ini melatih deklarasi variabel dengan tiga tipe dasar tersebut secara eksplisit.

## Persiapan & File Kerja

- Buat file `basic-primitives.ts`.
- Validasi dengan `npx tsc basic-primitives.ts --noEmit` dan jalankan dengan `npx tsx basic-primitives.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `nama` bertipe `string` dengan nilai `"Vincent"`.
- Deklarasikan variabel `umur` bertipe `number` dengan nilai `25`.
- Deklarasikan variabel `isAktif` (atau `isStudent`) bertipe `boolean` dengan nilai `true`.
- Cetak ketiganya dalam satu baris menggunakan `console.log(nama, umur, isAktif)`.

## Langkah Pengerjaan

1. Buat file `basic-primitives.ts`.
2. Deklarasikan ketiga variabel lengkap dengan anotasi tipe `: string`, `: number`, dan `: boolean`.
3. Cetak ketiganya dengan `console.log(nama, umur, isAktif)`.
4. Jalankan `npx tsc basic-primitives.ts --noEmit` lalu jalankan file-nya.

## Hasil yang Diharapkan

Output di terminal:

```text
Vincent 25 true
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba ubah sementara `umur` menjadi `"25"` atau `isAktif` menjadi `"true"` — pastikan compiler menampilkan error `TS2322` karena `"25"` dan `"true"` adalah `string`, bukan `number` atau `boolean`.

## Checklist Pengumpulan

- [ ] Tiga variabel dideklarasikan dengan tipe eksplisit `string`, `number`, dan `boolean`.
- [ ] Tidak ada error dari `npx tsc --noEmit`.
- [ ] Output terminal sesuai: `Vincent 25 true`.

---

[← Kembali ke Daftar Assignment](../README.md)
