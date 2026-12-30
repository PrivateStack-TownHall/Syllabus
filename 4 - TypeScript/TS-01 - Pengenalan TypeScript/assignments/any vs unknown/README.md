# Assignment 8 - any vs unknown

## Gambaran Tugas

Saat menerima data yang belum pasti bentuknya (misalnya dari input pengguna atau API eksternal), TypeScript menyediakan `any` dan `unknown`. Keduanya bisa menerima nilai tipe apa pun, tetapi `any` mematikan seluruh pengecekan tipe, sedangkan `unknown` memaksa kita memvalidasi tipenya terlebih dahulu sebelum dipakai.

## Persiapan & File Kerja

- Buat file `any-vs-unknown.ts`.
- Validasi dengan `npx tsc any-vs-unknown.ts --noEmit` dan jalankan dengan `npx tsx any-vs-unknown.ts`.

## Spesifikasi & Aturan

- Deklarasikan satu variabel `dataAny: any` dan satu variabel `dataUnknown: unknown`, keduanya bisa menerima nilai `"teks"` (atau data lain).
- Tunjukkan dalam komentar (atau uji sementara) bahwa `dataAny.toUpperCase()` tidak memicu error di compiler walau isinya angka, sedangkan `dataUnknown.toUpperCase()` langsung ditolak compiler jika belum dicek tipenya.
- Gunakan pengecekan tipe (*type guard*) `if (typeof dataUnknown === "string")` untuk memanggil `.toUpperCase()` dengan aman pada `dataUnknown` yang bernilai `"teks"`, lalu tampilkan hasilnya ke console.
- Tambahkan komentar singkat di file yang merangkum perbedaan `any` vs `unknown`.

## Langkah Pengerjaan

1. Buat file `any-vs-unknown.ts` dan tulis komentar penjelasan perbedaan `any` (mematikan type checking) dan `unknown` (wajib narrowing sebelum digunakan).
2. Deklarasikan `let dataAny: any = "teks";` dan `let dataUnknown: unknown = "teks";`.
3. Coba panggil `dataUnknown.toUpperCase()` tanpa `if` terlebih dahulu, lalu jalankan `npx tsc any-vs-unknown.ts --noEmit` untuk melihat error `TS18046` (*is of type unknown*).
4. Bungkus pemanggilan tersebut di dalam pengecekan `if (typeof dataUnknown === "string") { console.log(dataUnknown.toUpperCase()); }`.
5. Jalankan kembali pemeriksaan tipe (pastikan 0 error) dan jalankan file untuk melihat output `TEKS`.

## Hasil yang Diharapkan

Output di terminal setelah `dataUnknown` divalidasi dengan `typeof`:

```text
TEKS
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Jika `dataAny` diisi angka `123` lalu dipanggil `dataAny.toUpperCase()`, TypeScript tidak memperingatkan apa pun dan aplikasi crash saat runtime (`TypeError`). Dengan `unknown`, compiler memaksa kamu menulis `typeof` guard sehingga crash seperti itu tidak terjadi.

## Checklist Pengumpulan

- [ ] Terdapat contoh variabel `any` dan `unknown` beserta komentar perbedaan keduanya.
- [ ] Pemanggilan `.toUpperCase()` pada `dataUnknown` dilindungi pengecekan `typeof dataUnknown === "string"`.
- [ ] Lolos `npx tsc --noEmit` dengan 0 error dan mencetak `TEKS`.

---

[← Kembali ke Daftar Assignment](../README.md)
