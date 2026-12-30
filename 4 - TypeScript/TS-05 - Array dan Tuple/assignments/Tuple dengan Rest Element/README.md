# Assignment 8 - Tuple dengan Rest Element

## Gambaran Tugas

Kadang kita ingin elemen pertama memiliki tipe tetap (misalnya nama siswa bertipe `string`), diikuti oleh jumlah elemen angka yang bebas banyaknya (`...number[]`). Fitur *variadic tuple* / rest element pada tuple menyelesaikan pola ini dengan sangat elegan.

## Persiapan & File Kerja

- Buat file `tuple-rest.ts`.
- Validasi dengan `npx tsc tuple-rest.ts --noEmit` dan jalankan dengan `npx tsx tuple-rest.ts`.

## Spesifikasi & Aturan

- Deklarasikan tipe tuple `[string, ...number[]]` (elemen pertama wajib `string`, diikuti nol atau lebih elemen bertipe `number`).
- Buat variabel `nilaiSiswa: [string, ...number[]] = ["Vincent", 90, 85, 88];`.
- Cetak `nilaiSiswa` dengan `console.log(nilaiSiswa)`.

## Langkah Pengerjaan

1. Buat file `tuple-rest.ts`.
2. Tulis `const nilaiSiswa: [string, ...number[]] = ["Vincent", 90, 85, 88];`.
3. Cetak dengan `console.log(nilaiSiswa);`.
4. Validasi dengan `npx tsc tuple-rest.ts --noEmit` dan jalankan program.

## Hasil yang Diharapkan

Output di terminal:

```text
[ 'Vincent', 90, 85, 88 ]
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba masukkan string `"A"` di indeks ke-3 (`["Vincent", 90, 85, "A"]`) — compiler akan menolak karena setelah elemen pertama, seluruh elemen sisanya wajib bertipe `number`.

## Checklist Pengumpulan

- [ ] Menggunakan rest element pada tuple: `[string, ...number[]]`.
- [ ] Nilai tersimpan adalah `["Vincent", 90, 85, 88]`.
- [ ] Lolos `tsc --noEmit` dan mencetak `[ 'Vincent', 90, 85, 88 ]`.

---

[← Kembali ke Daftar Assignment](../README.md)
