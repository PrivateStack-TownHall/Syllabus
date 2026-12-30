# Assignment 8 - Kombinasi Union dan Intersection

## Gambaran Tugas

Pola *discriminated union* yang dikombinasikan dengan *intersection* (`&`) adalah salah satu kekuatan terbesar TypeScript. Kita bisa mendefinisikan properti umum (seperti `jumlah`) sekali saja, lalu menggabungkannya dengan varian metode pembayaran (`Transfer` vs `CreditCard`) yang masing-masing punya properti spesifik berbeda.

## Persiapan & File Kerja

- Buat file `pembayaran-union-intersection.ts`.
- Validasi dengan `npx tsc pembayaran-union-intersection.ts --strict --noEmit` dan jalankan dengan `npx tsx pembayaran-union-intersection.ts`.

## Spesifikasi & Aturan

- Buat tipe dasar `type PembayaranDasar = { jumlah: number };`.
- Buat dua tipe khusus metode pembayaran:
  - `type Transfer = PembayaranDasar & { metode: "transfer"; bank: string };`
  - `type CreditCard = PembayaranDasar & { metode: "credit_card"; nomorKartu: string };`
- Gabungkan keduanya menjadi union: `type MetodePembayaran = Transfer | CreditCard;`.
- Buat function `prosesPembayaran(bayar: MetodePembayaran): void` yang mengecek `bayar.metode`:
  - Jika `"transfer"` → cetak `` `Transfer via ${bayar.bank} sebesar ${bayar.jumlah}` ``
  - Jika `"credit_card"` → cetak `` `Credit Card (${bayar.nomorKartu}) sebesar ${bayar.jumlah}` ``
- Panggil `prosesPembayaran({ metode: "transfer", bank: "BCA", jumlah: 100000 })`.

## Langkah Pengerjaan

1. Buat file `pembayaran-union-intersection.ts`.
2. Definisikan `PembayaranDasar`, lalu bentuk `Transfer` dan `CreditCard` memakai intersection `&`.
3. Buat union `type MetodePembayaran = Transfer | CreditCard;`.
4. Tulis function `prosesPembayaran(bayar: MetodePembayaran): void` dengan pengecekan `if (bayar.metode === "transfer")`. Perhatikan bahwa di dalam blok `if`, TypeScript otomatis tahu `bayar.bank` tersedia!
5. Panggil `prosesPembayaran` dengan data Transfer BCA sebesar `100000`, validasi dengan `--strict --noEmit`, dan jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
Transfer via BCA sebesar 100000
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba buat object `{ metode: "transfer", nomorKartu: "4111-xxxx", jumlah: 100000 }` — compiler langsung menolak karena `nomorKartu` tidak cocok dengan `metode: "transfer"`, dan `bank` belum diisi!

## Checklist Pengumpulan

- [ ] Menggabungkan intersection (`&`) dan union (`|`) untuk memodelkan `Transfer` dan `CreditCard`.
- [ ] Narrowing menggunakan properti diskriminator `metode` berjalan aman tanpa `any`.
- [ ] Lolos `tsc --strict --noEmit` dan mencetak `Transfer via BCA sebesar 100000`.

---

[← Kembali ke Daftar Assignment](../README.md)
