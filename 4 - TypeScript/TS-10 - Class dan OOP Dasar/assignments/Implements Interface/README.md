# Assignment 7 - Implements Interface

## Gambaran Tugas

Kata kunci `implements` memaksa sebuah class memenuhi seluruh kontrak properti dan method yang ditetapkan oleh sebuah `interface`. Pola ini menjadi tulang punggung arsitektur aplikasi modern karena memisahkan kontrak (*what*) dari implementasi (*how*).

## Persiapan & File Kerja

- Buat file `implements-interface.ts`.
- Validasi dengan `npx tsc implements-interface.ts --strict --noEmit` dan jalankan dengan `npx tsx implements-interface.ts`.

## Spesifikasi & Aturan

- Buat `interface Kendaraan { merk: string; nyalakanMesin(): void; }`.
- Buat `class Motor implements Kendaraan` (atau `class Mobil implements Kendaraan`) yang memiliki properti `merk: string`, `constructor(merk: string)`, dan method `nyalakanMesin(): void`.
- Method `nyalakanMesin()` mencetak `` `${this.merk}: Mesin menyala!` ``.
- Buat instance `const motor = new Motor("Honda");` lalu panggil `motor.nyalakanMesin()`.

## Langkah Pengerjaan

1. Buat file `implements-interface.ts`.
2. Definisikan `interface Kendaraan`.
3. Buat `class Motor implements Kendaraan` dengan `merk: string`, `constructor`, dan `nyalakanMesin(): void`.
4. Instansiasi `new Motor("Honda")` dan panggil `motor.nyalakanMesin();`.
5. Validasi dengan `--strict --noEmit` dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
Honda: Mesin menyala!
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba hapus sementara method `nyalakanMesin()` dari class `Motor` — compiler langsung menampilkan error `TS2420` bahwa class `Motor` tidak mengimplementasikan interface `Kendaraan` secara benar.

## Checklist Pengumpulan

- [ ] Interface `Kendaraan` dibuat dengan `merk` dan `nyalakanMesin()`.
- [ ] Class menggunakan `implements Kendaraan` dan mengimplementasikan seluruh kontraknya.
- [ ] Output mencetak `Honda: Mesin menyala!` dan lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
