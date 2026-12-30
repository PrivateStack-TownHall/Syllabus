# Assignment 2 - Staging dan Commit Pertama

## Gambaran Tugas

Git memisahkan perubahan ke dalam tiga area: *Working Directory* (file yang baru kamu buat/edit), *Staging Area* (perubahan yang dipilih lewat `git add`), dan *Repository* (rekaman permanen lewat `git commit`). Latihan ini mempraktikkan siklus commit pertamamu.

## Persiapan & File Kerja

- Gunakan folder repository `latihan-git` dari Assignment 1.
- Pastikan terminal berada di dalam folder `latihan-git`.

## Spesifikasi & Aturan

- Buat satu file kosong bernama `index.html` di dalam folder `latihan-git`.
- Masukkan `index.html` ke staging area menggunakan `git add index.html`.
- Buat commit pertama dengan pesan persis `"initial commit"` menggunakan `git commit -m "initial commit"`.

## Langkah Pengerjaan

1. Buat file `index.html` kosong (via VS Code atau perintah terminal seperti `type nul > index.html` di CMD / `New-Item index.html` di PowerShell / `touch index.html` di Git Bash).
2. Jalankan `git status` dan perhatikan `index.html` berada pada bagian *Untracked files*.
3. Jalankan `git add index.html` lalu cek `git status` lagi — sekarang file masuk ke *Changes to be committed*.
4. Jalankan `git commit -m "initial commit"` untuk menyimpan snapshot pertama ke repository.

## Hasil yang Diharapkan

Output terminal saat commit pertama berhasil dibuat:

```text
[main (root-commit) a1b2c3d] initial commit
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 index.html
```

### Hal yang Perlu Diperhatikan

Hash commit (`a1b2c3d`) akan unik dan berbeda di setiap komputer — itu hal yang sepenuhnya normal.

## Checklist Pengumpulan

- [ ] File `index.html` dibuat di dalam `latihan-git`.
- [ ] File berhasil dimasukkan ke staging area dengan `git add`.
- [ ] Commit pertama berhasil dibuat dengan pesan `"initial commit"`.

---

[← Kembali ke Daftar Assignment](../README.md)
