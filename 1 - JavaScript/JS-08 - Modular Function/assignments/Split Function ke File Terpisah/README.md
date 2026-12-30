# Assignment 3 - Split Function ke File Terpisah

## Gambaran Tugas

Saat proyek bertumbuh, menumpuk semua function dalam satu file panjang membuat kode sulit dirawat. Latihan ini mempraktikkan prinsip *Separation of Concerns* dengan memecah 3 fungsi geometri ke 3 module terpisah lalu menggabungkannya di satu entry point `index.js`.

## Persiapan & File Kerja

- Buat folder proyek `geometri-modular/` dengan `package.json` berisi `{ "type": "module" }`.
- Buat 4 file: `luas.js`, `keliling.js`, `volume.js`, dan `index.js`.
- Jalankan dengan perintah `node index.js`.

## Spesifikasi & Aturan

- `luas.js`: ekspor `hitungLuas(sisi)` yang mengembalikan luas persegi (`sisi * sisi`).
- `keliling.js`: ekspor `hitungKeliling(sisi)` yang mengembalikan keliling persegi (`4 * sisi`).
- `volume.js`: ekspor `hitungVolume(sisi)` yang mengembalikan volume kubus (`sisi * sisi * sisi` atau `sisi ** 3`).
- `index.js`: impor ketiga fungsi dari masing-masing file, gunakan `const sisi = 4;`, dan cetak hasil dengan format `Luas: 16`, `Keliling: 16`, `Volume: 64`.

**Struktur Folder yang Diharapkan:**

```text
geometri-modular/
├── package.json   ({ "type": "module" })
├── luas.js        (export function hitungLuas)
├── keliling.js    (export function hitungKeliling)
├── volume.js      (export function hitungVolume)
└── index.js       (import ketiganya & cetak hasil)
```

## Langkah Pengerjaan

1. Siapkan folder `geometri-modular/` dan buat `package.json` berisi `{ "type": "module" }`.
2. Buat `luas.js`, `keliling.js`, dan `volume.js`, masing-masing mengekspor satu fungsi yang fokus pada satu rumus.
3. Di `index.js`, impor ketiga fungsi dari `./luas.js`, `./keliling.js`, dan `./volume.js`.
4. Tetapkan `const sisi = 4;` dan cetak `Luas`, `Keliling`, serta `Volume` sesuai format.
5. Jalankan `node index.js` dan verifikasi ketiga baris output.

## Hasil yang Diharapkan

Output di terminal untuk `sisi = 4`:

```text
Luas: 16
Keliling: 16
Volume: 64
```

## Checklist Pengumpulan

- [ ] Ketiga fungsi berada di 3 file terpisah (`luas.js`, `keliling.js`, `volume.js`).
- [ ] `index.js` mengimpor ketiga fungsi dan tidak menuliskan rumus langsung di dalamnya.
- [ ] Output menampilkan `Luas: 16`, `Keliling: 16`, dan `Volume: 64`.

---

[← Kembali ke Daftar Assignment](../README.md)
