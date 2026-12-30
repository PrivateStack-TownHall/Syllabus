# Assignment 2 - Method pada Class

## Gambaran Tugas

Selain menyimpan data pada properti, class membungkus perilaku (*behavior*) melalui method. Method dapat membaca properti instance menggunakan `this` secara type-safe.

## Persiapan & File Kerja

- Buat file `class-method.ts`.
- Validasi dengan `npx tsc class-method.ts --strict --noEmit` dan jalankan dengan `npx tsx class-method.ts`.

## Spesifikasi & Aturan

- Buat `class Siswa` dengan properti `nama: string` (dan `umur: number` bila diinginkan) beserta `constructor`.
- Tambahkan method `sapa(): void` yang mencetak `` `Halo, nama saya ${this.nama}` ``.
- Buat instance `const siswa1 = new Siswa("Vincent", 25);` lalu panggil `siswa1.sapa()`.

## Langkah Pengerjaan

1. Buat file `class-method.ts`.
2. Tulis `class Siswa` dengan properti dan `constructor`.
3. Tambahkan method `sapa(): void { console.log(`Halo, nama saya ${this.nama}`); }`.
4. Instansiasi `new Siswa("Vincent", 25)` dan panggil `siswa1.sapa();`.
5. Validasi tipe dan jalankan file.

## Hasil yang Diharapkan

Output di terminal:

```text
Halo, nama saya Vincent
```

## Checklist Pengumpulan

- [ ] Method `sapa()` didefinisikan di dalam class `Siswa` dengan return type `: void`.
- [ ] Method memanfaatkan `this.nama` untuk membentuk kalimat sapaan.
- [ ] Output mencetak `Halo, nama saya Vincent` dan lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
