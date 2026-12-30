# Assignment 3 - Access Modifier private

## Gambaran Tugas

Enkapsulasi melindungi data sensitif seperti `saldo` rekening agar tidak bisa diubah sembarangan dari luar class (misalnya `akun.saldo = -999999`). Access modifier `private` memastikan `saldo` hanya bisa dibaca atau diubah melalui method resmi di dalam class `Akun`.

## Persiapan & File Kerja

- Buat file `access-private.ts`.
- Validasi dengan `npx tsc access-private.ts --strict --noEmit` dan jalankan dengan `npx tsx access-private.ts`.

## Spesifikasi & Aturan

- Buat `class Akun` dengan properti `private saldo: number;`.
- Buat `constructor(saldoAwal: number)` untuk mengisi `this.saldo = saldoAwal`.
- Tambahkan method `public setor(jumlah: number): void` (opsional, untuk menambah saldo) dan `public getSaldo(): number` yang mengembalikan `this.saldo`.
- Buat instance `const akun = new Akun(50000);` (atau `new Akun(0)` lalu `akun.setor(50000)`).
- Cetak saldo lewat method public: `console.log(akun.getSaldo())`.

## Langkah Pengerjaan

1. Buat file `access-private.ts`.
2. Buat `class Akun` dengan `private saldo: number`, `constructor`, dan method `getSaldo(): number`.
3. Instansiasi `const akun = new Akun(50000);`.
4. Uji sementara mengakses `akun.saldo` secara langsung dari luar class — jalankan `tsc --noEmit` dan pastikan muncul error `TS2341` (*Property 'saldo' is private and only accessible within class 'Akun'*).
5. Hapus/komentari baris akses langsung tersebut, lalu cetak `console.log(akun.getSaldo());` dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
50000
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Ingat bahwa `private` di TypeScript adalah perlindungan compile-time; jika ingin perlindungan yang juga ketat di level runtime JavaScript modern, ECMAScript juga mendukung `#saldo` (private field JS).

## Checklist Pengumpulan

- [ ] Properti `saldo` menggunakan access modifier `private`.
- [ ] Saldo diakses melalui method publik `getSaldo()`.
- [ ] Sudah memverifikasi error `TS2341` saat mencoba akses langsung `akun.saldo`.
- [ ] Output mencetak `50000`.

---

[← Kembali ke Daftar Assignment](../README.md)
