# Assignment 2 - Optional Parameter

## Gambaran Tugas

Tidak semua parameter function selalu wajib diisi saat dipanggil. TypeScript menggunakan tanda `?` setelah nama parameter (misalnya `salam?: string`) untuk menandai parameter opsional yang nilainya bertipe `string | undefined`.

## Persiapan & File Kerja

- Buat file `optional-param.ts`.
- Validasi dengan `npx tsc optional-param.ts --strict --noEmit` dan jalankan dengan `npx tsx optional-param.ts`.

## Spesifikasi & Aturan

- Buat function `sapa(nama: string, salam?: string): string` (atau `: void` jika langsung `console.log`).
- Jika `salam` tidak diberikan (`undefined`), gunakan sapaan default `"Halo"` sehingga menghasilkan `"Halo, <nama>!"`.
- Jika `salam` diberikan, gunakan nilai `salam` tersebut sehingga menghasilkan `"<salam>, <nama>!"`.
- Panggil `sapa("Vincent")` dan `sapa("Vincent", "Selamat pagi")`, lalu tampilkan kedua hasilnya.

## Langkah Pengerjaan

1. Buat file `optional-param.ts`.
2. Definisikan function `sapa(nama: string, salam?: string): string`.
3. Di dalam function, gunakan operator nullish coalescing `const teksSalam = salam ?? "Halo";` (atau `if (salam)`) lalu kembalikan `` `${teksSalam}, ${nama}!` ``.
4. Cetak `console.log(sapa("Vincent"))` dan `console.log(sapa("Vincent", "Selamat pagi"))`.
5. Validasi tipe dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
Halo, Vincent!
Selamat pagi, Vincent!
```

### Hal yang Perlu Diperhatikan

- Parameter opsional (`?`) **harus** diletakkan setelah parameter wajib; menaruh parameter wajib setelah parameter opsional akan menghasilkan error `TS1016`.

## Checklist Pengumpulan

- [ ] Parameter kedua `salam` ditandai opsional dengan `?`.
- [ ] Pemanggilan 1 argumen dan 2 argumen keduanya bekerja tanpa error.
- [ ] Output menampilkan `Halo, Vincent!` dan `Selamat pagi, Vincent!`.

---

[← Kembali ke Daftar Assignment](../README.md)
