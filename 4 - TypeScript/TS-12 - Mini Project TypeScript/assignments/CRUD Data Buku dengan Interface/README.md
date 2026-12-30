# Assignment 6 - CRUD Data Buku dengan Interface

## Gambaran Tugas

Operasi CRUD (*Create, Read, Update, Delete*) adalah inti hampir semua aplikasi web. Di latihan ini kamu akan membangun manajemen daftar buku secara type-safe menggunakan `interface Buku`, `Partial<Buku>` untuk update, dan fungsi terpisah untuk setiap operasi.

## Persiapan & File Kerja

- Buat file `crud-buku.ts`.
- Validasi dengan `npx tsc crud-buku.ts --strict --noEmit` dan jalankan dengan `npx tsx crud-buku.ts`.

## Spesifikasi & Aturan

- Buat `interface Buku { judul: string; penulis: string; tahun: number; }`.
- Siapkan array penampung `let daftarBuku: Buku[] = [];`.
- Implementasikan minimal 3 fungsi operasi CRUD bertipe jelas:
  - `tambahBuku(buku: Buku): void` — menambahkan buku baru ke `daftarBuku`.
  - `editBuku(judul: string, dataBaru: Partial<Buku>): void` — mencari buku berdasarkan `judul` lalu memperbarui properti yang dikirim di `dataBaru`.
  - `hapusBuku(judul: string): void` — menghapus buku dari `daftarBuku` berdasarkan `judul`.
- Jalankan skenario uji berikut agar menghasilkan output akhir yang diharapkan:
  1. Tambah `{ judul: "Laskar Pelangi", penulis: "Andrea Hirata", tahun: 2005 }`.
  2. Tambah `{ judul: "Bumi", penulis: "Tere Liye", tahun: 2014 }`.
  3. Edit `"Laskar Pelangi"` untuk memperbarui `{ tahun: 2006 }`.
  4. Hapus `"Bumi"`.
  5. Cetak `daftarBuku` menggunakan `console.log(daftarBuku)`.

## Langkah Pengerjaan

1. Buat file `crud-buku.ts` dan definisikan `interface Buku` beserta array `daftarBuku: Buku[] = []`.
2. Implementasikan `tambahBuku(buku: Buku): void` menggunakan `daftarBuku.push(buku)`.
3. Implementasikan `editBuku(judul: string, dataBaru: Partial<Buku>): void` dengan mencari index buku (`findIndex`), lalu jika ditemukan (`index !== -1`), perbarui dengan spread `{ ...daftarBuku[index], ...dataBaru }`.
4. Implementasikan `hapusBuku(judul: string): void` dengan `daftarBuku = daftarBuku.filter((b) => b.judul !== judul)`.
5. Jalankan keempat langkah skenario uji di atas, cetak `console.log(daftarBuku);`, lalu validasi dengan `--strict --noEmit` dan eksekusi.

## Hasil yang Diharapkan

Output akhir `daftarBuku` di terminal setelah tambah, edit tahun, dan hapus:

```text
[ { judul: 'Laskar Pelangi', penulis: 'Andrea Hirata', tahun: 2006 } ]
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Menggunakan `Partial<Buku>` pada parameter `dataBaru` di `editBuku` memungkinkan kamu mengubah hanya `tahun` tanpa perlu mengirim ulang `judul` dan `penulis`, sekaligus tetap melarang tipe yang salah (misal `tahun: "2006"`).

## Checklist Pengumpulan

- [ ] Interface `Buku` digunakan pada seluruh operasi `tambahBuku`, `editBuku`, dan `hapusBuku`.
- [ ] Fungsi `editBuku` menggunakan `Partial<Buku>` agar bisa memperbarui sebagian properti.
- [ ] Ketiga operasi (tambah, edit, hapus) diuji dalam skenario dan menghasilkan output persis sesuai spesifikasi.
- [ ] Lolos `tsc --strict --noEmit` dengan 0 error.

---

[← Kembali ke Daftar Assignment](../README.md)
