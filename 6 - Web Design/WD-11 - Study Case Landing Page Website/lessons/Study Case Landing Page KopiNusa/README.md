# Study Case: Landing Page KopiNusa Specialty Coffee

## Tujuan Pembelajaran

- Mampu merancang dan membangun **1 halaman Landing Page** utuh bertema **KopiNusa Specialty Coffee** dari tahap perencanaan wireframe dan token desain hingga publikasi (*live deployment*).
- Mampu menyusun alur cerita konversi (*conversion storytelling*) melalui 7 section standar industri: Sticky Navbar, Hero Section, Keunggulan Produk, Katalog Menu Unggulan, Paket Langganan, Testimoni + FAQ, serta Form Newsletter & Footer.
- Mampu mengoptimalkan performa aset gambar, kenyamanan anchor scroll, responsivitas lintas perangkat (`375px`, `768px`, `1280px`), dan skor audit **Chrome Lighthouse**.

## Gambaran & Alur Konsep

Berbeda dengan website informasi umum yang memiliki puluhan menu bercabang, sebuah **Landing Page** dirancang dengan **satu fokus tujuan konversi yang tajam**—pada studi kasus **KopiNusa Specialty Coffee**, tujuannya adalah mengajak pecinta kopi memesan varian biji Nusantara pilihan atau mendaftar paket langganan bulanan.

```mermaid
flowchart TD
    NAV["1. Sticky Navbar — Logo KopiNusa + 4 Anchor Links + Primary CTA"] --> HERO["2. Hero Section — Value Proposition 3 Detik + Foto Kopi + Dual CTA"]
    HERO --> VAL["3. Keunggulan — 4 Nilai Utama Biji Single Origin Nusantara"]
    VAL --> MENU["4. Menu Unggulan — Grid 6 Produk + Tasting Notes + Badge Best Seller"]
    MENU --> SUBS["5. Paket Langganan — 3 Tier Pricing (Sorot Paket Enthusiast)"]
    SUBS --> PROOF["6. Social Proof & FAQ — 3 Testimoni Pelanggan + 5 Pertanyaan Details"]
    PROOF --> FOOT["7. Final CTA Newsletter + Footer 4 Kolom"]
```

Setiap section di atas menjawab keraguan pengunjung secara berurutan: mulai dari menarik perhatian awal (*Hero*), menjelaskan alasan kualitas (*Keunggulan*), memperlihatkan produk nyata (*Menu*), menawarkan kemudahan rutin (*Paket Langganan*), membuktikan kepuasan pelanggan & menjawab keberatan (*Testimoni & FAQ*), hingga menutup dengan ajakan aksi (*Newsletter & CTA*).

## Pembahasan Materi Inti

### 1. Perencanaan Wireframe & Sistem Token Brand *Earthy/Warm*

Sebelum menulis satu baris HTML, tentukan terlebih dahulu **sketsa blok (wireframe)** dan **identitas visual brand**. Untuk merek kopi spesialti seperti **KopiNusa**, palet warna hangat (*warm earthy palette*) yang memadukan cokelat espresso pekat, krem susu hangat, dan aksen amber keemasan membangun suasana autentik sekaligus menjaga kontras baca tinggi:

| Peran Token (60-30-10) | Nama Variabel CSS | Kode Warna | Pemakaian pada Halaman KopiNusa |
| --- | --- | --- | --- |
| 60% Permukaan Dominan | `--cream-50` / `--surface` | `#faf6f0` / `#ffffff` | Latar halaman hangat & permukaan kartu bersih |
| 30% Struktur & Tipografi | `--coffee-900` / `--coffee-700` | `#2c1810` / `#5c3a21` | Heading, teks utama, dan latar footer gelap elegan |
| 10% Aksen CTA Utama | `--amber-600` / `--amber-700` | `#d97706` / `#b45309` | Tombol *"Pesan Sekarang"*, badge *"Best Seller"*, border paket populer |

> **Pilih Satu Pendekatan Styling Secara Konsisten**: Kamu bebas membangun proyek KopiNusa menggunakan **Vanilla CSS + Custom Properties** *atau* **Tailwind CSS** (dengan kustomisasi warna tema KopiNusa)—namun jangan mencampur keduanya.

### 2. Anatomi *Above the Fold*, Konsistensi CTA, dan Smooth Anchor Scroll

