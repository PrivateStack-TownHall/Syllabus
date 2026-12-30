# Cheatsheet — Checklist Desain & Optimisasi Landing Page

Panduan end-to-end merancang, membangun, mengoptimalkan performa, mengaudit Lighthouse, hingga mendeploy Landing Page berkonversi tinggi.

---

## 1. Peta Anatomi 7 Section Landing Page Berkonversi Tinggi

| Urutan | Nama Section | Tujuan Konversi Utama | Komponen Kunci yang Harus Ada |
| :---: | --- | --- | --- |
| **1** | **Sticky Navbar** | Navigasi cepat & tombol konversi selalu terjangkau | Logo brand, 3–4 anchor link utama, 1 tombol Primary CTA |
| **2** | **Hero (Above the Fold)** | Menjawab *Apa, Untuk Siapa, & Manfaat Utama* dalam 3 detik | Eyebrow badge, Headline `<h1>`, subjudul ringkas, Primary + Secondary CTA, foto/visual kuat |
| **3** | **Value Propositions** | Menjelaskan 3–4 alasan produk ini unggul dibanding alternatif | Grid 3–4 kartu berikon dengan judul manfaat konkret |
| **4** | **Product / Menu Showcase** | Memperlihatkan wujud nyata produk, varian, dan kisaran harga | Grid kartu `4:3`, badge *"Best Seller"*, deskripsi rasa/fitur, harga jelas |
| **5** | **Pricing / Subscription** | Mengarahkan pilihan ke paket paling bernilai | 3 kartu tier dengan sorotan visual kuat pada paket tengah |
| **6** | **Social Proof & FAQ** | Membangun kepercayaan & menjawab keraguan sebelum membeli | 3 kartu testimoni pelanggan nyata + 5 pertanyaan `<details>` |
| **7** | **Final CTA & Footer** | Menangkap prospek yang belum siap beli lewat newsletter + info kredibel | Banner input email aksesibel + Footer 4 kolom & hak cipta |

---

## 2. Pola CSS Wajib untuk Single-Page Landing Page

### A. Smooth Anchor Scroll + Offset Sticky Header

```css
html {
  scroll-behavior: smooth;
}

/* Menghormati pengguna yang memilih mengurangi animasi gerak di OS mereka */
@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }
}

/* Mencegah judul section tertutup oleh Sticky Navbar saat anchor diklik */
section[id] {
  scroll-margin-top: 88px;
}
```

### B. Fluid Section Spacing & Container Konsisten

```css
.section {
  padding-block: clamp(3.5rem, 6vw, 5.5rem);
}

.section-alt {
  background-color: #ffffff; /* Selang-seling dengan permukaan utama #faf6f0 */
}

.container {
  width: 100%;
  max-width: 1140px;
  margin-inline: auto;
  padding-inline: 20px;
}
```

---

## 3. Panduan Optimisasi Gambar & Core Web Vitals

| Elemen Gambar | Ukuran File Target | Atribut HTML Wajib | Catatan Performa (LCP & CLS) |
| --- | --- | --- | --- |
| **Foto Hero Utama** | `< 180 KB` (`.webp` / `.jpg`) | `width="..." height="..." fetchpriority="high"` | **JANGAN** beri `loading="lazy"` pada gambar Hero! |
| **Foto Kartu Produk** | `< 100 KB` per foto | `width="..." height="..." loading="lazy"` | Kombinasikan dengan CSS `aspect-ratio: 4 / 3; object-fit: cover` |
| **Foto Avatar Kecil** | `< 25 KB` (`96px × 96px`) | `width="48" height="48" loading="lazy"` | Jangan memuat foto `2000px` hanya untuk lingkaran `48px`! |
| **Ikon & Logo** | `< 5 KB` (`.svg`) | `aria-hidden="true"` (jika dekoratif) | Tajam sempurna di layar Retina pada ukuran berapa pun |

---

## 4. Penyebab Umum Skor Lighthouse Turun & Cara Memperbaikinya

