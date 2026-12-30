# Assignment 8 - Kombinasi Literal Type dan Union

## Gambaran Tugas

Menggabungkan *literal type* dan *union* pada parameter function membuat alur logika bisnis (seperti status pesanan e-commerce) jauh lebih aman. Compiler memastikan pemanggil hanya boleh mengirim status yang valid.

## Persiapan & File Kerja

- Buat file `status-pesanan.ts`.
- Validasi dengan `npx tsc status-pesanan.ts --strict --noEmit` dan jalankan dengan `npx tsx status-pesanan.ts`.

## Spesifikasi & Aturan

- Buat function `cekStatus(status: "pending" | "diproses" | "selesai"): void`.
- Tangani ketiga kemungkinan status menggunakan `if/else if` atau `switch`:
  - `"pending"` → mencetak `"Pesanan menunggu konfirmasi"`
  - `"diproses"` → mencetak `"Pesanan sedang diproses"`
  - `"selesai"` → mencetak `"Pesanan telah selesai"`
- Panggil `cekStatus("diproses")` agar menghasilkan output sesuai ekspektasi.

## Langkah Pengerjaan

1. Buat file `status-pesanan.ts`.
2. Buat function `cekStatus` dengan parameter bertipe `"pending" | "diproses" | "selesai"` dan return type `void`.
3. Gunakan blok `switch (status)` untuk mencetak pesan berbeda pada setiap status.
4. Panggil `cekStatus("diproses");` di bawah deklarasi function.
5. Validasi tipe dan jalankan program.

## Hasil yang Diharapkan

Output di terminal saat memanggil `cekStatus("diproses")`:

```text
Pesanan sedang diproses
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba panggil sementara `cekStatus("dibatalkan")` — compiler harus menolak dengan `TS2345` karena `"dibatalkan"` tidak terdaftar dalam union literal. Hapus panggilan uji itu setelah verifikasi.

## Checklist Pengumpulan

- [ ] Parameter `status` dibatasi pada `"pending" | "diproses" | "selesai"`.
- [ ] Ketiga status memiliki pesan output yang berbeda di dalam function.
- [ ] Pemanggilan `cekStatus("diproses")` mencetak `Pesanan sedang diproses` dan lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
