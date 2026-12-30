# Assignment 6 - Client-side vs Server-side

## Gambaran Tugas

JavaScript dapat berjalan di dua lingkungan utama: di **browser (client-side)** dengan akses ke DOM (`document`, `window`, `alert`) untuk interaksi UI, serta di **Node.js (server-side)** untuk mengakses sistem file (`fs`), database, dan HTTP server tanpa browser.

## Persiapan & File Kerja

- Buat file HTML sederhana `client-demo.html` untuk menguji JavaScript client-side di browser.
- Buka `client-demo.html` di browser (Chrome/Edge/Firefox) dan klik tombolnya.

## Spesifikasi & Aturan

- Buat halaman HTML dengan sebuah `<button>` yang saat diklik memanggil JavaScript untuk menampilkan `alert("Diklik dari browser!")`.
- Di dalam tag `<script>`, tambahkan komentar yang menjelaskan minimal 2 perbedaan JavaScript client-side (browser) vs server-side (Node.js), misalnya akses `window`/`document`/`alert` vs akses `fs`/database/HTTP server.

**Kerangka Awal `client-demo.html`:**

```html
<!DOCTYPE html>
<html lang="id">
<head><meta charset="UTF-8"><title>Demo Client-Side JS</title></head>
<body>
  <button id="btnKlik">Klik Saya</button>
  <script>
    // Tambahkan event listener klik yang memanggil alert("Diklik dari browser!")
    // Jelaskan perbedaan client-side (browser) vs server-side (Node.js) di komentar ini
  </script>
</body>
</html>
```

## Langkah Pengerjaan

1. Buat file `client-demo.html` menggunakan kerangka awal di atas.
2. Ambil elemen tombol dengan `document.getElementById("btnKlik")` dan pasang `addEventListener("click", () => { alert("Diklik dari browser!"); })`.
3. Tuliskan komentar penjelasan perbedaan client-side vs server-side (dan kenapa `alert()` akan error jika dijalankan di Node.js).
4. Buka `client-demo.html` di browser, klik tombolnya, dan verifikasi popup alert muncul.

## Hasil yang Diharapkan

Perilaku yang diharapkan saat file dibuka di browser:

```text
(muncul alert "Diklik dari browser!" saat tombol diklik di browser)
```

## Checklist Pengumpulan

- [ ] Tombol di halaman HTML memunculkan alert `"Diklik dari browser!"` saat diklik.
- [ ] Terdapat komentar yang menjelaskan perbedaan JavaScript client-side dan server-side.

---

[← Kembali ke Daftar Assignment](../README.md)
