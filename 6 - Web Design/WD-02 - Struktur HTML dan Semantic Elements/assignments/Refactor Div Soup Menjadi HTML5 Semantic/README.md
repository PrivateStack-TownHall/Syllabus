# Assignment 1 - Refactor Div Soup Menjadi HTML5 Semantic

## Gambaran Tugas

Di banyak proyek web lama, kamu akan sering menemukan istilah **Div Soup** — yaitu kode HTML yang seluruh bagiannya dibungkus menggunakan `<div>` berlapis-lapis seperti `<div class="header">`, `<div class="menu">`, `<div class="post">`, hingga `<div class="btn">`. Meskipun tampilannya di layar bisa terlihat normal berkat CSS, halaman seperti ini sulit dipahami oleh *screen reader* (pembaca layar tunanetra), mesin pencari (SEO), maupun rekan kerja satu tim.

Pada tugas ini, kamu diberikan potongan kode *Div Soup* sebuah halaman profil perusahaan teknologi. Tugasmu adalah melakukan **refactoring** (perombakan struktur kode tanpa merusak tampilan visualnya) menjadi dokumen HTML5 semantik yang bersih, bermakna, dan dapat dioperasikan menggunakan keyboard.

## Prasyarat & Struktur Folder

Buat struktur folder proyek berikut untuk mengerjakan hasil refactor:

```txt
refactor-semantic/
├── index.html
├── style.css
└── images/
    └── office-banner.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Pelajari Kode Awal (*Div Soup*)**: Perhatikan potongan kode bermasalah pada bagian spesifikasi di bawah. Identifikasi setiap blok `<div>` dan `<span>` yang sebenarnya memiliki peran semantik spesifik di HTML5.
2. **Langkah 2 — Ganti Landmark Utama Halaman**:
   - Ubah `<div class="top-bar">` menjadi `<header class="site-header">`.
   - Ubah `<div class="menu">` menjadi `<nav aria-label="Navigasi utama">` yang berisi daftar `<ul>` dan `<li>` dengan elemen `<a href="...">` asli.
   - Ubah `<div class="page-content">` menjadi satu-satunya elemen `<main>` di halaman.
   - Ubah `<div class="bottom-bar">` menjadi `<footer class="site-footer">`.
3. **Langkah 3 — Perbaiki Elemen Heading, Section, Article & Aside**:
   - Ganti `<div class="big-title">` dan `<div class="sub-title">` menjadi hierarki heading yang benar (`<h1>`, `<h2>`, `<h3>`).
   - Bungkus kelompok layanan/fitur dengan `<section>`, kartu pengumuman/berita mandiri dengan `<article>`, dan kotak info jam operasional di samping dengan `<aside>`.
4. **Langkah 4 — Perbaiki Elemen Interaktif (`<a>` vs `<button>`)**:
   - Semua menu perpindahan halaman/section wajib memakai `<a href="...">` (bukan `<span>`).
   - Tombol aksi seperti *"Hubungi Tim Kami"* atau *"Unduh Brosur"* yang memicu aksi di halaman wajib memakai `<button type="button">` (bukan `<div class="button">`), agar bisa difokuskan dengan tombol `Tab` di keyboard.
5. **Langkah 5 — Sesuaikan Selector di `style.css`**: Pastikan class atau selector di `style.css` tetap menata tampilan halaman dengan rapi, kontras, dan tidak menyisakan `<div>` yang tidak perlu.

## Spesifikasi Elemen & Panduan Visual

| Kode Awal (*Div Soup* — Dilarang) | Hasil Refactor Semantik (Wajib) | Alasan Perubahan |
| --- | --- | --- |
| `<div class="header">` | `<header class="site-header">` | Menandai landmark kepala halaman |
| `<div class="nav">` + `<span>Home</span>` | `<nav>` + `<ul><li><a href="...">` | Tautan dapat diklik & difokuskan keyboard |
| `<div class="big-title">` | `<h1>` (dan `<h2>` / `<h3>` berurutan) | Memberi struktur topik bagi SEO & pembaca layar |
| `<div class="main-wrapper">` | `<main>` | Menandai area konten inti unik halaman |
| `<div class="news-card">` | `<article class="news-card">` | Konten berita bersifat mandiri (*self-contained*) |
| `<div class="sidebar-info">` | `<aside class="sidebar-info">` | Informasi pendukung di luar alur berita utama |
| `<div class="btn">Kirim</div>` | `<button type="button" class="btn">Kirim</button>` | Dapat diakses via tombol `Tab`, `Enter`, dan `Space` |
| `<div class="footer">` | `<footer class="site-footer">` | Menandai informasi hak cipta & kaki halaman |

**Kode Awal *Div Soup* yang Harus Kamu Refactor:**

```html
<!-- KODE LAMA (JANGAN DISALIN MENTAH — UBAH KE HTML5 SEMANTIK!) -->
<div class="header">
  <div class="logo">NusantaraTech</div>
  <div class="nav">
    <span>Beranda</span>
    <span>Layanan</span>
    <span>Kontak</span>
  </div>
