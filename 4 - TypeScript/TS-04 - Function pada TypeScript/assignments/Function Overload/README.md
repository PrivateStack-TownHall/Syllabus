# Assignment 8 - Function Overload

## Gambaran Tugas

Kadang satu nama function perlu mendukung beberapa kombinasi tipe input dengan tipe return yang berbeda-beda — misalnya `gabungkan(5, 10)` mengembalikan `number`, sedangkan `gabungkan("Halo, ", "Vincent!")` mengembalikan `string`. *Function overload* menjaga agar tipe return tetap presisi tanpa mengizinkan campuran tipe yang salah seperti `gabungkan(5, "Halo")`.

## Persiapan & File Kerja

- Buat file `function-overload.ts`.
- Validasi dengan `npx tsc function-overload.ts --strict --noEmit` dan jalankan dengan `npx tsx function-overload.ts`.

## Spesifikasi & Aturan

- Tulis 2 *overload signature* (tanpa body) untuk function `gabungkan`:
  - `function gabungkan(a: number, b: number): number;`
  - `function gabungkan(a: string, b: string): string;`
- Tulis 1 *implementation signature* di bawahnya: `function gabungkan(a: number | string, b: number | string): number | string`.
- Di dalam body implementasi, lakukan pengecekan `if (typeof a === "number" && typeof b === "number")` untuk mengembalikan `a + b`, dan cabang lainnya mengembalikan `${a}${b}`.
- Panggil `gabungkan(7, 8)` (menghasilkan `15`) dan `gabungkan("Halo, ", "Vincent!")` (menghasilkan `"Halo, Vincent!"`), lalu cetak keduanya.

## Langkah Pengerjaan

1. Buat file `function-overload.ts`.
2. Deklarasikan kedua overload signature untuk `number` dan `string` di bagian atas.
3. Buat implementation signature tepat di bawahnya dengan parameter `number | string`.
4. Implementasikan pengecekan `typeof` agar penjumlahan angka dan penggabungan string keduanya type-safe tanpa error operator `+`.
5. Panggil `console.log(gabungkan(7, 8));` dan `console.log(gabungkan("Halo, ", "Vincent!"));`, lalu validasi dan jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
15
Halo, Vincent!
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba panggil sementara `gabungkan(7, "Vincent")` — meskipun implementation signature menerima `number | string`, pemanggil hanya boleh mengikuti overload signature yang tersedia, sehingga campuran `number` dan `string` otomatis ditolak oleh compiler!

## Checklist Pengumpulan

- [ ] Memiliki minimal 2 overload signature (`number` dan `string`) diikuti 1 implementation signature.
- [ ] Pemanggilan campuran tipe (`number` + `string`) ditolak oleh TypeScript.
- [ ] Output menampilkan `15` dan `Halo, Vincent!` tanpa error kompilasi.

---

[← Kembali ke Daftar Assignment](../README.md)
