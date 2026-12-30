# Assignment 5 - Readonly Array

## Gambaran Tugas

Seperti yang sudah dilihat sebelumnya, `const` saja tidak mencegah perubahan isi array (`.push()`, `.pop()`, atau mengubah elemen lewat indeks). Untuk membuat array benar-benar tidak bisa dimodifikasi, gunakan `readonly string[]` atau `ReadonlyArray<string>`.

## Persiapan & File Kerja

- Buat file `readonly-array.ts`.
- Validasi dengan `npx tsc readonly-array.ts --noEmit` dan jalankan dengan `npx tsx readonly-array.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `warna` bertipe `readonly string[]` (atau `ReadonlyArray<string>`) berisi `["merah", "hijau", "biru"]`.
- Uji sementara bahwa `warna.push("kuning")` atau `warna[0] = "putih"` ditolak compiler, lalu hapus/komentari baris uji tersebut.
- Cetak `warna` menggunakan `console.log(warna)`.

## Langkah Pengerjaan

1. Buat file `readonly-array.ts`.
2. Tulis `const warna: readonly string[] = ["merah", "hijau", "biru"];`.
3. Coba tambahkan `warna.push("kuning");` lalu jalankan `npx tsc readonly-array.ts --noEmit` untuk memverifikasi error `TS2339` (*Property 'push' does not exist on type 'readonly string[]'*).
4. Komentari baris uji error tersebut, cetak `console.log(warna);`, lalu jalankan program.

## Hasil yang Diharapkan

Output di terminal:

```text
[ 'merah', 'hijau', 'biru' ]
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Method yang **tidak** mengubah array asli (seperti `.map()`, `.filter()`, `.slice()`, `.includes()`) tetap boleh dipanggil pada `readonly` array karena menghasilkan array baru tanpa memutasi data lama.

## Checklist Pengumpulan

- [ ] Array dideklarasikan menggunakan `readonly string[]` atau `ReadonlyArray<string>`.
- [ ] Sudah menguji bahwa `.push()` atau assignment indeks menghasilkan error kompilasi.
- [ ] Output mencetak `[ 'merah', 'hijau', 'biru' ]`.

---

[← Kembali ke Daftar Assignment](../README.md)
