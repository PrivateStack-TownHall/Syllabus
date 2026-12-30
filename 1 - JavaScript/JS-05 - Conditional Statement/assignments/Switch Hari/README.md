# Assignment 1 - Switch Hari

## Gambaran Tugas

Ketika kamu membandingkan satu variabel terhadap banyak nilai pasti (seperti nomor hari `1` sampai `7`), struktur `switch...case` jauh lebih rapi dan mudah dibaca dibandingkan rangkaian panjang `if / else if`.

## Persiapan & File Kerja

- Buat file `switch-hari.js`.
- Jalankan dengan perintah `node switch-hari.js`.

## Spesifikasi & Aturan

- Siapkan variabel `nomorHari` bernilai angka `1` sampai `7` (gunakan `const nomorHari = 3;` untuk menghasilkan `"Rabu"`).
- Gunakan `switch (nomorHari)` untuk memetakan:
  - `1` → `"Senin"`, `2` → `"Selasa"`, `3` → `"Rabu"`, `4` → `"Kamis"`, `5` → `"Jumat"`, `6` → `"Sabtu"`, `7` → `"Minggu"`.
- Tambahkan blok `default` untuk menangani angka di luar `1–7` (misalnya `"Nomor hari tidak valid"`).
- Pastikan setiap `case` diakhiri `break;` agar tidak terjadi *fall-through* ke case berikutnya.

## Langkah Pengerjaan

1. Buat file `switch-hari.js` dan deklarasikan `const nomorHari = 3;`.
2. Tulis blok `switch (nomorHari)` dengan 7 `case` (1 sampai 7) dan 1 `default`.
3. Tambahkan `break;` di akhir setiap `case`.
4. Jalankan `node switch-hari.js` dan pastikan muncul `Rabu`. Uji juga dengan nilai `7` (`Minggu`) dan `9` (`Nomor hari tidak valid`).

## Hasil yang Diharapkan

Output di terminal saat `nomorHari = 3`:

```text
Rabu
```

### Hal yang Perlu Diperhatikan

Coba hapus sementara `break;` pada `case 3` — perhatikan bahwa JavaScript akan terus mengeksekusi `case 4` dan seterusnya (*fall-through*). Jangan pernah lupa `break;` kecuali memang disengaja.

## Checklist Pengumpulan

- [ ] Menggunakan `switch...case` untuk memetakan angka `1`–`7` ke nama hari.
- [ ] Setiap `case` memiliki `break;` dan tersedia blok `default`.
- [ ] Untuk input `3`, program mencetak `Rabu`.

---

[← Kembali ke Daftar Assignment](../README.md)
