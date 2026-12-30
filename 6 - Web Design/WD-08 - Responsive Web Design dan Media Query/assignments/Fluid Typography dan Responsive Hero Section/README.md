# Assignment 3 - Fluid Typography dan Responsive Hero Section

## Gambaran Tugas

Salah satu tantangan terbesar pada desain responsif adalah membuat **Hero Section** (area pembuka halaman pertama) terlihat berani dan proporsional baik di layar ponsel `375px` maupun di monitor lebar `1440px`–`2560px`. Jika ukuran judul `<h1>` dipatok kaku `48px`, teks akan pecah terpotong di ponsel; sebaliknya jika dipatok `28px`, judul tampak terlalu kerdil di monitor desktop.

Pada tugas ini kamu akan merancang **Split-Screen Hero Section** (kolom teks & CTA di kiri, visual/ilustrasi produk di kanan) menggunakan fungsi CSS modern **`clamp(min, preferred, max)`** untuk menciptakan *fluid typography* dan *fluid spacing* yang membesar serta mengecil secara mulus mengikuti lebar viewport.

## Prasyarat & Struktur Folder

Siapkan struktur folder tugas sebagai berikut:

```txt
assignment-3-fluid-hero-section/
├── index.html
├── css/
│   └── styles.css
└── assets/
    └── hero-illustration.png
```

Kamu juga dapat menyertakan bar navigasi ringkas di atas Hero agar konteks halaman terlihat utuh layaknya website produk modern.

## Langkah Pengerjaan

1. **Langkah 1 — Definisikan Skala `clamp()` di `:root`**: Buat CSS Custom Properties di `:root` untuk ukuran `<h1>` (`--step-h1`), subjudul/section `<h2>` (`--step-h2`), teks deskripsi (`--step-lead`), serta padding vertikal section (`--space-section`). Pastikan nilai *preferred* pada `clamp()` menggabungkan satuan `vw` dan `rem` (misalnya `4vw + 0.75rem`) agar fitur *browser zoom* aksesibilitas tetap berfungsi!
2. **Langkah 2 — Susun Markup Hero Split-Screen**: Di dalam `<section class="hero">`, buat `<div class="container hero-grid">` yang memuat 2 bagian: `.hero-copy` (eyebrow badge, `<h1>`, paragraf deskripsi, grup 2 tombol CTA Primary + Secondary, serta baris metrik kecil) dan `.hero-media` (gambar ilustrasi/mockup produk).
3. **Langkah 3 — Atur Tampilan Mobile (`< 1024px`)**: Susun `.hero-grid` menjadi 1 kolom vertikal. Buat grup tombol `.hero-actions` menumpuk vertikal (`flex-direction: column`) di ponsel sempit dengan tombol selebar penuh (`width: 100%; text-align: center;`) agar mudah dijangkau ibu jari.
4. **Langkah 4 — Atur Tampilan Desktop (`>= 1024px`)**: Melalui `@media (min-width: 1024px)`, ubah `.hero-grid` menjadi 2 kolom sejajar (`grid-template-columns: 1.1fr 0.9fr; align-items: center;`), serta ubah `.hero-actions` menjadi berjejer horizontal (`flex-direction: row`) dengan lebar tombol otomatis (`width: auto`).
5. **Langkah 5 — Tambahkan Section Pendamping untuk Uji `<h2>`**: Tambahkan satu section ringkas di bawah Hero yang menggunakan `<h2>` ber-`clamp()` dan padding vertikal `--space-section` untuk membuktikan transisi ukuran huruf dan ruang kosong bekerja harmonis di seluruh halaman.

## Spesifikasi Layout & Panduan Visual

