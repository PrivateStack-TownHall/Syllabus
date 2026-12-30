# Assignment 3 - Array dengan Generic `Array<T>`

## Gambaran Tugas

Selain penulisan shorthand `number[]`, TypeScript juga menyediakan sintaks generic `Array<number>`. Keduanya memiliki makna tipe yang identik, namun sintaks `Array<T>` akan sering kamu temui saat membaca dokumentasi dan library TypeScript.

## Persiapan & File Kerja

- Buat file `array-generic.ts`.
- Validasi dengan `npx tsc array-generic.ts --noEmit` dan jalankan dengan `npx tsx array-generic.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `nilai: Array<number>` berisi `[80, 90, 100]` (wajib menggunakan sintaks generic `Array<number>`, bukan `number[]`).
- Cetak variabel `nilai` menggunakan `console.log(nilai)`.

## Langkah Pengerjaan

1. Buat file `array-generic.ts`.
2. Tulis `const nilai: Array<number> = [80, 90, 100];`.
3. Cetak dengan `console.log(nilai);`.
4. Jalankan pemeriksaan tipe dan eksekusi file.

## Hasil yang Diharapkan

Output di terminal:

```text
[ 80, 90, 100 ]
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Sintaks `Array<number>` dan `number[]` sepenuhnya kompatibel satu sama lain. Pada array berisi union seperti `Array<string | number>`, bentuk generic sering terasa lebih rapi dibaca daripada `(string | number)[]`.

## Checklist Pengumpulan

- [ ] Menggunakan sintaks generic `Array<number>`.
- [ ] Nilai elemen adalah `[80, 90, 100]`.
- [ ] Lolos `tsc --noEmit` dan mencetak `[ 80, 90, 100 ]`.

---

[← Kembali ke Daftar Assignment](../README.md)
