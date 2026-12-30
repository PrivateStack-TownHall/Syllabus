# Assignment 3 - Hero Banner dengan Background Image dan Gradient Overlay

## Gambaran Tugas

Bagian *Hero Banner* adalah kesan visual pertama yang dilihat pengunjung ketika membuka sebuah website. Tantangan terbesarnya adalah menjaga judul, subjudul, dan tombol aksi tetap tajam terbaca meskipun dipasang di atas foto penuh warna atau latar belakang gradasi dekoratif.

Pada tugas ini kamu akan membangun halaman showcase yang berisi **2 variasi Hero Banner modern**:
1. **Hero Variasi 1 — Photographic Hero + Dark Linear Gradient Overlay**: memadukan foto berkualitas tinggi (`background-size: cover`) dengan lapisan gradasi gelap terarah agar teks terang di atasnya kontras sempurna.
2. **Hero Variasi 2 — Modern CSS Mesh / Radial + Linear Gradient Hero**: membangun latar atmosferik modern murni menggunakan tumpukan `radial-gradient` dan `linear-gradient` CSS tanpa file gambar sama sekali.

## Prasyarat & Struktur Folder

Siapkan minimal 1 foto lanskap resolusi baik (terkompresi `< 300 KB`) di dalam folder `images/` dengan struktur berikut:

```txt
assignment-3-hero-background-overlay/
├── index.html
├── css/
│   └── styles.css
└── images/
    └── hero-coffee-roastery.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan Tipografi & Reset Dasar**: Muat Google Fonts pilihanmu di `index.html`, lalu pasang `box-sizing: border-box` dan `margin: 0` pada `body` di `css/styles.css`.
2. **Langkah 2 — Bangun Struktur HTML Hero Variasi 1 (Foto + Overlay)**: Buat `<section class="hero-photo">` yang di dalamnya memuat `<div class="hero-content">` berisi badge kategori, judul `<h1>` yang kuat, paragraf deskripsi singkat, serta 2 tombol aksi (*Primary Solid Button* dan *Secondary Ghost/Outline Button*).
3. **Langkah 3 — Terapkan Multi-Layer `background-image` pada Hero 1**: Di CSS `.hero-photo`, tumpuk `linear-gradient(...)` semi-transparan di urutan pertama diikuti `url("../images/hero-coffee-roastery.jpg")` (perhatikan path relatif dari dalam folder `css/` menuju `../images/`!), lalu tambahkan `background-size: cover; background-position: center; background-repeat: no-repeat; min-height: 520px;`.
4. **Langkah 4 — Bangun Struktur & Gaya Hero Variasi 2 (Pure CSS Multi-Gradient)**: Di bawah Hero 1, buat `<section class="hero-gradient">` untuk tema produk digital/SaaS. Gunakan kombinasi minimal dua `radial-gradient` (sebagai pendar cahaya warna aksen di sudut kiri atas dan kanan bawah) di atas satu `linear-gradient` dasar tanpa memakai gambar eksternal.
5. **Langkah 5 — Pastikan Responsivitas & Keterbacaan di Semua Lebar Layar**: Batasi lebar teks hero (`max-width: 640px`) dan uji pada layar sempit `375px` maupun layar lebar `1280px` agar gambar tidak gepeng dan teks tidak menabrak tepi layar.

## Spesifikasi Elemen & Panduan Kode

| Bagian | Properti CSS Wajib | Nilai / Teknik Kunci | Tujuan Visual |
| --- | --- | --- | --- |
| `.hero-photo` | `background-image` (2 layer) | `linear-gradient(rgba(...)), url("../images/...")` | Foto tetap terlihat estetis sekaligus teks kontras |
| `.hero-photo` | `background-size` & `position` | `cover`, `center`, `no-repeat` | Gambar memenuhi area hero tanpa distorsi aspek rasio |
| `.hero-gradient` | `background-image` (multi-gradient) | `radial-gradient(...), radial-gradient(...), linear-gradient(...)` | Efek latar modern ringan (0 KB request gambar) |
| `.btn-primary` & `.btn-outline` | Kontras & State `:hover` | Solid warna aksen vs border transparan terang | Hierarki jelas antara aksi utama dan aksi sekunder |

**Contoh Pola Multi-Layer Background CSS (dari `css/styles.css`):**

```css
/* Hero 1: Foto + Overlay Gelap Terarah */
.hero-photo {
  padding: 96px 24px;
  color: #ffffff;
  background-color: #0f172a; /* Fallback jika gambar lambat dimuat */
  background-image:
    linear-gradient(
      105deg,
      rgb(15 23 42 / 0.9) 0%,
      rgb(15 23 42 / 0.72) 55%,
      rgb(15 23 42 / 0.4) 100%
    ),
    url("../images/hero-coffee-roastery.jpg");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

/* Hero 2: Pure CSS Radial + Linear Mesh Gradient */
.hero-gradient {
  padding: 96px 24px;
  color: #f8fafc;
  background-color: #090d16;
  background-image:
    radial-gradient(circle at 15% 20%, rgb(59 130 246 / 0.35), transparent 45%),
    radial-gradient(circle at 85% 80%, rgb(16 185 129 / 0.28), transparent 45%),
    linear-gradient(180deg, #0b1120 0%, #111827 100%);
}
```

## Panduan Pengujian Mandiri

1. **Cek Path Relatif Gambar di Tab Network**: Karena stylesheet berada di `css/styles.css`, pastikan `url("../images/...")` mengarah naik satu folder dengan benar dan berstatus `200` di tab **Network** DevTools.
2. **Uji Fallback Warna Latar**: Matikan sementara centang `background-image` pada `.hero-photo` di panel **Styles** DevTools; pastikan `background-color` gelap cadangan tetap menjaga teks putih terbaca penuh.
3. **Uji Rasio Layar Mobile vs Desktop**: Buka Device Toolbar (`Ctrl + Shift + M`) dan geser lebar viewport dari `375px` ke `768px` hingga `1280px`; pastikan foto ter-crop secara proporsional di tengah (`cover` + `center`) dan teks memiliki ruang padding tepi yang lega.

## Checklist Pengumpulan

- [ ] Menampilkan 2 variasi Hero Banner dalam satu halaman (Foto + Gradient Overlay & Pure CSS Multi-Gradient)
- [ ] Hero 1 menggunakan `background-size: cover`, `background-position: center`, dan `background-color` fallback
- [ ] Path gambar di dalam `css/styles.css` memakai path relatif lokal yang valid (`../images/...`)
- [ ] Kedua Hero memiliki badge/eyebrow, judul, subjudul (`max-width` terkontrol), serta pasangan tombol Primary & Secondary CTA
- [ ] Kontras seluruh teks dan tombol di atas kedua background mudah dibaca di layar `375px` hingga `1280px`

---

[← Kembali ke Daftar Assignment](../README.md)
