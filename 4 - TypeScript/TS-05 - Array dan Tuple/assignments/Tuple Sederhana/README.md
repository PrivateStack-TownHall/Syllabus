# Assignment 4 - Tuple Sederhana

## Gambaran Tugas

Tuple memungkinkan kita mengelompokkan beberapa data dengan **tipe berbeda** pada posisi indeks yang sudah pasti — misalnya indeks `0` selalu nama (`string`) dan indeks `1` selalu umur (`number`).

## Persiapan & File Kerja

- Buat file `tuple-siswa.ts`.
- Validasi dengan `npx tsc tuple-siswa.ts --noEmit` dan jalankan dengan `npx tsx tuple-siswa.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `siswa` bertipe tuple `[string, number]` (boleh memakai labeled tuple `[nama: string, umur: number]` agar lebih deskriptif).
- Isi dengan nilai `["Vincent", 25]`.
- Cetak `siswa` dengan `console.log(siswa)`.

## Langkah Pengerjaan

1. Buat file `tuple-siswa.ts`.
2. Tulis `const siswa: [string, number] = ["Vincent", 25];`.
3. Cetak dengan `console.log(siswa);`.
4. Validasi dengan `npx tsc tuple-siswa.ts --noEmit` lalu jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
[ 'Vincent', 25 ]
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba tukar urutan nilai menjadi `[25, "Vincent"]` sementara — compiler akan langsung menampilkan error `TS2322` karena posisi indeks 0 wajib `string` dan indeks 1 wajib `number`.

## Checklist Pengumpulan

- [ ] Variabel menggunakan tipe tuple `[string, number]`.
- [ ] Urutan elemen tepat: string di indeks 0, number di indeks 1.
- [ ] Output menampilkan `[ 'Vincent', 25 ]`.

---

[← Kembali ke Daftar Assignment](../README.md)
