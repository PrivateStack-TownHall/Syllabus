# Assignment 6 - Index Signature

## Gambaran Tugas

Kadang kita tidak tahu semua nama key object di awal — misalnya daftar harga produk di mana key-nya adalah nama produk apa saja (`"Mouse"`, `"Keyboard"`, `"Monitor"`) dan semua nilainya bertipe `number`. Untuk kasus kamus/dictionary seperti ini, gunakan *index signature* `{ [namaProduk: string]: number }`.

## Persiapan & File Kerja

- Buat file `index-signature.ts`.
- Validasi dengan `npx tsc index-signature.ts --noEmit` dan jalankan dengan `npx tsx index-signature.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `daftarHarga` bertipe `{ [produk: string]: number }`.
- Isi minimal dua produk, dengan `"Mouse": 150000` (misalnya `{ Mouse: 150000, Keyboard: 300000 }`).
- Akses dan cetak harga `"Mouse"` menggunakan `console.log(daftarHarga["Mouse"])` (atau `daftarHarga.Mouse`).

## Langkah Pengerjaan

1. Buat file `index-signature.ts`.
2. Tulis `const daftarHarga: { [produk: string]: number } = { Mouse: 150000, Keyboard: 300000 };`.
3. Tambahkan `console.log(daftarHarga["Mouse"]);`.
4. Validasi tipe dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
150000
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba tambahkan entry `{ Monitor: "dua juta" }` sementara — compiler langsung menolak karena index signature mengunci **semua** nilai properti agar wajib bertipe `number`.

## Checklist Pengumpulan

- [ ] Menggunakan index signature `{ [key: string]: number }`.
- [ ] Mengakses harga produk `"Mouse"` dan mencetak `150000`.
- [ ] Lolos `tsc --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
