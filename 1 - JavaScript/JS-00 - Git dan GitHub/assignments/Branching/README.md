# Assignment 6 - Branching

## Gambaran Tugas

Saat mengembangkan fitur baru (seperti halaman login), developer tidak langsung mengedit branch utama (`main`). Kita membuat branch terpisah agar pekerjaan yang belum selesai tidak mengganggu kode produksi yang stabil.

## Persiapan & File Kerja

- Gunakan folder repository `latihan-git` yang kondisi `git status`-nya bersih (*working tree clean*).
- Pastikan kamu sedang berada di branch `main` (`git branch`).

## Spesifikasi & Aturan

- Buat branch baru bernama `feature-login` sekaligus berpindah ke branch tersebut (`git checkout -b feature-login` atau `git switch -c feature-login`).
- Lakukan perubahan pada `index.html` (misalnya tambahkan elemen `<form>Login</form>` atau 2 baris teks fitur login).
- Stage perubahan (`git add index.html`) dan commit dengan pesan `"add login feature"`.
- Jalankan `git branch` dan `git log --oneline` untuk memastikan commit baru hanya ada di `feature-login`.

## Langkah Pengerjaan

1. Jalankan `git checkout -b feature-login` (atau `git switch -c feature-login`).
2. Buka `index.html`, tambahkan 2 baris kode untuk fitur login, lalu simpan.
3. Jalankan `git add index.html` dan `git commit -m "add login feature"`.
4. Coba berpindah sebentar ke `git switch main` dan lihat isi `index.html` — perubahan login tidak ada di `main`! Lalu kembali ke `feature-login` atau lanjut ke Assignment 7.

## Hasil yang Diharapkan

Output terminal saat membuat branch dan melakukan commit di `feature-login`:

```text
Switched to a new branch 'feature-login'
[feature-login d4e5f6g] add login feature
```

### Hal yang Perlu Diperhatikan

Perintah `git switch -c <nama-branch>` adalah perintah modern yang lebih jelas dibanding `git checkout -b <nama-branch>`, namun keduanya menghasilkan hasil yang sama.

## Checklist Pengumpulan

- [ ] Branch `feature-login` berhasil dibuat dan aktif.
- [ ] Perubahan pada `index.html` berhasil di-commit di branch `feature-login` dengan pesan `"add login feature"`.
- [ ] Branch `main` tetap bersih dan belum memuat perubahan tersebut sebelum proses merge.

---

[← Kembali ke Daftar Assignment](../README.md)
