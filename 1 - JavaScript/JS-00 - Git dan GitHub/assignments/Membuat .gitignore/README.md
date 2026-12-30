# Assignment 5 - Membuat .gitignore

## Gambaran Tugas

Tidak semua file boleh masuk ke Git — folder `node_modules/` berukuran ratusan megabyte dan file `.env` berisi password/API key. File `.gitignore` memberi tahu Git file dan folder mana yang wajib diabaikan dari pelacakan (*tracking*).

## Persiapan & File Kerja

- Masuk kembali ke folder repository `latihan-git`.
- Pastikan tidak ada perubahan lama yang mengganggu (`git status`).

## Spesifikasi & Aturan

- Buat folder dummy `node_modules` dan satu file uji di dalamnya (misalnya `node_modules/test.txt`).
- Buat file `.gitignore` di root folder `latihan-git` dengan isi baris `node_modules/`.
- Jalankan `git status` dan pastikan `node_modules/` **tidak muncul** di daftar *Untracked files*, hanya `.gitignore` yang terdeteksi.
- Stage dan commit file `.gitignore` dengan pesan `"add gitignore"`.

## Langkah Pengerjaan

1. Buat folder `node_modules` beserta 1 file dummy di dalamnya agar kamu bisa menguji efek `.gitignore` secara nyata.
2. Jalankan `git status` — perhatikan bahwa `node_modules/` awalnya terdeteksi sebagai untracked.
3. Buat file bernama `.gitignore` (diawali titik, tanpa ekstensi lain) berisi teks `node_modules/`.
4. Jalankan `git status` lagi — pastikan `node_modules/` sekarang lenyap dari daftar untracked dan hanya `.gitignore` yang terlihat.
5. Jalankan `git add .gitignore` lalu `git commit -m "add gitignore"`.

## Hasil yang Diharapkan

Output terminal saat commit `.gitignore` berhasil:

```text
[main abc1234] add gitignore
 1 file changed, 1 insertion(+)
 create mode 100644 .gitignore
```

### Hal yang Perlu Diperhatikan

File `.gitignore` hanya mengabaikan file yang **belum pernah** di-commit. Jika suatu file terlanjur di-commit sebelumnya, kamu harus menghapusnya dari index Git dengan `git rm --cached <file>`.

## Checklist Pengumpulan

- [ ] File `.gitignore` dibuat di root repository dan berisi `node_modules/`.
- [ ] Folder `node_modules/` terbukti tidak muncul di `git status`.
- [ ] File `.gitignore` berhasil di-commit dengan pesan `"add gitignore"`.

---

[← Kembali ke Daftar Assignment](../README.md)