| Elemen / Properti | Formula `clamp()` / Mobile (`375px`) | Perilaku di Desktop (`>= 1024px`) | Tujuan UX |
| --- | --- | --- | --- |
| Judul Utama (`<h1>`) | `clamp(2rem, 3.8vw + 1rem, 3.5rem)` | Membesar mulus hingga batas `3.5rem` (`56px`) | Tegas tanpa pecah baris berlebihan di HP |
| Subjudul Section (`<h2>`) | `clamp(1.5rem, 2.5vw + 0.75rem, 2.25rem)` | Membesar mulus hingga `2.25rem` (`36px`) | Hierarki judul jelas di semua layar |
| Padding Vertikal Section | `clamp(2.5rem, 6vw, 5.5rem)` | Ruang napas atas-bawah lebih lega di monitor besar | Proporsi ruang putih (*whitespace*) seimbang |
| Layout `.hero-grid` | `1fr` (vertikal) | `1.1fr 0.9fr`, `align-items: center` | Fokus baca jelas dari kiri ke kanan |
| Tombol CTA (`.btn`) | `width: 100%`, tinggi min `48px` | `width: auto`, `padding-inline: 1.5rem` | Ramah sentuhan jari di HP, proporsional di desktop |

Potongan kode CSS acuan untuk fluid typography dan tombol adaptif:

```css
:root {
  --font-h1: clamp(2rem, 3.8vw + 1rem, 3.5rem);
  --font-h2: clamp(1.5rem, 2.5vw + 0.75rem, 2.25rem);
  --font-lead: clamp(1rem, 0.8vw + 0.85rem, 1.2rem);
  --space-section: clamp(2.5rem, 6vw, 5.5rem);
}

.hero {
  padding-block: var(--space-section);
}

.hero-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 2.25rem;
}

.hero-title {
  font-size: var(--font-h1);
  line-height: 1.12;
  letter-spacing: -0.02em;
  max-width: 18ch;
}

.hero-lead {
  font-size: var(--font-lead);
  line-height: 1.65;
  max-width: 56ch;
}

.hero-actions {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.hero-actions .btn {
  width: 100%;
  min-height: 48px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

@media (min-width: 1024px) {
  .hero-grid {
    grid-template-columns: 1.1fr 0.9fr;
    align-items: center;
    gap: 3.5rem;
  }

  .hero-actions {
    flex-direction: row;
  }

  .hero-actions .btn {
    width: auto;
    padding-inline: 1.5rem;
  }
}
```

## Panduan Pengujian Mandiri

1. **Inspeksi Computed Font-Size di DevTools**: Buka tab *Computed* di Chrome DevTools pada elemen `<h1>`. Amati nilai `font-size` dalam piksel berubah secara kontinu saat lebar viewport digeser dari `375px` → `768px` → `1280px` → `1600px` (dan berhenti membesar setelah mencapai nilai maksimum `clamp()`).
2. **Uji Browser Zoom `200%`**: Tekan `Ctrl +` hingga zoom browser `200%`; pastikan ukuran huruf `<h1>` dan `<h2>` ikut membesar dengan lancar karena formula *preferred* menyertakan satuan `rem`.
3. **Audit Keyboard & Lighthouse**: Cek fokus `Tab` pada kedua tombol CTA serta jalankan Lighthouse untuk memastikan gambar Hero cepat dimuat dan kontras warna lulus standar WCAG AA.

## Checklist Pengumpulan

- [ ] Ukuran `<h1>`, `<h2>`, dan padding vertikal section menggunakan fungsi `clamp()` dengan nilai minimum, *preferred* (`vw + rem`), dan maksimum yang wajar
- [ ] Pada layar mobile, Hero tampil 1 kolom vertikal dengan kedua tombol CTA selebar penuh (`width: 100%`)
- [ ] Pada layar desktop (`>= 1024px`), Hero tampil 2 kolom sejajar dan tombol CTA menyesuaikan lebar konten (`width: auto`)
- [ ] Panjang baris paragraf dibatasi nyaman dibaca (misalnya `max-width: 55ch–65ch`) dan gambar tidak meluber di ukuran layar berapa pun
- [ ] Tampilan diuji mulus dari `375px`, `768px`, `1280px`, hingga layar lebar `1440px+`

---

[← Kembali ke Daftar Assignment](../README.md)
