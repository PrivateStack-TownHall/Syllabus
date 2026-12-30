# Assignment 3 - void pada Function

## Gambaran Tugas

Ketika sebuah function hanya menjalankan aksi sampingan (*side effect*) seperti mencetak ke console atau memperbarui DOM tanpa mengembalikan nilai, gunakan return type `: void`. Ini memberi sinyal jelas kepada pembaca kode dan compiler.

## Persiapan & File Kerja

- Buat file `void-function.ts`.
- Validasi dengan `npx tsc void-function.ts --noEmit` dan jalankan dengan `npx tsx void-function.ts`.

## Spesifikasi & Aturan

- Buat function `tampilkanPesan()` dengan return type eksplisit `: void`.
- Di dalam function, cetak teks `"Selamat belajar TypeScript!"` menggunakan `console.log`.
- Jangan mengembalikan nilai apa pun dari function tersebut.
- Panggil `tampilkanPesan()` di bagian bawah file.

## Langkah Pengerjaan

1. Buat file `void-function.ts`.
2. Tulis `function tampilkanPesan(): void { console.log("Selamat belajar TypeScript!"); }`.
3. Panggil `tampilkanPesan();`.
4. Jalankan pemeriksaan tipe dan eksekusi file.

## Hasil yang Diharapkan

Output di terminal:

```text
Selamat belajar TypeScript!
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba tambahkan sementara `return "halo";` di dalam `tampilkanPesan()` lalu jalankan `tsc --noEmit` — compiler akan menolak dengan `TS2322` karena function bertipe `void` tidak boleh mengembalikan nilai.

## Checklist Pengumpulan

- [ ] Function memiliki return type eksplisit `: void`.
- [ ] Tidak ada `return` dengan nilai di dalam function.
- [ ] Output menampilkan `Selamat belajar TypeScript!`.

---

[← Kembali ke Daftar Assignment](../README.md)
