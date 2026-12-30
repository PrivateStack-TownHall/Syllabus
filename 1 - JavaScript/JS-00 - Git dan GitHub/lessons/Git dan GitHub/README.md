# Git dan GitHub untuk Kolaborasi Developer

## Tujuan Pembelajaran

- Memahami konsep *Version Control System (VCS)* dan perbedaan Git (lokal) vs GitHub (remote hosting)
- Mampu menjalankan siklus dasar Git: `git init`, `git status`, `git add`, `git commit`, `git log`, dan `.gitignore`
- Mampu bekerja dengan *branching*, `git switch`, `git merge`, serta kolaborasi `git clone`, `git pull`, dan `git push`
- Mampu membaca penanda konflik dan menyelesaikan *merge conflict* sederhana dengan aman

## Gambaran & Alur Konsep

Git melacak setiap perubahan kode melalui tiga ruang kerja lokal (**Working Directory**, **Staging Area**, dan **Local Repository**) sebelum disinkronkan ke **Remote Repository** di GitHub agar seluruh anggota tim dapat berkolaborasi tanpa saling menimpa pekerjaan.

```mermaid
flowchart LR
    WD["Working Directory (Edit File)"] -- "git add" --> SA["Staging Area (Siap Commit)"]
    SA -- "git commit" --> LR["Local Repository (.git)"]
    LR -- "git push" --> GH["GitHub (Remote Origin)"]
    GH -- "git pull / clone" --> WD
```

## Pembahasan Materi Inti

### 1. Mengapa Git & GitHub Wajib Dikuasai?

Tanpa version control, developer sering menyimpan salinan seperti `tugas-final.js`, `tugas-final-v2.js`, hingga `tugas-final-beneran.js`. **Git** menggantikan kebiasaan itu dengan sistem rekaman snapshot yang terstruktur: kamu bisa melihat siapa mengubah baris mana, kembali ke versi lama kapan saja, dan mengerjakan banyak fitur secara paralel.

Penting untuk membedakan keduanya: **Git** adalah aplikasi *command-line* yang berjalan di komputermu (bisa dipakai 100% offline), sedangkan **GitHub** adalah layanan cloud untuk menyimpan repository Git, melakukan *Code Review* lewat Pull Request, dan berkolaborasi bersama tim.

### 2. Siklus Harian Git & Peran `.gitignore`

Hampir setiap pekerjaan di Git mengikuti empat langkah berulang: edit file → cek `git status` → pilih file dengan `git add` → simpan snapshot dengan `git commit -m "..."`.

```bash
git init -b main
git status
git add index.html
git commit -m "initial commit"
git log --oneline
```

Agar folder besar seperti `node_modules/` atau file rahasia seperti `.env` tidak pernah bocor ke GitHub, buat file `.gitignore` di root proyek dan daftarkan pola file/folder yang harus diabaikan sejak awal proyek.

### 3. Branching dan Merging Fitur

**Branch** adalah jalur pengembangan terpisah yang memungkinkan kamu membangun fitur baru (mis. `feature-login`) sambil menjaga branch utama (`main`) tetap stabil dan siap rilis.

```bash
# Buat dan langsung pindah ke branch baru
git switch -c feature-login

# Setelah selesai & di-commit, kembali ke main lalu gabungkan
git switch main
git merge feature-login
```

Jika tidak ada commit baru di `main` selama `feature-login` dikerjakan, Git melakukan **Fast-forward merge** dengan cepat. Jika kedua branch sama-sama memiliki commit baru, Git membuat **3-way merge commit**.

### 4. Memahami & Menyelesaikan Merge Conflict

Merge conflict bukan error yang menakutkan — itu hanyalah cara Git meminta keputusan manusia karena dua branch mengubah **baris yang sama pada file yang sama**.

Saat conflict muncul, Git menandai bagian yang bentrok langsung di dalam file dengan tiga penanda:
```text
<<<<<<< HEAD
<h1>Versi dari branch main</h1>
=======
<h1>Versi dari branch feature-login</h1>
>>>>>>> feature-login
```

Cara menyelesaikannya: pilih isi final yang benar, **hapus ketiga baris penanda (`<<<<<<<`, `=======`, `>>>>>>>`)**, simpan file, lalu jalankan `git add <file>` dan `git commit` untuk menutup proses merge.

## Contoh Implementasi Lengkap

Alur terminal lengkap mulai dari inisialisasi proyek, menambahkan `.gitignore`, mengembangkan fitur di branch terpisah, hingga menggabungkannya kembali ke `main`:

```bash
# 1. Setup repository lokal & identitas
mkdir proyek-web && cd proyek-web
git init -b main

# 2. Tambahkan .gitignore sejak awal
echo "node_modules/" > .gitignore
echo ".env" >> .gitignore
git add .gitignore
git commit -m "chore: add gitignore"

# 3. Kembangkan fitur di branch terpisah
git switch -c feature-login
echo "<h1>Halaman Login</h1>" > login.html
git add login.html
git commit -m "feat: add login page"

# 4. Gabungkan kembali ke main & cek grafik riwayat
git switch main
git merge feature-login
git log --oneline --graph --all
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Meng-commit folder `node_modules/` atau file `.env` berisi rahasia:**
  *Penyebab:* Lupa membuat `.gitignore` sebelum menjalankan `git add .`.
  *Solusi:* Buat `.gitignore` di commit pertama. Jika sudah terlanjur masuk Git, hapus dari tracking tanpa menghapus file lokal memakai `git rm -r --cached node_modules`.
- **Menjalankan `git clone` di dalam folder repository Git lain:**
  *Penyebab:* Menimbulkan nested repository (`.git` di dalam `.git`) yang membuat status dan push membingungkan.
  *Solusi:* Selalu `cd` keluar ke folder induk (misal `D:/Projects`) sebelum menjalankan `git clone`.
- **Lupa menghapus penanda `<<<<<<<` / `=======` / `>>>>>>>` saat menyelesaikan conflict:**
  *Penyebab:* Menyebabkan syntax error pada kode HTML/JS meski `git commit` berhasil.
  *Solusi:* Pastikan seluruh penanda konflik terhapus bersih dan uji jalankan file sebelum `git add` + `git commit`.
- **Pesan commit tidak jelas seperti `"update"`, `"fix"`, `"asdf"`:**
  *Penyebab:* Menyulitkan pelacakan perubahan saat mencari sumber bug di `git log`.
  *Solusi:* Tulis pesan singkat yang menjelaskan *apa* dan *kenapa*, misalnya `"feat: tambah validasi form login"`.

## Checklist Pemahaman

- [ ] Memahami alur Working Directory → Staging Area → Local Repository → Remote GitHub
- [ ] Mampu memakai `git init`, `git status`, `git add`, `git commit`, `git log`, dan `.gitignore`
- [ ] Mampu membuat branch baru (`git switch -c`), berpindah branch, dan menggabungkannya dengan `git merge`
- [ ] Mampu membaca penanda konflik dan menyelesaikan merge conflict tanpa panik

---

[← Kembali ke Daftar Lessons](../README.md)
