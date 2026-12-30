# Assignment 7 - Type Annotation pada Object

## Gambaran Tugas

Sebelum mempelajari `type` alias dan `interface`, penting untuk memahami bagaimana TypeScript mendefinisikan struktur object secara langsung (inline object type annotation) pada sebuah variabel.

## Persiapan & File Kerja

- Buat file `object-annotation.ts`.
- Validasi dengan `npx tsc object-annotation.ts --noEmit` dan jalankan dengan `npx tsx object-annotation.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `user` (atau `siswa`) dengan tipe inline `{ nama: string; umur: number }` **tanpa** menggunakan `interface` atau `type`.
- Isi dengan nilai `{ nama: "Vincent", umur: 25 }`.
- Cetak object tersebut menggunakan `console.log(user)`.

## Langkah Pengerjaan

1. Buat file `object-annotation.ts`.
2. Tulis deklarasi `const user: { nama: string; umur: number } = { nama: "Vincent", umur: 25 };`.
3. Cetak dengan `console.log(user);`.
4. Jalankan validasi tipe dan eksekusi file.

## Hasil yang Diharapkan

Output di terminal:

```text
{ nama: 'Vincent', umur: 25 }
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba hapus sementara properti `umur` atau tambahkan properti ekstra `alamat: "Bekasi"` — compiler akan langsung melaporkan error karena bentuk object harus persis sesuai kontrak `{ nama: string; umur: number }`.

## Checklist Pengumpulan

- [ ] Object diberi tipe inline `{ nama: string; umur: number }` tanpa `type` atau `interface`.
- [ ] Nilai properti sesuai (`Vincent` dan `25`).
- [ ] Output menampilkan `{ nama: 'Vincent', umur: 25 }`.

---

[← Kembali ke Daftar Assignment](../README.md)