Area **Above the Fold** (bagian Hero yang langsung terlihat sebelum layar digulir) wajib lulus **Tes 3 Detik**: pengunjung baru harus seketika paham *apa yang ditawarkan KopiNusa*, *mengapa kopi ini istimewa*, dan *tombol mana yang harus diklik*.

Saat menghubungkan link navigasi ke section di halaman yang sama (`href="#menu"`, `href="#langganan"`) pada halaman yang memiliki **Sticky Navbar**, tambahkan `scroll-margin-top` pada setiap `<section id="...">` agar judul section tidak tertutup oleh bar navigasi yang menempel di atas:

```css
html {
  scroll-behavior: smooth;
}

section[id] {
  scroll-margin-top: 88px; /* Sesuaikan dengan tinggi Sticky Navbar + ruang napas */
}
```

### 3. Optimisasi Gambar, Lazy Loading & Checklist Pra-Deploy

Penyebab nomor satu landing page lambat dimuat adalah foto produk beresolusi mentah `4000px` (`5–10 MB`) yang langsung dipasang ke HTML. Terapkan tiga disiplin performa gambar:
1. **Kompres & Ubah Format**: perkecil resolusi foto hero ke lebar `~1200px–1600px` dan foto kartu menu ke `~600px–800px` (format `.webp` atau `.jpg` terkompresi di bawah `200 KB` per file).
2. **Eager untuk Hero, Lazy untuk Bawah Layar**: biarkan gambar utama di Hero dimuat segera, tetapi tambahkan atribut `loading="lazy"` serta dimensi `width` dan `height` (atau `aspect-ratio`) pada ke-6 foto produk dan avatar testimoni di bawah layar untuk mencegah loncatan layout (*Cumulative Layout Shift*).
3. **Audit Lighthouse**: uji di Chrome DevTools untuk memastikan **Performance `>= 85`** dan **Accessibility `>= 95`** sebelum mempublikasikan URL live ke GitHub Pages, Vercel, atau Netlify.

## Contoh Implementasi Lengkap

Berikut fondasi kode awal (`index.html` & `css/styles.css`) untuk Sticky Navbar + Split Hero Section **KopiNusa Specialty Coffee**:

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>KopiNusa Specialty Coffee — Biji Kopi Nusantara Segar Sangrai</title>
    <meta
      name="description"
      content="Nikmati kopi single origin Gayo, Toraja, dan Flores yang disangrai segar setiap minggu langsung dari petani Nusantara."
    />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap"
      rel="stylesheet"
    />
    <link rel="stylesheet" href="./css/styles.css" />
  </head>
  <body id="top">
    <header class="site-header">
      <nav class="navbar container" aria-label="Navigasi Utama">
        <a href="#top" class="brand">Kopi<span>Nusa</span></a>
        <ul class="nav-links">
          <li><a href="#keunggulan">Keunggulan</a></li>
          <li><a href="#menu">Menu Unggulan</a></li>
          <li><a href="#langganan">Langganan</a></li>
          <li><a href="#faq">FAQ</a></li>
        </ul>
        <a href="#langganan" class="btn btn-primary">Pesan Sekarang</a>
      </nav>
    </header>

    <main>
      <section class="hero">
        <div class="container hero-grid">
          <div class="hero-copy">
            <span class="eyebrow">100% Arabika Single Origin Indonesia</span>
            <h1>Aroma Segar Pegunungan Nusantara di Setiap Seduhan Pagi</h1>
            <p>
              Disangrai dalam batch kecil maksimal 48 jam sebelum dikirim ke rumahmu, menjaga karakter rasa alami petani lokal dari Aceh Gayo hingga Flores Bajawa.
            </p>
            <div class="hero-actions">
              <a href="#menu" class="btn btn-primary">Jelajahi Menu Kopi</a>
              <a href="#langganan" class="btn btn-secondary">Lihat Paket Rutin</a>
            </div>
          </div>
          <div class="hero-visual">
            <img
              src="./images/hero-kopinusa.jpg"
              alt="Seduhan pour over V60 KopiNusa dengan biji kopi sangrai segar di meja kayu"
              width="640"
              height="480"
            />
          </div>
        </div>
      </section>
    </main>
  </body>
