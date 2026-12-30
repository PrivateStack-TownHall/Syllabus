# Responsive Web Design Mobile-First dan Media Query

## Tujuan Pembelajaran

- Memahami fondasi **Responsive Web Design (RWD)**: peran `<meta name="viewport">`, fluid container, media fleksibel, dan CSS Media Queries
- Mampu menerapkan strategi **Mobile-First (`@media (min-width: ...)`)** secara konsisten dibanding pendekatan *Desktop-First*
- Mampu membangun tipografi dan jarak cair (*fluid typography & spacing*) menggunakan fungsi `clamp()` serta unit relatif (`rem`, `%`, `vw`, `ch`)
- Mampu mendeteksi dan memperbaiki akar masalah *horizontal overflow* maupun target sentuh sempit menggunakan Chrome DevTools

## Gambaran & Alur Konsep

Lebih dari separuh trafik web modern berasal dari perangkat genggam dengan lebar layar antara `360px` hingga `430px`. Responsive Web Design memastikan **satu basis kode HTML dan CSS** dapat beradaptasi dengan anggun di layar ponsel, tablet, laptop, hingga monitor lebar.

```mermaid
flowchart LR
    VP["1. Meta Viewport Aktif"] --> BASE["2. Base CSS Mobile (375px) — 1 Kolom & Fluid Width"]
    BASE --> SM["3. min-width: 640px — Grid 2 Kolom"]
    SM --> MD["4. min-width: 768px — Layout Tablet & Nav Horizontal"]
    MD --> LG["5. min-width: 1024px+ — Multi-Kolom Desktop & Sidebar"]
```

Dalam pendekatan **Mobile-First**, gaya CSS di luar `@media` adalah tampilan untuk layar terkecil. Setiap blok `@media (min-width: ...)` berikutnya hanya menambahkan perubahan ketika ruang layar sudah cukup lebar (*progressive enhancement*), sehingga kode CSS jauh lebih ringkas dan tidak saling menimpa bolak-balik.

## Pembahasan Materi Inti

### 1. Peran Krusial `<meta name="viewport">` dan Fluid Box

Tanpa tag `<meta name="viewport">`, browser ponsel akan berpura-pura memiliki layar desktop selebar `980px` lalu mengecilkan seluruh halaman (*zoom-out*) hingga teks tampak sangat kecil dan media query mobile tidak terpicu. Karena itu setiap dokumen HTML wajib memuat tag berikut di dalam `<head>`:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

Padukan meta viewport tersebut dengan tiga aturan fondasi anti-overflow di awal stylesheet:

```css
*, *::before, *::after {
  box-sizing: border-box;
}

img, picture, video, canvas, svg {
  max-width: 100%;
  height: auto;
  display: block;
}

.container {
  width: 100%;
  max-width: 1180px; /* Jangan pernah menulis width: 1180px kaku! */
  margin-inline: auto;
  padding-inline: 1rem;
}
```

### 2. Mobile-First Media Queries (`min-width` vs `max-width`)

Media query mengizinkan browser menerapkan blok CSS hanya bila kondisi layar terpenuhi. Bandingkan kedua pendekatan berikut:

- **Mobile-First (`min-width`) — Direkomendasikan**: Base CSS sederhana (1 kolom), lalu diperluas pada `640px`, `768px`, `1024px`, dan `1280px`. Perangkat mobile hanya memproses gaya dasar tanpa perlu membatalkan layout multi-kolom yang rumit.
- **Desktop-First (`max-width`)**: Base CSS kompleks (4 kolom, sidebar, lebar besar), lalu di layar kecil harus membongkar ulang satu per satu aturan tersebut.

```css
/* Base: Mobile (< 640px) */
.feature-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

/* Tablet Kecil (>= 640px) */
@media (min-width: 640px) {
  .feature-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 1.25rem;
  }
}

/* Desktop (>= 1024px) */
@media (min-width: 1024px) {
  .feature-grid {
    grid-template-columns: repeat(4, 1fr);
    gap: 1.5rem;
  }
}
```

### 3. Fluid Typography & Spacing dengan `clamp()`

Daripada mengubah `font-size` berkali-kali di tiga media query berbeda, fungsi `clamp(minimum, preferred, maksimum)` menghitung ukuran secara proporsional di antara batas bawah dan batas atas:

```css
.hero-heading {
  /* Minimal 1.875rem (30px), tumbuh mengikuti layar, maksimal 3.25rem (52px) */
  font-size: clamp(1.875rem, 3.5vw + 0.85rem, 3.25rem);
  line-height: 1.15;
}

.section-block {
  padding-block: clamp(2.5rem, 6vw, 5.5rem);
}
```

Selalu gabungkan `vw` dengan `rem` pada parameter tengah (`3.5vw + 0.85rem`) agar teks tetap membesar ketika pengguna memperbesar zoom browser (`Ctrl +`).

### 4. Ergonomi Layar Sentuh & Preferensi Pengguna

Responsif bukan sekadar memadatkan kotak ke layar kecil, melainkan menyesuaikan cara interaksi manusia:

