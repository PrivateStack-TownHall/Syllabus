# Assignment 3 - Halaman Berita dengan Landmark dan Heading Hierarchy

## Gambaran Tugas

Portal berita modern memiliki kepadatan informasi yang tinggi: terdapat lebih dari satu menu navigasi (navigasi utama situs dan navigasi topik/kategori), satu berita utama (*headline*), deretan kartu berita terbaru, hingga daftar topik populer. Tanpa penataan **landmark ARIA (`aria-label`)**, **hierarki heading yang ketat**, dan fitur **Skip to Main Content**, pengguna keyboard maupun pembaca layar harus menekan tombol `Tab` puluhan kali melewati menu navigasi setiap kali membuka halaman.

Pada tugas ini, kamu akan merancang halaman depan portal berita yang mempraktikkan standar aksesibilitas navigasi tingkat lanjut menggunakan HTML5 semantik dan CSS fokus keyboard.

## Prasyarat & Struktur Folder

Siapkan struktur folder proyek beserta minimal 4 gambar thumbnail berita:

```txt
portal-berita-semantic/
├── index.html
├── style.css
└── images/
    ├── headline.jpg
    ├── berita-1.jpg
    ├── berita-2.jpg
    └── berita-3.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Pasang Tautan *"Skip to Main Content"***: Tepat sebagai elemen pertama di dalam `<body>` (sebelum `<header>`), buat tautan `<a href="#main-content" class="skip-link">Lewati ke konten utama</a>`. Sembunyikan tautan ini di luar layar menggunakan CSS, lalu tampilkan secara mencolok saat menerima fokus keyboard (`.skip-link:focus`).
2. **Langkah 2 — Bedakan Dua Elemen `<nav>` dengan `aria-label`**:
   - Di dalam `<header>`, buat `<nav aria-label="Navigasi utama">` untuk menu global (Beranda, Redaksi, Tentang, Langganan).
   - Buat baris kedua `<nav aria-label="Kategori berita">` untuk topik berita (`#teknologi`, `#ekonomi`, `#sains`, `#olahraga`). Pemberian `aria-label` wajib dilakukan bila ada lebih dari satu `<nav>` agar pembaca layar tidak menyebut keduanya hanya sebagai *"navigation"* yang membingungkan.
3. **Langkah 3 — Bangun Area `<main id="main-content">`**:
   - Tetapkan satu `<h1>` jelas untuk identitas halaman atau judul laporan utama.
   - Buat `<section aria-labelledby="heading-headline">` untuk **Berita Utama (Headline)** dan `<section aria-labelledby="heading-terbaru">` untuk **Berita Terbaru** (minimal 3 kartu `<article>`).
   - Jaga urutan heading tanpa lompatan: `<h1>` → `<h2>` (judul section) → `<h3>` (judul masing-masing `<article>` berita).
4. **Langkah 4 — Tambahkan `<aside>` Kategori/Trending & `<footer>`**: Tambahkan `<aside aria-label="Berita terpopuler">` berisi daftar `<ol>` 5 berita terpopuler, lalu tutup halaman dengan `<footer>` berisi informasi redaksi dan `<nav aria-label="Tautan footer">`.
5. **Langkah 5 — Tata Gaya Fokus Keyboard yang Jelas**: Pastikan setiap tautan dan tombol memiliki gaya `:focus-visible` yang kontras (misalnya `outline: 3px solid #2563eb; outline-offset: 2px;`).

## Spesifikasi Elemen & Panduan Visual

| Komponen Portal | Markup & Atribut Wajib | Perilaku / Kriteria Visual |
| --- | --- | --- |
| Skip Link | `<a href="#main-content" class="skip-link">` | Tersembunyi default (`top: -100px`), muncul di pojok kiri atas saat `:focus` |
| Dua Blok Navigasi | `<nav aria-label="Navigasi utama">` & `<nav aria-label="Kategori berita">` | Masing-masing memiliki label unik tanpa kata *"navigasi"* ganda yang membingungkan |
| Konten Inti | `<main id="main-content">` | Target lompatan dari `.skip-link` |
| Kartu Berita | `<article>` di dalam `<section>` | Memuat `<img>` (`alt`), kategori, judul `<h3>`, `<time datetime="...">`, dan ringkasan `<p>` |
| Sidebar Populer | `<aside aria-label="Berita terpopuler">` | Menggunakan daftar berurut `<ol>` peringkat 1 sampai 5 |

