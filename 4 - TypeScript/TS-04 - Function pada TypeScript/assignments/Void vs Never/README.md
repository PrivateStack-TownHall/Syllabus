# Assignment 7 - Void vs Never

## Gambaran Tugas

Pemula sering tertukar antara `void` dan `never`. Function bertipe `void` selesai berjalan secara normal namun tidak mengembalikan nilai berguna (`undefined`), sedangkan function bertipe `never` **tidak pernah selesai secara normal** (selalu melempar error atau berjalan dalam infinite loop).

## Persiapan & File Kerja

- Buat file `void-vs-never.ts`.
- Validasi dengan `npx tsc void-vs-never.ts --strict --noEmit` dan jalankan dengan `npx tsx void-vs-never.ts`.

## Spesifikasi & Aturan

- Buat function `cetakInfo(): void` yang mencetak `"Ini function void"` ke terminal.
- Buat function `lemparError(pesan: string): never` yang langsung menjalankan `throw new Error(pesan);`.
- Tambahkan komentar di dalam file yang menjelaskan perbedaan antara `void` dan `never`.
- Panggil `cetakInfo()` agar program berjalan normal dan mencetak output yang diharapkan (jangan memanggil `lemparError` tanpa `try/catch` agar eksekusi tidak berhenti dengan uncaught error).

## Langkah Pengerjaan

1. Buat file `void-vs-never.ts`.
2. Tulis `function cetakInfo(): void { console.log("Ini function void"); }`.
3. Tulis `function lemparError(pesan: string): never { throw new Error(pesan); }`.
4. Tulis komentar penjelasan singkat kapan memakai `void` (function selesai tanpa return nilai) dan kapan memakai `never` (function selalu throw error / tidak pernah kembali ke pemanggil).
5. Panggil `cetakInfo();`, validasi dengan `tsc --strict --noEmit`, lalu jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
Ini function void
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba hapus sementara baris `throw new Error(pesan)` di dalam `lemparError` — compiler langsung melaporkan `TS2534: A function returning 'never' cannot have a reachable end point`, membuktikan bahwa `never` benar-benar melarang akhir function yang dapat dicapai.

## Checklist Pengumpulan

- [ ] Terdapat function bertipe `void` dan function bertipe `never`.
- [ ] Terdapat komentar penjelasan perbedaan `void` dan `never`.
- [ ] Lolos `tsc --strict --noEmit` dan mencetak `Ini function void`.

---

[← Kembali ke Daftar Assignment](../README.md)
