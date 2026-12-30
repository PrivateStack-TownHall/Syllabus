# Assignment 6 - Inheritance dengan super

## Gambaran Tugas

Ketika child class (`Karyawan`) mewarisi parent class (`Manusia`) dan memiliki `constructor` sendiri untuk properti baru (`jabatan`), TypeScript dan JavaScript **mewajibkan** pemanggilan `super(...)` terlebih dahulu sebelum menggunakan `this`.

## Persiapan & File Kerja

- Buat file `inheritance-super.ts`.
- Validasi dengan `npx tsc inheritance-super.ts --strict --noEmit` dan jalankan dengan `npx tsx inheritance-super.ts`.

## Spesifikasi & Aturan

- Buat parent class `Manusia` dengan properti `nama: string` dan `umur: number` serta `constructor(nama: string, umur: number)`.
- Buat child class `Karyawan extends Manusia` dengan properti tambahan `jabatan: string`.
- Di dalam `constructor(nama: string, umur: number, jabatan: string)` milik `Karyawan`, panggil `super(nama, umur);` lalu isi `this.jabatan = jabatan;`.
- Buat instance `const karyawan1 = new Karyawan("Vincent", 25, "Frontend Developer");` dan cetak dengan `console.log(karyawan1)`.

## Langkah Pengerjaan

1. Buat file `inheritance-super.ts`.
2. Definisikan `class Manusia` dengan `nama`, `umur`, dan `constructor`.
3. Definisikan `class Karyawan extends Manusia` dengan `jabatan: string`.
4. Pada `constructor` `Karyawan`, panggil `super(nama, umur)` sebelum `this.jabatan = jabatan`.
5. Buat `karyawan1` dan cetak `console.log(karyawan1);`, lalu validasi dan jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
Karyawan { nama: 'Vincent', umur: 25, jabatan: 'Frontend Developer' }
```

### Hal yang Perlu Diperhatikan

- Menulis `this.jabatan = jabatan` **sebelum** `super(nama, umur)` akan menghasilkan error `TS17009: 'super' must be called before accessing 'this' in the constructor of a derived class`.

## Checklist Pengumpulan

- [ ] Class `Karyawan` menggunakan `extends Manusia`.
- [ ] Constructor `Karyawan` memanggil `super(nama, umur)` sebelum mengakses `this`.
- [ ] Output mencetak instance `Karyawan` sesuai ekspektasi dan lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
