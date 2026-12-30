# Cheatsheet — HTML5 Semantic Elements & Aksesibilitas

Panduan referensi lengkap pemilihan elemen HTML5 semantik, pembeda elemen *block* vs *inline*, aturan aksesibilitas formulir & navigasi keyboard, serta cara melakukan audit cepat di Chrome DevTools.

---

## 1. Peta Elemen Landmark & Struktur Halaman

| Elemen HTML5 | Peran ARIA Bawaan | Kapan Digunakan? | Catatan Penting |
| --- | --- | --- | --- |
| `<header>` | `banner` (jika di level `<body>`) | Kepala situs (logo, judul, menu) atau kepala `<article>` | Boleh ada lebih dari satu (mis. header halaman & header artikel) |
| `<nav>` | `navigation` | Kumpulan tautan navigasi utama, kategori, atau *breadcrumb* | Beri `aria-label="..."` unik bila ada > 1 `<nav>` di halaman |
| `<main>` | `main` | Konten inti unik dari halaman tersebut | **Wajib hanya 1 per halaman**; jangan taruh di dalam `<article>`/`<aside>` |
| `<section>` | `region` (bila punya nama/heading) | Pengelompokan konten bertema dalam satu bab halaman | Selalu sertakan heading (`<h2>`–`<h6>`) di dalamnya |
| `<article>` | `article` | Konten mandiri yang tetap utuh maknanya bila berdiri sendiri | Cocok untuk postingan blog, kartu berita, komentar, kartu produk |
| `<aside>` | `complementary` | Konten pendukung di luar alur utama (sidebar, bio penulis, iklan) | Jangan gunakan untuk konten inti yang wajib dibaca berurutan |
| `<footer>` | `contentinfo` (jika di level `<body>`) | Kaki halaman (hak cipta, kontak) atau catatan kaki `<article>` | Hindari menaruh navigasi utama situs hanya di dalam `<footer>` |

---

## 2. Pohon Keputusan Pemilihan Tag Pembungkus

```txt
Apakah konten ini berdiri sendiri (bisa disindikasikan ke RSS / kartu mandiri)?
 ├── YA  ──► Gunakan <article>
 └── TIDAK
      └── Apakah konten ini merupakan konten sampingan / pendukung (sidebar / baca juga)?
           ├── YA  ──► Gunakan <aside>
           └── TIDAK
                └── Apakah kelompok ini memiliki topik khusus beserta judul heading (<h2>/<h3>)?
                     ├── YA  ──► Gunakan <section>
                     └── TIDAK (murni untuk layout Flexbox/Grid/Container CSS) ──► Gunakan <div>
```

---

## 3. Elemen Semantik Teks, Media & Interaktif

| Elemen | Jenis Default | Fungsi Semantik |
| --- | --- | --- |
| `<figure>` + `<figcaption>` | Block | Membungkus gambar, ilustrasi, grafik, atau blok kode beserta teks keterangannya |
| `<blockquote cite="...">` | Block | Kutipan panjang dari narasumber atau publikasi lain |
| `<cite>` | Inline | Menyebutkan judul karya atau sumber kutipan |
| `<time datetime="...">` | Inline | Tanggal/jam yang dapat dipahami mesin (`2026-08-17` atau `2026-08-17T09:00`) |
| `<details>` + `<summary>` | Block | Panel akordeon buka-tutup bawaan browser (tanpa JavaScript) |
| `<address>` | Block | Informasi kontak penulis artikel atau pemilik situs (bukan sembarang alamat jalan) |
| `<mark>` | Inline | Menyorot kata kunci yang relevan (misalnya kata hasil pencarian) |
| `<code>` / `<pre>` | Inline / Block | Menampilkan potongan kode pemrograman sebaris (`<code>`) atau multi-baris (`<pre><code>`) |

### Perbandingan Karakteristik *Block-Level* vs *Inline*

