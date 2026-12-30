# Assignment 1 - Wireframe Design Token dan Hero Section KopiNusa

## Gambaran Tugas

Selamat datang di studi kasus proyek utuh pertama: **KopiNusa Specialty Coffee — Landing Page**! Keempat tugas pada modul `WD-11` ini bersifat **kumulatif dan berkesinambungan**: kamu akan membangun satu repositori/folder proyek yang terus bertumbuh dari fondasi atas (*above the fold*) pada Tugas 1 hingga menjadi satu landing page penuh yang terpublikasi online pada Tugas 4.

Pada tahap pertama ini, kamu akan merancang sketsa kerangka section (*wireframe*), menetapkan **Brand Design Tokens** bertema kopi spesialti Nusantara yang hangat, serta membangun **Sticky Navbar** dan **Hero Section** yang memikat dalam 3 detik pertama.

## Prasyarat & Struktur Folder

Buat satu folder proyek utama `kopinusa-landing/` yang akan terus kamu kembangkan hingga Assignment 4:

```txt
kopinusa-landing/
├── index.html
├── wireframe-notes.md
├── css/
│   └── styles.css
└── images/
    └── hero-kopinusa.jpg
```

*(Apabila kamu memilih menggunakan Tailwind CSS sebagai pengganti Vanilla CSS, tuliskan konfigurasi token warna & font KopiNusa di blok `tailwind.config` secara rapi dan konsisten di seluruh tugas).*

## Langkah Pengerjaan

1. **Langkah 1 — Dokumentasikan Rencana Wireframe & Brand di `wireframe-notes.md`**: Catat secara ringkas urutan 7 section halaman KopiNusa, pasangan Google Fonts yang kamu pilih (misalnya *Serif Display* + *Clean Sans*), serta pembagian palet warna 60-30-10 beserta rasio kontrasnya.
2. **Langkah 2 — Definisikan Design Tokens KopiNusa di `:root`**: Di `css/styles.css`, pasang reset `box-sizing: border-box`, `scroll-behavior: smooth`, `section[id] { scroll-margin-top: 88px; }`, serta variabel token warna hangat (`--coffee-900`, `--coffee-700`, `--cream-50`, `--cream-200`, `--amber-600`, `--surface`), skala spacing, radius sudut, dan bayangan kartu.
3. **Langkah 3 — Bangun Sticky Navbar Responsif**: Di `index.html`, buat `<header class="site-header">` ber-`position: sticky; top: 0; z-index: 40;`. Muat logo teks/ikon **KopiNusa**, 4 anchor link navigasi (`#keunggulan`, `#menu`, `#langganan`, `#faq`), tombol CTA *"Pesan Sekarang"*, serta penanganan tampilan mobile yang rapi (menu toggle hamburger atau tata letak responsif bebas luber di `375px`).
4. **Langkah 4 — Bangun Split Hero Section yang Kuat**: Di dalam `<main>`, buat `<section class="hero">` yang berisi:
   - Badge pembuka (*"100% Biji Arabika Petani Lokal"* atau serupa).
   - Headline `<h1>` yang ekspresif dengan ukuran responsif `clamp()`.
   - Subjudul ringkas (`max-width: 55ch`) yang menjelaskan kesegaran sangrai & karakter rasa.
   - Grup 2 tombol aksi: **Primary CTA** (*"Pesan Biji Segar"*) dan **Secondary CTA** (*"Lihat Menu Unggulan"*).
   - Baris *quick trust metrics* kecil di bawah tombol (misalnya: *"4.9/5 dari 1.200+ Penyeduh • Sangrai Segar Mingguan • Kirim Seluruh Indonesia"*).
   - Visual foto kopi berkualitas tinggi (sudah dikompresi `< 200 KB`) dengan `alt` deskriptif dan sudut membulat estetis.
