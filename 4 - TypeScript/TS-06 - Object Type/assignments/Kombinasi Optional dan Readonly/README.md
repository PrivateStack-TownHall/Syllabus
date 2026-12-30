# Assignment 7 - Kombinasi Optional dan Readonly

## Gambaran Tugas

Dalam pemodelan entitas nyata seperti katalog produk, kita sering menggabungkan beberapa modifier sekaligus: `id` wajib ada tetapi `readonly`, `nama` wajib dan boleh diedit, sementara `deskripsi` bersifat opsional (`?`).

## Persiapan & File Kerja

- Buat file `optional-readonly.ts`.
- Validasi dengan `npx tsc optional-readonly.ts --strict --noEmit` dan jalankan dengan `npx tsx optional-readonly.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `produk` bertipe `{ readonly id: number; nama: string; deskripsi?: string }`.
- Isi dengan `{ id: 1, nama: "Laptop" }` tanpa menyertakan `deskripsi`.
- Cetak `produk` menggunakan `console.log(produk)`.

## Langkah Pengerjaan

1. Buat file `optional-readonly.ts`.
2. Tulis deklarasi `const produk: { readonly id: number; nama: string; deskripsi?: string } = { id: 1, nama: "Laptop" };`.
3. Uji sementara mengubah `produk.id = 99` (harus error `TS2540`) dan mengubah `produk.deskripsi = "Laptop kerja"` (harus diperbolehkan), lalu kembalikan ke kondisi awal tanpa `deskripsi` agar output sesuai.
4. Cetak `console.log(produk);`, lalu validasi dan jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
{ id: 1, nama: 'Laptop' }
```

## Checklist Pengumpulan

- [ ] Properti `id` bertipe `readonly number`, `nama` bertipe `string`, dan `deskripsi` opsional (`string?`).
- [ ] Object dibuat tanpa `deskripsi` dan lolos `tsc --strict --noEmit`.
- [ ] Output menampilkan `{ id: 1, nama: 'Laptop' }`.

---

[← Kembali ke Daftar Assignment](../README.md)
