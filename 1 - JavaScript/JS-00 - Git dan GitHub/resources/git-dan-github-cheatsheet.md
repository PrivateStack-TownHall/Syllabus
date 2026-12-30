# Cheatsheet — Git & GitHub

## 1. Setup Identitas & Konfigurasi Awal

```bash
git --version                                    # Cek versi Git terpasang
git config --global user.name "Nama Lengkap"     # Set nama author commit
git config --global user.email "email@anda.com"  # Set email author commit
git config --global init.defaultBranch main      # Jadikan "main" branch default
git config --list                                # Lihat seluruh konfigurasi aktif
```

---

## 2. Referensi Perintah Harian Git

| Perintah | Fungsi | Contoh |
| --- | --- | --- |
| `git init` | Inisialisasi folder saat ini menjadi repo Git | `git init -b main` |
| `git clone <url>` | Salin repo remote beserta riwayatnya | `git clone https://github.com/user/repo.git` |
| `git status` | Cek branch aktif, file berubah, & file staged | `git status -s` |
| `git add <file>` | Masukkan perubahan ke staging area | `git add index.html` atau `git add .` |
| `git commit -m "..."` | Simpan snapshot perubahan ke local repo | `git commit -m "feat: add navbar"` |
| `git diff` | Lihat baris detail yang berubah (belum di-stage) | `git diff --staged` (yang sudah staged) |
| `git log` | Lihat riwayat commit | `git log --oneline --graph --all` |

---

## 3. Branching, Merging, & Remote Sync

```bash
# Manajemen Branch
git branch                        # Daftar semua branch lokal
git switch -c feature-login       # Buat & pindah ke branch baru (modern)
git switch main                   # Pindah ke branch yang sudah ada
git merge feature-login           # Gabungkan feature-login ke branch aktif saat ini
git branch -d feature-login       # Hapus branch yang sudah selesai di-merge

# Sinkronisasi dengan GitHub (Remote)
git remote -v                     # Lihat daftar URL remote (origin)
git remote add origin <url>       # Hubungkan repo lokal ke repo GitHub baru
git push -u origin main           # Upload commit pertama kali + set upstream
git push                          # Upload commit berikutnya
git pull origin main              # Ambil & gabungkan perubahan terbaru dari GitHub
```

---

## 4. Template `.gitignore` Standar Proyek JavaScript / Node.js

```gitignore
# Dependencies
node_modules/

# Environment & Secrets
.env
.env.local

# Build outputs & Logs
dist/
build/
*.log

# OS & Editor
.DS_Store
Thumbs.db
```

---

## 5. Penyelamat Saat Salah Langkah (Undo & Conflict)

| Situasi | Perintah Aman |
| --- | --- |
| Batal `git add` (keluarkan dari staging tanpa hapus editan) | `git restore --staged <file>` |
| Buang perubahan file lokal kembali ke commit terakhir | `git restore <file>` |
| Batalkan merge conflict yang sedang berlangsung | `git merge --abort` |
| Simpan sementara pekerjaan setengah jadi sebelum pindah branch | `git stash` lalu `git stash pop` |
| Hapus file dari Git tapi tetap simpan file di komputer | `git rm --cached <file>` |

---

## 6. Konvensi Pesan Commit (Conventional Commits)

- `feat:` — penambahan fitur baru (`feat: tambah kalkulator diskon`)
- `fix:` — perbaikan bug (`fix: perbaiki rumus keliling lingkaran`)
- `docs:` — perubahan dokumentasi / README (`docs: lengkapi panduan instalasi`)
- `refactor:` — perapihan struktur kode tanpa mengubah perilaku
- `chore:` — konfigurasi proyek, `.gitignore`, atau dependensi

---

[← Kembali ke Daftar Resources](./README.md)
