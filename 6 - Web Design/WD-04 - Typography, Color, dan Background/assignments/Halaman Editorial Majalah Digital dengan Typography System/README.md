# Assignment 4 - Halaman Editorial Majalah Digital dengan Typography System

## Gambaran Tugas

Pada tugas puncak modul ini, kamu akan menggabungkan seluruh keahlian tipografi, teori warna **60-30-10**, kontras aksesibilitas, dan teknik lapisan background menjadi satu halaman **Feature Story Majalah Digital** yang utuh dan berkelas (seperti artikel mendalam di *National Geographic*, *Kinfolk*, atau *The Verge*).

Kamu akan mempraktikkan detail tipografi editorial klasik di web modern: *Full-bleed Hero Header* dengan gradient overlay, huruf awal besar (*Drop-Cap*) pada paragraf pembuka menggunakan `::first-letter`, kutipan sorotan (*Pull-Quote*) yang kontras, serta kotak *Key Takeaways* dengan harmoni warna yang lembut.

## Prasyarat & Struktur Folder

Siapkan foto sampul utama dan minimal 1 foto ilustrasi artikel di dalam folder `images/`:

```txt
assignment-4-majalah-editorial/
├── index.html
├── css/
│   └── styles.css
└── images/
    ├── cover-story.jpg
    └── article-figure.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Rancang Sistem Token Font & Warna 60-30-10**: Muat pasangan font editorial dari Google Fonts (sangat disarankan kombinasi *Serif Display* seperti `Playfair Display` atau `Fraunces` untuk judul/drop-cap + *Clean Sans-Serif* seperti `Plus Jakarta Sans` atau `Manrope` untuk teks bacaan). Simpan token font dan palet warna 60-30-10 di `:root`.
2. **Langkah 2 — Bangun Full-Bleed Hero Header**: Buat `<header class="story-hero">` selebar layar penuh dengan foto sampul, lapisan `linear-gradient` gelap, badge rubrik kategori, judul artikel `<h1>` yang dramatis, ringkasan dek (*deck/subtitle*), serta baris penulis dan tanggal `<time>`.
3. **Langkah 3 — Terapkan Drop-Cap pada Paragraf Pembuka**: Di dalam `<article class="story-body">`, targetkan huruf pertama paragraf pembuka (`.story-body > p:first-of-type::first-letter`) menggunakan `float: left`, ukuran huruf besar (`3.5rem–4rem`), `line-height: 0.9`, font serif display, dan warna aksen brand.
4. **Langkah 4 — Tambahkan Figure Bergambar & Pull-Quote**: Sisipkan satu `<figure>` lengkap dengan `<img>` dan `<figcaption>`, serta satu `<blockquote class="pull-quote">` dengan ukuran font lebih besar, aksen garis/latar warna 10%, dan informasi narasumber `<cite>`.
5. **Langkah 5 — Bangun Kotak Key Takeaways**: Di akhir atau tengah artikel, buat `<aside class="key-takeaways">` dengan latar warna sekunder/aksen lembut, border halus, judul ringkasan, dan 3–4 poin intisari artikel yang memiliki kontras WCAG AA (`>= 4.5:1`).

## Spesifikasi Elemen & Panduan Kode

| Komponen Editorial | Elemen / Selector Kunci | Teknik Tipografi & Warna |
| --- | --- | --- |
| Full-Bleed Hero | `<header class="story-hero">` | `background-size: cover` + dark gradient overlay + badge warna aksen 10% |
| Drop-Cap Pembuka | `.story-body > p:first-of-type::first-letter` | `float: left; font-size: 3.75rem; line-height: 0.88; padding-right: 10px` |
| Badan Artikel | `.story-body` | `max-width: 65ch`, `line-height: 1.75`, warna permukaan netral 60% |
| Pull-Quote | `<blockquote class="pull-quote">` | Font display `1.4rem`, `border-left: 4px solid var(--accent)` |
| Key Takeaways Box | `<aside class="key-takeaways">` | Permukaan kontras lembut, sudut membulat, poin `<ul>` berjarak lega |

**Contoh Pola CSS Drop-Cap & Key Takeaways:**

```css
.story-body {
  max-width: 65ch;
  margin: 56px auto;
  padding: 0 20px;
}

.story-body > p:first-of-type::first-letter {
  float: left;
  font-family: var(--font-display);
  font-size: 3.8rem;
  font-weight: 700;
  line-height: 0.88;
  padding-right: 12px;
  padding-top: 4px;
  color: var(--color-accent);
}

.pull-quote {
  margin: 36px 0;
  padding: 20px 24px;
  border-left: 4px solid var(--color-accent);
  background-color: var(--surface-tint);
  font-family: var(--font-display);
  font-size: 1.35rem;
  line-height: 1.45;
}

.key-takeaways {
  margin: 40px 0;
  padding: 24px 28px;
  background-color: #ffffff;
  border: 1px solid var(--border-subtle);
  border-radius: 16px;
}
```

## Panduan Pengujian Mandiri

1. **Periksa Kerapian Drop-Cap**: Uji tampilan paragraf pertama di Chrome pada lebar `1280px` dan `375px`; pastikan huruf besar pertama sejajar rapi dengan tinggi 3 baris teks di sebelahnya dan tidak menabrak baris di bawahnya.
2. **Audit Kontras & Semantik di Lighthouse**: Jalankan audit **Lighthouse Accessibility** di Chrome DevTools; pastikan skor mencapai **`>= 95`**, semua `<img>` memiliki `alt`, dan seluruh teks di atas hero maupun kotak *Key Takeaways* lolos rasio kontras WCAG AA.
3. **Evaluasi Proporsi 60-30-10**: Pastikan warna aksen hanya muncul secara strategis (pada badge kategori, drop-cap, border pull-quote, dan poin sorotan) sehingga halaman tetap tenang dan nyaman dibaca lama.

## Checklist Pengumpulan

- [ ] Memiliki Full-Bleed Hero Header dengan gambar lokal, gradient overlay, badge kategori, judul `<h1>`, dan metadata `<time>`
- [ ] Paragraf pembuka menerapkan efek *Drop-Cap* menggunakan pseudo-element `::first-letter`
- [ ] Memuat minimal 2 sub-bab `<h2>`, 1 `<figure>` + `<figcaption>`, 1 `<blockquote>` (*Pull-Quote*), dan 1 `<aside>` (*Key Takeaways*)
- [ ] Lebar kolom bacaan terjaga di kisaran `60ch–70ch` dengan pasangan Google Fonts yang serasi
- [ ] Mengikuti aturan warna 60-30-10 dan lolos standar kontras WCAG AA di seluruh bagian halaman

---

[← Kembali ke Daftar Assignment](../README.md)
