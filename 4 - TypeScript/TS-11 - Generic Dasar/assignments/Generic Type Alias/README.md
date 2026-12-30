# Assignment 5 - Generic Type Alias

## Gambaran Tugas

Dalam aplikasi Frontend dan Backend, format response API biasanya seragam (`{ success: boolean; data: T }`) sementara bentuk `data`-nya berbeda di setiap endpoint. Type alias generic `Respons<T>` membuat pembungkus API tersebut konsisten dan aman.

## Persiapan & File Kerja

- Buat file `generic-type-alias.ts`.
- Validasi dengan `npx tsc generic-type-alias.ts --noEmit` dan jalankan dengan `npx tsx generic-type-alias.ts`.

## Spesifikasi & Aturan

- Buat type alias generic `type Respons<T> = { success: boolean; data: T };`.
- Buat variabel `responsPesan: Respons<string> = { success: true, data: "Berhasil disimpan" };`.
- Cetak `responsPesan` menggunakan `console.log(responsPesan)`.

## Langkah Pengerjaan

1. Buat file `generic-type-alias.ts`.
2. Definisikan `type Respons<T> = { success: boolean; data: T };`.
3. Buat `const responsPesan: Respons<string> = { success: true, data: "Berhasil disimpan" };`.
4. Cetak `console.log(responsPesan);`, validasi, dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
{ success: true, data: 'Berhasil disimpan' }
```

## Checklist Pengumpulan

- [ ] Type alias generic `Respons<T>` dibuat dengan `success: boolean` dan `data: T`.
- [ ] Variabel bertipe `Respons<string>` sesuai spesifikasi.
- [ ] Lolos `tsc --noEmit` dan mencetak output yang diharapkan.

---

[← Kembali ke Daftar Assignment](../README.md)
