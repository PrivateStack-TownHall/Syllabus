# Assignment 8 - Union Type Kompleks

## Gambaran Tugas

Saat sebuah function menerima parameter bertipe union (`string | number`), kamu tidak bisa langsung memanggil method khusus string seperti `.toUpperCase()` atau method khusus angka seperti `.toFixed(2)`. Kamu harus melakukan *type narrowing* dengan `typeof` agar TypeScript tahu cabang mana yang sedang dijalankan.

## Persiapan & File Kerja

- Buat file `union-narrowing.ts`.
- Validasi dengan `npx tsc union-narrowing.ts --strict --noEmit` dan jalankan dengan `npx tsx union-narrowing.ts`.

## Spesifikasi & Aturan

- Buat function `prosesData(input: string | number): void` (nama function boleh disesuaikan).
- Jika `typeof input === "string"`, cetak `"Ini string: " + input.toUpperCase()`.
- Jika bukan string (otomatis dipersempit menjadi `number`), cetak `"Ini number: " + input.toFixed(2)`.
- Panggil function tersebut dua kali: pertama dengan `"hello"` dan kedua dengan `3.14159` (atau `3.14`).

## Langkah Pengerjaan

1. Buat file `union-narrowing.ts`.
2. Deklarasikan function `prosesData(nilai: string | number): void`.
3. Di dalam function, tulis percabangan `if (typeof nilai === "string")` untuk menampilkan versi huruf kapital (`.toUpperCase()`).
4. Di blok `else`, gunakan `.toFixed(2)` untuk memformat angka 2 digit di belakang koma dan cetak hasilnya.
5. Panggil `prosesData("hello")` dan `prosesData(3.14159)` lalu jalankan kode.

## Hasil yang Diharapkan

Output di terminal:

```text
Ini string: HELLO
Ini number: 3.14
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Perhatikan autocomplete di VS Code: di dalam blok `if (typeof nilai === "string")`, editor hanya menyarankan method milik `string`; sedangkan di blok `else`, editor otomatis tahu `nilai` adalah `number` dan menyarankan `.toFixed()`.

## Checklist Pengumpulan

- [ ] Parameter function bertipe union `string | number`.
- [ ] Menggunakan `typeof` narrowing untuk memisahkan perlakuan `string` dan `number`.
- [ ] Output menampilkan `Ini string: HELLO` dan `Ini number: 3.14` tanpa error kompilasi.

---

[← Kembali ke Daftar Assignment](../README.md)
