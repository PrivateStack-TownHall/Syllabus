# Assignment 7 - Tuple

## Gambaran Tugas

Berbeda dari array biasa yang panjangnya bebas, *tuple* adalah array dengan **jumlah elemen tetap** dan **tipe spesifik di setiap posisi indeks**. Tuple sangat cocok untuk data berpasangan seperti koordinat `(x, y)` atau pasangan `(key, value)`.

## Persiapan & File Kerja

- Buat file `tuple-koordinat.ts`.
- Validasi dengan `npx tsc tuple-koordinat.ts --noEmit` dan jalankan dengan `npx tsx tuple-koordinat.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `koordinat` bertipe tuple `[number, number]`.
- Isi dengan nilai `[10, 20]` (x = 10, y = 20).
- Cetak `koordinat` menggunakan `console.log(koordinat)`.

## Langkah Pengerjaan

1. Buat file `tuple-koordinat.ts`.
2. Tulis `const koordinat: [number, number] = [10, 20];`.
3. Tampilkan `koordinat` dengan `console.log(koordinat);`.
4. Jalankan validasi tipe dan eksekusi file.

## Hasil yang Diharapkan

Output di terminal:

```text
[ 10, 20 ]
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba ubah sementara isi `koordinat` menjadi `[10, 20, 30]` atau `[10, "20"]` — compiler harus melaporkan error karena jumlah maupun tipe elemen tuple tidak boleh melanggar kontrak `[number, number]`.

## Checklist Pengumpulan

- [ ] Variabel `koordinat` menggunakan tipe tuple `[number, number]`, bukan `number[]`.
- [ ] Nilai yang disimpan adalah `[10, 20]`.
- [ ] Output menampilkan `[ 10, 20 ]` dan lolos `tsc --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
