# Assignment 2 - Type Inference

## Gambaran Tugas

Saat variabel langsung diberi nilai awal, TypeScript otomatis menyimpulkan (*infer*) tipenya. Di tugas ini kamu akan mendeklarasikan variabel tanpa anotasi tipe, lalu menampilkan tipe runtime-nya serta membuktikan bahwa tipe compile-time-nya tetap terkunci.

## Persiapan & File Kerja

- Buat file `inference-check.ts`.
- Validasi dengan `npx tsc inference-check.ts --noEmit` dan jalankan dengan `npx tsx inference-check.ts`.

## Spesifikasi & Aturan

- Deklarasikan `let kota = "Jakarta";` (atau string lain) **tanpa** menulis `: string`.
- Cetak `typeof kota` ke terminal menggunakan `console.log(typeof kota)`.
- Uji sementara dengan mencoba `kota = 123;` untuk membuktikan TypeScript mendeteksi tipe `string` secara otomatis, lalu hapus/komentari baris error tersebut agar file bisa dijalankan.

## Langkah Pengerjaan

1. Buat file `inference-check.ts`.
2. Deklarasikan `let kota = "Bekasi";` tanpa anotasi tipe.
3. Arahkan kursor ke `kota` di editor untuk melihat tooltip `let kota: string`.
4. Tambahkan komentar `// kota = 100; // Error TS2322: Type 'number' is not assignable to type 'string'.` setelah mengujinya dengan `tsc --noEmit`.
5. Tambahkan `console.log(typeof kota);` dan jalankan program.

## Hasil yang Diharapkan

Output di terminal:

```text
string
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Perhatikan perbedaan `let` vs `const` pada inferensi: `let kota = "Bekasi"` diinfer sebagai `string`, sedangkan `const kota = "Bekasi"` diinfer lebih sempit sebagai literal type `"Bekasi"`.

## Checklist Pengumpulan

- [ ] Variabel dideklarasikan tanpa anotasi tipe eksplisit.
- [ ] Sudah menguji bahwa assignment tipe lain ditolak oleh `tsc --noEmit`.
- [ ] Program mencetak `string` tanpa error.

---

[← Kembali ke Daftar Assignment](../README.md)
