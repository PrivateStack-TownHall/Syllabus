# Assignment 7 - Enum dengan Function

## Gambaran Tugas

Menggunakan `enum` sebagai tipe parameter function membuat alur percabangan (`switch`/`if`) lebih rapi dan bebas typo dibandingkan membandingkan string mentah secara langsung.

## Persiapan & File Kerja

- Buat file `enum-function.ts`.
- Validasi dengan `npx tsc enum-function.ts --strict --noEmit` dan jalankan dengan `npx tsx enum-function.ts`.

## Spesifikasi & Aturan

- Buat string enum `StatusPesanan` dengan nilai `Pending = "PENDING"`, `Diproses = "DIPROSES"`, dan `Selesai = "SELESAI"`.
- Buat function `tampilkanStatus(status: StatusPesanan): void` dengan `switch (status)`:
  - `StatusPesanan.Pending` → `"Pesanan menunggu konfirmasi"`
  - `StatusPesanan.Diproses` → `"Pesanan sedang diproses"`
  - `StatusPesanan.Selesai` → `"Pesanan telah selesai"`
- Panggil `tampilkanStatus(StatusPesanan.Diproses)`.

## Langkah Pengerjaan

1. Buat file `enum-function.ts`.
2. Definisikan `enum StatusPesanan`.
3. Buat function `tampilkanStatus(status: StatusPesanan): void` yang menangani ketiga kasus enum memakai `switch`.
4. Panggil `tampilkanStatus(StatusPesanan.Diproses);`, validasi tipe, dan jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
Pesanan sedang diproses
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba panggil `tampilkanStatus("DIPROSES")` (string mentah, bukan anggota enum) — TypeScript menolak dengan `TS2345` karena parameter bertipe enum `StatusPesanan` mewajibkan pemanggilan lewat `StatusPesanan.<Anggota>`.

## Checklist Pengumpulan

- [ ] Function menerima parameter bertipe enum `StatusPesanan`.
- [ ] Ketiga status ditangani dengan pesan berbeda.
- [ ] Pemanggilan `tampilkanStatus(StatusPesanan.Diproses)` mencetak `Pesanan sedang diproses`.

---

[← Kembali ke Daftar Assignment](../README.md)