| Karakteristik | Block-Level (`<div>`, `<p>`, `<h1>`–`<h6>`, `<section>`, `<ul>`) | Inline (`<span>`, `<a>`, `<strong>`, `<em>`, `<time>`, `<code>`) |
| --- | --- | --- |
| Baris Baru | Selalu memulai baris baru dari kiri ke kanan | Mengalir sebaris mengikuti teks di sekitarnya |
| Lebar Default | Mengisi `100%` lebar elemen induknya | Selebar isi konten teksnya saja |
| Ukuran & Ruang | Menghormati `width`, `height`, `margin`, dan `padding` keempat sisi | `width`/`height` diabaikan; `margin` vertikal tidak mendorong baris atas/bawah |

---

## 4. Pola Kode Aksesibilitas Siap Pakai (Copy-Paste)

### A. Skip to Main Content Link

```html
<!-- Letakkan tepat setelah tag pembuka <body> -->
<a href="#main-content" class="skip-link">Lewati ke konten utama</a>
<!-- ... header ... -->
<main id="main-content">...</main>
```

```css
.skip-link {
  position: absolute;
  top: -999px;
  left: 16px;
  background: #0f172a;
  color: #ffffff;
  padding: 10px 16px;
  border-radius: 0 0 8px 8px;
  font-weight: 600;
  z-index: 1000;
}

.skip-link:focus {
  top: 0;
}
```

### B. Formulir dengan Pasangan `<label>` Eksplisit

```html
<form action="#" method="post">
  <div class="field">
    <label for="user-email">Alamat Email</label>
    <input
      type="email"
      id="user-email"
      name="email"
      aria-describedby="email-hint"
      required
    />
    <small id="email-hint">Kami tidak akan membagikan email Anda ke pihak ketiga.</small>
  </div>
  <button type="submit">Berlangganan</button>
</form>
```

### C. Tombol Ikon & Tautan Deskriptif

```html
<!-- Tombol aksi tanpa teks terlihat WAJIB memakai aria-label -->
<button type="button" aria-label="Tutup jendela pengumuman">✕</button>

<!-- Tautan eksternal dengan konteks jelas (hindari teks "Klik di sini") -->
<a href="./studi-kasus-toko.html">Baca studi kasus desain TokoBuku</a>
```

---

## 5. Aturan Emas Aksesibilitas & SEO

1. **Satu `<h1>` & Urutan Ketat**: Pastikan setiap halaman memiliki tepat 1 `<h1>`, diikuti `<h2>`, lalu `<h3>` tanpa melompati level.
2. **Jangan Matikan Outline Fokus Tanpa Pengganti**: Hindari menulis `outline: none;` pada `a:focus` atau `button:focus` kecuali kamu menggantinya dengan gaya `:focus-visible` yang sama-sama kontras.
3. **Gambar Dekoratif vs Informatif**:
   - Gambar konten penting → tulis `alt="Penjelasan isi gambar"`.
   - Gambar murni ornamen dekoratif → tulis `alt=""` (kosong, tapi atribut `alt` tetap ada) agar dilewati oleh *screen reader*.

---

## 6. Tips Audit Semantik & Aksesibilitas di Chrome DevTools

- **Melihat Accessibility Tree**: Buka DevTools (`F12`) → tab **Elements** → buka sub-panel **Accessibility** di sisi kanan → centang **Enable full-page accessibility tree** untuk melihat halaman persis seperti yang dibaca oleh *screen reader*.
- **Uji Keyboard Murni**: Letakkan mouse, lalu tekan `Tab` (maju), `Shift + Tab` (mundur), `Enter` (klik link/tombol), dan `Space` (tekan tombol / buka `<summary>`). Semua fitur halaman wajib tetap bisa diakses.
- **Audit Lighthouse**: Jalankan tab **Lighthouse** → pilih kategori **Accessibility** & **SEO** di jendela *Incognito* untuk mendeteksi gambar tanpa `alt`, input tanpa `<label>`, atau urutan heading yang terputus.

---

[← Kembali ke Daftar Resource](./README.md)
