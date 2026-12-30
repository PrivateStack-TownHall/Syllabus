# Assignment 3 - Cek Status dan Riwayat

## Gambaran Tugas

Dalam kerja sehari-hari, `git status` dan `git log` adalah dua perintah yang paling sering dipakai untuk mengetahui file apa saja yang sudah diubah, mana yang belum di-stage, dan bagaimana urutan riwayat commit proyek.

## Persiapan & File Kerja

- Gunakan folder `latihan-git` yang sudah memiliki commit pertama (`index.html`).
- Buka `index.html` di editor kode.

## Spesifikasi & Aturan

- Edit file `index.html` dengan menambahkan teks atau tag HTML sederhana (misalnya `<h1>Halo Git</h1>`), lalu simpan.
- Jalankan `git status` **sebelum** melakukan `git add` untuk melihat status `modified: index.html`.
- Jalankan `git log` (dan coba juga `git log --oneline`) untuk melihat daftar riwayat commit.
- Opsional: jalankan `git diff` untuk melihat baris persis yang berubah.

## Langkah Pengerjaan

1. Tambahkan minimal 1 baris teks ke dalam `index.html` dan simpan file.
2. Jalankan `git status` di terminal dan amati bahwa `index.html` muncul di bawah *Changes not staged for commit*.
3. Jalankan `git log --oneline` untuk melihat ringkasan commit yang sudah ada (termasuk `"initial commit"`).
4. Setelah selesai mengamati, kamu boleh menyimpan perubahan tersebut dengan `git add index.html` dan `git commit -m "update index.html"` sebagai persiapan assignment berikutnya.

## Hasil yang Diharapkan

Output `git status` setelah `index.html` diubah namun belum di-stage:

```text
On branch main
Changes not staged for commit:
  modified:   index.html
```

### Hal yang Perlu Diperhatikan

Jika `git log` membuka tampilan pager (`:` di bagian bawah terminal), tekan tombol `q` pada keyboard untuk keluar kembali ke prompt terminal.

## Checklist Pengumpulan

- [ ] File `index.html` berhasil diubah.
- [ ] Berhasil menampilkan `modified: index.html` melalui `git status`.
- [ ] Berhasil membaca riwayat commit menggunakan `git log` / `git log --oneline`.

---

[← Kembali ke Daftar Assignment](../README.md)
