# Assignment 1 - Type Alias Sederhana

## Gambaran Tugas

Menulis ulang union seperti `string | number` di banyak tempat membuat kode berulang dan rawan inkonsistensi. Dengan `type`, kamu memberi nama yang bermakna (seperti `ID`) sehingga kode lebih mudah dibaca dan cukup diubah di satu tempat.

## Persiapan & File Kerja

- Buat file `type-alias-id.ts`.
- Validasi dengan `npx tsc type-alias-id.ts --noEmit` dan jalankan dengan `npx tsx type-alias-id.ts`.

## Spesifikasi & Aturan

- Buat type alias `type ID = string | number;`.
- Deklarasikan variabel `userId: ID = 101;`.
- Deklarasikan variabel `orderId: ID = "ORD-101";`.
- Cetak keduanya dalam satu baris: `console.log(userId, orderId)`.

## Langkah Pengerjaan

1. Buat file `type-alias-id.ts`.
2. Definisikan `type ID = string | number;`.
3. Buat dua variabel bertipe `ID`: satu bernilai `101`, satu bernilai `"ORD-101"`.
4. Cetak `console.log(userId, orderId);`, validasi, dan jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
101 ORD-101
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Konvensi penamaan TypeScript: nama `type` alias dan `interface` menggunakan `PascalCase` (misalnya `ID`, `Siswa`, `StatusPesanan`).

## Checklist Pengumpulan

- [ ] Type alias `ID` didefinisikan sebagai `string | number`.
- [ ] Digunakan pada dua variabel dengan tipe angka dan string.
- [ ] Output mencetak `101 ORD-101` dan lolos `tsc --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