</html>
```

```css
/* css/styles.css */
*,
*::before,
*::after {
  box-sizing: border-box;
}

:root {
  --coffee-900: #2c1810;
  --coffee-700: #5c3a21;
  --cream-50: #faf6f0;
  --cream-200: #efe5d8;
  --amber-600: #b45309; /* Kontras putih >= 4.5:1 */
  --amber-700: #92400e;
  --surface: #ffffff;
  --font-display: "Fraunces", Georgia, serif;
  --font-sans: "Plus Jakarta Sans", system-ui, sans-serif;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: var(--font-sans);
  background-color: var(--cream-50);
  color: var(--coffee-900);
  line-height: 1.65;
}

img {
  max-width: 100%;
  height: auto;
  display: block;
}

section[id] {
  scroll-margin-top: 88px;
}

.container {
  width: 100%;
  max-width: 1140px;
  margin-inline: auto;
  padding-inline: 20px;
}

.site-header {
  position: sticky;
  top: 0;
  z-index: 40;
  background-color: rgb(250 246 240 / 0.94);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--cream-200);
}

.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  min-height: 72px;
}

.nav-links {
  display: flex;
  gap: 24px;
  list-style: none;
  padding: 0;
  margin: 0;
}

.hero {
  padding-block: clamp(3rem, 6vw, 5.5rem);
}

.hero-grid {
  display: grid;
  grid-template-columns: 1fr;
  align-items: center;
  gap: 40px;
}

@media (min-width: 960px) {
  .hero-grid {
    grid-template-columns: 1.1fr 0.9fr;
  }
}

.hero h1 {
  font-family: var(--font-display);
  font-size: clamp(2rem, 4vw, 3.25rem);
  line-height: 1.15;
  margin: 12px 0 16px;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 28px;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 46px;
  padding: 12px 22px;
  border-radius: 12px;
  font-weight: 700;
  text-decoration: none;
}

.btn-primary {
  background-color: var(--amber-600);
  color: #ffffff;
}

.btn-primary:hover {
  background-color: var(--amber-700);
}

.btn-secondary {
  border: 2px solid var(--coffee-700);
  color: var(--coffee-900);
}

.hero-visual img {
  border-radius: 20px;
  aspect-ratio: 4 / 3;
  object-fit: cover;
}
```

## Kesalahan Umum & Solusinya

| Kesalahan Umum | Dampak pada Konversi & Performa | Solusi yang Benar |
| --- | --- | --- |
| Memasukkan foto kamera/Unsplash mentah berukuran `5–8 MB` per gambar | Halaman butuh belasan detik untuk terbuka di jaringan mobile | Kompres seluruh gambar ke `.webp` / `.jpg` `< 200 KB` dan pasang `loading="lazy"` di bawah Hero |
| Memakai warna tombol CTA kuning/amber muda dengan teks putih | Teks tombol silau dan gagal kontras WCAG AA (`< 4.5:1`) | Gunakan shade amber pekat (`#b45309`) untuk teks putih, atau gunakan teks cokelat gelap (`#2c1810`) di atas amber terang |
| Lupa memasang `scroll-margin-top` pada section ber-`id` | Saat klik menu `#menu` di Navbar, judul section tertutup oleh Sticky Header | Tambahkan `section[id] { scroll-margin-top: 88px; }` |
| Setiap section memakai warna tombol CTA yang berubah-ubah | Pengunjung bingung mengenali mana tombol aksi utama halaman | Jaga warna **Primary CTA** 100% konsisten dari Navbar, Hero, Menu, hingga Paket Langganan |

## Checklist Pemahaman

- [ ] Saya memahami urutan 7 section landing page berkonversi tinggi dan fungsi psikologis masing-masing section
- [ ] Saya dapat menyusun sistem token warna dan pasangan tipografi yang selaras dengan karakter brand **KopiNusa**
- [ ] Saya mampu menghubungkan navigasi anchor ke seluruh section halaman dengan `scroll-behavior: smooth` dan `scroll-margin-top`
- [ ] Saya mampu mengoptimalkan ukuran aset gambar, rasio aspek, dan `loading="lazy"`
- [ ] Saya mampu mendeploy website statis dan mengevaluasi hasil akhirnya menggunakan Chrome Lighthouse

---

[← Kembali ke Daftar Lessons](../README.md)