5. **Langkah 5 — Siapkan Kerangka Placeholder Section Berikutnya**: Buat kerangka `<section id="keunggulan">`, `<section id="menu">`, `<section id="langganan">`, dan `<section id="faq">` sementara agar keempat anchor link di Navbar sudah bisa langsung diuji meluncur ke targetnya.

## Spesifikasi Elemen & Panduan Kode

| Komponen | Elemen / Selector Kunci | Kriteria Desain & Teknis |
| --- | --- | --- |
| Dokumen & SEO Awal | `<html lang="id">`, `<title>`, `<meta name="description">` | Judul dan deskripsi spesifik merek **KopiNusa Specialty Coffee** |
| Design Tokens | `:root` (atau `tailwind.config`) | Palet hangat 60-30-10, skala font, radius, dan `scroll-margin-top` |
| Sticky Navbar | `<header>` + `<nav aria-label="Navigasi Utama">` | Logo + 4 anchor (`#keunggulan`, `#menu`, `#langganan`, `#faq`) + CTA |
| Hero Copy | `<h1>` (`clamp`), `<p>`, 2 tombol CTA (`min-height: 46px`) | Lulus tes 3 detik, kontras teks & tombol lolos WCAG AA (`>= 4.5:1`) |
| Hero Image | `<img src="./images/..." alt="..." width="..." height="...">` | Terkompresi `< 200 KB`, `object-fit: cover`, proporsional di semua layar |

**Contoh Kerangka Token & Hero Metrics:**

```html
<div class="hero-metrics">
  <div>
    <strong>12+ Origin</strong>
    <span>Gayo, Kintamani, Toraja, Flores</span>
  </div>
  <div>
    <strong>&lt; 48 Jam</strong>
    <span>Sangrai segar sebelum dikirim</span>
  </div>
  <div>
    <strong>4.9 / 5.0</strong>
    <span>Rating komunitas penyeduh</span>
  </div>
</div>
```

```css
.hero-metrics {
  display: flex;
  flex-wrap: wrap;
  gap: 24px;
  margin-top: 32px;
  padding-top: 24px;
  border-top: 1px solid var(--cream-200);
}

.hero-metrics strong {
  display: block;
  font-size: 1.15rem;
  color: var(--coffee-900);
}

.hero-metrics span {
  font-size: 0.85rem;
  color: var(--coffee-700);
}
```

## Panduan Pengujian Mandiri

1. **Cek Ukuran Gambar Hero di Tab Network**: Buka Chrome DevTools → tab **Network** → filter **Img** → refresh. Pastikan file `hero-kopinusa.jpg` (atau `.webp`) berukuran ringan (`< 200 KB`) dan langsung termuat cepat.
2. **Cek Kontras Tombol CTA Amber/Kopi**: Klik kanan tombol **Pesan Sekarang** → **Inspect** → cek rasio kontras di Color Picker DevTools. Pastikan nilainya `>= 4.5:1`.
3. **Uji Responsivitas Mobile `375px` & Desktop `1280px`**: Pastikan pada `375px` Navbar tidak meluber ke samping, tombol CTA mudah disentuh jari, serta kolom teks dan foto Hero menumpuk dengan rapi.

## Checklist Pengumpulan

- [ ] Menyertakan `wireframe-notes.md` berisi rencana struktur 7 section, font pairing, dan palet warna KopiNusa
- [ ] Token desain tema **KopiNusa** sudah didefinisikan terpusat di `:root` (atau `tailwind.config`)
- [ ] Sticky Navbar memiliki logo, 4 anchor menu (`#keunggulan`, `#menu`, `#langganan`, `#faq`), dan tombol CTA yang responsif di mobile & desktop
- [ ] Hero Section menampilkan headline `<h1>` proporsional (`clamp`), subjudul, 2 tombol CTA (*Primary* + *Secondary*), metrik singkat, dan foto kopi berkualitas `< 200 KB`
- [ ] Lolos pengecekan kontras warna WCAG AA dan nol horizontal scroll di `375px`

---

[← Kembali ke Daftar Assignment](../README.md)
