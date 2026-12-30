# Assignment 5 - Deklarasi Tanpa Nilai Awal

## Gambaran Tugas

Jika kamu mendeklarasikan `let nilai;` tanpa nilai awal dan tanpa anotasi tipe, TypeScript menganggapnya bertipe `any` (atau melaporkannya jika `noImplicitAny` aktif). Karena itu, deklarasi tanpa nilai awal **wajib** diberi type annotation eksplisit.

## Persiapan & File Kerja

- Buat file `delayed-init.ts`.
- Validasi dengan `npx tsc delayed-init.ts --strict --noEmit` dan jalankan dengan `npx tsx delayed-init.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `nilai` menggunakan `let nilai: number;` (tanpa langsung diberi nilai).
- Pada baris berikutnya, isi `nilai = 90;`.
- Cetak `nilai` menggunakan `console.log(nilai)`.

## Langkah Pengerjaan

1. Buat file `delayed-init.ts`.
2. Tulis `let nilai: number;` pada baris pertama.
3. Jika kamu mencoba `console.log(nilai)` sebelum mengisinya, perhatikan bahwa mode `strict` melaporkannya (`TS2454: Variable is used before being assigned`).
4. Isi `nilai = 90;`, lalu panggil `console.log(nilai);`.
5. Jalankan `npx tsc delayed-init.ts --strict --noEmit` dan eksekusi file-nya.

## Hasil yang Diharapkan

Output di terminal:

```text
90
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba isi sementara `nilai = "sembilan puluh";` — compiler langsung menolak meski deklarasi awalnya tidak punya nilai, karena anotasi `: number` sudah mengunci tipenya sejak awal.

## Checklist Pengumpulan

- [ ] Variabel dideklarasikan tanpa nilai awal menggunakan `let` dan anotasi `: number`.
- [ ] Variabel diisi `90` sebelum dicetak.
- [ ] Lolos `tsc --strict --noEmit` dan mencetak `90`.

---

[← Kembali ke Daftar Assignment](../README.md)
