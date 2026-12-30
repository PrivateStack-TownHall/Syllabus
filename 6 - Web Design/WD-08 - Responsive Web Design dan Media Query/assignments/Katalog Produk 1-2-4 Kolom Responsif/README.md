# Assignment 2 - Katalog Produk 1-2-4 Kolom Responsif

## Gambaran Tugas

Pada halaman e-commerce nyata, perancang UI sering membutuhkan kendali eksplisit atas jumlah kolom per perangkat: tepat **1 kolom di ponsel**, **2 kolom di tablet**, dan **4 kolom di layar desktop**. Berbeda dari `auto-fit` yang berpindah kolom kapan saja ruang mencukupi, di tugas ini kamu akan melatih pengendalian breakpoint eksplisit menggunakan pendekatan **Mobile-First Media Queries** (`min-width: 640px` dan `min-width: 1024px`).

Kamu akan membangun halaman katalog berisi **8 kartu produk** lengkap dengan header filter/info koleksi, serta menyesuaikan padding container, ukuran celah (`gap`), dan proporsi kartu di setiap breakpoint.

## Prasyarat & Struktur Folder

Siapkan folder tugas dengan struktur berikut:

```txt
assignment-2-responsive-catalog-1-2-4/
├── index.html
├── css/
│   └── styles.css
└── assets/
    └── products/
        ├── prod-1.jpg
        └── ... (8 gambar produk terkompresi)
```

Pastikan semua gambar memiliki ukuran file ringan dan atribut `alt` yang mendeskripsikan produk secara spesifik.

## Langkah Pengerjaan

1. **Langkah 1 — Susun Kerangka Halaman & 8 Kartu Produk**: Buat `<header>` judul katalog beserta barisan tombol kategori filter (misalnya `Semua`, `Pakaian`, `Sepatu`, `Tas` yang diberi `flex-wrap: wrap` agar aman di layar sempit), diikuti `<main>` berisi `<section class="catalog-grid">` dengan 8 `<article class="product-card">`.
2. **Langkah 2 — Tulis Base Style Mobile (`< 640px`, 1 Kolom)**: Atur `.container` dengan `padding-inline: 1rem;` dan `.catalog-grid` dengan `display: grid; grid-template-columns: 1fr; gap: 1rem;`. Pastikan gambar produk memakai `aspect-ratio: 1 / 1` atau `4 / 3` dengan `object-fit: cover`.
3. **Langkah 3 — Tambahkan Breakpoint Tablet (`>= 640px`, 2 Kolom)**: Buat `@media (min-width: 640px)` yang mengubah `.catalog-grid` menjadi `grid-template-columns: repeat(2, 1fr); gap: 1.25rem;` dan melonggarkan padding container menjadi `1.5rem`.
4. **Langkah 4 — Tambahkan Breakpoint Desktop (`>= 1024px`, 4 Kolom)**: Buat `@media (min-width: 1024px)` yang mengubah `.catalog-grid` menjadi `grid-template-columns: repeat(4, 1fr); gap: 1.5rem;` serta `max-width: 1200px` pada container.
5. **Langkah 5 — Poles Keterbacaan & Tombol Kartu**: Pastikan di layar desktop 4 kolom judul produk yang panjang tidak merusak keselarasan harga dan tombol `Tambah ke Keranjang` di bawah kartu (gunakan `display: flex; flex-direction: column;` pada kartu dan `margin-top: auto;` pada footer kartu).

## Spesifikasi Layout & Panduan Visual

| Rentang Viewport | Breakpoint CSS | Jumlah Kolom | Nilai `gap` | Padding `.container` | Susunan Baris (8 Produk) |
| --- | --- | --- | --- | --- | --- |
| `< 640px` (Mobile) | Base CSS (Default) | **1 Kolom** (`1fr`) | `1rem` (`16px`) | `1rem` (`16px`) | 8 baris × 1 produk |
| `640px – 1023px` (Tablet) | `@media (min-width: 640px)` | **2 Kolom** (`repeat(2, 1fr)`) | `1.25rem` (`20px`) | `1.5rem` (`24px`) | 4 baris × 2 produk |
| `>= 1024px` (Desktop) | `@media (min-width: 1024px)` | **4 Kolom** (`repeat(4, 1fr)`) | `1.5rem` (`24px`) | `2rem` (`32px`) | 2 baris × 4 produk |

Contoh implementasi CSS Mobile-First yang rapi dan berurutan dari kecil ke besar:

```css
.container {
  width: 100%;
  max-width: 1200px;
  margin-inline: auto;
  padding-inline: 1rem;
}

.filter-pills {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-block: 1rem 1.5rem;
}

/* Mobile Default (< 640px): 1 Kolom */
.catalog-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

.product-card {
  display: flex;
  flex-direction: column;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  overflow: hidden;
  background-color: #ffffff;
}

.product-card img {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  display: block;
}

/* Tablet (>= 640px): 2 Kolom */
@media (min-width: 640px) {
  .container {
    padding-inline: 1.5rem;
  }

  .catalog-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 1.25rem;
  }
}

/* Desktop (>= 1024px): 4 Kolom */
@media (min-width: 1024px) {
  .container {
    padding-inline: 2rem;
  }

  .catalog-grid {
    grid-template-columns: repeat(4, 1fr);
    gap: 1.5rem;
  }
}
```

## Panduan Pengujian Mandiri

1. **Verifikasi Titik Perpindahan Breakpoint**: Di Chrome DevTools mode *Responsive*, periksa lebar `375px` (1 kolom), `639px` (masih 1 kolom), `640px` & `768px` (tepat 2 kolom), `1023px` (masih 2 kolom), serta `1024px` & `1280px` (tepat 4 kolom).
2. **Uji Area Sentuh Tombol di Mobile**: Pada lebar `375px`, pastikan tombol `Tambah ke Keranjang` dan pill filter memiliki tinggi minimal `40px`–`44px` agar nyaman disentuh jari.
3. **Uji Keyboard & Audit Lighthouse**: Pastikan urutan fokus `Tab` mengalir berurutan dari produk 1 ke produk 8 dan jalankan Lighthouse untuk memastikan skor *Accessibility* di atas `95`.

## Checklist Pengumpulan

- [ ] Katalog memuat minimal 8 kartu produk dengan foto, nama, kategori/rating, harga, dan tombol aksi
- [ ] Urutan media query konsisten *Mobile-First*: base 1 kolom → `@media (min-width: 640px)` 2 kolom → `@media (min-width: 1024px)` 4 kolom
- [ ] Padding container, `gap`, dan rasio gambar proporsional di semua ukuran layar
- [ ] Tinggi kartu dalam satu baris seragam dan bagian harga/tombol rata bawah
- [ ] Nol horizontal overflow saat diuji pada `375px`, `768px`, dan `1280px`

---

[← Kembali ke Daftar Assignment](../README.md)
