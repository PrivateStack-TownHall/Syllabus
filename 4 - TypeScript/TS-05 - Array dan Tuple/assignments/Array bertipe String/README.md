# Assignment 2 - Array bertipe String

## Gambaran Tugas

Daftar teks seperti nama produk, kategori, atau nama buah direpresentasikan dengan `string[]`. Dengan tipe ini, setiap elemen otomatis memiliki akses penuh ke method string saat di-loop.

## Persiapan & File Kerja

- Buat file `array-string.ts`.
- Validasi dengan `npx tsc array-string.ts --noEmit` dan jalankan dengan `npx tsx array-string.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `buah: string[]` berisi `["Apel", "Jeruk", "Mangga"]`.
- Cetak array tersebut menggunakan `console.log(buah)`.

## Langkah Pengerjaan

1. Buat file `array-string.ts`.
2. Tulis `const buah: string[] = ["Apel", "Jeruk", "Mangga"];`.
3. Tambahkan `console.log(buah);`.
4. Validasi tipe dan jalankan program.

## Hasil yang Diharapkan

Output di terminal:

```text
[ 'Apel', 'Jeruk', 'Mangga' ]
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba masukkan angka `100` ke dalam array `buah` sementara — compiler akan langsung menolak karena setiap elemen harus bertipe `string`.

## Checklist Pengumpulan

- [ ] Array dideklarasikan dengan tipe `string[]`.
- [ ] Isi array sesuai: `["Apel", "Jeruk", "Mangga"]`.
- [ ] Lolos `tsc --noEmit` dan mencetak output yang diharapkan.

---

[← Kembali ke Daftar Assignment](../README.md)
