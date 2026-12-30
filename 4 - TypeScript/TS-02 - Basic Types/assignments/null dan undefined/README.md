# Assignment 4 - null dan undefined

## Gambaran Tugas

Di TypeScript dengan mode `strict` (`strictNullChecks: true`), `null` dan `undefined` adalah tipe tersendiri yang tidak boleh sembarangan dimasukkan ke variabel bertipe `string` atau `number`. Memahami deklarasi eksplisit keduanya penting sebelum bekerja dengan data opsional dan API.

## Persiapan & File Kerja

- Buat file `null-undefined.ts`.
- Validasi dengan `npx tsc null-undefined.ts --strict --noEmit` dan jalankan dengan `npx tsx null-undefined.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `dataKosong` bertipe `null` dengan nilai `null`.
- Deklarasikan variabel `belumDiisi` bertipe `undefined` dengan nilai `undefined`.
- Cetak keduanya dalam satu baris menggunakan `console.log(dataKosong, belumDiisi)`.

## Langkah Pengerjaan

1. Buat file `null-undefined.ts`.
2. Tulis `const dataKosong: null = null;` dan `const belumDiisi: undefined = undefined;`.
3. Cetak keduanya dengan `console.log(dataKosong, belumDiisi);`.
4. Jalankan `npx tsc null-undefined.ts --strict --noEmit`, lalu jalankan programnya.

## Hasil yang Diharapkan

Output di terminal:

```text
null undefined
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Perhatikan perbedaan konsep: `null` biasanya dipakai untuk menandai nilai yang *sengaja dikosongkan*, sedangkan `undefined` menandai nilai yang *belum ditetapkan*. Pada kasus nyata, keduanya sering dikombinasikan dengan union seperti `string | null`.

## Checklist Pengumpulan

- [ ] Variabel bertipe eksplisit `: null` dan `: undefined` telah dibuat.
- [ ] Lolos pengecekan dengan flag `--strict --noEmit`.
- [ ] Output menampilkan `null undefined`.

---

[← Kembali ke Daftar Assignment](../README.md)
