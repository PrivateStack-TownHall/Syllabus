# Assignment 8 - Abstract Class

## Gambaran Tugas

`abstract class` adalah class dasar yang **tidak bisa diinstansiasi langsung dengan `new`**, melainkan berfungsi sebagai kerangka bagi class turunannya. Method `abstract` di dalamnya memaksa setiap class turunan (`Lingkaran`, `Persegi`) menyediakan rumus `hitungLuas()` masing-masing.

## Persiapan & File Kerja

- Buat file `abstract-class.ts`.
- Validasi dengan `npx tsc abstract-class.ts --strict --noEmit` dan jalankan dengan `npx tsx abstract-class.ts`.

## Spesifikasi & Aturan

- Buat `abstract class Bentuk` dengan deklarasi `abstract hitungLuas(): number;`.
- Buat `class Lingkaran extends Bentuk` yang menerima `radius: number` di constructor dan mengimplementasikan `hitungLuas(): number` dengan rumus `Math.PI * this.radius * this.radius`.
- Buat `class Persegi extends Bentuk` yang menerima `sisi: number` di constructor dan mengimplementasikan `hitungLuas(): number` dengan rumus `this.sisi * this.sisi`.
- Buat `const lingkaran = new Lingkaran(7);` dan cetak luasnya dibulatkan 2 desimal (`lingkaran.hitungLuas().toFixed(2)` → `153.94`).
- Buat `const persegi = new Persegi(5);` dan cetak luasnya (`persegi.hitungLuas()` → `25`).

## Langkah Pengerjaan

1. Buat file `abstract-class.ts`.
2. Definisikan `abstract class Bentuk { abstract hitungLuas(): number; }`.
3. Buat `class Lingkaran extends Bentuk` dengan `private radius: number` dan implementasi `hitungLuas()` menggunakan `Math.PI * this.radius ** 2`.
4. Buat `class Persegi extends Bentuk` dengan `private sisi: number` dan implementasi `hitungLuas()` menggunakan `this.sisi * this.sisi`.
5. Uji sementara `new Bentuk()` untuk memastikan compiler menolak dengan `TS2511` (*Cannot create an instance of an abstract class*), lalu hapus baris uji tersebut.
6. Instansiasi `new Lingkaran(7)` dan `new Persegi(5)`, cetak `lingkaran.hitungLuas().toFixed(2)` dan `persegi.hitungLuas()`, lalu validasi dan jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
153.94
25
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Gunakan `Number(lingkaran.hitungLuas().toFixed(2))` atau `.toFixed(2)` saat mencetak agar hasil `Math.PI * 7 * 7` (`153.93804...`) tampil rapi sebagai `153.94`.

## Checklist Pengumpulan

- [ ] Abstract class `Bentuk` memiliki abstract method `hitungLuas(): number`.
- [ ] Class `Lingkaran` dan `Persegi` sama-sama `extends Bentuk` dan mengimplementasikan `hitungLuas()`.
- [ ] Output mencetak `153.94` dan `25` serta lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
