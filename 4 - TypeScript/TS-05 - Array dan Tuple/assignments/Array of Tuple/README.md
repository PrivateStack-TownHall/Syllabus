# Assignment 7 - Array of Tuple

## Gambaran Tugas

Ketika kamu memiliki banyak baris data berpasangan — seperti daftar pasangan `(nama, nilai)` untuk beberapa siswa — kamu dapat menggabungkan array dan tuple menjadi `[string, number][]`.

## Persiapan & File Kerja

- Buat file `array-of-tuple.ts`.
- Validasi dengan `npx tsc array-of-tuple.ts --noEmit` dan jalankan dengan `npx tsx array-of-tuple.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `daftarNilai` bertipe `[string, number][]` (atau `Array<[string, number]>`).
- Isi dengan dua tuple siswa: `[["Vincent", 90], ["Budi", 85]]`.
- Cetak `daftarNilai` dengan `console.log(daftarNilai)`.

## Langkah Pengerjaan

1. Buat file `array-of-tuple.ts`.
2. Tulis `const daftarNilai: [string, number][] = [["Vincent", 90], ["Budi", 85]];`.
3. Cetak dengan `console.log(daftarNilai);`.
4. Validasi tipe dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
[ [ 'Vincent', 90 ], [ 'Budi', 85 ] ]
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba tambahkan elemen yang salah bentuk seperti `["Citra"]` (kurang nilai) atau `[95, "Citra"]` (terbalik) — compiler akan langsung mendeteksi kesalahan struktur di dalam array tersebut.

## Checklist Pengumpulan

- [ ] Variabel menggunakan tipe `[string, number][]` atau `Array<[string, number]>`.
- [ ] Memuat dua tuple siswa: `["Vincent", 90]` dan `["Budi", 85]`.
- [ ] Output sesuai ekspektasi dan lolos `tsc --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
