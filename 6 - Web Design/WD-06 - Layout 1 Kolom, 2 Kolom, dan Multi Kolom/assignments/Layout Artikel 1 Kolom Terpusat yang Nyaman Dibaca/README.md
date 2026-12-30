# Assignment 1 - Layout Artikel 1 Kolom Terpusat yang Nyaman Dibaca

## Gambaran Tugas

Layout **1 Kolom Terpusat** (*Centered Single-Column Layout*) adalah pola desain paling abadi untuk halaman yang menuntut fokus tinggi tanpa gangguan, seperti publikasi artikel di *Medium* atau *Substack*, halaman studi kasus portofolio, maupun halaman kebijakan produk.

Pada tugas ini kamu akan membangun halaman baca artikel teknologi lengkap dalam wadah terpusat `max-width: 720px` dengan ritme jarak vertikal yang lega, gambar sampul proporsional penuh selebar container, kotak sorotan (*callout box*), deretan *topic tags* ber-`display: inline-block`, serta kartu profil penulis di bagian penutup.

## Prasyarat & Struktur Folder

Siapkan 1 foto sampul artikel dan 1 foto avatar penulis di dalam folder `images/`:

```txt
assignment-1-layout-1-kolom/
├── index.html
├── css/
│   └── styles.css
└── images/
    ├── cover-artikel.jpg
    └── penulis.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Container Terpusat `720px`**: Di `css/styles.css`, pasang reset `box-sizing: border-box`, atur `img { max-width: 100%; height: auto; display: block; }`, lalu buat class `.article-container` dengan `width: 100%; max-width: 720px; margin-inline: auto; padding-inline: 20px;`.
2. **Langkah 2 — Bangun Topbar Minimalis & Header Artikel**: Di `index.html`, buat `<header class="topbar">` sederhana berisi nama publikasi dan tombol kembali ke beranda, diikuti `<header class="article-header">` di dalam `<main class="article-container">` yang memuat tag topik (`display: inline-block`), judul `<h1>`, subjudul ringkas, serta tanggal rilis `<time>`.
3. **Langkah 3 — Sisipkan Gambar Utama Selebar Container**: Tambahkan `<figure class="hero-figure">` berisi gambar sampul dengan `border-radius: 16px`, `aspect-ratio: 16 / 9`, `object-fit: cover`, serta keterangan gambar `<figcaption>`.
4. **Langkah 4 — Susun Isi Artikel & Callout Box**: Tulis minimal **4 paragraf isi** yang dibagi ke dalam sub-judul `<h2>`, lalu sisipkan **1 Callout Box** (kotak catatan penting berlatar lembut dan `border-left: 4px solid`) di tengah pembahasan.
5. **Langkah 5 — Tambahkan Deretan Tag & Kartu Footer Penulis**: Di akhir `<article>`, tampilkan 3–4 pill tag topik menggunakan `display: inline-block` (atau flex) serta `<footer class="author-card">` berisi foto avatar penulis, nama, bio singkat, dan tautan profilnya.

## Spesifikasi Elemen & Panduan Kode

| Bagian Halaman | Selector / Elemen | Properti Layout Utama |
| --- | --- | --- |
| Container Baca | `.article-container` | `width: 100%; max-width: 720px; margin-inline: auto; padding-inline: 20px` |
| Tag Topik | `.topic-tag` | `display: inline-block; padding: 4px 12px; border-radius: 9999px` |
| Gambar Utama | `.hero-figure img` | `width: 100%; aspect-ratio: 16 / 9; object-fit: cover; border-radius: 16px` |
| Callout Box | `.article-callout` | `padding: 20px 24px; border-left: 4px solid #2563eb; margin-block: 28px` |
| Kartu Penulis | `<footer class="author-card">` | Permukaan kartu terpisah di penutup artikel dengan border & padding `24px` |

**Contoh Kerangka Awal HTML & CSS:**

```html
<main class="article-container">
  <article>
    <header class="article-header">
      <span class="topic-tag">Web Architecture</span>
      <h1>Kekuatan Layout Satu Kolom untuk Fokus Membaca Maksimal</h1>
      <p class="subtitle">Mengapa publikasi digital terbaik menghilangkan distraksi di kiri dan kanan layar.</p>
      <p class="meta">Oleh <strong>Dimas Prakoso</strong> · <time datetime="2026-04-12">12 April 2026</time></p>
    </header>

    <figure class="hero-figure">
      <img src="./images/cover-artikel.jpg" alt="Meja kerja minimalis dengan layar menampilkan artikel bersih" />
      <figcaption>Ruang kosong di sisi kiri dan kanan membantu mata tetap fokus pada alur cerita.</figcaption>
    </figure>

    <p>Isi paragraf pertama dimulai di sini...</p>
  </article>
</main>
```

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

img {
  max-width: 100%;
  height: auto;
  display: block;
}

.article-container {
  width: 100%;
  max-width: 720px;
  margin-inline: auto;
  padding-inline: 20px;
  padding-block: 40px 72px;
}

.topic-tag {
  display: inline-block;
  padding: 4px 12px;
  border-radius: 9999px;
  background-color: #eff6ff;
  color: #1d4ed8;
  font-size: 0.8rem;
  font-weight: 700;
}
```

## Panduan Pengujian Mandiri

1. **Uji Pemusatan di Monitor Lebar (`1280px–1440px`)**: Buka halaman di jendela penuh; pastikan kolom artikel berada tepat di tengah secara simetris (`margin-inline: auto` bekerja) dengan ruang putih yang tenang di sisi kiri dan kanan.
2. **Uji Jarak Tepi di Layar Mobile (`375px`)**: Aktifkan Device Toolbar pada ukuran `375px`; pastikan teks dan gambar tidak menempel ke pinggir layar HP berkat `padding-inline: 20px`, serta tidak ada scrollbar horizontal.
3. **Inspeksi Perbedaan `block` vs `inline-block`**: Pastikan elemen `.topic-tag` hanya selebar teks di dalamnya (`inline-block`), sedangkan `.article-callout` membentang penuh selebar container (`block`).

## Checklist Pengumpulan

- [ ] Container utama memakai `width: 100%; max-width: 720px; margin-inline: auto; padding-inline: 20px`
- [ ] Memuat struktur lengkap: header artikel, `<figure>` gambar penuh lebar container, minimal 4 paragraf isi, 1 callout box, topic tags, dan footer kartu penulis
- [ ] Gambar memiliki `aspect-ratio` proporsional, `object-fit: cover`, dan atribut `alt` deskriptif
- [ ] Tetap terpusat rapi di layar desktop lebar dan tidak menempel ke tepi layar di mobile `375px`
- [ ] Nol horizontal overflow di seluruh lebar layar

---

[← Kembali ke Daftar Assignment](../README.md)
