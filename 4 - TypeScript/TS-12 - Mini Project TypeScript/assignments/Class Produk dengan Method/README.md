# Assignment 5 - Class Produk dengan Method

## Gambaran Tugas

Membungkus data produk bersama logika bisnisnya (seperti perhitungan harga setelah diskon) di dalam sebuah `class` menjaga kode tetap terstruktur dan mudah dipakai ulang.

## Persiapan & File Kerja

- Buat file `class-produk-diskon.ts`.
- Validasi dengan `npx tsc class-produk-diskon.ts --strict --noEmit` dan jalankan dengan `npx tsx class-produk-diskon.ts`.

## Spesifikasi & Aturan

- Buat `class Produk` dengan properti `nama: string` dan `harga: number`, beserta `constructor(nama: string, harga: number)`.
- Tambahkan method `hitungHargaDiskon(persenDiskon: number): number` yang mengembalikan `this.harga - (this.harga * persenDiskon) / 100`.
- Buat instance `const laptop = new Produk("Laptop", 10000000);`.
- Panggil `laptop.hitungHargaDiskon(10)` (diskon 10% dari 10.000.000 = `9000000`) dan cetak hasilnya.

## Langkah Pengerjaan

1. Buat file `class-produk-diskon.ts`.
2. Definisikan `class Produk` dengan `nama: string`, `harga: number`, dan `constructor`.
3. Tambahkan method `hitungHargaDiskon(persenDiskon: number): number`.
4. Instansiasi `new Produk("Laptop", 10000000)` dan cetak `console.log(laptop.hitungHargaDiskon(10));`.
5. Validasi dengan `--strict --noEmit` dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
9000000
```

## Checklist Pengumpulan

- [ ] Class `Produk` memiliki constructor dan method `hitungHargaDiskon(persenDiskon: number): number`.
- [ ] Perhitungan diskon 10% dari `10000000` menghasilkan `9000000`.
- [ ] Lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
