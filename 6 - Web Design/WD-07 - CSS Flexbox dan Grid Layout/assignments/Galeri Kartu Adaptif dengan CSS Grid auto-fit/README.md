# Assignment 2 - Galeri Kartu Adaptif dengan CSS Grid auto-fit

## Gambaran Tugas

Pada tugas ini kamu akan membangun halaman **Galeri Katalog Produk / Portofolio** berisi 8 kartu yang jumlah kolomnya menyesuaikan lebar layar secara otomatis menggunakan CSS Grid dua dimensi. Kamu akan mempraktikkan pola modern `repeat(auto-fit, minmax(240px, 1fr))` sehingga galeri berubah secara mulus dari 4 kolom di desktop menjadi 3 kolom, 2 kolom, hingga 1 kolom di ponsel tanpa perlu menulis banyak aturan media query manual.

Selain tata letak grid utama, kamu juga akan menggabungkan rasio gambar konsisten (`aspect-ratio: 4 / 3` dan `object-fit: cover`) agar foto produk dengan dimensi asli berbeda tetap tampil seragam dan tidak gepeng.

## Prasyarat & Struktur Folder

Susun proyek dalam folder kerja berikut:

```txt
assignment-2-grid-adaptive-gallery/
├── index.html
├── css/
│   └── styles.css
└── assets/
    └── products/
        ├── item-1.jpg
        └── ... (atau gambar bebas royalti berukuran ringan)
```

Kamu boleh memakai foto produk lokal yang sudah dikompresi di folder `assets/products/` atau gambar ilustrasi berkualitas dengan atribut `alt` deskriptif pada setiap tag `<img>`.

## Langkah Pengerjaan

1. **Langkah 1 — Buat Header Halaman Galeri**: Di `index.html`, buat `<header class="page-header container">` berisi judul halaman katalog, subjudul singkat, dan informasi jumlah koleksi (`Menampilkan 8 Produk Pilihan`).
2. **Langkah 2 — Susun Markup 8 Kartu Produk**: Buat `<section class="gallery-section container">` yang di dalamnya terdapat `<div class="product-grid">`. Isi dengan 8 elemen `<article class="product-card">` yang masing-masing memuat pembungkus gambar, label kategori (`<span>`), judul produk (`<h2>` atau `<h3>`), deskripsi singkat, dan baris bawah berisi harga serta tombol `Lihat Detail`.
3. **Langkah 3 — Konfigurasi CSS Grid Adaptif**: Pada `.product-grid`, terapkan `display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 20px;`. Pastikan lebar minimum track tidak melebihi lebar layar ponsel sempit (atau gunakan `minmax(min(100%, 240px), 1fr)`).
4. **Langkah 4 — Seragamkan Rasio Gambar**: Atur elemen gambar `.product-card img` dengan `width: 100%; aspect-ratio: 4 / 3; object-fit: cover; display: block;` sehingga semua foto memiliki tinggi bingkai yang persis sama tanpa terdistorsi.
5. **Langkah 5 — Rapikan Konten Internal Kartu**: Jadikan `.product-card` sebagai flex container arah kolom (`display: flex; flex-direction: column;`) dan dorong baris harga + tombol ke dasar kartu memakai `margin-top: auto` agar seluruh kartu tampak rapi dan simetris di setiap baris grid.

## Spesifikasi Layout & Panduan Visual

| Lebar Layar | Jumlah Kolom Otomatis | Properti Pengendali | Catatan Visual |
| --- | --- | --- | --- |
| `1280px` (Desktop) | 4 Kolom | `max-width: 1140px`, track `minmax(240px, 1fr)`, `gap: 20px` | 2 baris penuh berisi masing-masing 4 kartu |
| `900px` (Small Laptop) | 3 Kolom | `auto-fit` melipat kolom ke-4 secara otomatis | Kartu melebar proporsional mengisi `1fr` ruang tersisa |
| `600px` – `768px` (Tablet) | 2 Kolom | `auto-fit` menyesuaikan ruang container | 4 baris × 2 kolom dengan jarak `20px` konsisten |
| `375px` (Mobile) | 1 Kolom | Track mengambil lebar penuh container | Gambar tajam, teks nyaman dibaca tanpa geser kanan-kiri |

Potongan kode awal yang dapat dijadikan referensi:

```html
<section class="container" aria-labelledby="judul-katalog">
  <h1 id="judul-katalog">Koleksi Kerajinan Nusantara</h1>
  <div class="product-grid">
    <article class="product-card">
      <img src="./assets/products/item-1.jpg" alt="Tas anyaman rotan alami" />
      <div class="card-body">
        <span class="card-category">Aksesoris</span>
        <h2 class="card-title">Tas Rotan Mandalika</h2>
        <p class="card-desc">Anyaman tangan pengrajin lokal dengan lapisan kain katun halus.</p>
        <div class="card-footer">
          <strong class="card-price">Rp285.000</strong>
          <a href="#" class="btn-detail">Detail</a>
        </div>
      </div>
    </article>
    <!-- Lanjutkan hingga 8 kartu produk -->
  </div>
</section>
```

```css
.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 240px), 1fr));
  gap: 20px;
}

.product-card {
  display: flex;
  flex-direction: column;
  border: 1px solid #e2e8f0;
  border-radius: 14px;
  overflow: hidden;
  background: #ffffff;
}

.product-card img {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  display: block;
}

.card-body {
  display: flex;
  flex-direction: column;
  flex: 1;
  gap: 0.5rem;
  padding: 1.125rem;
}

.card-footer {
  margin-top: auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 0.75rem;
}
```

## Panduan Pengujian Mandiri

1. **Tarik Lebar Jendela Browser Perlahan**: Di Chrome DevTools mode *Responsive*, tarik pegangan sisi kanan layar dari `1280px` turun perlahan ke `375px`. Amati transisi jumlah kolom `4 → 3 → 2 → 1` berlangsung mulus tanpa kartu terpotong.
2. **Aktifkan Badge `grid` di DevTools**: Klik label `grid` pada elemen `.product-grid` di tab Elements untuk memeriksa garis track, nomor baris/kolom, dan celah `20px`.
3. **Cek Keyboard & Lighthouse**: Uji fokus tombol `Detail` di ke-8 kartu memakai `Tab`, pastikan semua `<img>` punya atribut `alt` bermakna, lalu jalankan Lighthouse *Accessibility* dan *Best Practices*.

## Checklist Pengumpulan

- [ ] Terdapat minimal 8 kartu lengkap dengan gambar, kategori, judul, deskripsi singkat, harga, dan tombol aksi
- [ ] Grid menggunakan `repeat(auto-fit, minmax(..., 1fr))` dan `gap: 20px`
- [ ] Semua gambar memiliki bingkai seragam dengan `aspect-ratio: 4 / 3` dan `object-fit: cover` tanpa distorsi
- [ ] Tinggi kartu per baris serta posisi harga/tombol di bagian bawah kartu sejajar rapi
- [ ] Tampilan bebas horizontal overflow pada viewport `375px`, `768px`, dan `1280px`

---

[← Kembali ke Daftar Assignment](../README.md)
