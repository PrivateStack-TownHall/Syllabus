# Assignment 7 - Interface dengan Method

## Gambaran Tugas

Interface dapat mendefinisikan bukan hanya data (properti), tetapi juga perilaku (method) yang wajib dimiliki sebuah object. Ini memastikan setiap implementasi `Kendaraan` pasti punya cara untuk menyalakan mesinnya.

## Persiapan & File Kerja

- Buat file `interface-method.ts`.
- Validasi dengan `npx tsc interface-method.ts --strict --noEmit` dan jalankan dengan `npx tsx interface-method.ts`.

## Spesifikasi & Aturan

- Buat `interface Kendaraan { merk: string; nyalakanMesin(): void; }`.
- Buat object `mobil: Kendaraan` dengan `merk: "Toyota"` dan implementasi `nyalakanMesin()` yang mencetak `` `${this.merk}: Mesin menyala!` `` (atau `"Toyota: Mesin menyala!"`).
- Panggil `mobil.nyalakanMesin()`.

## Langkah Pengerjaan

1. Buat file `interface-method.ts`.
2. Definisikan `interface Kendaraan` dengan properti `merk: string` dan method `nyalakanMesin(): void`.
3. Buat object `mobil: Kendaraan` yang mengimplementasikan `merk: "Toyota"` dan method `nyalakanMesin()` (gunakan syntax method biasa `nyalakanMesin() { ... }` agar `this.merk` mengarah ke object `mobil`).
4. Panggil `mobil.nyalakanMesin();`, validasi tipe, dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
Toyota: Mesin menyala!
```

### Hal yang Perlu Diperhatikan

- Jika memakai `this.merk`, gunakan method syntax `nyalakanMesin() { ... }` dan **bukan** arrow function `() => { ... }`, karena arrow function tidak mengikat `this` ke object pemiliknya.

## Checklist Pengumpulan

- [ ] Interface `Kendaraan` memiliki properti `merk` dan method `nyalakanMesin(): void`.
- [ ] Object `mobil` mengimplementasikan interface tersebut dan memanggil method-nya.
- [ ] Lolos `tsc --strict --noEmit` dan mencetak `Toyota: Mesin menyala!`.

---

[← Kembali ke Daftar Assignment](../README.md)
