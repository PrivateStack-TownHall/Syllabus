# Assignment 3 - Galeri Foto dengan Link dan Daftar Terstruktur

## Gambaran Tugas

Pada tugas ini, kamu akan merancang halaman **Galeri Destinasi Wisata atau Kuliner Favorit** yang dibagi ke dalam tiga kategori tematik. Ketika halaman web memuat banyak konten visual, pengunjung membutuhkan navigasi cepat untuk melompat ke bagian tertentu tanpa harus menggulir layar terlalu jauh.

Kamu akan mempraktikkan cara kerja **navigasi internal (*anchor link*)** menggunakan pasangan atribut `href="#id"` dan `id="..."`, efek gulir halus (`scroll-behavior: smooth`), pengendalian proporsi gambar dengan `object-fit: cover` agar foto tidak terlihat gepeng, serta penyusunan daftar informasi (*highlight*) yang terstruktur di setiap kartu foto.

## Prasyarat & Struktur Folder

Siapkan minimal **6 file gambar** bertema wisata/kuliner (2 gambar per kategori: Alam, Kuliner, Budaya) di dalam folder `images/`. Susun struktur proyekmu sebagai berikut:

```txt
galeri-favorit/
├── index.html
├── style.css
└── images/
    ├── alam-1.jpg
    ├── alam-2.jpg
    ├── kuliner-1.jpg
    ├── kuliner-2.jpg
    ├── budaya-1.jpg
    └── budaya-2.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Aktifkan Smooth Scrolling**: Di paling atas `style.css`, tambahkan aturan `html { scroll-behavior: smooth; }` agar perpindahan layar saat mengklik *anchor link* berjalan mulus.
2. **Langkah 2 — Buat Header & Baris Navigasi Anchor**: Di bagian atas `<body>`, buat judul halaman `<h1>` dan menu navigasi berisi 3 tautan internal: `<a href="#alam">Wisata Alam</a>`, `<a href="#kuliner">Kuliner Lokal</a>`, dan `<a href="#budaya">Warisan Budaya</a>`. Tambahkan pula `id="top"` pada elemen pembungkus paling atas.
3. **Langkah 3 — Buat 3 Section Kategori Ber-ID**: Buat tiga bagian terpisah dengan atribut `id="alam"`, `id="kuliner"`, dan `id="budaya"`. Masing-masing bagian diawali judul `<h2>` yang jelas.
4. **Langkah 4 — Susun Minimal 6 Kartu Galeri**: Isi setiap kategori dengan minimal 2 kartu (total minimal **6 kartu** di seluruh halaman). Di dalam setiap kartu, tampilkan:
   - Gambar `<img>` dengan atribut `alt` deskriptif (bukan sekadar `"foto1"`).
   - Judul item `<h3>` dan *caption* singkat `<p>`.
   - Daftar `<ul>` berisi 3 *highlight* informasi (misalnya Lokasi, Jam Buka, Kisaran Harga / Daya Tarik Utama).
   - Tautan eksternal *"Lihat Lokasi / Info Lengkap"* atau tautan *"Kembali ke Atas (`#top`)"*.
5. **Langkah 5 — Jaga Proporsi Gambar di CSS**: Berikan tinggi seragam pada gambar kartu (misalnya `width: 100%; height: 220px; object-fit: cover; display: block;`) sehingga foto lanskap maupun potret tetap terpotong rapi tanpa terdistorsi.

## Spesifikasi Elemen & Panduan Visual

| Area Halaman | Elemen & Atribut Kunci | Spesifikasi CSS |
| --- | --- | --- |
| Root Dokumen | `<html lang="id">` | `scroll-behavior: smooth;` |
| Menu Anchor | `<a href="#alam">`, `#kuliner`, `#budaya` | Ditampilkan sejajar dengan `padding: 8px 16px`, `border-radius: 999px`, latar kontras |
| Section Kategori | `<section id="alam">` (dan 2 kategori lain) | `padding-top: 24px`, `margin-bottom: 48px` agar ruang antar kategori lega |
| Gambar Kartu | `<img src="./images/..." alt="...">` | `width: 100%`, `height: 220px`, `object-fit: cover`, sudut atas membulat |
| Konten Kartu | `<h3>`, `<p>`, `<ul>` + `<li>` | Padding konten `20px`, warna caption `#475569`, daftar 3 poin highlight rapi |

**Contoh Pola Anchor Link & Kartu Gambar (`index.html` & `style.css`):**

```html
<header id="top" class="page-header">
  <h1>Jelajah Nusantara: Alam, Kuliner & Budaya</h1>
  <nav class="category-nav">
    <a href="#alam">Alam</a>
    <a href="#kuliner">Kuliner</a>
    <a href="#budaya">Budaya</a>
  </nav>
</header>

<main class="container">
  <section id="alam" class="gallery-section">
    <h2>Destinasi Alam</h2>
    <div class="photo-card">
      <img src="./images/alam-1.jpg" alt="Pemandangan matahari terbit di kawah Gunung Bromo" />
      <div class="card-body">
        <h3>Kawah Gunung Bromo</h3>
        <p>Hamparan lautan pasir vulkanik dengan panorama matahari terbit ikonik.</p>
        <ul>
          <li><strong>Lokasi:</strong> Jawa Timur</li>
          <li><strong>Waktu Terbaik:</strong> Pukul 04.30 – 07.00 WIB</li>
          <li><strong>Daya Tarik:</strong> Sunrise Penanjakan & Pasir Berbisik</li>
        </ul>
      </div>
    </div>
  </section>
</main>
```

```css
html {
  scroll-behavior: smooth;
}

.photo-card {
  background-color: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 14px;
  overflow: hidden;
  margin-bottom: 24px;
}

.photo-card img {
  width: 100%;
  height: 220px;
  object-fit: cover;
  display: block;
}
```

## Panduan Pengujian Mandiri

1. **Uji Setiap Anchor Link**: Klik satu per satu tombol `#alam`, `#kuliner`, dan `#budaya` di bagian atas halaman, serta tautan `#top` di bagian bawah. Pastikan halaman meluncur mulus ke tepat judul section yang dituju (tidak diam di tempat karena salah ketik huruf besar/kecil pada `id`).
2. **Cek Distorsi Gambar**: Perhatikan keenam foto di browser. Buka Chrome DevTools (`F12`), pilih salah satu elemen `<img>`, lalu matikan sementara centang `object-fit: cover` di tab **Styles** untuk melihat perbedaannya — pastikan saat diaktifkan kembali tidak ada gambar yang gepeng atau tertarik.
3. **Verifikasi Kualitas Teks `alt`**: Periksa keenam tag `<img>` di tab **Elements** dan pastikan tidak ada `alt=""` kosong atau tidak informatif seperti `alt="gambar"`.

## Checklist Pengumpulan

- [ ] Navigasi *anchor link* (`#alam`, `#kuliner`, `#budaya`) berfungsi melompat mulus (`scroll-behavior: smooth`) ke masing-masing section
- [ ] Terdapat minimal 6 kartu gambar yang terbagi rapi ke dalam 3 kategori
- [ ] Setiap kartu memuat gambar dengan `alt` deskriptif, judul `<h3>`, caption `<p>`, dan daftar highlight `<ul>`
- [ ] Semua gambar tampil proporsional dengan `object-fit: cover` (tidak gepeng atau pecah keluar dari kartu)
- [ ] Seluruh kode styling berada di file `style.css` eksternal

---

[← Kembali ke Daftar Assignment](../README.md)
