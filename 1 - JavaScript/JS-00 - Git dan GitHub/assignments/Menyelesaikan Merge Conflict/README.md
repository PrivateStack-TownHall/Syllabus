# Assignment 8 - Menyelesaikan Merge Conflict

## Gambaran Tugas

Merge conflict terjadi ketika dua branch mengubah **baris yang sama pada file yang sama** dengan isi berbeda, sehingga Git tidak bisa memutuskan versi mana yang benar secara otomatis. Kemampuan membaca penanda konflik (`<<<<<<<`, `=======`, `>>>>>>>`) dan menyelesaikannya dengan tenang adalah skill wajib setiap developer.

## Persiapan & File Kerja

- Gunakan folder `latihan-git` dengan branch `main` dalam kondisi bersih.
- Pastikan `index.html` memiliki minimal 1 baris judul (misalnya `<h1>Judul Awal</h1>`).

## Spesifikasi & Aturan

- Dari `main`, buat branch baru `conflict-a` (`git switch -c conflict-a`), ubah baris pertama `index.html` menjadi `<h1>Versi Branch A</h1>`, lalu commit.
- Kembali ke `main` (`git switch main`), ubah **baris pertama yang sama** di `index.html` menjadi `<h1>Versi Branch Main</h1>`, lalu commit.
- Di branch `main`, jalankan `git merge conflict-a` untuk memicu `CONFLICT (content): Merge conflict in index.html`.
- Buka `index.html`, hapus penanda konflik (`<<<<<<< HEAD`, `=======`, `>>>>>>> conflict-a`), tentukan isi final yang diinginkan, lalu selesaikan merge dengan `git add index.html` dan `git commit -m "resolve merge conflict"`.

## Langkah Pengerjaan

1. Jalankan `git switch -c conflict-a`, ubah baris ke-1 `index.html`, lalu `git add index.html` dan `git commit -m "ubah judul di conflict-a"`.
2. Jalankan `git switch main`, ubah baris ke-1 `index.html` menjadi teks berbeda, lalu `git add index.html` dan `git commit -m "ubah judul di main"`.
3. Jalankan `git merge conflict-a` dan amati pesan `CONFLICT` di terminal.
4. Buka `index.html` di editor: kamu akan melihat blok `<<<<<<< HEAD ... ======= ... >>>>>>> conflict-a`. Hapus ketiga baris penanda tersebut dan sisakan hasil gabungan yang bersih.
5. Simpan file, jalankan `git add index.html`, lalu `git commit -m "resolve merge conflict"`. Verifikasi dengan `git status` dan `git log --oneline --graph`.

## Hasil yang Diharapkan

Output terminal saat merge conflict terdeteksi (sebelum kamu menyelesaikannya di editor):

```text
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```

### Hal yang Perlu Diperhatikan

Jangan panik saat melihat `CONFLICT`! Jika ingin membatalkan merge di tengah jalan dan kembali ke kondisi sebelum merge, kamu selalu bisa menjalankan `git merge --abort`.

## Checklist Pengumpulan

- [ ] Berhasil mensimulasikan merge conflict pada baris yang sama di `index.html`.
- [ ] Seluruh penanda konflik (`<<<<<<<`, `=======`, `>>>>>>>`) sudah dihapus bersih dari file.
- [ ] Merge berhasil diselesaikan dengan `git add` + `git commit` dan `git status` menunjukkan working tree clean.

---

[← Kembali ke Daftar Assignment](../README.md)
