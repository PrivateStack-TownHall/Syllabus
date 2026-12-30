# Assignment 7 - Merge Branch

## Gambaran Tugas

Setelah fitur di branch `feature-login` selesai diuji, langkah berikutnya adalah menggabungkan (*merge*) perubahan tersebut kembali ke branch utama `main` agar menjadi bagian dari kode utama.

## Persiapan & File Kerja

- Gunakan folder `latihan-git` setelah menyelesaikan Assignment 6 (branch `feature-login` sudah punya commit `"add login feature"`).
- Pastikan tidak ada perubahan yang belum di-commit (`git status`).

## Spesifikasi & Aturan

- Pindah terlebih dahulu ke branch tujuan: `git switch main` (atau `git checkout main`).
- Gabungkan `feature-login` ke dalam `main` menggunakan `git merge feature-login`.
- Verifikasi dengan `git log --oneline` bahwa commit `"add login feature"` kini sudah ada di branch `main`.

## Langkah Pengerjaan

1. Jalankan `git switch main` untuk memastikan kamu berada di branch penerima (`main`).
2. Jalankan `git merge feature-login`.
3. Amati pesan `Fast-forward` yang berarti Git cukup memajukan pointer `main` karena tidak ada commit baru di `main` sejak branch dibuat.
4. Cek isi `index.html` dan jalankan `git log --oneline` untuk memastikan perubahan login kini sudah menyatu di `main`.

## Hasil yang Diharapkan

Output terminal saat fast-forward merge berhasil:

```text
Updating a1b2c3d..d4e5f6g
Fast-forward
 index.html | 2 ++
 1 file changed, 2 insertions(+)
```

### Hal yang Perlu Diperhatikan

Aturan emas merge: **selalu pindah ke branch tujuan dulu** (`main`), baru jalankan `git merge <branch-sumber>`.

## Checklist Pengumpulan

- [ ] Berhasil berpindah ke branch `main` sebelum merge.
- [ ] Perintah `git merge feature-login` berhasil menggabungkan perubahan.
- [ ] Commit dari `feature-login` kini tampil di riwayat `git log --oneline` branch `main`.

---

[← Kembali ke Daftar Assignment](../README.md)
