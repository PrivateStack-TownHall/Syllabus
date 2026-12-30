# Assignment 1 - Konversi Suhu dengan Tipe

## Gambaran Tugas

Sebagai pemanasan modul akhir, buat function utilitas konversi suhu dari Celsius ke Fahrenheit dengan anotasi tipe lengkap pada parameter, variabel antara, dan return value.

## Persiapan & File Kerja

- Buat file `konversi-suhu.ts`.
- Validasi dengan `npx tsc konversi-suhu.ts --strict --noEmit` dan jalankan dengan `npx tsx konversi-suhu.ts`.

## Spesifikasi & Aturan

- Buat function `celsiusKeFahrenheit(celsius: number): number`.
- Gunakan rumus konversi: `(celsius * 9) / 5 + 32`.
- Panggil `celsiusKeFahrenheit(30)` (hasil: `86`) dan cetak dengan `console.log`.

## Langkah Pengerjaan

1. Buat file `konversi-suhu.ts`.
2. Tulis `function celsiusKeFahrenheit(celsius: number): number { return (celsius * 9) / 5 + 32; }`.
3. Simpan `const hasil: number = celsiusKeFahrenheit(30);` dan cetak `console.log(hasil);`.
4. Validasi dengan `--strict --noEmit` dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
86
```

## Checklist Pengumpulan

- [ ] Parameter `celsius` dan return value memiliki tipe eksplisit `number`.
- [ ] Rumus konversi `(celsius * 9) / 5 + 32` benar.
- [ ] Output mencetak `86` dan lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