</div>

<div class="content">
  <div class="hero">
    <div class="big-title">Solusi Desain Web Modern</div>
    <div>Kami membantu UMKM membangun kehadiran digital yang cepat dan aksesibel.</div>
    <div class="btn">Konsultasi Gratis</div>
  </div>

  <div class="updates">
    <div class="section-title">Kabar Terbaru</div>
    <div class="card">
      <div class="card-title">Peluncuran Sistem Desain v2</div>
      <div class="date">12 Oktober 2026</div>
      <div>Pembaruan komponen antarmuka dengan standar aksesibilitas terbaru.</div>
    </div>
  </div>

  <div class="side-box">
    <div class="section-title">Jam Operasional</div>
    <div>Senin – Jumat, 09.00 – 17.00 WIB</div>
  </div>
</div>

<div class="footer">Copyright 2026 NusantaraTech</div>
```

```css
/* Contoh penataan dasar di style.css setelah refactor */
body {
  margin: 0;
  font-family: system-ui, sans-serif;
  background-color: #f8fafc;
  color: #0f172a;
  line-height: 1.6;
}

.site-header,
main,
.site-footer {
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
}

.btn {
  padding: 10px 18px;
  background-color: #1d4ed8;
  color: #ffffff;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1rem;
}
```

## Panduan Pengujian Mandiri

1. **Uji Navigasi Keyboard (`Tab`)**: Buka `index.html` di browser, klik area kosong di bagian paling atas, lalu tekan tombol `Tab` berkali-kali. Pastikan lingkaran fokus (*focus ring*) berpindah melewati semua tautan di `<nav>` dan berhenti tepat pada elemen `<button>`. (Pada kode `<div class="btn">` lama, tombol `Tab` akan melewatinya begitu saja!).
2. **Periksa Pohon Aksesibilitas di DevTools**: Buka Chrome DevTools (`F12`) → tab **Elements** → di panel sebelah kanan pilih sub-tab **Accessibility** (ikon manusia). Klik elemen `<header>`, `<nav>`, `<main>`, dan `<button>` untuk memverifikasi peran (*Role*) masing-masing terdeteksi sebagai `banner`, `navigation`, `main`, dan `button`.
3. **Pastikan Bebas Div Semu**: Tekan `Ctrl + F` di dalam `index.html` dan cari `<div`. Pastikan tidak ada lagi `<div class="header">`, `<div class="nav">`, `<div class="footer">`, atau `<div class="btn">`. `<div>` hanya boleh tersisa bila murni dibutuhkan untuk pengelompokan layout CSS tanpa makna semantik.

## Checklist Pengumpulan

- [ ] Seluruh struktur landmark memakai `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, dan `<footer>`
- [ ] Hanya terdapat 1 elemen `<main>` dan 1 elemen `<h1>` di dalam dokumen
- [ ] Tanggal pengumuman menggunakan tag `<time datetime="YYYY-MM-DD">` yang valid
- [ ] Seluruh item menu memakai `<a href="...">` dan tombol aksi memakai `<button>` (bukan `<div>` atau `<span>`)
- [ ] Tampilan halaman tertata bersih menggunakan `style.css` eksternal dan dapat dinavigasi dengan tombol `Tab`

---

[← Kembali ke Daftar Assignment](../README.md)
