# Soal Teori - Advanced Hooks

## Panduan Pengerjaan

1. Buat file bernama `jawaban-teori.md` di dalam folder proyek atau repositori tugasmu.
2. Jawablah kesepuluh pertanyaan di bawah ini menggunakan **bahasamu sendiri** secara ringkas, jelas, dan disertai contoh kasus nyata pada komponen React (2–5 kalimat per nomor).
3. Hindari menyalin definisi mentah dari dokumentasi tanpa menjelaskan *mengapa* dan *kapan* konsep tersebut dipakai.

**Contoh Format Jawaban Singkat:**

```md
### 1. Fungsi useContext dalam React
`useContext` digunakan untuk membaca nilai dari sebuah React Context secara langsung dari komponen mana pun di dalam pohon Provider tanpa harus mengoper props satu per satu melalui komponen perantara. Contohnya adalah membagikan data `theme` (light/dark) atau informasi user yang sedang login ke `Navbar`, `Sidebar`, dan `ProfileCard`.
```

---

## Daftar Pertanyaan

1. **Apa fungsi `useContext` dalam React?**
2. **Apa itu props drilling dan kenapa `useContext` bisa membantu mengatasinya?**
3. **Apa fungsi `useReducer` dan kapan lebih cocok dipakai dibanding `useState`?**
4. **Apa fungsi `useMemo`?**
5. **Apa fungsi `useCallback`?**
6. **Apa itu custom hook dan kenapa berguna?**
7. **Kapan sebaiknya sebuah logic dipisah menjadi custom hook?**
8. **Apa risiko penggunaan `useMemo`/`useCallback` secara berlebihan?**
9. **Apa itu dependency array pada `useMemo` dan `useCallback`?**
10. **Apa perbedaan antara state global (misalnya Context/Redux) dan state lokal (`useState` di dalam satu component)?**

---

[← Kembali ke Daftar Assignment](../README.md)
