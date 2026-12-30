# Assignment 3 - Default Parameter

## Gambaran Tugas

Berbeda dengan optional parameter yang bernilai `undefined` saat tidak diisi, *default parameter* langsung menyediakan nilai bawaan. Contoh nyatanya adalah function perhitungan harga dengan persentase diskon bawaan 10%.

## Persiapan & File Kerja

- Buat file `default-param.ts`.
- Validasi dengan `npx tsc default-param.ts --strict --noEmit` dan jalankan dengan `npx tsx default-param.ts`.

## Spesifikasi & Aturan

- Buat function `hitungHarga(harga: number, diskon: number = 10): number` (dalam persen, atau `0.1` bila memakai desimal).
- Rumus: `harga - (harga * diskon) / 100`.
- Panggil pertama tanpa argumen diskon: `hitungHarga(100000)` → menghasilkan `90000` (diskon default 10%).
- Panggil kedua dengan argumen diskon khusus: `hitungHarga(100000, 20)` → menghasilkan `80000` (diskon 20%).
- Cetak kedua hasil ke terminal.

## Langkah Pengerjaan

1. Buat file `default-param.ts`.
2. Buat function `hitungHarga(harga: number, diskon: number = 10): number`.
3. Kembalikan hasil potongan diskon: `return harga - (harga * diskon) / 100;`.
4. Cetak `console.log(hitungHarga(100000));` dan `console.log(hitungHarga(100000, 20));`.
5. Validasi tipe dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
90000
80000
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Kamu tidak boleh menggabungkan tanda `?` dan nilai default bersamaan (`diskon?: number = 10` akan error `TS1015`), karena parameter dengan nilai default otomatis sudah bersifat opsional saat dipanggil.

## Checklist Pengumpulan

- [ ] Parameter kedua memiliki default value bertipe `number` (misal `diskon: number = 10`).
- [ ] Pemanggilan tanpa argumen kedua menghasilkan `90000`, dan dengan argumen kedua menghasilkan `80000`.
- [ ] Lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
