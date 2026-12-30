# Assignment 3 - Multiple Variable dengan Tipe Berbeda

## Gambaran Tugas

Dalam satu blok kode, kamu sering perlu mendeklarasikan beberapa variabel dengan tipe berbeda sekaligus — misalnya angka kuantitas, teks keterangan, dan status boolean. Setiap variabel harus memiliki tipe yang sesuai maknanya.

## Persiapan & File Kerja

- Buat file `multiple-vars.ts`.
- Validasi dengan `npx tsc multiple-vars.ts --noEmit` dan jalankan dengan `npx tsx multiple-vars.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `angka: number = 10`.
- Deklarasikan variabel `teks: string = "sepuluh"`.
- Deklarasikan variabel `status: boolean = false`.
- Cetak ketiganya dalam satu baris dengan `console.log(angka, teks, status)`.

## Langkah Pengerjaan

1. Buat file `multiple-vars.ts`.
2. Tulis ketiga deklarasi variabel beserta anotasi tipenya secara terpisah agar kode rapi dan mudah dibaca.
3. Tambahkan `console.log(angka, teks, status);`.
4. Validasi tipe dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
10 sepuluh false
```

## Checklist Pengumpulan

- [ ] Terdapat 3 variabel dengan 3 tipe berbeda (`number`, `string`, `boolean`).
- [ ] Tidak ada error dari `npx tsc --noEmit`.
- [ ] Output sesuai: `10 sepuluh false`.

---

[← Kembali ke Daftar Assignment](../README.md)