| Kategori Lighthouse | Masalah yang Sering Muncul | Cara Memperbaiki Cepat |
| --- | --- | --- |
| **Performance** | *Properly size images* / *Serve images in next-gen formats* | Perkecil dimensi piksel gambar sesuai ukuran tampilnya & konversi ke `.webp` |
| **Performance** | *Cumulative Layout Shift (CLS)* tinggi | Selalu tulis atribut `width` dan `height` (atau CSS `aspect-ratio`) pada semua `<img>` |
| **Accessibility** | *Background and foreground colors do not have sufficient contrast* | Gelapkan warna tombol/teks hingga rasio di DevTools Color Picker `>= 4.5:1` |
| **Accessibility** | *Heading elements are not in a sequentially-descending order* | Jangan melompat dari `<h1>` langsung ke `<h3>`; urutkan `<h1>` → `<h2>` → `<h3>` |
| **Accessibility** | *Links / buttons do not have an accessible name* | Tambahkan `aria-label="..."` pada tombol hamburger atau link ikon media sosial |
| **SEO** | *Document does not have a meta description* | Tambahkan `<meta name="description" content="...">` unik di dalam `<head>` |

---

## 5. Pola Copy-Paste Metadata SEO, Open Graph & FAQ `<details>`

```html
<!-- Boilerplate Metadata SEO & Social Share Preview untuk Landing Page -->
<meta
  name="description"
  content="Pesan biji kopi Arabika single origin Nusantara segar sangrai mingguan langsung dari KopiNusa."
/>
<meta property="og:title" content="KopiNusa Specialty Coffee — Segar Sangrai Mingguan" />
<meta property="og:description" content="100% Arabika Gayo, Toraja, Kintamani & Flores dikirim dalam 48 jam setelah sangrai." />
<meta property="og:type" content="website" />
<meta property="og:image" content="./images/og-preview.jpg" />
<link rel="icon" type="image/svg+xml" href="./images/favicon.svg" />
```

```css
/* Pola Accordion FAQ Murni HTML5 <details> + <summary> Tanpa JS */
.faq-item {
  border: 1px solid #e5dccf;
  border-radius: 14px;
  background-color: #ffffff;
  padding-inline: 20px;
}

.faq-item summary {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-block: 16px;
  font-weight: 700;
  cursor: pointer;
  list-style: none;
}

.faq-item summary::-webkit-details-marker { display: none; }
.faq-item summary::after { content: "+"; font-size: 1.25rem; }
.faq-item[open] summary::after { content: "−"; }
```

---

## 6. Checklist Pra-Deploy Statis & Tips DevTools (Vercel / Netlify / GitHub Pages)

1. **File Utama Bernama `index.html`** (huruf kecil semua) di akar folder yang di-deploy.
2. **Seluruh Path Relatif & Huruf Kecil**: gunakan `./css/styles.css` dan `./images/kopi-gayo.jpg`. Ingat bahwa Windows tidak membedakan `Kopi.JPG` vs `kopi.jpg`, tetapi server hosting Linux akan menghasilkan **`404 Not Found`** jika besar-kecil hurufnya meleset!
3. **Nol Teks Dummy**: ganti seluruh kalimat *"Lorem ipsum dolor sit amet"* dengan copywriting berbahasa Indonesia yang sesuai konteks produk sehingga portofoliomu tampak nyata dan profesional.
4. **Simulasi Jaringan Seluler di DevTools**: Buka tab **Network** → ubah dropdown *No throttling* menjadi **Fast 4G**, centang **Disable cache**, lalu muat ulang halaman untuk merasakan langsung kecepatan buka pengunjung ponsel sesungguhnya.
5. **Jalankan Lighthouse di Jendela Incognito**: Ekstensi browser sering menyuntikkan script tambahan yang menurunkan skor Performance; selalu jalankan audit Lighthouse di mode Penyamaran (*Incognito*) terhadap URL Live hasil deploy.

---

[← Kembali ke Daftar Resource](./README.md)
