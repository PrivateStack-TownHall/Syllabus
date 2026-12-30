# Assignment 4 - Clone Repository

## Gambaran Tugas

Untuk mengambil proyek yang sudah ada di GitHub (baik milik tim, proyek open-source, maupun repository silabus) lengkap bersama seluruh riwayat commit-nya, kita menggunakan perintah `git clone <url>`.

## Persiapan & File Kerja

- Buka terminal di direktori **di luar** `latihan-git` (jangan clone repository di dalam repository Git lain!).
- Pastikan komputer terhubung ke internet.

## Spesifikasi & Aturan

- Pilih satu repository publik di GitHub (misalnya repository latihan publik milikmu sendiri atau `https://github.com/octocat/Hello-World.git`).
- Jalankan perintah `git clone <url-repo-github>`.
- Masuk ke folder hasil clone (`cd <nama-repo>`) dan verifikasi dengan `git remote -v` serta `git log --oneline -n 5`.

## Langkah Pengerjaan

1. Salin URL HTTPS dari sebuah repository publik di GitHub (berakhiran `.git`).
2. Di terminal (di luar folder Git lain), jalankan `git clone https://github.com/octocat/Hello-World.git` (atau URL pilihanmu).
3. Tunggu proses download selesai, lalu masuk ke foldernya: `cd Hello-World`.
4. Jalankan `git remote -v` untuk memastikan remote `origin` otomatis terhubung ke URL GitHub tersebut.

## Hasil yang Diharapkan

Output terminal saat proses cloning berlangsung:

```text
Cloning into 'nama-repo'...
remote: Enumerating objects...
```

### Hal yang Perlu Diperhatikan

Berbeda dengan download ZIP dari GitHub, `git clone` langsung menyertakan folder `.git/`, riwayat commit, dan koneksi remote `origin` sehingga kamu bisa langsung melakukan `git pull` di kemudian hari.

## Checklist Pengumpulan

- [ ] Berhasil meng-clone satu repository publik GitHub menggunakan `git clone`.
- [ ] Tidak melakukan clone di dalam folder repository Git lain.
- [ ] Berhasil memverifikasi remote `origin` melalui `git remote -v`.

---

[← Kembali ke Daftar Assignment](../README.md)
