# Assignment 4 - Generic Interface

## Gambaran Tugas

Interface juga bisa memiliki parameter generic seperti `Kotak<T>` agar satu struktur wadah (*wrapper*) dapat menampung berbagai jenis isi secara type-safe (`Kotak<number>`, `Kotak<string>`, bahkan `Kotak<Produk>`).

## Persiapan & File Kerja

- Buat file `generic-interface.ts`.
- Validasi dengan `npx tsc generic-interface.ts --noEmit` dan jalankan dengan `npx tsx generic-interface.ts`.

## Spesifikasi & Aturan

- Buat `interface Kotak<T> { isi: T; }`.
- Buat variabel `kotakAngka: Kotak<number> = { isi: 100 };`.
- Buat variabel `kotakTeks: Kotak<string> = { isi: "Sekolah Stack" };`.
- Cetak keduanya dalam satu baris: `console.log(kotakAngka, kotakTeks)`.

## Langkah Pengerjaan

1. Buat file `generic-interface.ts`.
2. Definisikan `interface Kotak<T> { isi: T; }`.
3. Buat `kotakAngka` bertipe `Kotak<number>` (`100`) dan `kotakTeks` bertipe `Kotak<string>` (`"Sekolah Stack"`).
4. Cetak `console.log(kotakAngka, kotakTeks);`, validasi, dan jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
{ isi: 100 } { isi: 'Sekolah Stack' }
```

## Checklist Pengumpulan

- [ ] Interface generic `Kotak<T>` memiliki properti `isi: T`.
- [ ] Digunakan untuk `Kotak<number>` dan `Kotak<string>`.
- [ ] Output mencetak `{ isi: 100 } { isi: 'Sekolah Stack' }` dan lolos `tsc --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
