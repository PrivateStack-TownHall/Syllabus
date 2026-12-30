# Assignment 6 - Rest Parameter dengan Tipe

## Gambaran Tugas

Ketika sebuah function perlu menerima jumlah argumen yang tidak tetap (bisa 2 angka, 5 angka, atau lebih), gunakan *rest parameter* (`...angka`). Di TypeScript, tipe rest parameter harus berupa array (misalnya `...angka: number[]`).

## Persiapan & File Kerja

- Buat file `rest-param.ts`.
- Validasi dengan `npx tsc rest-param.ts --strict --noEmit` dan jalankan dengan `npx tsx rest-param.ts`.

## Spesifikasi & Aturan

- Buat function `jumlahkan(...angka: number[]): number`.
- Hitung total seluruh elemen di dalam array `angka` (bisa memakai `.reduce()` atau perulangan `for`).
- Panggil `jumlahkan(1, 2, 3, 4, 5)` dan cetak hasilnya (`15`).

## Langkah Pengerjaan

1. Buat file `rest-param.ts`.
2. Deklarasikan `function jumlahkan(...angka: number[]): number`.
3. Di dalam function, kembalikan `angka.reduce((total, nilai) => total + nilai, 0);`.
4. Panggil `console.log(jumlahkan(1, 2, 3, 4, 5));` dan jalankan kode.

## Hasil yang Diharapkan

Output di terminal:

```text
15
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba panggil sementara `jumlahkan(1, 2, "3")` — TypeScript akan langsung menolak argumen `"3"` karena seluruh argumen rest wajib bertipe `number`.

## Checklist Pengumpulan

- [ ] Menggunakan rest parameter dengan anotasi tipe array (`...angka: number[]`).
- [ ] Berhasil menjumlahkan seluruh argumen secara dinamis.
- [ ] Output menampilkan `15` dan lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
