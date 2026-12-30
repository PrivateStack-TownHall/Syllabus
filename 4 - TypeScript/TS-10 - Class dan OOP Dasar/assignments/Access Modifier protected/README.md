# Assignment 4 - Access Modifier protected

## Gambaran Tugas

Jika `private` hanya bisa diakses di dalam class itu sendiri dan `public` bisa diakses dari mana saja, maka `protected` berada di tengah: properti tidak bisa diakses dari luar class, **tetapi tetap bisa diakses oleh class turunannya** (`extends`).

## Persiapan & File Kerja

- Buat file `access-protected.ts`.
- Validasi dengan `npx tsc access-protected.ts --strict --noEmit` dan jalankan dengan `npx tsx access-protected.ts`.

## Spesifikasi & Aturan

- Buat parent class `Kendaraan` dengan properti `protected merk: string;` dan `constructor(merk: string)`.
- Buat child class `Mobil extends Kendaraan` dengan method `getMerk(): string` (atau `tampilkanMerk(): void`) yang membaca `this.merk`.
- Buat instance `const mobil = new Mobil("Toyota");` dan cetak hasilnya (`Toyota`) melalui method milik `Mobil`.

## Langkah Pengerjaan

1. Buat file `access-protected.ts`.
2. Definisikan `class Kendaraan` dengan `protected merk: string` dan `constructor(merk: string) { this.merk = merk; }`.
3. Definisikan `class Mobil extends Kendaraan` dengan method `getMerk(): string { return this.merk; }`.
4. Buat `const mobil = new Mobil("Toyota");` dan cetak `console.log(mobil.getMerk());`.
5. Uji sementara mengakses `mobil.merk` dari luar class — pastikan muncul error `TS2445` (*Property 'merk' is protected*), lalu hapus baris uji tersebut dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
Toyota
```

## Checklist Pengumpulan

- [ ] Properti `merk` pada `Kendaraan` menggunakan modifier `protected`.
- [ ] Class turunan `Mobil` berhasil mengakses `this.merk`.
- [ ] Akses langsung `mobil.merk` dari luar class ditolak oleh compiler (`TS2445`).
- [ ] Output mencetak `Toyota`.

---

[← Kembali ke Daftar Assignment](../README.md)
