# 🛠️ Installations

Checklist tools, akun, konfigurasi awal, dan ekstensi VS Code yang perlu disiapkan sebelum mulai belajar. Centang setiap kali sudah selesai!

## ✅ Checklist Instalasi Tools

- [ ] [Node.js](https://nodejs.org/en/download) *(pilih versi LTS)*
- [ ] [Git](https://git-scm.com/downloads)
- [ ] [Visual Studio Code](https://code.visualstudio.com/download)
- [ ] [Google Chrome](https://www.google.com/chrome/)
- [ ] [PostgreSQL](https://www.postgresql.org/download/)
- [ ] [pgAdmin](https://www.pgadmin.org/download/)
- [ ] [Postman](https://www.postman.com/downloads/)
- [ ] [GitHub Desktop](https://desktop.github.com/) *(opsional)*

## 👤 Checklist Akun Wajib

Buat akun gratis di platform berikut sebelum memulai proyek dan deployment:

- [ ] **[GitHub](https://github.com/signup)** — menyimpan seluruh tugas, proyek, dan portofolio kode
- [ ] **[Vercel](https://vercel.com/signup)** — deployment aplikasi Front End (React / Next.js), disarankan daftar langsung menggunakan akun GitHub
- [ ] **[Render](https://render.com/)** — deployment aplikasi Back End (Node.js / Express) dan database PostgreSQL, disarankan daftar menggunakan akun GitHub

## 🔗 Download Cepat

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/en/download)
[![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/downloads)
[![Visual Studio Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://code.visualstudio.com/download)
[![Google Chrome](https://img.shields.io/badge/Google%20Chrome-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.google.com/chrome/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/download/)
[![pgAdmin](https://img.shields.io/badge/pgAdmin-326690?style=for-the-badge)](https://www.pgadmin.org/download/)
[![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)](https://www.postman.com/downloads/)
[![GitHub Desktop](https://img.shields.io/badge/GitHub%20Desktop-181717?style=for-the-badge&logo=github&logoColor=white)](https://desktop.github.com/)

## 📋 Detail Tools

| Tools | Kegunaan | Link Download |
|---|---|---|
| **Node.js** | Runtime untuk menjalankan JavaScript di luar browser (CLI & Back End) + paket `npm` | [nodejs.org](https://nodejs.org/en/download) |
| **Git** | Version control untuk melacak perubahan kode | [git-scm.com](https://git-scm.com/downloads) |
| **Visual Studio Code** | Code editor utama sepanjang course | [code.visualstudio.com](https://code.visualstudio.com/download) |
| **Google Chrome** | Browser + DevTools untuk debugging Front End & Web Design | [google.com/chrome](https://www.google.com/chrome/) |
| **PostgreSQL** | Database relasional yang dipakai di materi Back End | [postgresql.org](https://www.postgresql.org/download/) |
| **pgAdmin** | GUI untuk mengelola database PostgreSQL | [pgadmin.org](https://www.pgadmin.org/download/) |
| **Postman** | Tool untuk menguji dan mendokumentasikan REST API | [postman.com](https://www.postman.com/downloads/) |
| **GitHub Desktop** *(opsional)* | Alternatif GUI untuk Git bagi yang belum terbiasa CLI | [desktop.github.com](https://desktop.github.com/) |

## ⚙️ Setup Awal Git (`git config`)

Setelah Git terpasang, jalankan perintah berikut **satu kali** di terminal agar setiap commit mencatat identitasmu dengan benar (gunakan email yang sama dengan akun GitHub-mu):

```bash
git config --global user.name "Nama Lengkap Kamu"
git config --global user.email "email-github-kamu@contoh.com"
git config --global init.defaultBranch main

# Verifikasi konfigurasi tersimpan
git config --list
```

## 🧩 Ekstensi VS Code Rekomendasi

Buka panel **Extensions** di VS Code (`Ctrl+Shift+X`) lalu pasang ekstensi berikut untuk mempercepat coding dan menangkap error lebih dini:

| Ekstensi | Publisher / ID | Kegunaan |
| --- | --- | --- |
| **vscode-icons** | `vscode-icons-team.vscode-icons` | Menampilkan ikon file & folder yang jelas sehingga struktur proyek mudah dibaca |
| **ESLint** | `dbaeumer.vscode-eslint` | Menangkap potensi bug dan kesalahan aturan kode JavaScript/TypeScript secara real-time |
| **Prettier - Code formatter** | `esbenp.prettier-vscode` | Merapikan format & indentasi kode otomatis setiap kali menekan Save |
| **GitLens** | `eamodio.gitlens` | Melihat riwayat commit per baris (*git blame*), diff, dan cabang Git langsung di editor |
| **Tailwind CSS IntelliSense** | `bradlc.vscode-tailwindcss` | Autocomplete, preview warna, dan validasi class Tailwind CSS |
| **Live Server** | `ritwickdey.LiveServer` | Menjalankan halaman HTML/CSS lokal dengan *auto-reload* (sangat berguna di Web Design) |
| **Error Lens** | `usernamehw.errorlens` | Menampilkan pesan error/warning langsung di sebelah baris kode yang bermasalah |
| **ES7+ React/Redux/React-Native snippets** | `dsznajder.es7-react-js-snippets` | Shortcut cepat membuat komponen React (`rafce`, `rfce`, dll.) |
| **Auto Rename Tag** | `formulahendry.auto-rename-tag` | Otomatis mengubah tag penutup HTML/JSX saat tag pembuka diedit |
| **Pretty TypeScript Errors** | `yoavbls.pretty-ts-errors` | Membuat pesan error TypeScript jauh lebih ringkas dan mudah dibaca |

<details>
<summary>🔍 Cara cek instalasi sudah berhasil (klik untuk lihat)</summary>
<br>

Buka terminal, lalu jalankan satu-satu:

```bash
node -v          # cek versi Node.js (disarankan v20+ / LTS)
npm -v           # cek versi npm (package manager bawaan Node.js)
git --version    # cek versi Git
psql --version   # cek versi PostgreSQL
```

Kalau nomor versi muncul (bukan pesan `"command not found"` atau `"is not recognized"`), berarti instalasi berhasil. Untuk VS Code, Chrome, pgAdmin, Postman, dan GitHub Desktop cukup dicek dengan membukanya langsung.

</details>

<details>
<summary>⚠️ Troubleshooting umum (klik untuk lihat)</summary>
<br>

- **`node` / `npm` / `git` not recognized (Windows)** → tutup dan buka ulang terminal (atau restart komputer) setelah instalasi, lalu pastikan folder instalasinya terdaftar di environment variable `PATH`.
- **PostgreSQL lupa password saat instalasi** → catat password `postgres` yang kamu buat saat proses instalasi karena akan terus dipakai sepanjang materi Back End.
- **PowerShell menolak menjalankan `npm` / `npx` (`running scripts is disabled`)** → jalankan di Command Prompt / Git Bash, atau aktifkan `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` di PowerShell.
- **Prettier tidak otomatis merapikan kode saat Save** → buka Settings VS Code (`Ctrl+,`), cari `Default Formatter` pilih **Prettier**, lalu centang `Format On Save`.

</details>

---

[← Kembali ke 0 - Roadmap](../README.md)
