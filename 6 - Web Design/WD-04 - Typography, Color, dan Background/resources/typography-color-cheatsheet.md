# Cheatsheet — Typography, Color & CSS Backgrounds

Panduan referensi cepat untuk merancang skala tipografi berbasis `rem`, memasang Google Fonts secara efisien, membangun palet warna 60-30-10 yang lolos WCAG AA, serta menata background berlapis di CSS.

---

## 1. Perbandingan Satuan Ukuran Tipografi CSS

| Satuan | Sifat | Acuan Perhitungan | Kapan Digunakan? |
| --- | --- | --- | --- |
| `rem` | Relatif ke Root | Mengacu pada `font-size` elemen `<html>` (default `16px`) | **Pilihan utama** untuk semua `font-size` dan spacing global |
| `em` | Relatif ke Elemen | Mengacu pada `font-size` elemen itu sendiri / induknya | Padding tombol atau ikon inline yang ikut membesar sesuai teksnya |
| `ch` | Lebar Karakter | Setara lebar karakter angka `"0"` pada font aktif | Membatasi lebar nyaman paragraf (`max-width: 65ch`) |
| `px` | Absolut Layar | Piksel CSS tetap | Garis `border: 1px`, `outline: 2px`, atau `box-shadow` halus |

### Tabel Skala Tipografi Editorial & UI (`1rem = 16px`)

| Level Elemen | `font-size` | Setara `px` | `line-height` | `letter-spacing` | `font-weight` |
| --- | --- | --- | --- | --- | --- |
| Display Hero | `2.75rem – 3.25rem` | `44px – 52px` | `1.12 – 1.18` | `-0.025em` | `800` |
| `<h1>` Halaman | `2.25rem` | `36px` | `1.2` | `-0.02em` | `700` |
| `<h2>` Section | `1.75rem` | `28px` | `1.3` | `-0.015em` | `700` |
| `<h3>` Kartu | `1.25rem` | `20px` | `1.4` | `-0.01em` | `600` |
| Lead Paragraph | `1.125rem` | `18px` | `1.65` | `0` | `400 / 500` |
| Body `<p>` | `1rem` | `16px` | `1.65 – 1.75` | `0` | `400` |
| Small / Label | `0.875rem` | `14px` | `1.5` | `0.01em` | `500` |
| Eyebrow Badge | `0.75rem` | `12px` | `1.4` | `0.08em` (`uppercase`) | `700` |

---

## 2. Pola Memasang Google Fonts + System Fallback

Letakkan `preconnect` di dalam `<head>` sebelum stylesheet utama agar koneksi unduhan font lebih cepat:

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link
  href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Plus+Jakarta+Sans:wght@700;800&display=swap"
  rel="stylesheet"
/>
```

### Rekomendasi Pasangan Google Fonts (*Font Pairings*)

| Karakter Brand | Font Heading (`--font-heading`) | Font Body (`--font-body`) |
| --- | --- | --- |
| SaaS / Startup Modern | `Plus Jakarta Sans` | `Inter` |
| Editorial / Majalah / Kopi | `Playfair Display` atau `Fraunces` | `Manrope` atau `Source Sans 3` |
| Studio Kreatif / Portofolio | `Space Grotesk` | `DM Sans` |
| Dokumentasi Teknis | `Inter` | `Inter` + `JetBrains Mono` (kode) |

---

## 3. Format Warna CSS & Aturan Palet 60-30-10

| Format | Contoh Sintaks Modern | Kelebihan Utama |
| --- | --- | --- |
| **HEX** | `#1d4ed8` | Ringkas, mudah disalin dari Figma / style guide |
| **RGB + Alpha** | `rgb(29 78 216 / 0.15)` | Mudah membuat latar transparan atau bayangan lembut |
| **HSL + Alpha** | `hsl(224 76% 48% / 1)` | Mudah membuat variasi hover/tint hanya dengan mengubah `% Lightness` |

### Standar Kontras WCAG 2.1

- **Teks Normal (`< 24px`)**: minimal rasio **`4.5 : 1`** (Level AA), ideal **`7.0 : 1`** (Level AAA).
- **Teks Besar (`>= 24px` regular atau `>= 18.66px` bold)**: minimal rasio **`3.0 : 1`** (Level AA).
- **Komponen UI & Border Input**: minimal rasio **`3.0 : 1`** terhadap permukaan di sekitarnya.

---

## 4. Referensi Properti Background & Pola Copy-Paste

| Properti CSS | Nilai Umum | Fungsi |
| --- | --- | --- |
| `background-color` | `#0f172a` | Warna dasar sekaligus cadangan (*fallback*) saat gambar belum selesai dimuat |
| `background-image` | `url("...")`, `linear-gradient(...)` | Menentukan satu atau beberapa lapisan gambar/gradasi (dipisahkan koma) |
| `background-size` | `cover`, `contain`, `auto` | `cover` memenuhi seluruh kotak tanpa gepeng; `contain` menampilkan gambar utuh |
| `background-position` | `center`, `top center`, `50% 30%` | Menentukan titik fokus gambar saat terpotong oleh `cover` |
| `background-repeat` | `no-repeat`, `repeat` | Mencegah foto latar berulang seperti ubin kecil |

### Pola 1: Hero Image + Dark Gradient Overlay (Teks Selalu Terbaca)

```css
.hero-cover {
  color: #ffffff;
  background-color: #0f172a;
  background-image:
    linear-gradient(110deg, rgb(15 23 42 / 0.88) 0%, rgb(15 23 42 / 0.55) 100%),
    url("../images/hero.jpg");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}
```

### Pola 2: Soft Mesh Background Tanpa Gambar (0 KB Asset)

```css
.mesh-surface {
  background-color: #f8fafc;
  background-image:
    radial-gradient(at 10% 15%, rgb(59 130 246 / 0.14) 0px, transparent 50%),
    radial-gradient(at 90% 85%, rgb(14 165 233 / 0.14) 0px, transparent 50%);
}
```

---

## 5. Tips Inspeksi Tipografi & Kontras di Chrome DevTools

- **Cek Kontras Instan**: Inspect teks → klik kotak sampel warna di samping `color:` pada tab **Styles**. Garis lengkung putih di dalam kotak pemilih warna adalah batas ambang lulus **AA** dan **AAA**!
- **Deteksi Gambar Background 404**: Ingat bahwa `url()` di dalam file `css/styles.css` dihitung relatif dari lokasi file **CSS tersebut** (gunakan `../images/foto.jpg`), bukan dari lokasi `index.html`.
- **Simulasi Gangguan Penglihatan Warna**: Buka Chrome DevTools → tekan `Ctrl + Shift + P` → ketik `Rendering` → gulir ke **Emulate vision deficiencies** (*Protanopia / Deuteranopia / Blurred vision*) untuk menguji kejelasan hierarki warna desainmu.

---

[← Kembali ke Daftar Resource](./README.md)
