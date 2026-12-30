# Assignment 4 - Default Parameter

## Tujuan Pembelajaran

- Memahami konsep _default parameter_ pada JavaScript.
- Mampu membuat function dengan parameter default.
- Mampu menangani parameter yang tidak diberikan saat function dipanggil.
- Mampu menggunakan _default parameter_ untuk membuat function yang lebih fleksibel.

## Soal

Buatlah sebuah **function** bernama `sapa` yang menerima satu parameter, yaitu `nama`.

Gunakan **default parameter** dengan nilai **`"Guest"`** apabila parameter `nama` tidak diberikan saat function dipanggil.

Function harus menampilkan sapaan sesuai dengan nama yang diterima.

> **Catatan:** Fokus utama assignment ini adalah memahami cara kerja _default parameter_ untuk memberikan nilai bawaan ketika sebuah parameter tidak diisi.

## Result / Test Case

**Input**

```javascript
sapa();
sapa("Vincent");
```

**Output**

```text
Halo, Guest!
Halo, Vincent!
```


## Panduan Pengerjaan

1. Buat file `.js` baru untuk soal ini dan tulis kode dengan rapi menggunakan `const` / `let` (hindari `var` kecuali diminta secara khusus oleh soal).
2. Jalankan program lewat terminal dengan `node <nama-file>.js` dan cocokkan output-nya dengan bagian **Result / Test Case**.
3. Uji juga dengan 1–2 variasi nilai input lain untuk memastikan logika kodemu tidak di-*hardcode*.

## Checklist Pengumpulan

- [ ] Program berjalan tanpa error saat dieksekusi dengan Node.js.
- [ ] Output cocok dengan seluruh contoh pada bagian **Result / Test Case**.


---

[← Kembali ke Daftar Assignment](../README.md)