- **Touch Target**: Jari manusia membutuhkan area ketuk minimal **`44px × 44px`** agar tidak salah pencet tombol di sebelahnya.
- **Lebar Baca Ideal**: Batasi paragraf teks dengan `max-width: 65ch` agar baris kalimat di monitor besar tidak terlalu melelahkan mata.

## Contoh Implementasi Lengkap

Berikut contoh Hero + Katalog Responsif Mobile-First yang memadukan `<meta name="viewport">`, `clamp()`, tombol ramah sentuh, dan transisi grid:

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Studio Ruang — Furnitur Modular</title>
  <link rel="stylesheet" href="./styles.css" />
</head>
<body>
  <section class="hero">
    <div class="container hero-layout">
      <div class="hero-text">
        <h1>Furnitur Modular untuk Ruang Kerja Modern</h1>
        <p>Dirancang presisi agar nyaman di kamar mungil maupun studio kreatif terbuka.</p>
        <div class="cta-group">
          <a href="#koleksi" class="btn-primary">Jelajahi Koleksi</a>
          <a href="#konsultasi" class="btn-outline">Konsultasi Ukuran</a>
        </div>
      </div>
      <div class="hero-visual">
        <img src="./meja-kerja.jpg" alt="Meja kerja kayu minimalis dengan lampu baca hangat" />
      </div>
    </div>
  </section>
</body>
</html>
```

```css
*, *::before, *::after { box-sizing: border-box; }
body { margin: 0; font-family: system-ui, sans-serif; color: #0f172a; }
img { max-width: 100%; height: auto; display: block; border-radius: 16px; }

.container {
  width: 100%;
  max-width: 1160px;
  margin-inline: auto;
  padding-inline: 1rem;
}

.hero { padding-block: clamp(2.5rem, 6vw, 5rem); }
.hero-layout { display: grid; grid-template-columns: 1fr; gap: 2rem; }
.hero-text h1 { font-size: clamp(1.85rem, 3.5vw + 0.9rem, 3.25rem); line-height: 1.15; margin: 0 0 1rem; }
.hero-text p { max-width: 58ch; line-height: 1.65; margin: 0 0 1.5rem; color: #475569; }

.cta-group { display: flex; flex-direction: column; gap: 0.75rem; }
.cta-group a {
  min-height: 46px;
  padding-inline: 1.25rem;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 10px;
  text-decoration: none;
  font-weight: 600;
}
.btn-primary { background: #0f172a; color: #ffffff; }
.btn-outline { border: 1px solid #cbd5e1; color: #0f172a; }

@media (min-width: 768px) {
  .container { padding-inline: 1.5rem; }
  .cta-group { flex-direction: row; }
}

@media (min-width: 1024px) {
  .hero-layout { grid-template-columns: 1.1fr 0.9fr; align-items: center; gap: 3rem; }
}
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

| Kesalahan Umum | Gejala yang Muncul | Solusi yang Benar |
| --- | --- | --- |
| Lupa memasang `<meta name="viewport">` | Tampilan di ponsel tampak miniatur desktop dan `@media` tidak akurat | Selalu pasang `<meta name="viewport" content="width=device-width, initial-scale=1.0">` |
| Menulis `width: 1200px` atau `min-width: 500px` pada blok | Muncul scrollbar horizontal di seluruh layar ponsel | Ganti menjadi `width: 100%; max-width: 1200px;` |
| Menulis urutan `@media (min-width)` terbalik (1024px di atas 640px) | Aturan `640px` di bawah menimpa aturan `1024px` di layar desktop | Urutkan `min-width` selalu **naik** dari angka kecil ke besar (`640 → 768 → 1024 → 1280`) |
| Memakai `100vw` pada elemen saat halaman punya scrollbar vertikal | `100vw` ikut menghitung lebar scrollbar Windows (`~15px`), memicu geser kanan | Gunakan `width: 100%` sebagai gantinya |
| Menutup masalah overflow dengan `body { overflow-x: hidden; }` | Konten di kanan benar-benar terpotong dan `position: sticky` bisa rusak | Cari elemen pelanggar lebar asli di DevTools lalu perbaiki ukurannya |

## Checklist Pemahaman

- [ ] Saya memahami mengapa `<meta name="viewport">` wajib ada agar ukuran piksel CSS sesuai lebar layar perangkat
- [ ] Saya dapat menyusun CSS dengan pola *Mobile-First* menggunakan urutan `@media (min-width: ...)` dari kecil ke besar
- [ ] Saya tahu perbedaan penggunaan unit `rem`, `%`, `vw`, `ch`, dan fungsi `clamp()` untuk elemen responsif
- [ ] Saya mampu menemukan dan memperbaiki elemen penyebab *horizontal overflow* tanpa mengandalkan `overflow-x: hidden` di `body`
- [ ] Saya rutin menguji halaman pada minimal 3 ukuran viewport (`375px`, `768px`, dan `1280px`) di Chrome DevTools

---

[← Kembali ke Daftar Lessons](../README.md)
