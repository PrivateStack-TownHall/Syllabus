# Cheatsheet — Responsive Web Design & Media Queries Reference

## 1. Boilerplate Wajib di Setiap Proyek Responsif

### HTML `<head>`

```html
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

### CSS Global Reset Anti-Overflow

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

img,
picture,
video,
canvas,
svg {
  max-width: 100%;
  height: auto;
  display: block;
}
```

---

## 2. Tabel Breakpoints Mobile-First Standar Industri

Urutkan deklarasi `@media (min-width: ...)` **selalu dari nilai terkecil ke terbesar** di bawah base CSS:

| Token / Nama | Media Query (`min-width`) | Target Perangkat Umum | Perubahan Layout Khas |
| --- | --- | --- | --- |
| **Base (Default)** | *(Tanpa `@media`)* (`< 640px`) | Smartphone portrait (`360px` – `430px`) | 1 kolom penuh, padding `16px`, tombol CTA full-width |
| **`sm`** | `@media (min-width: 640px)` | Phablet / HP besar / Tablet kecil | Katalog kartu naik ke 2 kolom, tombol mulai sejajar |
| **`md`** | `@media (min-width: 768px)` | Tablet portrait (iPad Mini / Air) | Layout artikel + sidebar, menu navbar mulai tampil horizontal |
| **`lg`** | `@media (min-width: 1024px)` | Laptop / Tablet landscape | Hero split 2 kolom, grid 3–4 kolom, sidebar dashboard terbuka |
| **`xl`** | `@media (min-width: 1280px)` | Monitor desktop standar | Container mencapai `max-width` (`1140px`–`1280px`), jarak antar kolom lebih lega |
| **`2xl`** | `@media (min-width: 1536px)` | Monitor widescreen / 2K / 4K | Membatasi lebar baca agar baris konten tidak terlalu melebar |

---

## 3. Panduan Memilih Satuan (CSS Units) untuk Responsivitas

| Satuan | Relatif Terhadap | Penggunaan Paling Tepat | Hindari Untuk |
| --- | --- | --- | --- |
| **`rem`** | `font-size` pada `<html>` (umumnya `16px`) | Ukuran font, `padding`, `margin`, `gap`, `max-width` komponen | Border tipis `1px` |
| **`em`** | `font-size` elemen itu sendiri | Padding internal badge/tombol yang perlu ikut skala hurufnya | Layout container bersarang dalam (efek perkalian berlipat) |
| **`%`** | Ukuran elemen induk (*parent*) | `width: 100%`, `max-width: 100%` | Tinggi vertikal bila induk tidak punya tinggi pasti |
| **`vw` / `vh` / `svh`** | Lebar / tinggi layar (*viewport*) | Kombinasi di dalam `clamp()`, tinggi hero `min-height: 100svh` | `width: 100vw` (memicu horizontal scroll karena scrollbar) |
| **`ch`** | Lebar karakter angka `0` font aktif | Membatasi lebar paragraf nyaman dibaca (`max-width: 60ch–70ch`) | Lebar kolom grid makro |
| **`px`** | Piksel CSS tetap | `border: 1px`, `border-radius`, batas angka media query | `font-size` teks utama (menghambat preferensi font user) |

---

## 4. Resep Copy-Paste Pola Responsif Modern

### A. Skala Tipografi & Spacing Cair dengan `clamp()`

```css
:root {
  --text-h1: clamp(2rem, 3.6vw + 1rem, 3.5rem);
  --text-h2: clamp(1.5rem, 2.4vw + 0.8rem, 2.25rem);
  --text-h3: clamp(1.2rem, 1.2vw + 0.9rem, 1.5rem);
  --space-y: clamp(2.5rem, 6vw, 5.5rem);
}
```

### B. Gambar Responsif & Art Direction dengan `<picture>`

```html
<picture>
  <source media="(min-width: 1024px)" srcset="./assets/banner-landscape.webp" />
  <img
    src="./assets/banner-portrait.webp"
    alt="Suasana ruang pamer produk kerajinan kayu"
    width="800"
    height="600"
    loading="lazy"
  />
</picture>
```

### C. Media Query Preferensi Aksesibilitas & Gerakan

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

---

## 5. Teknik Debugging Horizontal Overflow di Chrome DevTools

Jika halamanmu tiba-tiba bisa digeser ke kanan di layar `375px`, lakukan 3 langkah cepat ini:

1. **Jalankan Pelacak Elemen Pelanggar di Console DevTools**:
   ```js
   document.querySelectorAll('*').forEach((el) => {
     if (el.offsetWidth > document.documentElement.clientWidth) {
       console.log('Meluber:', el, el.offsetWidth);
     }
   });
   ```
2. **Periksa 4 Tersangka Utama**:
   - Elemen dengan `width: 500px` kaku (ubah ke `width: 100%; max-width: 500px;`).
   - Flex container berisi banyak item tanpa `flex-wrap: wrap`.
   - Tabel `<table>` lebar tanpa pembungkus `<div style="overflow-x: auto">`.
   - Teks URL panjang atau kode tanpa `overflow-wrap: anywhere` / `min-width: 0`.
3. **Checklist Uji 4 Titik Sebelum Mengumpulkan Tugas**:
   - [ ] `360px` / `375px` (Mobile sempit) — 0 horizontal scroll, tombol nyaman diketuk (`>= 44px`).
   - [ ] `768px` (Tablet) — transisi 2 kolom proporsional, gambar tidak gepeng.
   - [ ] `1024px` (Laptop kecil) — navigasi horizontal muat tanpa bertabrakan.
   - [ ] `1280px` / `1440px` (Desktop) — konten berada di tengah dalam `.container` dan tidak melar tanpa batas.

---

[← Kembali ke Daftar Resources](./README.md)
