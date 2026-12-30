# Assignment 1 - Inisialisasi Repository

## Gambaran Tugas

Setiap proyek yang dikelola dengan Git dimulai dari proses inisialisasi repository lokal (`git init`). Perintah ini membuat folder tersembunyi `.git/` yang menyimpan seluruh riwayat versi, cabang (*branch*), dan konfigurasi proyek.

## Persiapan & File Kerja

- Pastikan Git sudah terpasang di komputermu (cek dengan `git --version`).
- Pastikan identitas Git sudah dikonfigurasi minimal sekali (`git config --global user.name "Nama Kamu"` dan `git config --global user.email "email@contoh.com"`).
- Buka terminal di direktori kerja tempat kamu menyimpan proyek latihan.

## Spesifikasi & Aturan

- Buat folder baru bernama `latihan-git`.
- Masuk ke dalam folder `latihan-git`.
- Inisialisasi folder tersebut menjadi Git repository dengan perintah `git init` (gunakan `git init -b main` bila default branch Git-mu masih `master`).
- Verifikasi keberadaan folder `.git/` dan cek status awal dengan `git status`.

## Langkah Pengerjaan

1. Jalankan `mkdir latihan-git` lalu pindah ke dalamnya dengan `cd latihan-git`.
2. Jalankan `git init -b main` (atau `git init`).
3. Amati pesan konfirmasi bahwa repository Git kosong telah berhasil dibuat.
4. Jalankan `git status` untuk memastikan Git sudah aktif memantau folder tersebut.

## Hasil yang Diharapkan

Output terminal setelah menjalankan `git init`:

```text
Initialized empty Git repository in .../latihan-git/.git/
```

### Hal yang Perlu Diperhatikan

Folder `.git/` bersifat tersembunyi (*hidden*). Jangan hapus folder ini jika kamu masih ingin menyimpan riwayat commit proyek.

## Checklist Pengumpulan

- [ ] Folder `latihan-git` berhasil dibuat.
- [ ] Perintah `git init` berhasil membuat folder `.git/`.
- [ ] Perintah `git status` menampilkan branch aktif (`main`) tanpa error.

---

[← Kembali ke Daftar Assignment](../README.md)