**Contoh Implementasi Skip Link & Multi-Nav (`index.html` & `style.css`):**

```html
<body>
  <a href="#main-content" class="skip-link">Lewati ke konten utama</a>

  <header class="site-header">
    <div class="brand-row">
      <a href="./index.html" class="brand-logo">WartaDigital</a>
      <nav aria-label="Navigasi utama">
        <ul class="nav-list">
          <li><a href="./index.html">Beranda</a></li>
          <li><a href="#terbaru">Terbaru</a></li>
          <li><a href="#populer">Populer</a></li>
        </ul>
      </nav>
    </div>

    <nav aria-label="Kategori berita" class="category-bar">
      <ul class="nav-list">
        <li><a href="#teknologi">Teknologi</a></li>
        <li><a href="#desain">Desain UI/UX</a></li>
        <li><a href="#sains">Sains</a></li>
      </ul>
    </nav>
  </header>

  <main id="main-content">
    <h1>Laporan Utama & Berita Teknologi Hari Ini</h1>

    <section id="terbaru" aria-labelledby="judul-terbaru">
      <h2 id="judul-terbaru">Berita Terbaru</h2>
      <article class="news-card">
        <h3><a href="#main-content">Standar Web Aksesibel Semakin Diadopsi Industri</a></h3>
        <time datetime="2026-04-02">2 April 2026</time>
        <p>Ringkasan berita singkat dua kalimat yang padat dan jelas.</p>
      </article>
    </section>
  </main>
</body>
```

```css
.skip-link {
  position: absolute;
  top: -100px;
  left: 16px;
  background-color: #1e3a8a;
  color: #ffffff;
  padding: 10px 16px;
  border-radius: 0 0 8px 8px;
  font-weight: 700;
  text-decoration: none;
  z-index: 100;
}

.skip-link:focus {
  top: 0;
}

a:focus-visible,
button:focus-visible {
  outline: 3px solid #2563eb;
  outline-offset: 2px;
}
```

## Panduan Pengujian Mandiri

1. **Tes Fungsi *Skip to Main Content***: Muat ulang halaman di Chrome, jangan gerakkan mouse, lalu tekan tombol `Tab` **satu kali**. Tombol *"Lewati ke konten utama"* harus langsung muncul di kiri atas! Tekan `Enter`, lalu tekan `Tab` sekali lagi — fokus keyboard harus langsung berada di tautan pertama di dalam `<main>`, melewati belasan link di header.
2. **Periksa Landmark `<nav>` di DevTools**: Buka DevTools → panel **Accessibility** pada kedua elemen `<nav>`. Pastikan *Accessible Name* keduanya terbaca jelas (`"Navigasi utama"` dan `"Kategori berita"`).
3. **Verifikasi Urutan Tab Keseluruhan**: Tekan `Tab` dari atas hingga footer halaman untuk memastikan urutan fokus bergerak logis dari atas ke bawah tanpa ada elemen interaktif yang kehilangan garis fokus (`outline`).

## Checklist Pengumpulan

- [ ] Tautan *"Skip to main content"* terpasang paling atas di `<body>`, muncul saat difokuskan `Tab`, dan melompat ke `<main id="main-content">`
- [ ] Terdapat minimal 2 elemen `<nav>` yang masing-masing dibedakan dengan atribut `aria-label` yang jelas
- [ ] Setiap berita dibungkus `<article>` lengkap dengan `<img>` (`alt`), `<time datetime="...">`, dan ringkasan
- [ ] Hierarki heading berjalan ketat `<h1>` → `<h2>` → `<h3>` tanpa melompati level
- [ ] Seluruh tautan memiliki indikator `:focus-visible` yang terlihat jelas saat dinavigasi memakai keyboard

---

[← Kembali ke Daftar Assignment](../README.md)
