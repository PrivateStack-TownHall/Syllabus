# Assignment 4 - Konversi JS ke TS

## Gambaran Tugas

Di proyek nyata, banyak kode lama ditulis dalam JavaScript tanpa tipe data. Latihan ini melatih kemampuan migrasi kode JS sederhana ke TypeScript dengan menambahkan type annotation pada parameter dan return value function agar lebih aman dan mudah dipahami.

## Persiapan & File Kerja

- Buat file `konversi.ts` di folder latihanmu.
- Validasi tipe dengan `npx tsc konversi.ts --noEmit` dan jalankan dengan `npx tsx konversi.ts` (atau kompilasi `npx tsc konversi.ts` lalu `node konversi.js`).

## Spesifikasi & Aturan

- Gunakan kode JavaScript awal (starter code) di bawah ini sebagai dasar migrasi.
- Tambahkan tipe `: number` pada kedua parameter `a` dan `b` di function `tambah`.
- Tambahkan return type `: number` pada function `tambah`.
- Simpan hasil pemanggilan `tambah(7, 8)` (atau dua angka lain yang berjumlah `15`) ke variabel bertipe `number`, lalu cetak dengan `console.log`.

**Kode JavaScript Awal (untuk dikonversi ke TypeScript):**

```js
function tambah(a, b) {
  return a + b;
}

const hasil = tambah(7, 8);
console.log(hasil);
```

## Langkah Pengerjaan

1. Salin kode JavaScript di atas ke dalam file baru bernama `konversi.ts`.
2. Ubah signature function menjadi `function tambah(a: number, b: number): number`.
3. Opsional: tambahkan anotasi tipe pada variabel penampung `const hasil: number = tambah(7, 8);`.
4. Jalankan `npx tsc konversi.ts --noEmit` untuk memastikan tidak ada error tipe.
5. Jalankan kode dan pastikan output di terminal adalah `15`.

## Hasil yang Diharapkan

Output di terminal setelah file dijalankan:

```text
15
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba uji memanggil `tambah("7", 8)` sementara lalu jalankan `npx tsc konversi.ts --noEmit`. Di JavaScript hasilnya menjadi `"78"` (bug penggabungan string!), sedangkan di TypeScript compiler langsung menolak dengan `TS2345`. Kembalikan ke `tambah(7, 8)` setelah selesai menguji.

## Checklist Pengumpulan

- [ ] Parameter `a` dan `b` pada `tambah` memiliki anotasi `: number`.
- [ ] Return type function `tambah` ditulis secara eksplisit sebagai `: number`.
- [ ] Program berjalan tanpa error dan mencetak `15`.

---

[← Kembali ke Daftar Assignment](../README.md)
