# Soal Teori - Auth and RBAC (Front End)

## Panduan Pengerjaan

1. Buat file bernama `jawaban-teori.md` di dalam folder tugasmu.
2. Jawablah kesepuluh pertanyaan di bawah ini menggunakan **bahasamu sendiri** dengan jelas, terstruktur, dan relevan dengan alur komunikasi React ↔ REST API (2–5 kalimat per nomor).
3. Sertakan contoh konkret (misalnya header HTTP, nama hook/komponen, atau skenario serangan/keamanan sederhana) agar jawabanmu menunjukkan pemahaman mendalam.

**Contoh Format Jawaban Singkat:**

```md
### 1. Penyimpanan Token di Frontend
Setelah login berhasil, aplikasi SPA umumnya menyimpan JWT access token di `localStorage` (mudah diakses JavaScript untuk dikirim lewat header `Authorization: Bearer ...`) atau menerima `HttpOnly Cookie` yang diatur langsung oleh server backend. Pilihan penyimpanan ini menentukan bagaimana sesi dipulihkan ketika user me-refresh halaman.
```

---

## Daftar Pertanyaan

1. **Bagaimana frontend biasanya menyimpan token setelah user berhasil login?**
2. **Apa risiko menyimpan token di localStorage?**
3. **Apa itu protected route di frontend?**
4. **Bagaimana cara kerja umum protected route di React Router?**
5. **Apa yang dimaksud dengan role-based UI rendering?**
6. **Bagaimana cara frontend mengetahui role pengguna setelah login?**
7. **Apa yang sebaiknya dilakukan frontend saat menerima response 401 (Unauthorized) dari API?**
8. **Kenapa validasi role di frontend saja tidak cukup untuk keamanan aplikasi?**
9. **Apa itu logout dari sisi frontend, dan apa yang perlu dilakukan saat proses ini?**
10. **Bagaimana cara mengirim token ke backend saat melakukan request ke endpoint yang terproteksi?**

---

[← Kembali ke Daftar Assignment](../README.md)
