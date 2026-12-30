# Assignment 1 - Type Annotation Dasar

## Gambaran Tugas

Type annotation adalah penulisan tipe data secara eksplisit setelah nama variabel (`namaVariabel: tipe`). Latihan ini memantapkan kebiasaan mendeklarasikan beberapa variabel profil pengguna dengan tipe yang tepat.

## Persiapan & File Kerja

- Buat file `type-annotation.ts`.
- Validasi dengan `npx tsc type-annotation.ts --noEmit` dan jalankan dengan `npx tsx type-annotation.ts`.

## Spesifikasi & Aturan

- Deklarasikan `nama: string = "Vincent"`.
- Deklarasikan `umur: number = 25`.
- Deklarasikan `isMember: boolean = true`.
- Cetak ketiga variabel secara berurutan dengan `console.log(nama, umur, isMember)`.

## Langkah Pengerjaan

1. Buat file `type-annotation.ts`.
2. Deklarasikan ketiga variabel (`nama`, `umur`, `isMember`) dengan anotasi tipe eksplisit masing-masing.
3. Tampilkan ketiganya menggunakan `console.log(nama, umur, isMember);`.
4. Validasi dengan `npx tsc type-annotation.ts --noEmit` lalu jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
Vincent 25 true
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Pastikan kamu menggunakan `string`, `number`, `boolean` dengan huruf kecil — bukan `String`, `Number`, `Boolean` (wrapper object JS yang tidak disarankan di TypeScript).

## Checklist Pengumpulan

- [ ] Variabel `nama`, `umur`, dan `isMember` memiliki anotasi tipe eksplisit.
- [ ] Semua tipe ditulis dengan huruf kecil (`string`, `number`, `boolean`).
- [ ] Output terminal menampilkan `Vincent 25 true`.

---

[← Kembali ke Daftar Assignment](../README.md)
