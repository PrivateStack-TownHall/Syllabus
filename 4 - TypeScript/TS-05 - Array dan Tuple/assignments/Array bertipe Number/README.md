# Assignment 1 - Array bertipe Number

## Gambaran Tugas

Array bertipe `number[]` memastikan setiap elemen awal maupun elemen baru yang ditambahkan lewat `.push()` selalu berupa angka. Tugas ini melatih deklarasi array angka dan penambahan elemen secara type-safe.

## Persiapan & File Kerja

- Buat file `array-number.ts`.
- Validasi dengan `npx tsc array-number.ts --noEmit` dan jalankan dengan `npx tsx array-number.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `angka: number[] = [1, 2, 3];`.
- Tambahkan angka `4` ke akhir array menggunakan `angka.push(4);`.
- Cetak isi array dengan `console.log(angka)`.

## Langkah Pengerjaan

1. Buat file `array-number.ts`.
2. Deklarasikan `const angka: number[] = [1, 2, 3];`.
3. Panggil `angka.push(4);` untuk menambahkan elemen baru.
4. Tampilkan dengan `console.log(angka);` lalu validasi dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
[ 1, 2, 3, 4 ]
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Perhatikan bahwa `const` pada array tetap mengizinkan `.push()`, karena `const` hanya mencegah reassignment variabel (`angka = []`), bukan mutasi isi array. Coba uji `angka.push("4")` untuk memastikan compiler menolaknya dengan `TS2345`.

## Checklist Pengumpulan

- [ ] Variabel menggunakan anotasi tipe `number[]`.
- [ ] Angka `4` ditambahkan lewat method `.push()`.
- [ ] Output mencetak `[ 1, 2, 3, 4 ]` tanpa error.

---

[← Kembali ke Daftar Assignment](../README.md)
