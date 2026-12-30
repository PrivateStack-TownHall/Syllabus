# 📚 Study Guide

Panduan praktis agar proses belajarmu di **VICA** terarah, konsisten, dan efektif — mulai dari cara memakai materi, kebiasaan Git harian, hingga strategi mengatasi *error* secara mandiri.

---

## 🔄 Alur Belajar Setiap Modul

Setiap modul di VICA disusun dengan tiga komponen utama yang saling melengkapi. Ikuti alur berikut agar pemahamanmu utuh:

```mermaid
flowchart LR
    L["1. Baca Lesson"] --> P["2. Praktikkan Contoh Kode"]
    P --> A["3. Kerjakan Assignments"]
    A --> C["4. Rujuk Cheatsheet (Resources)"]
    C --> G["5. Commit & Push ke GitHub"]
    A -. "Stuck / Error?" .-> D["Debug Mandiri -> Tanya Mentor"]
    D -. "Selesai" .-> A
```

1. **Baca Lesson sampai tuntas** — fokus pahami *kenapa* sebuah konsep dipakai, bukan sekadar menghafal sintaks.
2. **Ketik ulang contoh kode sendiri** — jangan *copy-paste* mentah. Coba ubah input-nya dan lihat efeknya di terminal atau browser.
3. **Kerjakan semua Assignment berurutan** — baca bagian **Spesifikasi**, **Langkah Pengerjaan**, dan **Hasil yang Diharapkan**, lalu uji seluruh skenario valid maupun *edge case*.
4. **Simpan Cheatsheet di tab sebelah** — buka file di folder **Resources** sebagai referensi cepat saat mengerjakan soal atau proyek.
5. **Tutup dengan refleksi & Git commit** — pastikan semua item di **Checklist Pengumpulan** sudah terpenuhi sebelum lanjut ke modul berikutnya.

---

## 💻 Kebiasaan Git Harian

Jadikan Git bagian dari rutinitas belajarmu sejak hari pertama, bukan hanya saat proyek akhir:

- **Buat repository latihan terstruktur** (misalnya per program atau per modul) lengkap dengan `.gitignore` (`node_modules/`, `.env`).
- **Commit kecil & sering** setiap selesai 1 assignment atau 1 fitur kecil, bukan menumpuk 20 file dalam 1 commit raksasa.
- **Tulis pesan commit yang jelas** agar mudah dilacak kembali:
  - `feat: selesaikan assignment kalkulator kasir`
  - `fix: perbaiki validasi harga negatif di setter`
  - `docs: tambahkan catatan belajar oop`
- **Selalu cek `git status` dan `git diff`** sebelum commit agar tidak ada file rahasia (`.env`) atau folder `node_modules/` yang ikut masuk.

---

## 🐛 Checklist Debugging Mandiri Saat Stuck

Menemui error adalah hal paling wajar dalam pemrograman. Sebelum menyerah atau langsung bertanya, jalankan 5 langkah ini selama **15–20 menit**:

- [ ] **Baca pesan error dari baris pertama** — kenali jenis error (`SyntaxError`, `ReferenceError`, `TypeError`, `TS2322`, status HTTP `400/404/500`) beserta **nama file dan nomor barisnya**.
- [ ] **Periksa hal sepele dulu** — typo nama variabel/file, lupa `return`, lupa `await`, lupa simpan file (`Ctrl+S`), lupa menjalankan `npm install`, atau salah folder di terminal.
- [ ] **Inspeksi nilai variabel** — tambahkan `console.log({ variabelA, variabelB })` tepat sebelum baris yang error, atau cek tab **Console** & **Network** di Chrome DevTools.
- [ ] **Isolasi masalah** — komentari bagian kode lain sementara atau uji fungsi bermasalah dengan 1 input sederhana untuk memastikan sumber bug-nya.
- [ ] **Cek ulang Cheatsheet & dokumentasi resmi** — MDN Web Docs (JS/HTML/CSS), React Docs, Express Docs, atau pesan error persis di mesin pencari.

---

## 🙋 Cara Bertanya Efektif ke Mentor

Jika sudah mencoba debugging mandiri selama 15–20 menit namun masih buntu, tanyakan ke mentor dengan format yang jelas supaya langsung tertangani tanpa bolak-balik:

> **Template Bertanya yang Baik:**
> 1. **Konteks & Tujuan:** *"Saya sedang mengerjakan `BE-05` endpoint `POST /api/books`."*
> 2. **Apa yang Diharapkan vs Yang Terjadi:** *"Seharusnya mengembalikan status `201`, tapi malah muncul `TypeError: Cannot read properties of undefined (reading 'title')`."*
> 3. **Potongan Kode / Pesan Error:** *(lampirkan kode yang relevan + screenshot/teks error lengkap, bukan hanya bilang "kak error nih")*
> 4. **Apa yang Sudah Dicoba:** *"Saya sudah cek body JSON di Postman dan `req.body` ternyata `undefined`."*

---

## ⏱️ Kebiasaan Belajar Konsisten

- **Konsisten setiap hari lebih baik daripada maraton semalam** — 1–2 jam fokus setiap hari jauh lebih efektif untuk daya ingat dan logika dibanding 10 jam sekali seminggu.
- **Jangan hafalkan semua sintaks** — pahami pola berpikir (*problem solving*, alur data, arsitektur); sintaks selalu bisa dilihat di Cheatsheet atau dokumentasi.
- **Bangun proyek mini sendiri** setelah menyelesaikan setiap program untuk mengunci pemahamanmu.

---

[← Kembali ke 0 - Roadmap](../README.md)
