# Struktur HTML5 dan Semantic Elements

## Tujuan Pembelajaran

- Memahami mengapa **HTML5 Semantic Elements** sangat penting bagi aksesibilitas (*screen reader*), optimasi mesin pencari (SEO), dan kemudahan pemeliharaan kode tim.
- Mampu memetakan tata letak halaman web ke elemen landmark yang tepat (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`).
- Mampu membedakan kapan menggunakan `<section>` vs `<article>` vs `<div>`, serta `<button>` vs `<a href="...">`.
- Mampu menggunakan elemen semantik konten kaya seperti `<figure>`, `<figcaption>`, `<time>`, `<blockquote>`, dan `<details>` + `<summary>`.

## Gambaran & Alur Konsep

*Semantic* berarti **"memiliki makna"**. Sebelum HTML5 hadir, developer terpaksa menyusun seluruh halaman memakai `<div id="header">`, `<div class="nav">`, dan `<div class="article">` — kebiasaan yang sering disebut **Div Soup**. Bagi mata manusia yang melihat layar setelah diberi CSS, kotak-kotak tersebut mungkin tampak sama; namun bagi *screen reader* dan mesin perayap Google, kumpulan `<div>` hanyalah kotak kosong tanpa konteks.

```mermaid
flowchart TB
    BODY["body (Dokumen Halaman)"] --> HDR["header (Identitas Situs & nav Utama)"]
    BODY --> MAIN["main (Konten Inti Unik - Maksimal 1 per Halaman)"]
    BODY --> FTR["footer (Hak Cipta & Tautan Sekunder)"]
    MAIN --> ART["article (Konten Mandiri: Postingan / Kartu Berita)"]
    MAIN --> SEC["section (Kelompok Konten Bertema dengan Heading)"]
    MAIN --> ASD["aside (Konten Pendamping: Sidebar / Baca Juga)"]
    ART --> FIG["figure (img + figcaption)"]
```

Dengan memakai tag semantik, browser otomatis membangun **Accessibility Tree (Pohon Aksesibilitas)** sehingga pengguna tunanetra dapat langsung melompat ke landmark `<main>` atau `<nav>` menggunakan pintasan keyboard pembaca layar.

## Pembahasan Materi Inti

### 1. Landmark Utama Halaman Web

Landmark adalah penanda wilayah besar di dalam halaman:
- **`<header>`**: Kepala halaman (berisi logo, judul situs, atau bilah pencarian) atau kepala dari sebuah `<article>` (berisi judul tulisan dan nama penulis).
- **`<nav>`**: Blok navigasi penting. Tidak semua kumpulan link perlu `<nav>` — gunakan untuk navigasi utama, navigasi kategori, atau *breadcrumb*. Jika ada dua `<nav>` dalam satu halaman, beri atribut `aria-label` yang berbeda (mis. `<nav aria-label="Navigasi utama">`).
- **`<main>`**: Konten inti yang unik pada halaman tersebut. **Hanya boleh ada satu `<main>` aktif per halaman**, dan tidak boleh diletakkan di dalam `<header>`, `<article>`, `<aside>`, atau `<footer>`.
- **`<aside>`**: Informasi pendukung yang masih relevan namun terpisah dari alur bacaan utama, seperti *sidebar* profil penulis, daftar artikel populer, atau kotak iklan.
- **`<footer>`**: Kaki halaman atau kaki `<article>` yang memuat hak cipta, kontak singkat, atau tautan kebijakan privasi.

### 2. Memilih Antara `<article>`, `<section>`, dan `<div>`

Pemula sering bingung kapan memilih salah satu dari ketiganya. Gunakan uji pertanyaan sederhana berikut:

1. **Apakah blok konten ini tetap masuk akal bila dipotong lalu disebarkan sendiri di RSS feed atau media sosial?**
   → Gunakan **`<article>`** (contoh: satu tulisan blog, satu kartu berita, satu kartu produk, satu komentar pengguna).
2. **Apakah blok ini mengelompokkan suatu tema/bab khusus yang layak memiliki judul heading (`<h2>` / `<h3>`)?**
   → Gunakan **`<section>`** (contoh: seksi *Fitur Unggulan*, seksi *Testimoni*, seksi *Hubungi Kami*).
3. **Apakah pembungkus ini murni dibutuhkan hanya agar mudah diatur posisi/gayanya di CSS tanpa makna bab tersendiri?**
   → Gunakan **`<div>`** (contoh: `<div class="container">` atau `<div class="flex-row">`).

```html
<!-- Contoh kombinasi section, article, dan div yang tepat -->
<section aria-labelledby="judul-katalog">
  <div class="container">
    <h2 id="judul-katalog">Artikel Terbaru</h2>

    <article class="post-card">
      <h3>Memahami Pohon Aksesibilitas Browser</h3>
      <p>Bagaimana browser menerjemahkan HTML semantik bagi pembaca layar.</p>
    </article>
  </div>
</section>
```

### 3. Elemen Konten Kaya & Interaksi Native

HTML5 menyediakan tag khusus agar kita tidak perlu memalsukan komponen dengan `<div>`:
- **`<figure>` & `<figcaption>`**: Mengikat media visual (foto, diagram, potongan kode) dengan teks keterangannya secara semantik.
- **`<time datetime="2026-12-29">`**: Menampilkan tanggal ramah manusia di layar sekaligus format ISO terstandar di atribut `datetime` untuk mesin pencari.
- **`<details>` & `<summary>`**: Membuat komponen buka-tutup (*accordion* FAQ) yang langsung berfungsi dengan mouse maupun keyboard tanpa satu baris pun JavaScript.

### 4. Aturan Emas Elemen Interaktif: `<a href>` vs `<button>`

Jangan pernah menggunakan `<div onclick="...">` atau `<span>` untuk elemen yang dapat diklik!
- Gunakan **`<a href="...">`** apabila klik tersebut **membawa pengguna berpindah lokasi** (ke halaman lain, situs eksternal, atau melompat ke `#id` bagian halaman).
- Gunakan **`<button type="button">`** (atau `type="submit"` di dalam `<form>`) apabila klik tersebut **menjalankan aksi di halaman saat ini** (membuka dialog modal, mengganti tema gelap/terang, mengirim formulir).

Elemen `<button>` dan `<a href>` secara otomatis dapat difokuskan dengan tombol `Tab` dan diaktifkan dengan tombol `Enter` di keyboard.

## Contoh Implementasi Lengkap

Berikut struktur halaman artikel lengkap yang menerapkan landmark semantik, *skip link*, hierarki heading berurutan, dan formulir berlabel:

```html
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Arsitektur HTML5 Semantik — Jurnal Desain Web</title>
    <link rel="stylesheet" href="./style.css" />
  </head>
  <body>
    <a href="#main-content" class="skip-link">Lewati ke konten utama</a>

    <header class="site-header">
      <a href="./index.html" class="logo">JurnalWeb</a>
      <nav aria-label="Navigasi utama">
        <ul>
          <li><a href="./index.html">Beranda</a></li>
          <li><a href="#faq">FAQ</a></li>
          <li><a href="#newsletter">Berlangganan</a></li>
        </ul>
      </nav>
    </header>

    <main id="main-content">
      <article>
        <header>
          <h1>Membangun Antarmuka yang Ramah Pembaca Layar</h1>
          <p>Dipublikasikan pada <time datetime="2026-05-10">10 Mei 2026</time></p>
        </header>

        <figure>
          <img src="./images/semantic-tree.png" alt="Ilustrasi pemetaan tag header, main, aside, dan footer" />
          <figcaption>Pemetaan landmark HTML5 mempercepat navigasi pengguna keyboard.</figcaption>
        </figure>

        <section aria-labelledby="sub-manfaat">
          <h2 id="sub-manfaat">Manfaat Nyata di Proyek Produksi</h2>
          <p>Kode yang memakai tag bermakna jauh lebih cepat dipahami saat ditinjau bersama tim.</p>
        </section>

        <section id="faq" aria-labelledby="sub-faq">
          <h2 id="sub-faq">Pertanyaan Seputar Semantik</h2>
          <details>
            <summary>Apakah `<div>` dilarang sama sekali di HTML5?</summary>
            <p>Tidak dilarang. Gunakan `<div>` khusus untuk pembungkus tata letak visual ketika tidak ada tag semantik yang cocok.</p>
          </details>
        </section>
      </article>

      <aside id="newsletter" aria-label="Formulir buletin mingguan">
        <h2>Buletin Mingguan</h2>
        <form action="#" method="post">
          <label for="subscriber-email">Alamat Email</label>
          <input type="email" id="subscriber-email" name="email" required />
          <button type="submit">Daftar</button>
        </form>
      </aside>
    </main>

    <footer>
      <p>&copy; 2026 JurnalWeb. Seluruh hak cipta dilindungi.</p>
    </footer>
  </body>
</html>
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

| Kesalahan Umum | Mengapa Bermasalah? | Solusi Semantik yang Tepat |
| --- | --- | --- |
| Memilih `<h3>` atau `<h4>` langsung di bawah `<h1>` hanya karena ukuran hurufnya lebih kecil | Merusak kerangka dokumen bagi pembaca layar yang bernavigasi per level heading | Pilih tag berdasarkan urutan bab (`<h1>` → `<h2>` → `<h3>`), lalu atur besar kecil hurufnya lewat `font-size` di CSS |
| Menulis beberapa tag `<main>` dalam satu halaman | Pembaca layar bingung menentukan di mana konten utama dimulai | Pastikan hanya ada **1 `<main>`** yang tidak bersarang di dalam landmark lain |
| Membuat tombol dengan `<div class="btn">` | Tidak bisa difokuskan dengan tombol `Tab` maupun ditekan dengan `Enter`/`Space` | Gunakan `<button type="button" class="btn">` |
| Mengandalkan `placeholder="Masukkan email"` tanpa tag `<label>` | Saat pengguna mulai mengetik, petunjuk hilang dan *screen reader* kehilangan label resmi input | Selalu pasangkan `<label for="id-input">` dengan `<input id="id-input">` |
| Membungkus setiap paragraf dengan `<section>` tanpa heading | Menciptakan puluhan region kosong tak bernama di pohon aksesibilitas | Gunakan `<section>` hanya untuk pengelompokan bab yang memiliki judul heading |

## Checklist Pemahaman

- [ ] Saya memahami perbedaan peran `<article>`, `<section>`, `<aside>`, dan `<div>`
- [ ] Halaman yang saya buat selalu memiliki tepat satu `<main>` dan satu `<h1>`
- [ ] Saya menggunakan `<a href>` untuk navigasi URL/anchor dan `<button>` untuk aksi interaktif
- [ ] Setiap elemen input formulir yang saya tulis selalu memiliki pasangan `<label for="...">`
- [ ] Saya dapat memeriksa peran (*role*) elemen di tab **Accessibility** Chrome DevTools

---

[← Kembali ke Daftar Lessons](../README.md)
